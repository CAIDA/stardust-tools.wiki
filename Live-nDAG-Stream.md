In addition to post-processing archived pcap files, STARDUST users can also perform real-time analysis against a live feed of the traffic observed at the UCSD network telescope.

This feed is known as the "nDAG stream": DAG refers to the DAG hardware capture card that is used to capture the telescope traffic and the "n" stands for "network" (to reflect that we are taking a DAG capture and exporting it directly to multiple users via a network).

The nDAG methodology and protocol were invented specifically for the STARDUST project. There is a section further down this page that explains how nDAG works, but it is not necessary to fully understand nDAG to be able to make use of the live packet feed. 

### Receiving the Live Stream

Libtrace has built-in support for receiving packets via nDAG (as of version 4.0.2), so any libtrace programs or tools can use nDAG as an input source.

#### Limbo VMs

To access the UCSD telescope stream on a limbo VM, the URI that you'll want to use is:

    ndag:ens4,225.44.0.1,44000

You may need to replace `ens4` with the name of the interface that is on the `10.224.0.0/16` network. 

#### STARDUST containers

To access the UCSD telescope stream within a container, the URI to use will be:

    ndag:eth1,225.44.0.1,44000

#### Testing

`tracepktdump` is a good tool for testing whether your nDAG URI is correct. For instance,

    tracepktdump -c 5 ndag:eth1,225.44.0.1,44000

should result in 5 packets immediately being decoded and dumped to your terminal.

#### Parallelism
The UCSD telescope nDAG stream is delivered as eight (8) parallel streams. Packets within each stream are guaranteed to be in chronological order, but we can make no guarantees about the relative ordering of packets
between different streams.

For that reason, we strongly recommend that any libtrace analysis programs that are used with the nDAG feed are pre-configured to run eight processing threads of their own (one for each of the nDAG streams). Less threads will result in multiple streams being processed by the same thread and therefore the chronological order of packets cannot be guaranteed for each thread.

If you are using a pre-built libtrace tool that supports parallelism (e.g. `tracertstats`), then there will be a `-t` command line option which you can use to set the number of processing threads.

If you are writing your own parallel libtrace program, you can call the function `trace_set_perpkt_threads()` to specify the number of processing threads to use -- make sure you call this before you call `trace_pstart()`.


### Keeping Up
The nDAG stream is delivered to your VM / container using UDP multicast and are received using the standard kernel networking stack. There are no retransmits and there is no significant amount of buffering, so the onus is on you to ensure that you are processing packets quickly enough to prevent other packets from being dropped by the host networking stack.

Here are some tips to help you develop code that can keep up:
 * Make sure your program is configured to use 8 processing threads, as described above.
 * Have the per packet callback functions in your processing threads do as little work as possible before returning the packet. If you are doing a non-trivial amount of work, consider using libtrace functions to extract the information you need from the packet, save that into a structure, then pass that structure off to a separate worker thread for further analysis.
 * Avoid blocking operations in your per packet callback, especially if you're putting something into a queue for analysis by another thread.
 * Use a library like tcmalloc for more efficient memory allocation and freeing, especially if you're doing a lot of small mallocs and frees in a parallel environment.
 * At some point, you may need to combine the results from your eight threads together. If this is a heavy task (and it probably will be in a lot of cases), you need to make sure it doesn't affect the ability of the other threads to continue processing packets. In some cases, it may be better to have each thread write its own "interim" results to disk, then use a separate process to combine them into a single result separate to your main processing code (see `corsaroftmerge` and the `corsarotrace` flowtuple plugin for an example of how we do this in practice).
 * Use `trace_get_statistics()` to get an idea of whether you are losing packets due to being too slow. The `missing` statistic is the number you're interested in here; note that this number describes the number of nDAG frames that have been lost and a frame may contain multiple captured packets. Consider using a tick callback function in your parallel libtrace callback set to regularly report whether you are losing packets or not.

Occasionally, the UCSD telescope may get hammered with an exceptionally high packet rate due to some Internet event. In those situations, it is possible that your VM / container won't have enough resources to cope with traffic at that rate, regardless of the efficiency of your analysis software.

### nDAG Design
TODO
