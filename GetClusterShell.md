# Get ClusterShell

## Fedora, RedHat and CentOS RPMS

Two ClusterShell RPM packages are available:

* ``clustershell.noarch`` owns the tools and library
* ``vim-clustershell.noarch`` is an optional RPM which adds VIM syntax files for ClusterShell configuration files.

### Fedora
ClusterShell is part of [Fedora Linux](http://fedoraproject.org/). `yum` makes it easy to get it (do not disable the Fedora _updates_ repository):
```bash
$ yum install clustershell vim-clustershell
```

### CentOS/RHEL using EPEL
ClusterShell is part of EPEL repository (EL5, EL6 and EL7). [Enable EPEL repository](http://fedoraproject.org/wiki/EPEL/FAQ#Using_EPEL), then `yum` makes it easy to get it:
```bash
$ yum install clustershell vim-clustershell
```

## Debian

Packages for Debian are also available. Check [[http://packages.debian.org/clustershell]] to see which version is available for each Debian release. Currently, packages are available for, at least:

* [squeeze-backports](https://packages.debian.org/squeeze-backports/clustershell) _(Squeeze-Backports)_
* [wheezy](https://packages.debian.org/wheezy/clustershell) _(oldstable)_
* [jessy](https://packages.debian.org/jessie/clustershell) _(stable)_
* [stretch](https://packages.debian.org/stretch/clustershell) _(testing)_
* [sid](https://packages.debian.org/sid/clustershell) _(unstable)_

## Ubuntu

Packages for Ubuntu are available on _universe_ repository. Check [[http://packages.ubuntu.com/clustershell]].

## Arch Linux

Packages for Arch Linux are available in Arch User Repository (AUR):

* [[http://aur.archlinux.org/packages.php?ID=53476]]

## Gentoo

Official Packages available in portage.

* [package definition](http://packages.gentoo.org/package/app-admin/clustershell)

## Tarballs

If ClusterShell is not packaged for your distribution, you can still install it from source using a tarball or a git archive.

* [Download stable version tarball from Github](https://github.com/cea-hpc/clustershell/downloads)
* [Download latest development version tarball from Github](https://github.com/cea-hpc/clustershell/tarball/master) (not recommended for production systems)
* [Alternate download from pypi.python.org](http://pypi.python.org/pypi/ClusterShell)
