# Modify the source code ```velest.f```

We reference this blog post http://nota.tw/2011/04/21/adjust-velest-in-ubuntu/ and the content is reproduced here with some modifications.

Modify the following (original, from their [source code distribution](https://seg.ethz.ch/software/velest.html)) :

```fortran
C ORIGINAL
      subroutine CPUTIMER(cpusec)   ! Urs Kradolfer, 16.9.91
c
c     file: cputimer_unix.f
c
c     runs on:   HP-UX , UNIX System V (AT&T)
c      and on:   SunOS , BSD UNIX
c
c     first call:       start counting of CPU-time
c     subsequent calls: report elapsed CPU-time [sec] since first call
c
c     Call:   call CPUTIMER(cpusec)      where cpusec is a real variable
c
c
      implicit none
      integer icpu, clock
      real cpusec
      external clock !$pragma C(clock)
c
      icpu=clock()
      cpusec=float(icpu)/1000000.
c
      end ! of subroutine cputimer
c
      subroutine DATETIME(dattim)       ! Urs Kradolfer, 16.9.91
c
c     File:    datetime_sun.f
c
c     return UNIX-date and time
c
c     runs on: SunOS , BSD UNIX
c
c     Call:    call DATETIME(dattim) 
c
c     returned value: dattim  is a character*20
c
      implicit none
      character datum*26, dattim*20
      integer it, itime, ctime, time
      external ctime !$pragma C(ctime)
      external sprintf !$pragma C(sprintf)
      external time !$pragma C(time)
c
      it=time(itime)
      it=ctime(itime)
      call sprintf(datum,'%s',%val(it))
      dattim=datum(5:24)
c
      end ! of subroutine datetime
c
```

change the internals of the subroutines into:

```fortran
c MODIFIED
      subroutine CPUTIMER(cpusec)   ! Urs Kradolfer, 16.9.91
c
c     file: cputimer_unix.f
c
c     runs on:   HP-UX , UNIX System V (AT&T)
c      and on:   SunOS , BSD UNIX
c
c     first call:       start counting of CPU-time
c     subsequent calls: report elapsed CPU-time [sec] since first call
c
c     Call:   call CPUTIMER(cpusec)      where cpusec is a real variable
c
c
      implicit none
      real cpusec, icpu

      call cpu_time(icpu)
      cpusec=icpu

      end ! of subroutine cputimer
      subroutine DATETIME(dattim)       ! Urs Kradolfer, 16.9.91
c
c     File:    datetime_sun.f
c
c     return UNIX-date and time
c
c     runs on: SunOS , BSD UNIX
c
c     Call:    call DATETIME(dattim) 
c
c     returned value: dattim  is a character*20
c
      implicit none
      character datum*26, dattim*20
      character ctime
      integer(KIND=2) it
      !external ctime !$pragma C(ctime)

      it=time8()
      datum=ctime(it)
      dattim=datum(5:24)
      end ! of subroutine datetime
```

Also, there is a syntax error near at:
```fortran
OLD
10165 |         write(ifil,'(''North  rotate= '',f6.1,)') rotate
```
Remove the comma for 'f6.1'

```fortran
NEW
10165 |         write(ifil,'(''North  rotate= '',f6.1)') rotate
```

# Compile using GCC

```bash
$ gcc -x f77 velest.f -o velest -std=legacy -lm -lgfortran
```

# Writeup

1) Use GCC option because gfortran is difficult to muck around. Fedora no longer has the compat package for g77 available.

2) We modify the 'nota.tw' blog slightly following the comments in the following StackOverflow https://stackoverflow.com/questions/54161918/compiling-an-old-fortran-code-in-gfortran-of-ubuntu-18-04


> The problem with the invalid format is not mentioned in that note, so it seems that it is not that well known. Given the messages about missing ctime_ when linking, it is a clear indication the source code has an EXTERNAL statement, which means gfortran's CTIME will not be used. Delete the EXTERNAL statement. – 
> evets
> Jan 13 '19 at 18:13


