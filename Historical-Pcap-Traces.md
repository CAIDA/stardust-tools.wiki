Packets captured by the UCSD network telescope infrastructure are written to pcap trace files and archived to disk for later analysis.

### Accessing the traces
The most recently generated trace files for the UCSD network telescope can be found in the `telescope-ucsdnt-pcap-live` container in the Swift object store. The files in this container typically cover the last 30 days or so of telescope traffic. As new trace files are created, older trace files will be rotated out and moved to a separate archive where they cannot be easily reached by STARDUST users.

Archived files can be brought back from the archive and into a container upon request, but this will not be an instantaneous process and will require manual intervention from a STARDUST administrator. Also, space on the Swift object store is limited so the amount of archived data that can be made available at any one time will be restricted. Please bear these limitations in mind when making a request for archived pcap data.

**[Libtrace](Libtrace)** is the recommended method for reading and processing the pcap trace files, as it natively supports reading compressed pcaps through the Swift API.

Alternatively, if you have your own non-libtrace code that you want to run against the traces (e.g. something written using libpcap), you can use the `wandiocat` tool to stream the pcaps directly from Swift into your program (assuming it accepts stdin as an input source). If your system does not have wandiocat installed (it should be on any STARDUST VM or container by default), [some useful instructions can be found here.](https://github.com/wanduow/wandio/wiki/Installing-via-Debian-Package)

For instance, you can pipe a pcap trace from the Swift object store in `tcpdump` by doing something like:

    wandiocat swift://telescope-ucsdnt-pcap-live/datasource=ucsd-nt/year=X/month=Y/day=Z/ucsd-nt.TIMESTAMP.pcap.gz | tcpdump -r - <other tcpdump flags> | less

Obviously, replace 'X', 'Y', 'Z' and 'TIMESTAMP' with appropriate values for the pcap trace you want to examine. Note that the traces contain a lot of packets, hence my suggestion to use `less` as a sink for the output.

**Please do not download the pcap files to your VM / container** -- the files are large and your disk space allocation is going to be relatively small. Use **libtrace** or `wandiocat` to stream the data to you from the Swift object store, instead.

### Packet properties
Packets contained within the pcap traces are unanonymised and not truncated in any way. They should exactly match what was observed on the wire at the telescope capture point.