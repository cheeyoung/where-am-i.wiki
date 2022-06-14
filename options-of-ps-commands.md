### Time info.
* Start Time (stime) or Elapsed Time (etime)
* Execution Time or CPU Time (time)

### AIX
```
$ stty cols 255
$ /usr/bin/ps -e -o tty,pid,ppid,thcount,vsz,etime,time,user,ruser,args
```
```
...
      TIME
           (all flags) The total runtime for the process. The time is displayed in the
           format of mm:ss or mmmm:ss if the runtime reaches 100 minutes, which is
           different from the displayed format if you use the -o time flag.
...
             time
                  Indicates the cumulative CPU time since the process started. The time
                  is displayed in the following format:

                  [ dd-] hh:mm:ss
...
```
### Linux
```
$ /usr/bin/ps -e -o tty,pid,ppid,nlwp,psr,class,pri,stat,sz,vsz,start_time,etime,cputime,args --cols 255``
```
```
$ cat /etc/redhat-release
Red Hat Enterprise Linux Server release 7.3 (Maipo)
$ man ps
...
PROCESS FLAGS
       The sum of these values is displayed in the "F" column, which is provided by the
       flags output specifier:

               1    forked but didn't exec
               4    used super-user privileges

PROCESS STATE CODES
       Here are the different values that the s, stat and state output specifiers (header
       "STAT" or "S") will display to describe the state of a process:

               D    uninterruptible sleep (usually IO)
               R    running or runnable (on run queue)
               S    interruptible sleep (waiting for an event to complete)
               T    stopped by job control signal
               t    stopped by debugger during the tracing
               W    paging (not valid since the 2.6.xx kernel)
               X    dead (should never be seen)
               Z    defunct ("zombie") process, terminated but not reaped by its parent

       For BSD formats and when the stat keyword is used, additional characters may be
       displayed:

               <    high-priority (not nice to other users)
               N    low-priority (nice to other users)
               L    has pages locked into memory (for real-time and custom IO)
               s    is a session leader
               l    is multi-threaded (using CLONE_THREAD, like NPTL pthreads do)
               +    is in the foreground process group
...
       class       CLS       scheduling class of the process.  (alias policy, cls).
                             Field's possible values are:

                                      -   not reported
                                      TS  SCHED_OTHER
                                      FF  SCHED_FIFO
                                      RR  SCHED_RR
                                      B   SCHED_BATCH
                                      ISO SCHED_ISO
                                      IDL SCHED_IDLE
                                      ?   unknown value
...
$ man sched_setscheduler
...
   Scheduling Policies
       The scheduler is the kernel part that decides which runnable  process  will
       be  executed  by  the  CPU next. The Linux scheduler offers three different
       scheduling policies, one for normal processes and two for real-time  appli-
       cations. A static priority value sched_priority is assigned to each process
       and this value can be changed only  via  system  calls.  Conceptually,  the
       scheduler  maintains  a  list  of  runnable  processes  for  each  possible
       sched_priority value, and sched_priority can have a value in the range 0 to
       99.  In  order to determine the process that runs next, the Linux scheduler
       looks for the non-empty list with the highest static priority and takes the
       process at the head of this list. The scheduling policy determines for each
       process, where it will be inserted into the list of  processes  with  equal
       static priority and how it will move inside this list.

       SCHED_OTHER  is the default universal time-sharing scheduler policy used by
       most processes.  SCHED_BATCH is intended for  "batch"  style  execution  of
       processes.   SCHED_FIFO and SCHED_RR are intended for special time-critical
       applications that need precise control over the way in which runnable  pro-
       cesses are selected for execution.

       Processes  scheduled  with  SCHED_OTHER or SCHED_BATCH must be assigned the
       static priority 0.  Processes scheduled under SCHED_FIFO  or  SCHED_RR  can
       have   a  static  priority  in  the  range  1  to  99.   The  system  calls
       sched_get_priority_min() and sched_get_priority_max() can be used  to  find
       out  the  valid priority range for a scheduling policy in a portable way on
       all POSIX.1-2001 conforming systems.
```
```
$ date
Thu Nov 22 00:46:51 GMT 2018
$ uname -a
Linux ....................... 4.1.12-124.15.1.el7uek.x86_64 #2 SMP Tue May 8 16:27:00 PDT 2018 x86_64 x86_64 x86_64 GNU/Linux
$ cat /etc/oracle-release
Oracle Linux Server release 7.5
$ cat /etc/redhat-release
Red Hat Enterprise Linux Server release 7.5 (Maipo)
$ man ps
...
OUTPUT MODIFIERS
       c      Show the true command name.  This is derived from the name of the
              executable file, rather than from the argv value.  Command arguments and
              any modifications to them are thus not shown.  This option effectively
              turns the args format keyword into the comm format keyword; it is useful
              with the -f format option and with the various BSD-style format options,
              which all normally display the command arguments.  See the -f option, the
              format keyword args, and the format keyword comm.

       --cols n
              Set screen width.

       --columns n
              Set screen width.

...
       args        COMMAND   command with all its arguments as a string. Modifications to
                             the arguments may be shown.  The output in this column may
                             contain spaces.  A process marked <defunct> is partly dead,
                             waiting to be fully destroyed by its parent.  Sometimes the
                             process args will be unavailable; when this happens, ps will
                             instead print the executable name in brackets.  (alias
                             cmd, command).  See also the comm format keyword, the -f
                             option, and the c option.
                             When specified last, this column will extend to the edge of
                             the display.  If ps can not determine display width, as when
                             output is redirected (piped) into a file or another command,
                             the output width is undefined (it may be 80, unlimited,
                             determined by the TERM variable, and so on).  The COLUMNS
                             environment variable or --cols option may be used to exactly
                             determine the width in this case.  The w or -w option may be
                             also be used to adjust width.
...
```

### HP-UX
```
$ UNIX95=
$ export UNIX95
$ /usr/bin/ps -e -o tty,pid,ppid,vsz,sz,cls,pri,state,etime,time,stime,user,ruser,group,rgroup,args
```
```
...
           cls            Process scheduling class, see rtsched(1).
...
           pri            The priority of the process.  The meaning of the
                          value depends on the process scheduling class; see
                          cls, above, and rtsched(1).
...
      The default length of the COMMAND field is 128 (including the null
      terminator).  This can be configured by setting
      DEFAULT_CMD_LINE_WIDTH=value in the /etc/default/ps file.  The value
      of DEFAULT_CMD_LINE_WIDTH should be between 64 and 1020.  However,
      when the comm column is displayed, by default, the length of the
      COMMAND field will be 14 characters.  If the environment variable
      PS_CMD_BASENAME is defined, then the length of the COMMAND field will
$ man 1 rtsched
...
    Options
      -s scheduler   Specify the desired scheduler:
                           POSIX real-time schedulers:   SCHED_FIFO
                                                         SCHED_RR
                                                         SCHED_RR2

                           HP-UX real-time scheduler:    SCHED_RTPRIO

                           HP-UX timeshare scheduler:    SCHED_HPUX
                                                         SCHED_NOAGE

      -p priority    Specify priority range; any integer within the
                     inclusive priority range of the corresponding
                     scheduler.  -p priority is required for all schedulers
                     except SCHED_HPUX.  If scheduler is SCHED_HPUX, the
                     priority argument is ignored.  The default priority
                     range of each scheduler is as follows:

                        scheduler      highest priority   lowest priority
                        _________________________________________________
                        SCHED_FIFO                   31                 0
                        SCHED_RR                     31                 0
                        SCHED_RR2                    31                 0
                        SCHED_RTPRIO                  0               127
                        SCHED_NOAGE                 178               255
                        SCHED_HPUX                  N/A               N/A
...
```

### Solaris
```
$ /usr/bin/ps -e -o tty,pid,ppid,nlwp,osz,vsz,s,class,pri,etime,time,stime,user,ruser,args
```