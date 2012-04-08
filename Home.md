# Welcome to the ClusterShell Wiki

ClusterShell is an event-based Python library to execute commands on local or distant cluster nodes in parallel depending on the selected engine and worker mechanisms. The library provides advanced node sets and [[node groups|NodeGroups]] handling methods. Its goal is to improve the administration of cluster by providing a lightweight but scalable API for developers. Also, [[clush]], [[clubak]] and [[nodeset]], three convenient command-line tools using the library are included.

## ![](http://cea-hpc.github.com/clustershell/images/wiki/presentation.png) Why you need ClusterShell

### Write cluster-aware scripts in Python
ClusterShell allows for running commands in parallel on very large Linux clusters using present remote shell facilities on your cluster like SSH. Beyond traditional shell scripts, it is designed to easily write administrative scripts or applications for clusters in Python. A very simple example of ClusterShell script speaks louder than words (also see [[NodeSet|NodeSet-(class)]], [[Task|Task-(class)]]):

```python
from ClusterShell.Task import task_self, NodeSet

task = task_self()
task.run("/bin/uname -r", nodes="callisto[36-39,133]")

for output, nodes in task.iter_buffers():
    print NodeSet.fromlist(nodes), output
```

### Use the best parallel shell tool
ClusterShell comes with a full-featured command line ([[clush]]) for sending cluster commands and gathering output data. Some very simple examples follow:

```bash
$ clush -b -w callisto[32-157] uname -r
---------------
callisto[32-157]
---------------
2.6.18-164.11.1.el5
```

```bash
$ clush -b -r -w callisto[32-157] uname -r
---------------
@chassis[1-7]
---------------
2.6.18-164.11.1.el5
```

### Improve your admin life with node groups
The library defines a node groups syntax (through the [[NodeSet|NodeSet-(class)]] class) and allows you to bind several group sources to your ClusterShell-ready applications. The [[nodeset]] command allows you to easily compute node-set operations from the shell:

```bash
$ nodeset -f donut[1-9] -x donut[2,5]
donut[1,3-4,6-9]

$ nodeset -e pizza[2-22/2]
pizza2 pizza4 pizza6 pizza8 pizza10 pizza12 pizza14 pizza16 pizza18 pizza20 pizza22

$ for node in $(nodeset -e pizza[2-640]); do something_with $node; done
```
...and NodeGroups too:

```bash
$ nodeset -f @oss @mds
callisto[4-24]

$ nodeset -r @oss @mds
@lustre
```

## ![](http://cea-hpc.github.com/clustershell/images/wiki/download.png) Releases

* Stable version: [1.6](https://github.com/cea-hpc/clustershell/issues?milestone=12&state=closed)
* Development version: [2.0](https://github.com/cea-hpc/clustershell/issues?milestone=13&state=open)
* Supported plateforms are RHEL5, RHEL6, Fedora 11-16, Debian, Ubuntu and Arch Linux.
* If you're stuck with Python 2.3 (RHEL4), you can still use version [1.1](http://sourceforge.net/projects/clustershell/files/clustershell/1.1/).

## ![](http://cea-hpc.github.com/clustershell/images/wiki/reload.png) Download

* [[Get ClusterShell|GetClusterShell]]

## ![](http://cea-hpc.github.com/clustershell/images/wiki/doc.png) Documentation

 * Online [Epydoc](http://epydoc.sourceforge.net/) html documentation for developers:
   * Version 1.4.3 (stable, Python2.4+)
     * [[http://packages.python.org/ClusterShell]]
   * Old versions:
     * [Version 1.3 (stable, Python2.4+)](http://clustershell.sourceforge.net/csdoc-1.3/) ([milestone:1.3 milestone notes])
     * [Version 1.1 (stable, Python2.3)](http://clustershell.sourceforge.net/csdoc-1.1/)
 * [Class diagram for version 1.1](http://clustershell.sourceforge.net/CS11design.png)
 * [ClusterShell Quick Overview slides (June 2011, v1.4/1.5)](http://sourceforge.net/apps/trac/clustershell/raw-attachment/wiki/Documents/ClusterShell_overview_June2011.pdf)

### Presentation and example pages
* General
 * [[NodeGroups]]
* Libray
 * [[NodeSet|NodeSet-(class)]]
 * [[RangeSet|RangeSet-(class)]]
 * [[Task|Task-(class)]]
 * [[EventHandler|EventHandler-(class)]]
* Comparison with [[Pdsh]]

## ![](http://cea-hpc.github.com/clustershell/images/wiki/contribute.png) Contact/Contribute

* [Bug reports](/cea-hpc/clustershell/issues): to report bugs, login with your github account and use [New Issue link](/cea-hpc/clustershell/issues/new)
* [[Contributors|Thanks]]
* Contact us through clustershell-devel@lists.sourceforge.net ([subscribe to it](https://lists.sourceforge.net/lists/listinfo/clustershell-devel))
* Support us by telling [Ohloh](http://www.ohloh.net/p/clustershell) you like it. :)
* [/.](http://slashdot.org/journal/266980/A-Quick-Look-on-ClusterShell)

