### Problem Description
A parallel slave process(p0ss) received OS signal SIGBUS at lgrp_nlgrps()+12
```
alert_LGDMW1P4.log
...
186983  Wed Jul 22 21:13:35 2020
186984  Exception [type: SIGBUS, Invalid address alignment] [ADDR:0x37] [PC:0xFFFFFFFF78C02044, lgrp_nlgrps()+12] [flags: 0x0, count: 1]
186985  Errors in file /.../diag/rdbms/.../trace/..._p0ss_5167.trc  (incident=5615230):
186986  ORA-07445: exception encountered: core dump [lgrp_nlgrps()+12] [SIGBUS] [ADDR:0x37]
[PC:0xFFFFFFFF78C02044] [Invalid address alignment] []
186987  Incident details in: /.../diag/rdbms/.../incident/incdir_5615230/..._p0ss_5167_i5615230.trc
...
```
as the Oracle Database process receives OS signal SIGBUS, it recorded an ORA-7445 error in the (alert) log 
then created an incident dump file (incident 5616230, ..._p0ss_5167_i5615230.trc)

### Environment
```
Database Server : Oracle Database RAC on SuperCluster
Oracle Database 12.1.0.2
Oracle Solaris SPARC (SuperCluster)
```

### Review
1) When looking at the incident dump file, Call stack of the ORA-7445 (incident 5615230) was recorded as follows:
```
     1  dbkedDefDump()+1332
     2  ksedmp()+232
     3  ssexhd()+3460
     4  sslsshandler()+1388
     5  __sighndlr()+12
     6  call_user_handler()+852
     7  sigacthandler()+84
     8  lgrp_nlgrps()+12
     9  skgsnisize()+192
    10  skgsninit()+92
    11  ossnet_get_numa_info_for_ipconf()+4756
    12  ossnet_get_ipconf()+68
    13  ossnet_initialize()+1712
    14  oss_initialize()+2072
    15  kfk_oss_initialize()+1284
    16  kfk_load_by_idx_in_pga()+772
    17  kfk_check_load_lib_dbinst()+1532
    18  kfk_get_oss_ctx()+704
    19  kcfis_initialize()+7792
    20  kcbl_predpush_initialize()+2540
    21  kcbl_sage_initialize()+5100
    22  ktr_sage_ini()+2488
    23  kdsirsf()+10424
    24  kds_sage_irs()+5608
    25  qertbFetch()+17496
    26  qergiFetch()+2284
    27  rwsfcd()+140
    28  qerhjFetch()+1624
    29  qerflFetch()+476
    30  rwsfcd()+140
    31  qeruaFetch()+404
    32  qersoProcessULS()+592
    33  qersoFetchSimple()+468
    34  qersoFetch()+156
    35  qertqoFetch()+1208
    36  qerpxSlaveFetch()+5336
    37  qerpxFetch()+16384
    38  opiexe()+17816
    39  kpoal8()+2300
    40  opiodr()+1100
    41  kpoodr()+1052
    42  upirtrc()+2120
    43  kpurcsc()+116
    44  kpuexec()+7772
    45  OCIStmtExecute()+48
    46  kxfxsStmtExecute()+488
    47  kxfxsExecute()+644
    48  kxfxsp()+3472
    49  kxfxmai()+1624
    50  kxfprdp()+8684
    51  opirip()+1024
    52  opidrv()+648
    53  sou2o()+112
    54  opimai_real()+276
    55  ssthrdmain()+456
    56  main()+320
    57  _start()+300
```
lgrp_nlgrps() function was called in function skgsnisize()  
skgsnisize() is a function in Oracle Database  
and it look that lgrp_nlgrps() is one of lgrp library functions provided in Solaris:  
```
man pages section 3: Extended Library Functions, Volume 2
https://docs.oracle.com/cd/E88353_01/html/E37846/index.html

Thursday, June 13, 2019

This section describes the functions in the various specialized libraries, including ..., locality group (liblgrp), ...
Readers of this section should be familiar with C programming language constructs.
...

lgrp_nlgrps(3LGRP) (11.4)
https://docs.oracle.com/cd/E88353_01/html/E37846/lgrp-nlgrps-3lgrp.html#scrolltoc
```
2) When looking at other dumps in the incident dump file,
it looks that an invalid argument(parameter) was given to lgrp_nlgrps() function:

For example, in following incident dump, value 0xFFFFFFFFFFFFFFFF was given to lgrp_nlgrps() function,
```
LGDMW1P4_p0ss_5167_i5615230.trc
...
    90  [TOC00005]
    91  ----- Call Stack Trace -----
    92  calling              call     entry                argument values in hex
    93  location             type     point                (? means dubious value)
    94  -------------------- -------- -------------------- ----------------------------
...
   132  lgrp_nlgrps()+12     SIGNAL   sigacthandler()      00000000A ?
   133                                                     FFFFFFFF7DA11EF0 ?
   134                                                     FFFFFFFF7DA11BE0 ?
   135                                                     FFFFFFFFFFFFFFFF ?
   136                                                     FFFFFFFF7FFE5A8C ?
   137                                                     FFFFFFFF7BD28000 ?
   138  skgsnisize()+192     PTR_CALL lgrp_nlgrps()        FFFFFFFFFFFFFFFF ?
   139                                                     FFFFFFFFFFFFFFFF ?
   140                                                     114402D00 ? 1144057C8 ?
   141                                                     000000463 ? 00001818C ?
...
```
it looks that, the value (0xFFFFFFFFFFFFFFFF) was from register i0 and i1 and these cause the OS signal:
```
LGDMW1P4_p0ss_5167_i5615230.trc
...
    42  Exception [type: SIGBUS, Invalid address alignment] [ADDR:0x37] [PC:0xFFFFFFFF78C02044, lgrp_nlgrps()+12] [flags: 0x0, count: 1]
    43  Registers:
    44  ----------
    45  %i0: 0xffffffffffffffff %i1: 0xffffffffffffffff %i2: 0x0000000114402d00
    46  %i3: 0x00000001144057c8 %i4: 0x0000000000000463 %i5: 0x000000000001818c
    47  %i6: 0xffffffff7ffe5291 %fp: 0xffffffff7ffe5a90 %i7: 0x00000001107a3d60
    48  %l0: 0x0000000000000005 %l1: 0x0000000000000001 %l2: 0x0000000000000000
    49  %l3: 0xffffffff7dd44160 %l4: 0xffffffff1dd02e93 %l5: 0x0000000000000054
    50  %l6: 0xffffffff7d530248 %l7: 0x0000000114120008
    51  %o0: 0xffffffffffffffff %o1: 0xfffffffffffffffe %o2: 0x0000000000000008
    52  %o3: 0xffffffffffffffff %o4: 0xffffffff7ffe5a8c %o5: 0xffffffffffffffff
    53  %o6: 0xffffffff7ffe51e1 %sp: 0xffffffff7ffe59e0 %o7: 0xffffffff78c01e60
    54  %g1: 0x00000000000000cf %g2: 0xffffffff7ffef33c %g3: 0xffffffff78c02038
    55  %g4: 0x00000001148ac000 %g5: 0x0000000000000008 %g6: 0x0000000000000000
    56  %g7: 0xffffffff7dc33040
    57  %pc: 0xffffffff78c02044 %npc: 0xffffffff78c02048 %y: 0x0000000000000000
    58  %asi: 0x0000000000000082 %fprs: 0x0000000000000007
    59  Stack info:
    60  ----------
    61  ss_sp: 0xffffffff7e000000 ss_size: 0x0000000002000000 ss_flags: 0
    62  Swap entries = 1
    63  path=/dev/zvol/dsk/rpool/swap, size=51539599360, free=51539599360, length=100663280
    64
    65  Disass information
    66    lgrp_nlgrps()+0 save             %sp,0xffffffffffffff50,%sp
    67    lgrp_nlgrps()+4 brz,pn           %i0,0x78c02060
    68    lgrp_nlgrps()+8 nop
    69  > lgrp_nlgrps()+12 ldx              [%i0 + 0x38],%i1
    70    lgrp_nlgrps()+16 subcc            %i1,%i0,%g0
    71    lgrp_nlgrps()+20 bne,pn           %xcc,0x78c02060
    72    lgrp_nlgrps()+24 nop
    73    lgrp_nlgrps()+28 ld               [%i0 + 0x8],%i2
    74    lgrp_nlgrps()+32 return           %i7 + 0x8
...
```
And when looking at the library reference, lgrp_nlgrps() function only return EINVAL for NULL value: 
(does not return EINVAL for the other values)
```
lgrp_nlgrps(3LGRP) (11.4)
https://docs.oracle.com/cd/E88353_01/html/E37846/lgrp-nlgrps-3lgrp.html#scrolltoc
...
Synopsis

cc [ flag … ] file… –llgrp [ library … ]
#include <sys/lgrp_user.h>

int lgrp_nlgrps(lgrp_cookie_t cookie);

Description

The lgrp_nlgrps() function takes a cookie representing a snapshot of the lgroup hierarchy obtained from lgrp_init(3LGRP). It returns the number of lgroups in the hierarchy where the number is always at least one.
...

Errors

The lgrp_nlgrps() function will fail if:

EINVAL

    The cookie is NULL.
...

/usr/include/sys/lgrp_user.h
...
   183  /*
   184   * Type of lgroup cookie to use with interface routines
   185   */
   186  typedef uintptr_t       lgrp_cookie_t;
   187
   188  #define LGRP_COOKIE_NONE        0       /* no cookie */
...

/usr/include/sys/int_types.h
...
    92  /*
    93   * intptr_t and uintptr_t are signed and unsigned integer types large enough
    94   * to hold any data pointer; that is, data pointers can be assigned into or
    95   * from these integer types without losing precision.
    96   */
    97  #if defined(_LP64) || defined(_I32LPx)
    98  typedef long                    intptr_t;
    99  typedef unsigned long           uintptr_t;
   100  #else
   101  typedef int                     intptr_t;
   102  typedef unsigned int            uintptr_t;
   103  #endif
...
```