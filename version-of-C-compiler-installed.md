The version of C compiler can be displayed as follows:
|C compiler|Command-line Option|Reference(Command-line Option)|
|-|-|-|
|HP-UX C compiler|Add -V when running the compiler|$ man cc|
|IBM XL C/C++ compiler|$ cc -qversion|Run cc command with no command-line option|
|GNU project C and C++ compiler (GCC)|$ gcc --version|$ gcc --help<br/>$ man gcc|
|Microsoft Visual C/C++ (Microsoft Visual Studio)|C:\> cl|Run cl.exe command with no command-line option|
|Oracle Solaris Studio/Sun Studio : C compiler|$ cc -V|$ cc -flags<br/>$ man cc|

Examples:
|C compiler|Example|
|-|-|
|HP-UX C compiler B.11.11.16|$ cc -V -c hello.c<br/>cpp.ansi: HP92453-01 B.11.11.16 HP C Preprocessor (ANSI)<br/>ccom: HP92453-01 B.11.11.16 HP C Compiler|
|IBM XL C/C++ compiler 11.1|$ cc -qversion<br/>IBM XL C/C++ for AIX, V11.1 (5724-X13)<br/>Version: 11.01.0000.0009|
|GCC C compiler 4.4.6|$ gcc --version<br/>gcc (GCC) 4.4.6 20120305 (Red Hat 4.4.6-4)|
|Visual C/C++ Version 18 in Visual Studio 2013|Microsoft (R) C/C++ Optimizing Compiler Version 18.XX.YYYYY.ZZ for $$$|
|Oracle Solaris Studio 12.3 C Compiler version 5.12|$ cc -V<br/>cc: Sun C 5.12 SunOS_sparc 2011/11/16|

Additional Examples:
|C compiler|Example|
|-|-|
|IBM XL C/C++ compiler|$ cc -qversion=verbose<br/>IBM XL C/C++ for AIX, V11.1 (5724-X13)<br/>Version: 11.01.0000.0009<br/>Driver Version: 11.01(C/C++) Level: 111128<br/>C Front End Version: 11.01(C/C++) Level: 111128<br/>C++ Front End Version: 11.01(C/C++) Level: 111128<br/>High-Level Optimizer Version: 11.01(C/C++) and 13.01(Fortran) Level: 111222<br/>Low-Level Optimizer Version: 11.01(C/C++) and 13.01(Fortran) Level: 111128|
|Sun Studio 12: C 5.9 compiler|$ cc -V<br/>cc: Sun C 5.9 SunOS_sparc Patch 124867-01 2007/07/12<br/>usage: cc [ options] files. Use 'cc -flags' for details|
|Sun WorkShop[tm] 6 C Compiler|$ cc -V<br/>cc: Sun C 5.5 Patch 112760-19 2007/08/02<br/>usage: cc [ options] files. Use 'cc -flags' for details|

Created on 14 July 2017