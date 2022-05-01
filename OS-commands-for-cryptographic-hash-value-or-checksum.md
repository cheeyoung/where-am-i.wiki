Please, see following IBM Document 157247.  
[How to get the MD5 and SHA1 checksum for a file: md5sum, digest, csum, certUtil (sha1sum)](https://www.ibm.com/support/pages/how-get-md5-and-sha1-checksum-file-md5sum-digest-csum-certutil-sha1sum) or [Old Link for the same document, checked at 14:32 on 02 March 2017](http://www-01.ibm.com/support/docview.wss?uid=swg21496703)

### AIX
```
/usr/bin/csum
/usr/bin/sum
```
```
$ csum -h SHA1 p24006111_112040_AIX64-5L.zip
453d6d2da50663b85f7859638a50b3c7b147a6ff  p24006111_112040_AIX64-5L.zip
$ 
```

### Solaris (10)
``/usr/bin/digest``
```
$ digest -l
sha1
md5
sha256
sha384
sha512
$ digest -a sha1 p24006111_112040_SOLARIS64.zip
169297ddb7419bb970e6024d01a7ff6a98394192
$ digest -v -a sha1 p24006111_112040_SOLARIS.zip
sha1 (p24006111_112040_SOLARIS64.zip) = 169297ddb7419bb970e6024d01a7ff6a98394192
$ 
```

### Tru64
```
/usr/bin/cksum
/usr/bin/sum
```