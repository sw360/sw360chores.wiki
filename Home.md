Welcome to the sw360chores wiki!

## Installation Notes for Mac OS X Computers

#### Prerequisites

* Docker https://www.docker.com/products/docker-desktop
* Homebrew https://brew.sh
* Well, sw360chores ...

#### Steps

At first you may need to install a tool which computes hashes for the downloads to check their integrity:

```
$ brew install md5sha1sum
```

Then execute the main command for sw360chores:

```
$ ./sw360chores.pl --build -- up
```