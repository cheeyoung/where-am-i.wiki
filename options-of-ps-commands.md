### AIX
```
$ stty cols 255
$ /usr/bin/ps -e -o tty,pid,ppid,thcount,vsz,etime,time,user,ruser,args
```

### Linux
```
$ /usr/bin/ps -e -o ... --cols 255
```

### HP-UX
```
$ UNIX95=
$ export UNIX95
```