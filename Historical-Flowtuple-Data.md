The flowtuple data is an aggregated form of the raw packet data collected through the STARDUST system, which groups together packets which are almost certainly duplicates into a single entity. For instance, if a host sent a million TCP SYNs to a target within the telescope IP space, all of which were the same (e.g. same TTL, same packet size, same source/dest ports, etc), this would appear as a single flowtuple entry (with a packet count of one million) as opposed to appearing as one million packets in the raw packet data.

Flowtuple data is also tagged with additional properties which have been derived from the source IP address for that flowtuple, such as geo-location data for the source IP or whether we think the source address was spoofed.

Flowtuple data is stored in Openstack Swift using the Apache Avro data format. Users can access the Avro files directly, if desired, but the best way to work with the flowtuple data is to use our Pyspark API to run queries against the flowtuple data using the Spark cluster. This is the main benefit of working with flowtuple data rather than the raw packet data.

### Flowtuple definition
A STARDUST flowtuple has a slightly different definition to what one might commonly think of when they hear the term _flowtuple_ (i.e. the 5-tuple of source IP, dest IP, source port, dest port and transport protocol). Because we are often dealing with unsolicited one-way traffic, it is useful for us to extend the definition of a flowtuple so that we can distinguish between traffic that may have been triggered in a different way (e.g. TCP SYN vs a TCP SYN ACK, a 40 byte packet vs a 64 byte one etc).

Therefore, the definition of a flowtuple is a set of one or more packets that share the same values for all of the following properties:

 * time -- the time interval in which the packets were observed
 * source IP
 * destination IP
 * source port (ICMP type for ICMP packets)
 * destination port (ICMP code for ICMP packets)
 * transport protocol
 * IP TTL
 * TCP flags (if the protocol is TCP)
 * IP length

### Intervals
During the collection process flowtuples are reported on a regular basis. For the UCSD telescope, an interval of 60 seconds is used. When an interval boundary is reached, all known flowtuples are written to disk with their current packet counts and the timestamp at the start of the interval. Between intervals, the packet count for any given flowtuple is reset to zero. Therefore any packet count associated with a given flowtuple record applies to the corresponding interval _only_; the count is not cumulative.

The Avro file that flowtuple records are being written into is rotated every hour, on the exact hour boundary (i.e. 1:00, 2:00, 3:00...). Each Avro file uploaded to the Swift object store, aside from the very first one and any that are affected by outages, will contain flowtuples for 60 consecutive intervals.  

### Contents of a flowtuple record

Fields are described below in the order that they appear in the Avro schema for a flowtuple file.

| Field Name | Avro Type | corsaro3 Only | Description |
| ---------- | --------- | ------------- | ----------- |
| `time` | long | No | The timestamp (in seconds since the epoch) at the start of the interval that this flowtuple belongs to. |
| `src_ip` | long | No | The IPv4 address that (supposedly) sent the packets belonging to this flowtuple (stored as a 32 bit integer). |
| `dst_ip` | long | No | The IPv4 address that the packets belonging to this flowtuple were sent to (stored as a 32 bit integer). |
| `src_port` | int | No | For TCP and UDP flowtuples, the value of the source port from the corresponding header. For ICMP flowtuples, the value of the ICMP type. |
| `dst_port` | int | No | For TCP and UDP flowtuples, the value of the destination port from the corresponding header. For ICMP flowtuples, the value of the ICMP code. | 
| `protocol` | int | No | The transport protocol for the flowtuple, as per [the IANA allocation](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml) (e.g. 6 == TCP, 17 == UDP, 1 == ICMP). |
| `ttl` | int | No | The TTL as reported by the IP header for the flowtuple packets. |
| `tcp_flags` | int | No | The TCP flags that were set for packets within this flowtuple (only applies if the protocol was TCP, will be zero otherwise). See below for a description of how to interpret the TCP flags field. |
| `ip_len` | int | No | The length of each packet within this flowtuple, as reported by the IP header. |
| `tcp_synlen` | int | Yes | If the flowtuple describes TCP SYN packets (not SYN ACKs), this field will contain the size of the first observed TCP header (including options). Otherwise, this will be zero. |
| `tcp_synwinlen` | int | Yes | If the flowtuple describes TCP SYN packets (not SYN ACKs), this field will contain the value of the window size field in the TCP header. This field does **NOT** account for any window scaling options later in the header; it just reports the raw value from the 16 bit field in the header. Will be zero for non-TCP SYN flowtuples. |
| `packet_cnt` | long | No | The number of packets seen in the described interval that matched this flowtuple, i.e. `(time, src_ip, dst_ip, src_port, dst_port, protocol, ttl, tcp_flags, ip_len)`. |
| `is_spoofed` | int | Yes | If the corsaro tagging software thinks that the source address for this flowtuple has been spoofed, this will be set to 1. Otherwise it will be set to 0. See [Spoofing Detection](https://github.com/CAIDA/stardust-tools/wiki/Spoofing-Detection) for more information about how spoofing is detected. |
| `is_masscan` | int | Yes | If the corsaro tagging software thinks that the packets for this flowtuple were generated by the [masscan tool](https://github.com/robertdavidgraham/masscan), this will be set to 1. Otherwise it will be set to 0. |
| `maxmind_continent` | string | No | A two character code describing the geo-located continent for the source IP address, according to the Maxmind geo-location database at the time of collection. If Maxmind was not available at the time of collection, or the IP address lookup was unsuccessful, this will be set to `??`. |
| `maxmind_country` | string | No | A two character code (from ISO 3166) describing the geo-located country for the source IP address, according to the Maxmind geo-location database at the time of collection. If Maxmind was not available at the time of collection, or the IP address lookup was unsuccessful, this will be set to `??`. |
| `netacq_continent` | string | No | A two character code describing the geo-located continent for the source IP address, according to the Netacq-Edge geo-location database at the time of collection. If Netacq-Edge was not available at the time of collection, or the IP address lookup was unsuccessful, this will be set to `??`. Note that this field is only available to users affiliated with CAIDA due to licensing regulations. |
| `netacq_country` | string | No | A two character code (from ISO 3166) describing the geo-located country for the source IP address, according to the Netacq-Edge geo-location database at the time of collection. If Netacq-Edge was not available at the time of collection, or the IP address lookup was unsuccessful, this will be set to `??`. Note that this field is only available to users affiliated with CAIDA due to licensing regulations. |
| `prefix2asn` | long | No | The ASN that the source IP address belongs to, according to the `prefix2asn` database at the time of collection. |

**Corsaro3 records vs earlier records:** as part of the corsaro3 re-write of the flowtuple collection code, some new fields have been added to the flowtuple record. Flowtuples collected prior to the deployment of the corsaro3 code have been converted to the new record format, but the values for these records should be considered invalid and ignored. The fields that were added were:

 * `tcp_synlen`
 * `tcp_synwinlen`
 * `is_spoofed`
 * `is_masscan`

**TCP Flags:** TCP flags are expressed as an 8 bit bitmask, which shows which TCP flags were set in the TCP header. Note that the "NS" flag is currently not included due to historical reasons. The arrangement of bits in this field matches the order that the bits appear in the TCP header, from most significant bit to least significant bit. Specifically, the TCP flags field can be interpreted according to the following diagram:

| MSB |     |     |     |     |     |     | LSB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CWR | ECE | URG | ACK | PSH | RST | SYN | FIN |

For example, a TCP SYN ACK packet (assuming no other flags are set) would have a TCP flags value of 0b00010010 (18 in decimal). A TCP RST packet would have a TCP flags value of 0b00000100 (4 in decimal).