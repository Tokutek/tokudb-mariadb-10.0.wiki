Since TokuDB requires jemalloc to run, and MariaDB no longer bundles jemalloc, the system MUST provide jemalloc.  Some systems like Ubuntu 14 include a jemalloc package that must be installed when MariaDB is build.  Other systems like Centos 5 do not include a jemalloc package (AFAIK).  

If a jemalloc package is included in the linux distribution, then the MariaDB build will link mysqld to it.

If a jemalloc package is not included in the linux distribution, or if one wants to run a different jemalloc version, then one must build jemalloc and use LD_PRELOAD when launching mysqld.