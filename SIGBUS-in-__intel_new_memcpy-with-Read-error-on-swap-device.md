ORA-7445 [__intel_new_memcpy()+5497] [SIGBUS] with "Read-error on swap-device" in OS log  

### Symptom
```
alert_....log
...
16656  Thu Feb 01 03:00:09 2018
16657  Exception [type: SIGBUS, Non-existent physical address] [ADDR:0x40B0E4000] [PC:0x42762D9, __intel_new_memcpy()+5497] [flags: 0x0, count: 1]
16658  Errors in file /.../diag/rdbms/.../trace/..._j002_15962.trc  (incident=144111):
16659  ORA-07445: exception encountered: core dump [__intel_new_memcpy()+5497] [SIGBUS] [ADDR:0x40B0E4000] [PC:0x42762D9] [Non-existent physical address] []
16660  Incident details in: /.../diag/rdbms/.../incident/incdir_144111/..._j002_15962_i144111.trc
...
 16672  Thu Feb 01 03:00:15 2018
 16673  SMON: Parallel transaction recovery tried
 16674  Exception [type: SIGBUS, Non-existent physical address] [ADDR:0x40B0E4000] [PC:0x90EAC9F, kcbhfho()+49] [flags: 0x0, count: 1]
 16675  Errors in file /.../diag/rdbms/.../trace/..._smon_4160.trc  (incident=128113):
 16676  ORA-07445: exception encountered: core dump [kcbhfho()+49] [SIGBUS] [ADDR:0x40B0E4000] [PC:0x90EAC9F] [Non-existent physical address] []
 16677  Incident details in: /.../diag/rdbms/.../incident/incdir_128113/..._smon_4160_i128113.trc
...
```
Process 15962(J002) received OS signal SIGBUS during call to function __intel_new_memcpy(). this means that the process was calling memcpy() library function provided by the OS as memcpy() is used in the Oracle code to copy data between memories.  
The call stack recorded in the incident dump file is as follows:
```
__intel_new_memcpy() <- _intel_fast_memcpy.J() <- kcbzswcu() <- kcbgcur() <- ...
```
   
### Changes
The process was calling memcpy() library function to copy data between blocks in memory to use a new block
```
$ man memcpy
MEMCPY(3)                  Linux Programmer’s Manual                 MEMCPY(3)

NAME
       memcpy - copy memory area

SYNOPSIS
       #include <string.h>

       void *memcpy(void *dest, const void *src, size_t n);

DESCRIPTION
       The  memcpy()  function  copies n bytes from memory area src to memory area
       dest.  The memory areas should not overlap.  Use memmove(3) if  the  memory
       areas do overlap.

RETURN VALUE
       The memcpy() function returns a pointer to dest.
...
```
and when looking at the dump in the incident file, the function was called with following parameter values:
```
0x40b0e4000 (address)
0x4bf422000 (address)
0x2000 (length)
```
  
```
...
   566  ========== FRAME [10] (kcbzswcu()+593 -> _intel_fast_memcpy.J()) ==========
   567  defined by frame pointers 0x7ffe83ad0f80  and 0x7ffe83ad0ec0
   568  CALL TYPE: call   ERROR SIGNALED: no   COMPONENT: CACHE_RCV
   569  RDI 000000040B0E4000 RSI 00000004BF422000 RDX 00000004BF422000
   570  RCX 000000040B0E4000 R8 0000000000002000 R9 0000000000400000
   571  RAX 000000040B0E4000 RBX 000000058EC5FCA0 ...
...
```
and the parameter values looks correct as dump on the addresses were done with no problem as follows:
```
...
 69884  BH (0x40bf749d0) file#: 2 rdba: 0x0081b65b (2/112219) class: 1 ba: 0x40b0e4000
 69885    set: 33 pool: 3 bsz: 8192 bsi: 0 sflg: 1 pwc: 181,19
 69886    dbwrid: 0 obj: 6073 objn: 6073 tsn: 1 afn: 2 hint: f
 69887    hash: [0x4bff94450,0x5ab28f740] lru: [0x393edf9a8,0x597cb7058]
 69888    ckptq: [NULL] fileq: [NULL] objq: [NULL] objaq: [NULL]
 69889    use: [0x58fe56db8,0x58fe56db8] wait: [NULL]
 69890    st: FREE md: EXCL tch: 0 lfb: 245
 69891    flags: only_sequential_access
 69892    Buffer contents not dumped
 69893  BH (0x4bff94398) file#: 2 rdba: 0x0081b65b (2/112219) class: 1 ba: 0x4bf422000
 69894    set: 33 pool: 3 bsz: 8192 bsi: 0 sflg: 1 pwc: 181,19
 69895    dbwrid: 0 obj: 6073 objn: 6073 tsn: 1 afn: 2 hint: f
 69896    hash: [0x177dd0a58,0x40bf74a88] lru: [0x407f8b110,0x413da1348]
 69897    ckptq: [NULL] fileq: [NULL] objq: [0x453e7e308,0x1a7f5a2c8] objaq: [0x17ffde080,
0x183fb7a40]
 69898    use: [NULL] wait: [NULL] fast-cr-pins: 1
 69899    st: XCURRENT md: NULL fpin: 'kdswh11: kdst_fetch' tch: 4
 69900    flags: block_written_once redo_since_read
 69901    LRBA: [0x0.0.0] LSCN: [0x0.0] HSCN: [0xffff.ffffffff] HSUB: [1]
 69902    buffer tsn: 1 rdba: 0x0081b65b (2/112219)
 69903    scn: 0x0000.023d1903 seq: 0x01 flg: 0x06 tail: 0x19030601
 69904    frmt: 0x02 chkval: 0xa106 type: 0x06=trans data
...
```
  
At the same time, following error is logged from kernel in OS log file:
```
kernel: ... Read-error on swap-device
```
  
```
/var/log/messages
...
13665  Feb  1 02:57:51 ... kernel: [7292386.082650] sd 2:0:4:0: [sda] tag#0 Sense Key : Recovered Error [current]
13666  Feb  1 02:57:51 ... kernel: [7292386.082666] sd 2:0:4:0: [sda] tag#0 Add. Sense: Recovered data - data auto-reallocated
13667  Feb  1 03:00:09 ... kernel: [7292524.662928] sd 2:0:4:0: [sda] tag#0 FAILED Result: hostbyte=DID_OK driverbyte=DRIVER_SENSE
13668  Feb  1 03:00:09 ... kernel: [7292524.662943] sd 2:0:4:0: [sda] tag#0 Sense Key : Medium Error [current]
13669  Feb  1 03:00:09 ... kernel: [7292524.662948] sd 2:0:4:0: [sda] tag#0 Add. Sense: Unrecovered read error
13670  Feb  1 03:00:09 ... kernel: [7292524.662954] sd 2:0:4:0: [sda] tag#0 CDB: Read(10) 28 00 45 3f 8d 60 00 00 20 00
13671  Feb  1 03:00:09 ... kernel: [7292524.662958] blk_update_request: critical medium error, dev sda, sector 1161792871
13672  Feb  1 03:00:09 ... kernel: [7292524.663233] Read-error on swap-device (251:1:8207712)
13673  Feb  1 03:00:09 ... kernel: [7292524.663375] Read-error on swap-device (251:1:8207720)
13674  Feb  1 03:00:09 ... kernel: [7292524.663513] Read-error on swap-device (251:1:8207728)
13675  Feb  1 03:00:09 ... kernel: [7292524.663652] Read-error on swap-device (251:1:8207736)
...
```
  
### Cause
The root cause was not determined when the problem was found. The customer contacted OS or hardware support. and the problem has not been reproduced again after that.