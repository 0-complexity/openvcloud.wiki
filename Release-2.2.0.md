# Release 2.2.0

The main addition of release 2.2.0 compared to 2.1.7 is the added support of OpenvStorage Enterprise Edition.
See [docs](../tree/2.2.0/docs/Sysadmin/AdvancedConfiguration/OpenvStorage.md) for configuration of OpenvStorage.

Additional fixes have been applied.
* Don't show jobs nobody is waiting for as timeout.
* Reorganize capacity planner to consider CPU nodes with more memory than others.
* Adjust timings of several healthchecks.
* Make portforwarding more performant when having 10+ per cloudspace.
* Hide destroyed objects by default (Accounts, Cloudspaces and Virtual Machines) in operation portal.
* Improve maintenance of storagenode.

Full changelog: [see](https://github.com/0-complexity/openvcloud/compare/2.1.7...2.2.0?expand=1)