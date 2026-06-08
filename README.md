# cmgauger's Windows Build Library Dependencies

This is a package of several pre-built libraries for use in Windows builds.  The
libraries are built in both 32- and 64-bit versions, with both release and debug
builds.

Included libraries are:

* CUnit v2.1-3
  - `libcunit.lib`
* International Components for Unicode v58.2
  - `libicudt.lib`
  - `libicuin.lib`
  - `libicuio.lib`
  - `libicutest.lib`
  - `libicutu.lib`
  - `libicuuc.lib`
* iconv v1.18
  - `libiconv.lib`
* OpenSSL v1.1.1w
  - `libcrypto.lib`
  - `libssl.lib`
* PDCurses v3.8
  - `libpdcurses.lib`
* Zlib v1.3.1
  - `libz.lib`
* libpng16 v1.6.37
 - `libpng16.lib`
* libxml2 v2.14.5
  - `libxml2.lib`
* libxslt v1.1.43
  - `libxslt.lib`
  - `libexslt.lib`
* pthreads4w v3.0.0
  - `libpthread.lib`

Further, the following two header-only "libraries" are included among the header
files.

* NetBSD `sys/queue.h` v1.77
* NetBSD `sys/tree.h` v1.21

The headers for the libraries are in the `include/` directory, under their
respective folders if applicable.  The (static) libraries themselves are under
the `lib/` directory, further separated into `Win32/` and `x64/` libraries, and
then further subdivided into `Debug/` and `Release/` libraries.
