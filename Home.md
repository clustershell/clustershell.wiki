# Welcome to the ClusterShell Wiki

ClusterShell is an event-based Python library to execute commands on local or distant cluster nodes in parallel depending on the selected engine and worker mechanisms. The library provides advanced nodeset and [[NodeGroups]] handling methods. Its goal is to improve the administration of cluster by providing a lightweight but scalable API for developers. Also, [[clush]], [[clubak]] and [[nodeset]], three convenient command-line tools using the library are included.

## ![](http://cea-hpc.github.com/clustershell/images/wiki/presentation.png) Why you need ClusterShell

### Beyond shell scripts: easily write cluster-aware scripts in Python
ClusterShell allows for running commands in parallel on very large Linux clusters using present remote shell facilities on your cluster like SSH. It is designed to easily write administrative scripts or applications for clusters. A very simple example of ClusterShell script speaks louder than words (also see [NodeSet](NodeSet-%28class%29), [Task](Task-%28class%29)):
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
The library defines a node groups syntax (through the [NodeSet](NodeSet-%28class%29) class) and allows you to bind several group sources to your ClusterShell-ready applications. The [[nodeset]] command allows you to easily compute node-set operations from the shell:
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

* Stable version: 1.5.1
* Development version: [milestone:2.0]
* Deprecated versions: 1.0, 1.1, 1.2 ([milestone:1.2 milestone notes]), 1.3.3 ([milestone:1.3 milestone notes]), 1.4.3 ([milestone:1.4.3], [milestone:1.4.2], [milestone:1.4.1], [milestone:1.4] milestone notes)
* Supported plateforms are RHEL5, RHEL6, Fedora 11-16 and Debian.
* If you're stuck with Python 2.3 (RHEL4), you can still use version 1.1.

## ![](http://cea-hpc.github.com/clustershell/images/wiki/reload.png) Download

### Tarball

* [Download latest version from Sourceforge](http://sourceforge.net/projects/clustershell/files/)
* [Alternate download from pypi.python.org](http://pypi.python.org/pypi/ClusterShell)

### Fedora, RedHat and CentOS RPMS

Two ClusterShell RPM packages are available:

* ``clustershell.noarch`` owns the tools and library
* ``vim-clustershell.noarch`` is an optional RPM which adds VIM syntax files for ClusterShell configuration files.

#### From Sourceforge
Latest ClusterShell release RPMS are available on Sourceforge:

* [Download latest version from Sourceforge](http://sourceforge.net/projects/clustershell/files/)

#### Fedora/EPEL repositories
ClusterShell is part of [Fedora Linux](http://fedoraproject.org/). ''Yum'' makes it easy to get it:
```bash
$ yum install clustershell vim-clustershell
```

You can also check this Fedora "stable" download matrix (v1.5.1):

<table>
    <tr>
        <td>Fedora 15</td>
        <td><a href="http://download.fedora.redhat.com/pub/fedora/linux/updates/15/x86_64/clustershell-1.5.1-1.fc15.noarch.rpm">RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/fedora/linux/updates/15/x86_64/vim-clustershell-1.5.1-1.fc15.noarch.rpm">VIM syntax files RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/fedora/linux/updates/15/SRPMS/clustershell-1.5.1-1.fc15.src.rpm">Source RPM</a></td>
    </tr>
    <tr>
        <td>Fedora 14</td>
        <td><a href="http://download.fedora.redhat.com/pub/fedora/linux/updates/14/x86_64/clustershell-1.5.1-1.fc14.noarch.rpm">RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/fedora/linux/updates/14/x86_64/vim-clustershell-1.5.1-1.fc14.noarch.rpm">VIM syntax files RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/fedora/linux/updates/14/SRPMS/clustershell-1.5.1-1.fc14.src.rpm">Source RPM</a></td>
    </tr>
    <tr>
        <td>Fedora 13</td>
        <td><a href="http://download.fedora.redhat.com/pub/fedora/linux/updates/testing/13/x86_64/clustershell-1.5.1-1.fc13.noarch.rpm">RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/fedora/linux/updates/testing/13/x86_64/vim-clustershell-1.5.1-1.fc13.noarch.rpm">VIM syntax files RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/fedora/linux/updates/testing/13/SRPMS/clustershell-1.5.1-1.fc13.src.rpm">Source RPM</a></td>
    </tr>
    <tr>
        <td>EPEL 6</td>
        <td><a href="http://download.fedora.redhat.com/pub/epel/6/x86_64/repoview/clustershell.html">RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/epel/6/x86_64/repoview/vim-clustershell.html">VIM syntax files RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/epel/6/SRPMS/repoview/clustershell.html">Source RPM</a></td>
    </tr>
    <tr>
        <td>EPEL 5</td>
        <td><a href="http://download.fedora.redhat.com/pub/epel/5/x86_64/repoview/clustershell.html">RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/epel/5/x86_64/repoview/vim-clustershell.html ">VIM syntax files RPM</a></td>
        <td><a href="http://download.fedora.redhat.com/pub/epel/5/SRPMS/repoview/clustershell.html">Source RPM</a></td>
    </tr>
</table>

#### Debian

* Packages for Debian are also available. Check [[http://packages.debian.org/clustershell]] to see which version is available for each Debian release. Currently, packages are available for, at least:
 * [wheezy](http://packages.debian.org/wheezy/clustershell) _(Testing)_
 * [sid](http://packages.debian.org/sid/clustershell) _(Unstable)_

#### Ubuntu

* Packages for Ubuntu are available on _universe_ repository. Check [[http://packages.ubuntu.com/clustershell]].
  * [natty](http://packages.ubuntu.com/natty/clustershell)
  * [oneiric](http://packages.ubuntu.com/oneiric/clustershell)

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
 * [NodeSet](NodeSet-%28class%29)
 * [RangeSet](RangeSet-%28class%29)
 * [Task](Task-%28class%29)
 * [EventHandler](EventHandler-%28class%29)
* Comparison with [[Pdsh]]

## ![](http://cea-hpc.github.com/clustershell/images/wiki/contribute.png) Contact/Contribute

* [Bug reports](/cea-hpc/clustershell/issues): to report bugs, login with your github account and use [New Issue link](/cea-hpc/clustershell/issues/new)
* Contact us through clustershell-devel@lists.sourceforge.net ([subscribe to it](https://lists.sourceforge.net/lists/listinfo/clustershell-devel))
* Support us by telling [Ohloh](http://www.ohloh.net/p/clustershell) you like it. :)
* [/.](http://slashdot.org/journal/266980/A-Quick-Look-on-ClusterShell)

