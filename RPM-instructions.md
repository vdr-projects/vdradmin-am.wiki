# Information

RPM spec file is included since release 3.6.11, tested at least on Fedora Linux

# Download Source
Download source tar-ball with proper version

EXAMPLE for release 3.6.11:

```
https://github.com/vdr-projects/vdradmin-am/archive/v3.6.11/vdradmin-am-3.6.11.tar.gz
```

# Rebuild RPM

## Local rebuild
Rebuild RPM, should not report any issues and finally create binary RPM
Note: do not build RPM as root-user!

EXAMPLE:

```
rpmbuild -ta vdradmin-am-3.6.11.tar.gz
...
Wrote: $HOME/rpmbuild/SRPMS/vdradmin-am-3.6.11-6.0.fc37.src.rpm
Wrote: $HOME/rpmbuild/RPMS/noarch/vdradmin-am-3.6.11-6.0.fc37.noarch.rpm
...
```

## Rebuild using Red Hat/Fedora build system

Note: only for those who have access to

EXAMPLE:

```
koji-build --scratch f37 $HOME/rpmbuild/SRPMS/vdradmin-am-3.6.11-6.0.fc37.src.rpm
...
https://koji.fedoraproject.org/koji/taskinfo?taskID=98023146
...
98023146 build (f37, vdradmin-am-3.6.11-6.0.fc37.src.rpm): open (buildvm-x86-22.iad2.fedoraproject.org) -> closed
  0 free  0 open  3 done  0 failed
...
```

# Install RPM on target system

## Local rebuild

Transfer binary RPM in advance

EXAMPLE:
```
yum localinstall vdradmin-am-3.6.11-6.0.fc37.noarch.rpm
```

## Rebuild using Red Hat/Fedora build system

Download and install

EXAMPLE:

```
yum localinstall https://kojipkgs.fedoraproject.org//work/tasks/3203/98023203/vdradmin-am-3.6.11-6.0.fc37.noarch.rpm
```
