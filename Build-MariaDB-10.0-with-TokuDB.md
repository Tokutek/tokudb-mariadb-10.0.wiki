## Get MariaDB 10.0 source with TokuDB
There are three ways to get MariaDB 10.0 source with TokuDB.  

1 Branch maria from launchpad.
```
bzr branch lp:maria
```

2 Download a source tarball from https://downloads.mariadb.org and extract its contents.

3 Clone from Tokutek's mariadb-10.0 github repository.
```
git clone -b mariadb-10.0.15 git@github.com:Tokutek/mariadb-10.0 maria
```
The clone will pick up Tokutek's bug fixes and enhancements.

## Jemalloc
Jemalloc is no longer bundled with MariaDB.  If the jemalloc package for linux is installed, then the MariaDB build will link it into mysqld.

## Build a release tarball
```
mkdir maria-release
cd maria-release
cmake -DBUILD_CONFIG=mysql_release -DCMAKE_BUILD_TYPE=RelWithDebInfo ../maria
make package
```

## Build a debug tarball
```
mkdir maria-debug
cd maria-debug
cmake -DBUILD_CONFIG=mysql_release -DCMAKE_BUILD_TYPE=Debug ../maria
make package
```

