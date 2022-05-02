http://www.sun.com/blueprints/0101/SunOracle.pdf  
...

An AIO problem has often been perceived when truss is used to observe Oracle I/O
operations. With AIO on filesystems, a kaio(2) call can be observed to routinely
return ENOTSUP results, and the mistaken conclusion is drawn that AIO is ’broken’.
Actually, the kaio(2) system call is not an exposed interface. That is, only the library
functions aioread(3) and kin are published as supported by Sun, and kaio(2) is one
of the secrets to the libaio.so implementation underlying the AIO API. In other
words, this is not a bug - it’s a feature!
AIO and KAIO are discussed in detail in one of Jim Mauro’s SunWorld online
articles.

...

Page 22 in  
"Configuring & Tuninig Databases on the Solaris platform"  
ISBN 0130834173
  
Page 122 in  
"Oracle 8i & UNIX Performance Tuning"  
ISBN 0130187062