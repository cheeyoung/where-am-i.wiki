```
$ gzip -V
gzip 1.5
$ gzip -t cmake-3.22.2.tar.gz
$ echo $?
0
$ gzip -tv cmake-3.22.2.tar.gz
$ gzip -tv cmake-3.22.2.tar.gz
cmake-3.22.2.tar.gz:     OK
$ gzip -dv cmake-3.22.2.tar.gz
cmake-3.22.2.tar.gz:     83.9% -- replaced with cmake-3.22.2.tar
$ tar --version
tar (GNU tar) 1.26
$ g++ -v
...
gcc version 4.8.5 20150623 (Red Hat 4.8.5-39) (GCC)
$ make -v
GNU Make 3.82
$ 
```
```
# ./bootstrap --version
CMake 3.22.2, Copyright 2000-2021 Kitware, Inc. and Contributors
# /usr/bin/openssl version
OpenSSL 1.0.2k-fips  26 Jan 2017
# 
```
```
-- Could NOT find OpenSSL, try to set the path to OpenSSL root folder in the system variable OPENSSL_ROOT_DIR (missing: OPENSSL_CRYPTO_LIBRARY OPENSSL_INCLUDE_DIR)
CMake Error at Utilities/cmcurl/CMakeLists.txt:562 (message):
  Could not find OpenSSL.  Install an OpenSSL development package or
  configure CMake with -DCMAKE_USE_OPENSSL=OFF to build without OpenSSL.


-- Configuring incomplete, errors occurred!
```