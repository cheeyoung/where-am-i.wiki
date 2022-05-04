ORA-7445 [ri_resmngr_retrieve()+288] [SIGSEGV] when trying to use NetWorker

### Symptoms
ORA-7445 error is recorded when trying to run RMAN as follows:  
```
...
 56693  Sun Jun 23 05:00:46 2019
 56694  Exception [type: SIGSEGV, Address not mapped to object] [ADDR:0x600000000] [PC:0xC00000001B76D930, ri_resmngr_retrieve()+288] [flags: 0x0, count: 1]
 56695  Errors in file /.../diag/rdbms/.../.../trace/..._ora_23338.trc  (incident=248777):
 56696  ORA-07445: exception encountered: core dump [ri_resmngr_retrieve()+288] [SIGSEGV] [ADDR:0x600000000] [PC:0xC00000001B76D930] [Address not mapped to object] []
 56697  Incident details in: /.../diag/rdbms/.../.../incident/incdir_248777/..._ora_23338_i248777.trc
.
.
.
 59143  Mon Jun 24 05:04:51 2019
 59144  Exception [type: SIGSEGV, Address not mapped to object] [ADDR:0x600000000] [PC:0xC00000001B76D930, ri_resmngr_retrieve()+288] [flags: 0x0, count: 1]
 59145  Errors in file /.../diag/rdbms/.../.../trace/..._ora_7596.trc  (incident=248802):
 59146  ORA-07445: exception encountered: core dump [ri_resmngr_retrieve()+288] [SIGSEGV] [ADDR:0x600000000] [PC:0xC00000001B76D930] [Address not mapped to object] []
 59147  Incident details in: /.../diag/rdbms/.../.../incident/incdir_248802/..._ora_7596_i248802.trc
...
```
  
RMAN was trying to allocating a channel and was waiting as follows:
```
...
    22  Dump continued from file: /.../diag/rdbms/.../.../trace/..._ora_7596.trc
    23  ORA-07445: exception encountered: core dump [ri_resmngr_retrieve()+288] [SIGSEGV] [ADDR:0x600000000] [PC:0xC00000001B76D930] [Address not mapped to object] []
    24
    25  ========= Dump for incident 248802 (ORA 7445 [ri_resmngr_retrieve()+288]) ========
...
 44074      Current Wait Stack:
 44075       0: waiting for 'Backup: MML extended initialization'
...
 44084      Session Wait History:
 44085          elapsed time of 0.000016 sec since current wait
 44086       0: waited for 'Backup: MML initialization'
...
 44093       1: waited for 'SQL*Net message from client'
...
```

### Changes
Before the symptom was found, the customer environment was as follows:
```
Database Server: Single instance
Oracle Database 11.2.0.4 with DB PSU 11.2.0.4.160419
Dell EMC NetWorker (as Media Manager of RMAN)
NetWorker Module for Databases and Applications (Dell EMC NetWorker)
```
  
and the symptom was found after they upgraded the database to 11.2.0.4.190115

### Cause
The customer found that the problem is resolved after update of NetWorker Module software.

### Related Document
1942402.1