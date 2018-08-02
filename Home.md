# TODO

* Runnable as non-root user on Linux
* Is there anything in Genera that needs to talk the X Window System network protocol? The VLM X stuff all seems to be in `life-support/cold_load.c` and seems to just draw a bunch of graphics/text from some buffer. Try to port VLM to use SDL instead of Xlib. That ought to be the fastest way to find out (by succeeding or failing at the porting effort).
* Is the non-TUN-based Linux networking code still relevant? I think there's lots of duplicate code in `life-support/network*`.
* Intercept and answer time/daytime UDP packets from Genera so user doesn't need to set up inetd
* Intercept NFSv2 packets from Genera, do a built-in NFS server. NFSv2 is not that complex:
  * [RFC 1057 - RPC: Remote Procedure Call Protocol Specification Version 2](https://tools.ietf.org/html/rfc1057) (1988)
  * [RFC 1094 - NFS: Network File System Protocol Specification](https://tools.ietf.org/html/rfc1094) (1989)
* The codebase is full of unportable and generally dodgy stuff:
  * way too much `#ifdef`...
  * `printf()` family functions called in random places, consolidate into a unified debug API
  * `mprotect()`
  * `mmap()`
  * `libpcap` at least on FreeBSD (I got the impression that the FreeBSD port is not finished)
  * pthreads, luckily almost exclusively in `life-support/`
* Figure out what code is obsolete and remove it. Does anyone own a DEC Alpha anymore?
* Figure out what all the Lisp bootstrap code does and can we still run it on modern Common Lisp implementations.
* Currently we just `make genera`. Find out what `make minima` and `make iverify` are for. Probably bootstrap/debug?