<p align="center"><i>Chris Downey <br>
John Downey</i></p>

<p style="margin-top: 1em"><b>Xvi</b> (pronounced <i>ecks-vee-eye</i>) is a free,
portable, multi-window implementation of the popular
<small><small>UNIX</small></small> &reg; editor
<b>vi</b>.</p>

<p style="margin-top: 1em">This document contains
information on how to port <b>xvi</b> to systems not
currently supported. It also explains how the <b>xvi</b>
source code is arranged into modules, and explains some of
the data structures which are used, so that modifications
may be made if and when necessary to the editor itself.</p>

<h2>1. INTRODUCTION
<a name="1. INTRODUCTION"></a>
</h2>


<p style="margin-top: 1em"><b>Xvi</b> is intended to be
portable to just about any system. This is one of the
central reasons for its existence; the authors wish to be
able to use the same editor everywhere.</p>

<p style="margin-top: 1em">The main body of the editor is
(supposedly) fully portable, relying only on standard
facilities defined by the White Book, and on a set of
<i>primitives</i> which are provided by a set of one or more
modules for each operating system. If <b>__STDC__</b> is
defined, certain ANSI C facilities will be used, but the
editor will compile with non-ANSI compilers.</p>

<p style="margin-top: 1em">Therefore, in order to port
<b>xvi</b> to a new system, all that is necessary is to
provide the defined set of <i>primitives</i>, and then build
the editor. Or at least, that&rsquo;s the idea; we have
refined the set of primitives as we port the editor to new
environments, and it&rsquo;s getting pretty easy now.</p>

<p style="margin-top: 1em">The rest of this document is
divided into sections as follows:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="63%">


<p style="margin-top: 1em"><i>Section 2: System-Specific
Modules</i></p> </td>
<td width="37%">
</td></tr>
</table>

<p style="margin-left:9%;">This section deals with the
layout of source files and makefiles which you will have to
deal with when porting <b>xvi</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="69%">


<p style="margin-top: 1em"><i>Section 3: Primitives
Provided by xvi</i></p></td>
<td width="31%">
</td></tr>
</table>

<p style="margin-left:9%;">Discusses what primitives are
provided by the main body of the editor source code for use
by the system interface code.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="50%">


<p style="margin-top: 1em"><i>Section 4: System
Interface</i></p> </td>
<td width="50%">
</td></tr>
</table>

<p style="margin-left:9%;">Explains the primitives which
need to be provided in order to make <b>xvi</b> work.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="48%">


<p style="margin-top: 1em"><i>Section 5: Data
Structures</i></p> </td>
<td width="52%">
</td></tr>
</table>

<p style="margin-left:9%;">Details the internal data types
used in the editor, and any functions available for
operating on those types.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="43%">


<p style="margin-top: 1em"><i>Section 6: Source
Files</i></p> </td>
<td width="57%">
</td></tr>
</table>

<p style="margin-left:9%;">Lists the source files
comprising the editor, and explains what functionality is
provided by each one.</p>

<h2>2. SYSTEM-SPECIFIC MODULES
<a name="2. SYSTEM-SPECIFIC MODULES"></a>
</h2>


<p style="margin-top: 1em">The system-specific code
normally consists of three (or more) files; a
&ldquo;<b>.c</b>&rdquo; file, a &ldquo;<b>.h</b>&rdquo;
file, and a makefile. For example:</p>

<p style="margin-left:9%; margin-top: 1em"><b>qnx.c <br>
qnx.h <br>
makefile.qnx</b></p>

<p style="margin-top: 1em">comprise the system-specific
module for the QNX operating system.</p>

<p style="margin-top: 1em">In most cases, the
system-specific code is divided into two or more modules,
where one (called the <i>system interface module</i>) is
concerned with general interactions with the operating
system and the other (called the <i>terminal interface
module</i>) is designed for a specific interface to a
display and keyboard (and possibly, a mouse).</p>

<p style="margin-top: 1em">For example, the generic
<small><small>UNIX</small></small> implementation has
<b>unix.c</b> and <b>unix.h</b> for the system interface
module, and <b>termcap.c</b> and <b>termcap.h</b> for the
terminal interface module; this should work reasonably with
any full-duplex terminal that can be described in the
<b>termcap</b> database. On consoles with memory-mapped
displays, or systems with graphic user interfaces, however,
it may be possible to achieve faster display updating, and
perhaps other benefits, by replacing the <b>termcap</b>
module with another one that makes better use of whatever
facilities are available. For instance, there is an
experimental version for SunView, which allows mouse input
on Sun workstations running the SunView window system.</p>

<p style="margin-top: 1em">On the other hand, the
<b>termcap</b>-specific routines might conceivably be useful
on some other operating systems (such as VMS), so in general
it seemed a good idea to make the <b>termcap</b>-specific
routines a separate module.</p>

<p style="margin-top: 1em">The current MS-DOS
implementation has a separate terminal interface module,
which is designed specifically for IBM PC compatible
computers. This is in the files</p>

<p style="margin-left:9%; margin-top: 1em"><b>ibmpc_a.asm
<br>
ibmpc_c.c <br>
ibmpc.h</b></p>

<p style="margin-top: 1em">The first of these is written in
assembly language because there are not enough routines
common to the various MS-DOS C compilers which reliably
access the display and keyboard at a low enough level.</p>

<p style="margin-top: 1em">The hardware-independent system
interface module for MS-DOS is in</p>

<p style="margin-left:9%; margin-top: 1em"><b>msdos_a.asm
<br>
msdos_c.c <br>
msdos.h</b></p>

<p style="margin-top: 1em">The first of these is written in
assembly language for the same reason as is
<b>ibmpc_a.asm</b>.</p>

<p style="margin-top: 1em">Theoretically, different
terminal interface modules could be written for MS-DOS
systems running on hardware which is not IBM-compatible but,
unfortunately, such systems seem to be virtually extinct
nowadays.</p>

<p style="margin-top: 1em">Sometimes more than one makefile
is provided, as in the case of
<small><small>UNIX</small></small> , where different
versions work in slightly different ways.</p>

<p style="margin-top: 1em">It is, of couse, not necessary
to provide all &mdash; or any &mdash; of these files for a
particular implementation; this is just a convention. The
makefile(s) for each system determine what files are used in
the compilation of the editor.</p>

<p style="margin-top: 1em">The following porting modules
are available at present:</p>

<table style="margin-top: 1em" align=center border=1 cellspacing=0 cellpadding=4>
<tr>
  <td align=center>System
  <td align=center>Makefile
  <td align=center>Source Files

<tr>
  <td>UNIX
  <td>&nbsp;
  <td>&nbsp;
<tr>
  <td>&nbsp;&nbsp;BSD
  <td><B>makefile.bsd</B>
  <td><B>unix.[ch] termcap.[ch]</B>
<tr>
  <td>&nbsp;&nbsp;System V <B>&dagger;</B>
  <td><B>makefile.usg</B>
  <td><B>unix.[ch] termcap.[ch]</B>
<tr>
  <td>&nbsp;&nbsp;AIX
  <td><B>makefile.aix</B>
  <td><B>unix.[ch] termcap.[ch]</B>
<tr>
  <td>&nbsp;&nbsp;ULTRIX
  <td><B>makefile.ult</B>
  <td><B>unix.[ch] termcap.[ch]</B>
<tr>
  <td>&nbsp;&nbsp;Xenix <B>&dagger;</B>
  <td><B>makefile.xen</B>
  <td><B>unix.[ch] termcap.[ch]</B>
<tr>
  <td>&nbsp;&nbsp;POSIX (e.g. BSDI)
  <td><B>makefile.pos</B>
  <td><B>unix.[ch] termcap.[ch]</B>
<tr>
  <td>&nbsp;&nbsp;SunOS
  <td><B>makefile.sun</B>
  <td><B>unix.[ch] termcap.[ch]</B>
<tr>
  <td>&nbsp;&nbsp;SunView
  <td><B>makefile.sv</B>
  <td><B>unix.[ch] sunview.h</B>
  <br><B>sunfront.c sunback.c</B>
  <br><B>xvi.icn</B>

<tr>
  <td>MS-DOS
  <td>&nbsp;
  <td><B>msdos_c.c msdos.h</B>
  <br><B>ibmpc_c.c ibmpc.h</B>
<tr>
  <td>&nbsp;&nbsp;Microsoft C 5.*
  <br>&nbsp;&nbsp;& MASM 5.*
  <td><B>makefile.msc</B>
  <td><B>8086mm.inc ibmpc_a.asm</B>
  <br><B>msdos_a.asm</B>
<tr>
  <td>&nbsp;&nbsp;Microsoft Quick C
  <br>&nbsp;&nbsp;& MASM 5.*
  <td><B>makefile.qc</B>
  <td><B>8086mm.inc ibmpc_a.asm</B>
  <br><B>msdos_a.asm</B>
<tr>
  <td>&nbsp;&nbsp;Zortech C++ 2.*
  <br>&nbsp;&nbsp;& MASM 5.*
  <td><B>makefile.zc2</B>
  <td><B>8086mm.inc ibmpc_a.asm</B>
  <br><B>msdos_a.asm</B>
<tr>
  <td>&nbsp;&nbsp;Zortech C++ 3.*
  <br>&nbsp;&nbsp;& MASM 5.*
  <td><B>makefile.zc3</B>
  <td><B>8086mm.inc ibmpc_a.asm</B>
  <br><B>msdos_a.asm</B>
<tr>
  <td>&nbsp;&nbsp;Zortech C++ 3.*
  <br>&nbsp;&nbsp;386 protected mode
  <td><B>makefile.386</B>
  <td><B>pc386.[ch]</B>

<tr>
  <td>OS/2 <B>&dagger;</B>
  <td>&nbsp;
  <td>&nbsp;
<tr>
  <td>&nbsp;&nbsp;Version 1, text mode
  <br>&nbsp;&nbsp;Microsoft C 5.1
  <br>&nbsp;&nbsp;& MASM 5.1
  <td><B>makefile.os2</B>
  <td><B>os2vio.[ch]</B>
  <br><B>i286.asm</B>

<tr>
  <td>QNX
  <td>&nbsp;
  <td>&nbsp;
<tr>
  <td>&nbsp;&nbsp;Version 2/3 (CII)
  <td><B>makefile.qnx</B>
  <td><B>qnx.[ch]</B>
<tr>
  <td>&nbsp;&nbsp;Version 4 (Watcom C)
  <td><B>makefile.qn4</B>
  <td><B>unix.[ch] termcap.[ch]</B>

<tr>
  <td>TOS <B>&dagger;</B>
  <td>&nbsp;
  <td>&nbsp;
<tr>
  <td>&nbsp;&nbsp;Lattice C
  <td><B>makefile.tos</B>
  <td><B>tos.[ch] tos.lnk</B>
</table>


<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em"><b>&dagger;</b></p></td>
<td width="2%"></td>
<td width="96%">


<p style="margin-top: 1em">Versions marked with
<b>&dagger;</b> probably do not work, as systems have not
been recently available to the authors for testing.</p></td></tr>
</table>

<h2>3. PRIMITIVES PROVIDED BY XVI
<a name="3. PRIMITIVES PROVIDED BY XVI"></a>
</h2>


<h3>3.1. General Definitions
<a name="3.1. General Definitions"></a>
</h3>


<p style="margin-top: 1em">The file <b>xvi.h</b> should be
included by all system-specific modules; this file should
also be edited so that a system-specific header file (or
files), as determined by a predefined keyword, will be
included.</p>

<p style="margin-top: 1em">For instance, under
<small><small>UNIX</small></small> , the word <b>UNIX</b> is
defined by passing the <b>-DUNIX</b> flag to the C compiler
from the makefile, and <b>xvi.h</b> contains the following
lines:</p>

<p style="margin-left:9%; margin-top: 1em"><b>#ifdef UNIX
<br>
# include &quot;unix.h&quot; <br>
#endif</b></p>

<p style="margin-top: 1em">in order to obtain the
<small><small>UNIX</small></small> -related definitions from
that header file.</p>

<p style="margin-top: 1em">Among the definitions in
<b>xvi.h</b> are the following:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="17%">



<p style="margin-top: 1em"><b>bool_t&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="83%">
</td></tr>
</table>

<p style="margin-left:9%;">A Boolean type having values
<b>TRUE</b> or <b>FALSE</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="20%">



<p style="margin-top: 1em"><b>const&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="80%">
</td></tr>
<tr valign="top" align="left">
<td width="20%">



<p style="margin-top: 1em"><b>volatile&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="80%">
</td></tr>
</table>

<p style="margin-left:9%;">These are defined out when
<b>__STDC__</b> is not defined, so that it is always safe to
use them.</p>

<p style="margin-top: 1em"><b>xvi.h</b> also includes
various other header files which are needed. The following
system header files are always included:</p>

<p style="margin-left:9%; margin-top: 1em"><b>stdio.h <br>
ctype.h <br>
signal.h <br>
string.h</b></p>

<p style="margin-top: 1em">These files are included if
<b>__STDC__</b> is defined:</p>

<p style="margin-left:9%; margin-top: 1em"><b>stddef.h <br>
stdlib.h <br>
limits.h</b></p>

<p style="margin-top: 1em">and if <b>__STDC__</b> is not
defined, <b>xvi.h</b> will provide its own definitions for
the following:</p>

<p style="margin-left:9%; margin-top: 1em"><b>INT_MAX <br>
INT_MIN <br>
ULONG_MAX</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="9%"></td>
<td width="10%">


<p><b>FILE</b></p></td>
<td width="81%">


<p><b>*fopen();</b></p></td></tr>
<tr valign="top" align="left">
<td width="9%"></td>
<td width="10%">


<p><b>char</b></p></td>
<td width="81%">


<p><b>*malloc();</b></p></td></tr>
<tr valign="top" align="left">
<td width="9%"></td>
<td width="10%">


<p><b>char</b></p></td>
<td width="81%">


<p><b>*getenv();</b></p></td></tr>
</table>

<p style="margin-top: 1em">Finally, one of the following
header files will be included:</p>

<p style="margin-left:9%; margin-top: 1em"><b>stdarg.h <br>
varargs.h</b></p>

<p style="margin-top: 1em">depending on whether
<b>__STDC__</b> is defined or not. In order to make coding
of <b>varargs</b> functions easier, a macro
<b>VA_START</b>() is defined, which takes the same arguments
as the ANSI-style <b>va_start</b>(), but which is also
available in non-ANSI environments (e.g. BSD).</p>

<p style="margin-top: 1em">In order to make it possible to
use ANSI-style prototypes for function declarations, but
still allow compilation under non-ANSI environments, the
following macro is provided:</p>

<p style="margin-left:9%; margin-top: 1em"><b>#ifdef
__STDC__ <br>
# define P(args) args <br>
#else <br>
# define P() () <br>
#endif</b></p>

<p style="margin-top: 1em">so that function declarations
may be specified thus:</p>

<p style="margin-left:9%; margin-top: 1em"><b>extern FILE
*fopen P((const char *, const char *));</b></p>

<p style="margin-top: 1em">Please use this facility when
you provide declarations for your system primitives, unless
your system always uses an ANSI compiler.</p>

<h3>3.2. Parameters
<a name="3.2. Parameters"></a>
</h3>


<p style="margin-top: 1em">An important facility provided
for use by system-specific modules is access to the
editor&rsquo;s parameter table. This is achieved by means of
some apparent functions, and a set of <b>#define</b>d token
values. The functions are:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="54%">


<p style="margin-top: 1em"><b>void set_param(int n,
val)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="46%">
</td></tr>
</table>

<p style="margin-left:9%;">This function sets the indicated
parameter to the passed value, which must be of an
appropriate type. Parameter values may be obtained by means
of the following functions (actually macros):</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="33%">


<p style="margin-top: 1em"><b>char *Ps(int
n)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="67%">
</td></tr>
</table>

<p style="margin-left:9%;">return value of string
parameter</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="30%">


<p style="margin-top: 1em"><b>int Pn(int
n)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="70%">
</td></tr>
</table>

<p style="margin-left:9%;">return value of numeric
parameter</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="35%">


<p style="margin-top: 1em"><b>bool_t Pb(int
n)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="65%">
</td></tr>
</table>

<p style="margin-left:9%;">return value of boolean
parameter</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="35%">


<p style="margin-top: 1em"><b>char **Pl(int
n)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="65%">
</td></tr>
</table>

<p style="margin-left:9%;">return value of list parameter
(a <b>NULL</b>-terminated array of character pointers)</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="31%">


<p style="margin-top: 1em"><b>int Pen(int
n)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="69%">
</td></tr>
</table>

<p style="margin-left:9%;">return numeric value (index) of
enumerated parameter</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="37%">


<p style="margin-top: 1em"><b>char **Pes(int
n)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="63%">
</td></tr>
</table>

<p style="margin-left:9%;">return string value of
enumerated parameter</p>

<p style="margin-top: 1em">In all cases, the <b>int n</b>
argument is the index of the parameter in the table; a set
of <b>#define</b>s is provided, of the form:</p>


<p style="margin-left:9%; margin-top: 1em"><b>P_name</b></p>

<p style="margin-top: 1em">which map the parameter names
into integral values. Thus, for example, we might obtain the
value of the <b>colour</b> parameter:</p>

<p style="margin-left:9%; margin-top: 1em"><b>colour =
Pn(P_colour);</b></p>

<p style="margin-top: 1em">or set the value of the
<b>helpfile</b> parameter:</p>


<p style="margin-left:9%; margin-top: 1em"><b>set_param(P_helpfile,
&quot;/usr/lib/xvi/help&quot;);</b></p>

<h2>4. SYSTEM INTERFACE
<a name="4. SYSTEM INTERFACE"></a>
</h2>


<h3>4.1. Introduction
<a name="4.1. Introduction"></a>
</h3>


<p style="margin-top: 1em">There follows a list of the
primitives which must be provided either by the system
interface module or by the underlying OS. Note that it is
perfectly acceptable to implement functions or external
variables as macros so long as they &ldquo;look the
same&rdquo; as the definitions below. As a guideline,
anything which is (a) in capitals, or (b) is a <b>const</b>
variable, will be implemented as a <b>#define</b> for most
systems.</p>

<p style="margin-top: 1em">When you want to actually do the
port, it is highly recommended that you copy the
system-specific files for the system which seems closest to
your own, and modify those files, rather than starting from
scratch.</p>

<p style="margin-top: 1em">All the following symbols should
be defined in the system interface module, or by standard
header files already included by <b>xvi.h</b>, or by other
header files explicitly included by the system-specific
header file:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="59%">


<p style="margin-top: 1em"><b>const unsigned int
MAXPATHLEN&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="41%">
</td></tr>
</table>

<p style="margin-left:9%;">The maximum number of characters
in a pathname.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="57%">


<p style="margin-top: 1em"><b>const unsigned int
MAXNAMLEN&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="43%">
</td></tr>
</table>

<p style="margin-left:9%;">The maximum number of characters
in a filename.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="54%">


<p style="margin-top: 1em"><b>int remove(char
*filename)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="46%">
</td></tr>
</table>

<p style="margin-left:9%;">Remove the named file as per
ANSI.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="65%">


<p style="margin-top: 1em"><b>int rename(char *old, char
*new)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="35%">
</td></tr>
</table>

<p style="margin-left:9%;">Rename the file <b>old</b> to
<b>new</b> as per ANSI.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="65%">


<p style="margin-top: 1em"><b>void sleep(unsigned int
seconds)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="35%">
</td></tr>
</table>

<p style="margin-left:9%;">Put the process to sleep for the
given number of seconds.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="54%">


<p style="margin-top: 1em"><b>const char * const
DIRSEPS&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="46%">
</td></tr>
</table>

<p style="margin-left:9%;">The pathname separators
supported for system calls (e.g. <b>&quot;\\/&quot;</b> for
MS-DOS).</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="52%">


<p style="margin-top: 1em"><b>FILE *fopenrb(char
*file)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="48%">
</td></tr>
<tr valign="top" align="left">
<td width="52%">


<p style="margin-top: 1em"><b>FILE *fopenwb(char
*file)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="48%">
</td></tr>
</table>

<p style="margin-left:9%;">Like the standard <b>fopen()</b>
library call, but they both open files in
&ldquo;binary&rdquo; mode (i.e. no conversion of cr/lf/crlf
is done), for reading and writing respectively.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="59%">


<p style="margin-top: 1em"><b>bool_t exists(char
*filename)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="41%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns <b>TRUE</b> if the named
file exists.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="65%">


<p style="margin-top: 1em"><b>bool_t can_write(char
*filename)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="35%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns <b>TRUE</b> if the named
file can be written, i.e. if a <b>fopenwb(filename)</b> will
succeed.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="59%">


<p style="margin-top: 1em"><b>char *fexpand(char
*filename)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="41%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns a filename-expanded
version of the passed filename.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="59%">


<p style="margin-top: 1em"><b>#define
SETVBUF_AVAIL&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="41%">
</td></tr>
<tr valign="top" align="left">
<td width="59%">


<p style="margin-top: 1em"><b>const unsigned int
READBUFSIZ&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="41%">
</td></tr>
<tr valign="top" align="left">
<td width="59%">


<p style="margin-top: 1em"><b>const unsigned int
WRTBUFSIZ&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="41%">
</td></tr>
</table>

<p style="margin-left:9%;">If <b>SETVBUF_AVAIL</b> (or
<b>__STDC__</b>) is defined, these constant values are used
to set I/O buffer sizes (using the <b>setvbuf()</b>
function) for reading and writing files. Note that if
buffers of these sizes are unavailable at runtime, the
editor will try to allocate smaller buffers by iteratively
halving the buffer size until the allocation succeeds. It is
therefore acceptable for these values to be quite large.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="74%">


<p style="margin-top: 1em"><b>char *tempfname(const char
*filename)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="26%">
</td></tr>
</table>

<p style="margin-left:9%;">Create a unique name for a
temporary file, possibly using <b>filename</b> as a base
(this will be used by <b>do_preserve()</b> to create a
backup file for the file named by <b>filename</b>). The
string returned must have been allocated using
<b>malloc()</b>; <b>NULL</b> can be returned if there is no
more memory available.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="61%">


<p style="margin-top: 1em"><b>int call_system(char
*command)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="39%">
</td></tr>
</table>

<p style="margin-left:9%;">Invoke the given command in a
subshell. This is used for shell escapes from <b>xvi</b>.
The command string may contain metacharacters which are
expected to be expanded by a command interpreter, e.g.
<small><small>UNIX</small></small> <b>/bin/sh</b>, MS-DOS
<b>command.com</b>. Return value is 0 for success. In many
environments, this call may safely be <b>#define</b>d as
<b>system(command)</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="56%">


<p style="margin-top: 1em"><b>int call_shell(char
*shell)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="44%">
</td></tr>
</table>

<p style="margin-left:9%;">Invoke the named shell. This is
used for the <b>:shell</b> command. It may be mapped into
<b>call_system()</b>, but is separate on some systems for
efficiency reasons (i.e. not invoking two shells to get
one). Return value is 0 for success.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="100%">

<p style="margin-top: 1em"><b>bool_t&nbsp;sys_pipe(char *cmd, int
(*wf)(FILE *), long (*rf)(FILE *))&nbsp;&nbsp;&nbsp;</b></p></td></tr>
</table>

<p style="margin-left:9%;">Used for the <b>!</b> command.
The first parameter is the command to invoke, while the
second and third are functions which should be called with
an open file pointer in order to write out old, or read in
new lines (respectively). Note that if &ldquo;real&rdquo;
pipes are not available, it is acceptable to implement this
function using temporary files, but the <b>wf</b> function
must obviously be called before <b>rf</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="48%">


<p style="margin-top: 1em"><b>void sys_exit(int
code)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="52%">
</td></tr>
</table>

<p style="margin-left:9%;">Exit with given exit status.
This routine must not return. The editor is considered
&ldquo;dead&rdquo; once it has been called, and no further
calls to editor functions should be made.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="35%">


<p style="margin-top: 1em"><b>void
delay(void)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="65%">
</td></tr>
</table>

<p style="margin-left:9%;">Delay for a short time, about a
fifth of a second. This is used for showing matching
brackets when <b>showmatch</b> is set. It is acceptable to
just return if implementing this is not easy.</p>

<h3>4.2. Screen Control
<a name="4.2. Screen Control"></a>
</h3>


<p style="margin-top: 1em">An instance of the following
structure must be defined in order to allow screen output to
take place:</p>

<PRE style="margin-top: 1em">
  typedef struct virtscr {
    genptr      *pv_window;
    int pv_rows;
    int pv_cols;
/* public: */
    VirtScr     *(*v_new)(VirtScr *);
    void        (*v_close)(VirtScr *);

    int         (*v_rows)(VirtScr *);
    int         (*v_cols)(VirtScr *);

    void        (*v_clear_all)(VirtScr *);
    void        (*v_clear_line)(VirtScr *);

    void        (*v_goto)(VirtScr *, int row, int col);
    void        (*v_advise)(VirtScr *, int row, int col,
                int index, char *str);

    void        (*v_write)(VirtScr *, int row, int col, char *str);
    void        (*v_putc)(VirtScr *, int row, int col, int ch);

    void        (*v_set_colour)(VirtScr *, int colour);
    int         (*v_colour_cost)(VirtScr *);

    void        (*v_flush)(VirtScr *);

    void        (*v_beep)(VirtScr *);

/* optional: not used if NULL */
    void        (*v_insert)(VirtScr *, int row, int col, char *str);

    int         (*v_scroll)(VirtScr *, int start, int end, int nlines);
  } VirtScr;
</PRE>

<p style="margin-top: 1em">The first three fields in this
structure are &ldquo;private&rdquo;, for use only within the
implementation of the &ldquo;public&rdquo; functions. The
remaining fields are all function pointers, and are
described below. Note that all functions have at least one
parameter, which is a pointer to the instance of the
<b>VirtScr</b> in question. This is always referred to as
<b>vs</b> below. Note also that the top-left-hand corner of
the window is taken to be (0,0).</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="22%">



<p style="margin-top: 1em"><b>v_new(vs)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="78%">
</td></tr>
</table>

<p style="margin-left:9%;">Obtain a new <b>VirtScr</b>, and
return a pointer to it. This is not used at present, and
should return <b>NULL</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="26%">



<p style="margin-top: 1em"><b>v_close(vs)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="74%">
</td></tr>
</table>

<p style="margin-left:9%;">Close the window to which
<b>vs</b> refers.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="24%">



<p style="margin-top: 1em"><b>v_rows(vs)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="76%">
</td></tr>
</table>

<p style="margin-left:9%;">Return the number of rows in
<b>vs</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="24%">



<p style="margin-top: 1em"><b>v_cols(vs)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="76%">
</td></tr>
</table>

<p style="margin-left:9%;">Return the number of columns in
<b>vs</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="33%">



<p style="margin-top: 1em"><b>v_clear_all(vs)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="67%">
</td></tr>
</table>

<p style="margin-left:9%;">Clear the window completely.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="69%">


<p style="margin-top: 1em"><b>v_clear_line(vs, int row, int
col)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="31%">
</td></tr>
</table>

<p style="margin-left:9%;">Clear the specified line, from
the given column to the right hand edge of the window,
inclusive.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="57%">


<p style="margin-top: 1em"><b>v_goto(vs, int row, int
col)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="43%">
</td></tr>
</table>

<p style="margin-left:9%;">Move the cursor to the specified
row and column.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="100%">


<p style="margin-top: 1em"><b>v_advise(vs, int row, int
col, int index, char *str)&nbsp;&nbsp;&nbsp;</b></p></td></tr>
</table>

<p style="margin-left:9%;">This function is called when the
editor is about to produce some output on the same line as
the last output, but separate from it by one or more
characters. The destination position is the coordinate pair
<b>(row, col + index)</b>, and <b>str</b> contains the
string of characters which are in the window starting at
position <b>(row, col)</b>. Where there is a cost incurred
by moving the cursor to a specific screen position, the
terminal interface module may decide to write the
intervening characters to the screen rather than using a
specific &ldquo;move cursor&rdquo; sequence, in order to
minimise the number of characters written to the
terminal.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="6%">


<p style="margin-top: 1em">&nbsp;&nbsp;&nbsp;</p></td>
<td width="3%"></td>
<td width="91%">


<p style="margin-top: 1em">Note that for many environments,
the cost of re-positioning the cursor is nil, and under
these circumstances this function need not do anything.</p></td></tr>
</table>

<p style="margin-top: 1em"><b>v_write(vs, int row, int col,
char *str)&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="9%"></td>
<td width="91%">


<p>Write the specified string of characters into the
window, starting at the specified row and column. The
parameters will be such that the string will always fit into
a single line of the window, i.e. no line-wrapping is
necessary; however, it is quite possible for the string to
end on the last character of a line, and some
implementations will need to take special precautions to
handle this correctly.</p></td></tr>
</table>

<p style="margin-top: 1em"><b>v_putc(vs, int row, int col,
int ch)&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="9%"></td>
<td width="89%">


<p>This is like <b>v_write</b> but for a single
character.</p> </td>
<td width="2%">
</td></tr>
</table>

<p style="margin-top: 1em"><b>v_set_colour(vs, int
colour)&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="9%"></td>
<td width="91%">


<p>Set the colour for all subsequent output (including
clearing of lines or the whole window) to the specified
colour. The meaning of the value is system-specific.</p></td></tr>
</table>


<p style="margin-top: 1em"><b>v_colour_cost(vs)&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="9%"></td>
<td width="91%">


<p>Return the number of extra characters which are taken up
in the window by a colour change. This is almost always 0,
but there exist some terminals for which it is not (see the
&ldquo;<b>sg</b>&rdquo; <b>termcap</b> capability).</p></td></tr>
</table>


<p style="margin-top: 1em"><b>v_flush(vs)&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="9%"></td>
<td width="91%">


<p>Flush all screen output, and move the cursor on the
screen to the correct position. The screen need not actually
be updated until either this function is called, or
<b>xvi_handle_event()</b> returns.</p></td></tr>
</table>


<p style="margin-top: 1em"><b>v_beep(vs)&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="9%"></td>
<td width="91%">


<p>Beep. It is acceptable to flash the screen or window if
no audio facility is available.</p></td></tr>
</table>

<p style="margin-top: 1em"><b>v_insert(vs, int row, int
col, char *str)&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="9%"></td>
<td width="91%">


<p>This function inserts the given string at the given
position, pushing any other characters on the same row to
the right. If such a facility is not available, the function
pointer should be set to <b>NULL</b>.</p></td></tr>
</table>

<p style="margin-top: 1em"><b>v_scroll(vs, int start, int
end, int nlines)&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="6%"></td>
<td width="3%"></td>
<td width="91%">


<p>This function scrolls the set of lines between
<b>start</b> and <b>end</b> (inclusive) by <b>nlines</b>
lines. If <b>nlines</b> is positive, <i>normal</i> scrolling
should be done, i.e. the lines should be moved upwards with
respect to the window. If <b>nlines</b> is negative,
scrolling should be in the reverse direction. The lines
which are left by the scrolling should be cleared. The
function should return non-zero if the scrolling was
successful, otherwise 0.</p></td></tr>
<tr valign="top" align="left">
<td width="6%">


<p style="margin-top: 1em">&nbsp;&nbsp;&nbsp;</p></td>
<td width="3%"></td>
<td width="91%">


<p style="margin-top: 1em">If scrolling is not available,
the function pointer should be set to <b>NULL</b>.</p></td></tr>
</table>

<h3>4.3. Parameters
<a name="4.3. Parameters"></a>
</h3>

<p style="margin-top: 1em">Default values should be
<b>#define</b>d for certain parameters as follows:</p>

<table align="center" border="1" cellspacing=0 cellpadding=4>
<tr valign="top">
<td align="center">Parameter Name</td>
<td align="center">Type</td>
<td align="center"><B>#define</B> name</td>
</tr>
<tr valign="top">
 <td align="left"><B>syscolour</B>
 <td align="center">numeric
 <td align="left"><B>DEF_SYSCOLOUR</B>
<tr valign="top">
 <td align="left"><B>colour</B>
 <td align="center">numeric
 <td align="left"><B>DEF_COLOUR</B>
<tr valign="top">
 <td align="left"><B>statuscolour</B>
 <td align="center">numeric
 <td align="left"><B>DEF_STCOLOUR</B>
<tr valign="top">
 <td align="left"><B>roscolour</B>
 <td align="center">numeric
 <td align="left"><B>DEF_ROSCOLOUR</B>
<tr valign="top">
 <td align="left"><B>helpfile</B>
 <td align="center">string
 <td align="left"><B>HELPFILE</B>
<tr valign="top">
 <td align="left"><B>format</B>
 <td align="center">string
 <td align="left"><B>DEF_TFF</B>
</table>

<h3>4.4. File Formats
<a name="4.4. File Formats"></a>
</h3>


<p style="margin-top: 1em">The functions in <b>xvi</b>
which read and write text files are aware of several
different newline conventions (for example,
<b>&quot;\n&quot;</b> on <small><small>UNIX</small></small>
, <b>&quot;\r\n&quot;</b> on MS-DOS, and so on), so that any
version of the editor can read and write any of the
supported formats. The value of the <b>format</b> parameter
(which can be set to &ldquo;<b>unix</b>&rdquo;,
&ldquo;<b>msdos</b>&rdquo;, &ldquo;<b>macintosh</b>&rdquo;,
etc.) determines which format is currently being used. If
you are porting <b>xvi</b> to a system with a newline
convention which isn&rsquo;t one of those currently
supported (see the table called <b>tftable</b> in
<b>fileio.c</b>) you may have to add a new entry to the
table.</p>

<p style="margin-top: 1em">Unfortunately, the current
design is not as general as it ought to be. If you happen to
be porting to VMS, or some other system which doesn&rsquo;t
use either a single character or a consecutive pair of
characters to represent a newline, you will have quite a lot
of work to do if you want to retain the facility for
converting between file formats within the editor.</p>

<p style="margin-top: 1em">In any case, your system
interface module should define <b>DEF_TFF</b> to be the
index of the entry in <b>tftable</b> which represents the
default format for your system. This is the value for
<b>Pen(P_format)</b> which will be compiled into the
parameter table.</p>

<h3>4.5. Notes on Termcap Implementation
<a name="4.5. Notes on Termcap Implementation"></a>
</h3>


<p style="margin-top: 1em">There exists a <b>termcap</b>
implementation of the terminal interface, currently only
used for the <small><small>UNIX</small></small> port. This
module could quite easily be re-used for other systems if
desired; the following routines would need to be defined by
the system module:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="39%">


<p style="margin-top: 1em"><b>void foutch(int
c)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="61%">
</td></tr>
</table>

<p style="margin-left:9%;">Output a single character to the
terminal. This must be implemented as a function, not a
macro, because it is passed as a parameter into the
<b>termcap</b> library.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="39%">


<p style="margin-top: 1em"><b>void moutch(int
c)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="61%">
</td></tr>
</table>

<p style="margin-left:9%;">Same as <b>foutch()</b> except
that it can be implemented as a macro. This will be used by
the <b>termcap</b> interface module to write characters to
the screen.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="37%">


<p style="margin-top: 1em"><b>void
oflush(void)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="63%">
</td></tr>
</table>

<p style="margin-left:9%;">Flush buffered output to the
terminal.</p>

<h3>4.6. Entering/Leaving Visual Mode
<a name="4.6. Entering/Leaving Visual Mode"></a>
</h3>


<p style="margin-top: 1em">Some facility is commonly
necessary for the system interface module to be able to tell
the terminal interface module to enter or exit <i>visual</i>
mode. This might mean changing the terminal state between
&ldquo;raw&rdquo; and &ldquo;cooked&rdquo; modes, or
switching display pages. No specific interface for this is
defined, although the standard
<small><small>UNIX</small></small> and MS-DOS
implementations do use such a facility, and the interface
functions for both systems are identically defined.</p>

<h3>4.7. Function Keys/Mouse Handling
<a name="4.7. Function Keys/Mouse Handling"></a>
</h3>


<p style="margin-top: 1em">Function key values are coded
into a set of <b>#define</b>d constants in the file
<b>ascii.h</b>; e.g. the value <b>K_UARROW</b> might be
given as input when the keyboard up-arrow key has been
pressed.</p>

<p style="margin-top: 1em">If the global variable
<b>State</b> is not equal to <b>NORMAL</b>, all function
keys except for a backspace key are invalid input. If an
invalid key is pressed, the safest strategy may be to beep
and wait for another key to be pressed. <b>NORMAL</b> is
defined in <b>xvi.h</b>.</p>

<p style="margin-top: 1em">Another facility which may be
provided is handling mouse input on systems where it is
available. The strategy for interpreting mouse input is
controlled by the <b>mouseclick()</b> function (in
<b>mouse.c</b>); the idea is to make the strategy
independent of any specific device interface. If a mouse
button is pressed before a keyboard key is pressed, the
following routine should be called:</p>


<p style="margin-left:9%; margin-top: 1em"><b>mouseclick(int
row, int column);</b></p>

<p style="margin-top: 1em">where row and column are the
current co-ordinates, counted in character positions, of the
mouse pointer within the screen or editing window. If the
mouse is moved while a button is held down, the routine</p>


<p style="margin-left:9%; margin-top: 1em"><b>mousedrag(int
startrow, int endrow, int startcolumn, int
endcolumn);</b></p>

<p style="margin-top: 1em">should be called with
co-ordinates describing the movement. If the global variable
<b>State</b> is not equal to <b>NORMAL</b>, mouse input can
be ignored altogether.</p>

<p style="margin-top: 1em">All this will be considerably
tidied up at a later stage, when we have proper
<b>xvEvent</b> types for function keys and mouse
actions.</p>

<h3>4.8. Main
<a name="4.8. Main"></a>
</h3>


<p style="margin-top: 1em">Finally, the system interface
module must provide a <b>main()</b> function. This function
must call <b>xvi_startup(vs, argc, argv, env)</b> at
startup, with parameters as follows:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="30%">


<p style="margin-top: 1em"><b>VirstScr
*vs;&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="70%">
</td></tr>
</table>

<p style="margin-left:9%;">This is a pointer to the
<b>VirtScr</b> structure for the first window, or for the
terminal screen.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="46%">


<p style="margin-top: 1em"><b>int argc, char
**argv;&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="54%">
</td></tr>
</table>

<p style="margin-left:9%;">These are as for a <b>main()</b>
function.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="24%">


<p style="margin-top: 1em"><b>char
*env;&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="76%">
</td></tr>
</table>

<p style="margin-left:9%;">This is an environment string,
normally the return value from
<b>getenv(&quot;XVINIT&quot;)</b>. If the concept of
environment variables does not exist, a string of the form
<b>&quot;source&nbsp;</b><i>filename</i><b>&quot;</b> may be
passed instead, so as to allow users to localise their usage
of the editor.</p>

<p style="margin-top: 1em">The return value from
<b>xvi_startup()</b> is a pointer, which will be used in
future to identify the window for input events. For now, it
should be stored in the <b>VirtScr</b>&rsquo;s
<b>pv_window</b> field.</p>

<p style="margin-top: 1em">Having called
<b>xvi_startup()</b>, input events may then be passed to the
editor by calling <b>xvi_handle_event</b> with a pointer to
an <b>xvEvent</b> structure as the sole argument. This
structure is defined as follows:</p>

<PRE style="margin-top: 1em">
typedef struct event {
    enum {
        Ev_char,
        Ev_timeout
    }                   ev_type;
    union {
        /* Ev_char: */
        int evu_inchar;

        /* Ev_timeout: */
    }                   ev_u;
} xvEvent;

#define ev_inchar       ev_u.evu_inchar
</PRE>

<p style="margin-top: 1em">The <b>ev_type</b> field is a
tag which identifies the type of event which has occurred.
At present, only two events are supported: an input
character from the user, and a timeout. The union which
follows contains data associated with each event type;
currently only the type <b>Ev_char</b> requires data, as may
be seen. The <b>#define</b> for <b>ev_inchar</b> is provided
purely for convenience.</p>

<p style="margin-top: 1em">The return value from
<b>xvi_handle_event()</b> is a long integer value which is
the time in milliseconds for which the editor is prepared to
wait for more input. If no input arrives within that time,
the function should be called again with an event of type
<b>Ev_timeout</b>. The timeout value returned may be 0L,
indicating that no timeout is necessary. It is very
important that timeouts should actually be implemented
because they are needed for the <b>preserve</b>
facility.</p>

<p style="margin-top: 1em">Currently, if a keyboard
interrupt is received, <b>xvi_handle_event()</b> need not be
called (it should, in any case, never be called from an
asynchronous interrupt or signal handler) but the global
variable <b>kbdintr</b> should be set to a non-zero
value.</p>

<h2>5. DATA STRUCTURES
<a name="5. DATA STRUCTURES"></a>
</h2>


<p style="margin-top: 1em">Structures used in <b>xvi</b>
are all typedef&rsquo;d, and all begin with a capital
letter. They are defined in <b>xvi.h</b>. The following data
structures are defined:</p>

<h3>5.1. Line
<a name="5.1. Line"></a>
</h3>


<p style="margin-top: 1em">This structure is used to hold a
single text line. It contains forward and backward pointers
which are connected together to form a two-way linked list.
It also contains a pointer to an allocated text buffer, an
integer recording the number of bytes allocated for the
text, and the line number (an unsigned long). The text is
null-terminated, and the space allocated for it may be grown
but is never shrunk. The maximum size of this space is given
by <b>MAX_LINE_LENGTH</b>.</p>

<p style="margin-top: 1em">The line number is used when
showing line numbers on screen, but this is secondary to its
main purpose of providing an ordering on lines; the ordering
of two lines in a list may be established by simply
comparing their line numbers (macros are available for this
purpose; see later for details).</p>

<h3>5.2. Buffer
<a name="5.2. Buffer"></a>
</h3>


<p style="margin-top: 1em">This structure holds the
internal representation of a file. It contains pointers to
the linked list of lines which comprise the actual text. We
always allocate an extra line at the beginning and the end,
with line numbers 0 and <b>MAX_LINENO</b> respectively, in
order to make the code which deals with this structure
easier. The line numbers of <b>Line</b> structures in a
<b>Buffer</b> are always maintained by code in
<b>undo.c</b>, which is the only module which ever changes
the text of a <b>Buffer</b>.</p>

<p style="margin-top: 1em">The <b>Buffer</b> structure also
contains:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">flags, including readonly and
modified</p> </td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">current filename associated with
the buffer</p></td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">temporary filename for buffer
preservation</p> </td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">space for the <b>mark</b> module
to store information about marked lines</p></td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">space for the <b>undo</b> module
to store information about the last change</p></td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">number of windows associated
with the buffer</p></td></tr>
</table>

<p style="margin-top: 1em">The following macros are used to
find out certain information about <b>Line</b>s within
<b>Buffers</b>:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="54%">


<p style="margin-top: 1em"><b>lineno(Buffer *b, Line
*l)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="46%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns the line number of the
specified <b>Line</b>, which belongs to the specified
<b>Buffer</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="56%">


<p style="margin-top: 1em"><b>earlier(Line *l1, Line
*l2)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="44%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns <b>TRUE</b> if <b>l1</b>
is earlier in the buffer than <b>l2</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="52%">


<p style="margin-top: 1em"><b>later(Line *l1, Line
*l2)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="48%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns <b>TRUE</b> if <b>l1</b>
is later in the buffer than <b>l2</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="44%">


<p style="margin-top: 1em"><b>is_lastline(Line
*l1)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="56%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns <b>TRUE</b> if <b>l1</b>
is the last line (i.e. the extra line at the end, not the
last text line) of the buffer.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="39%">


<p style="margin-top: 1em"><b>is_line0(Line
*l1)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="61%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns <b>TRUE</b> if <b>l1</b>
is the 0th line (i.e. the extra line at the start, not the
first text line) of the buffer.</p>

<h3>5.3. Posn
<a name="5.3. Posn"></a>
</h3>


<p style="margin-top: 1em">This structure is very simple;
it contains a <b>Line</b> pointer and an integer index into
the line&rsquo;s text, and is used to record a position
within a buffer, e.g. the current cursor position.</p>

<p style="margin-top: 1em">These functions are available
for operating on <b>Posn</b> structures:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="30%">


<p style="margin-top: 1em"><b>gchar(Posn
*)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="70%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns the character which is
at the given position.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="26%">


<p style="margin-top: 1em"><b>inc(Posn
*)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="74%">
</td></tr>
</table>

<p style="margin-left:9%;">Increments the given position,
moving past end-of-line to the next line if necessary. The
following type is returned:</p>

<PRE style="margin-left:9%; margin-top: 1em">
  enum mvtype {
      mv_NOMOVE,        /* at beginning or end of buffer */
      mv_SAMELINE,      /* still within same line */
      mv_CHLINE,        /* changed to different line */
      mv_EOL,   /* at terminating '\e0' */
  };
</PRE>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="26%">


<p style="margin-top: 1em"><b>dec(Posn
*)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="74%">
</td></tr>
</table>

<p style="margin-left:9%;">As for <b>inc()</b> but
decrements the position.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="46%">


<p style="margin-top: 1em"><b>lt(Posn *p1, Posn
*p2)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="54%">
</td></tr>
</table>

<p style="margin-left:9%;">Returns <b>TRUE</b> if the
position specified by <b>p1</b> is earlier in the buffer
than that specified by <b>p2</b>.</p>

<h3>5.4. Xviwin
<a name="5.4. Xviwin"></a>
</h3>


<p style="margin-top: 1em">This structure maps a screen
window onto a <b>Buffer</b>. It contains:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">a pointer to the <b>Buffer</b>
structure which it is mapped onto</p></td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">the cursor&rsquo;s
<i>logical</i> position in the buffer (a <b>Posn</b>
structure)</p> </td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">the cursor&rsquo;s
<i>physical</i> position in the window (row and column)</p></td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">information about size and
location of screen window</p></td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">current text of status line</p></td></tr>
<tr valign="top" align="left">
<td width="2%">


<p style="margin-top: 1em">&bull;</p></td>
<td width="7%"></td>
<td width="91%">


<p style="margin-top: 1em">forward and backward pointers to
other windows</p></td></tr>
</table>

<p style="margin-top: 1em">Note that there is at least one
<b>Xviwin</b> for every <b>Buffer</b>.</p>

<p style="margin-top: 1em">When the editor was modified to
support buffer windows, many global variables were moved
into the <b>Buffer</b> and <b>Xviwin</b> structures; some
were left as globals. For instance, the <i>undo</i> and
<i>mark</i> facilities are obviously buffer-related, but
<i>yank</i> is useful if it is global (actually static
within its own module); it was decided that <i>search</i>
and <i>redo</i> should also be global.</p>

<p style="margin-top: 1em">Some modules have their own
internal static data structures; for instance, the
<b>search</b> module remembers the last pattern searched
for. Also, certain modules use data structures which are
included in more global ones; e.g. each <b>Buffer</b>
structure contains some data used only within <b>undo.c</b>.
This is not very well structured, but in practice it&rsquo;s
quite clean because we simply ensure that references to such
structures are kept local to the module which
&ldquo;owns&rdquo; them.</p>

<h3>5.5. Mark
<a name="5.5. Mark"></a>
</h3>


<p style="margin-top: 1em">This data structure records a
mark (defined by the <b>m</b> command). It contains a
<b>Posn</b> and a character field to hold the letter which
defines the mark. Each <b>Buffer</b> contains an array of
these structures for holding alphabetic marks, plus one for
the previous context mark (as used by the
<b>&rsquo;&rsquo;</b> and <b>&lsquo;&lsquo;</b> commands).
The file <b>mark.c</b> deals with marks.</p>

<h3>5.6. Change
<a name="5.6. Change"></a>
</h3>


<p style="margin-top: 1em">This structure records a single
change which has been made to a buffer. It also contains a
pointer, so that it may be formed into a list. See the
discussion of <b>undo.c</b> below for further details.</p>

<h3>5.7. Flexbuf
<a name="5.7. Flexbuf"></a>
</h3>


<p style="margin-top: 1em">This structure is used to store
text strings for which the length is unknown. The following
operations are defined for this type. All functions take a
Flexbuf pointer as a parameter.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="24%">



<p style="margin-top: 1em"><b>flexnew(f)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="76%">
</td></tr>
</table>

<p style="margin-left:9%;">Initialise a Flexbuf; not needed
for static Flexbufs.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="28%">



<p style="margin-top: 1em"><b>flexclear(f)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="72%">
</td></tr>
</table>

<p style="margin-left:9%;">Truncate a Flexbuf to zero
length, but don&rsquo;t free its storage.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="30%">



<p style="margin-top: 1em"><b>flexdelete(f)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="70%">
</td></tr>
</table>

<p style="margin-left:9%;">Free all storage belonging to a
Flexbuf.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="28%">



<p style="margin-top: 1em"><b>flexempty(f)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="72%">
</td></tr>
</table>

<p style="margin-left:9%;">Return <b>TRUE</b> if the
Flexbuf is empty.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="24%">



<p style="margin-top: 1em"><b>flexlen(f)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="76%">
</td></tr>
</table>

<p style="margin-left:9%;">Return the number of characters
in the Flexbuf.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="30%">



<p style="margin-top: 1em"><b>flexrmchar(f)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="70%">
</td></tr>
</table>

<p style="margin-left:9%;">Remove the last character from a
Flexbuf.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="28%">



<p style="margin-top: 1em"><b>flexpopch(f)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="72%">
</td></tr>
</table>

<p style="margin-left:9%;">Remove the first character from
a Flexbuf and return it.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="30%">



<p style="margin-top: 1em"><b>flexgetstr(f)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="70%">
</td></tr>
</table>

<p style="margin-left:9%;">Return a pointer to the string
contained in the Flexbuf.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="33%">


<p style="margin-top: 1em"><b>flexaddch(f,
c)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="67%">
</td></tr>
</table>

<p style="margin-left:9%;">Add the character <b>c</b> to
the end of the Flexbuf.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="43%">


<p style="margin-top: 1em"><b>lformat(f, fmt,
...)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="57%">
</td></tr>
</table>

<p style="margin-left:9%;">A subset of <b>sprintf()</b> but
for Flexbufs.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="50%">


<p style="margin-top: 1em"><b>vformat(f, fmt,
va_list)&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="50%">
</td></tr>
</table>

<p style="margin-left:9%;">A subset of <b>vsprintf()</b>
but for Flexbufs.</p>

<p style="margin-top: 1em">The last two functions are
especially useful, since they avoid the usual problems with
the lack of bounds-checking in <b>sprintf()</b>. All code in
the editor itself now uses Flexbufs to avoid the possibility
of buffer overruns, and to reduce the size of the
executable. Some OS-specific modules, however, may still use
the <b>printf()</b> family. The subset of <b>printf</b>-like
format specifiers implemented includes those for integers
and strings, but not for floating-point numbers.</p>

<h3>5.8. bool_t
<a name="5.8. bool_t"></a>
</h3>


<p style="margin-top: 1em">A simple Boolean type; has
values <b>TRUE</b> and <b>FALSE</b>, which are defined as 1
and 0 so as to be compatible with C comparison
operators.</p>

<h3>5.9. xvEvent
<a name="5.9. xvEvent"></a>
</h3>


<p style="margin-top: 1em">This type is defined in the
previous section, since it forms part of the porting
interface.</p>

<h3>5.10. VirtScr
<a name="5.10. VirtScr"></a>
</h3>


<p style="margin-top: 1em">This type represents a virtual
screen, and is constructed in a similar way to a
<i>class</i>. It contains some function pointers which may
be used to manipulate the screen in various ways, and some
private data which is used by the implementation of the
class.</p>

<p style="margin-top: 1em">The old terminal interface,
which consisted of a set of disparate functions, is being
replaced by the <b>VirtScr</b> interface; the first step in
this process has been accomplished by the provision of a
default <b>VirtScr</b> implementation using the old
primitive functions. New, native, <b>VirtScr</b>
implementations may now be coded, which will increase the
efficiency of screen output.</p>

<p style="margin-top: 1em">As the final stage, a windowing
implementation of the <b>VirtScr</b> class will be provided,
using the underlying <b>VirtScr</b> implementations, and the
window-handling code in the editor will be modified to that
each occurrence of an <b>Xviwin</b> references its own
<b>VirtScr</b>. It will then be possible to build a version
of the editor which operates in a true windowing environment
by using a separate screen window for each buffer, instead
of the current vertical-split method.</p>

<p style="margin-top: 1em">A full definition of the
<b>VirtScr</b> type will be found in the previous
section.</p>

<h3>5.11. Global Variables
<a name="5.11. Global Variables"></a>
</h3>


<p style="margin-top: 1em">There are only a few global
variables in the editor. These are the important ones:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="17%">



<p style="margin-top: 1em"><b>curbuf&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="83%">
</td></tr>
</table>

<p style="margin-left:13%;">pointer to the current
<b>Buffer</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="17%">



<p style="margin-top: 1em"><b>curwin&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="83%">
</td></tr>
</table>

<p style="margin-left:13%;">pointer to the current
<b>Xviwin</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="15%">



<p style="margin-top: 1em"><b>State&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="85%">
</td></tr>
</table>

<p style="margin-left:13%;">the current <i>state</i> of the
editor; controls what we do with input characters. The value
is one of the following:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="31%">



<p style="margin-top: 1em"><b>NORMAL&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="69%">


<p style="margin-top: 1em">The default state;
<b>vi</b>-mode commands may be executed</p></td></tr>
<tr valign="top" align="left">
<td width="31%">



<p style="margin-top: 1em"><b>INSERT&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="69%">


<p style="margin-top: 1em">Insert mode, i.e. characters
typed get inserted into the current buffer</p></td></tr>
<tr valign="top" align="left">
<td width="31%">



<p style="margin-top: 1em"><b>REPLACE&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="69%">


<p style="margin-top: 1em">Replace mode, characters in the
buffer get overwritten by what is typed</p></td></tr>
<tr valign="top" align="left">
<td width="31%">



<p style="margin-top: 1em"><b>CMDLINE&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="69%">


<p style="margin-top: 1em">Reading a colon-command, regular
expression or pipe command</p></td></tr>
<tr valign="top" align="left">
<td width="31%">



<p style="margin-top: 1em"><b>DISPLAY&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="69%">


<p style="margin-top: 1em">Displaying text, i.e. <b>:p</b>
command, or <b>:set</b> or <b>:map</b> with no argument</p></td></tr>
<tr valign="top" align="left">
<td width="31%">



<p style="margin-top: 1em"><b>echo&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="69%">
</td></tr>
</table>

<p style="margin-left:13%;">This variable controls what
output is currently displayable. It is used at various
points within the editor to stop certain output which is
either undesirable or sub-optimal. It must always be
restored to its previous value after the code which changed
it has finished what it is doing.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%">



<p style="margin-top: 1em"><b>kbdintr&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="81%">
</td></tr>
</table>

<p style="margin-left:13%;">This can be set to a non-zero
value to indicate that an asynchronous user-generated
interrupt (such as a keyboard interrupt) has occurred. See
the discussion of event handling in the previous
section.</p>

<h2>6. SOURCE FILES
<a name="6. SOURCE FILES"></a>
</h2>


<p style="margin-top: 1em">The header file <b>xvi.h</b>
contains all the type definitions used within the editor, as
well as function declarations etc.</p>

<p style="margin-top: 1em">The following source files form
the primary interface to the editor:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="22%">



<p style="margin-top: 1em"><b>startup.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="78%">
</td></tr>
</table>

<p style="margin-left:19%;">Entry point for the editor.
Deals with argument and option parsing and initial setup,
calling module initialisation functions as necessary.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="20%">



<p style="margin-top: 1em"><b>events.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="80%">
</td></tr>
</table>

<p style="margin-left:19%;">Contains the routine
<b>xvi_handle_event()</b>, which is the entry point for
handling input to the editor; input is passed to different
routines according to the <b>State</b> variable. Timeouts on
input are also handled here, by calling appropriate routines
in <b>map.c</b> or <b>preserve.c</b>.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="17%">



<p style="margin-top: 1em"><b>edit.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="2%"></td>
<td width="66%">


<p style="margin-top: 1em">Deals with insert and replace
modes.</p> </td>
<td width="15%">
</td></tr>
</table>


<p style="margin-top: 1em"><b>normal.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="15%"></td>
<td width="4%"></td>
<td width="81%">


<p>Handles normal-mode commands.</p></td></tr>
<tr valign="top" align="left">
<td width="15%">



<p style="margin-top: 1em"><b>map.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="4%"></td>
<td width="81%">


<p style="margin-top: 1em">This file is responsible for all
input mapping (both set up by the <b>:map</b> command and
internally for function-key mappings; it also implements a
stuff-characters-into-the-input-stream function for use
within the editor. This is used, for example, to implement
command redo (but <i>not</i> to implement &ldquo;undo&rdquo;
and &ldquo;put&rdquo; as in STEVIE).</p></td></tr>
</table>

<p style="margin-top: 1em">Colon (<b>ex</b>-type) commands
are handled by this group:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="22%">



<p style="margin-top: 1em"><b>cmdline.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="78%">
</td></tr>
</table>

<p style="margin-left:19%;">Decodes and executes colon
commands.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="24%">



<p style="margin-top: 1em"><b>ex_cmds1.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="76%">
</td></tr>
</table>

<p style="margin-left:19%;">File-, <b>Buffer</b>- and
<b>Xviwin</b>-related colon commands.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="24%">



<p style="margin-top: 1em"><b>ex_cmds2.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="76%">
</td></tr>
</table>

<p style="margin-left:19%;">Other colon commands (e.g.
shell escape).</p>

<p style="margin-top: 1em">Screen updating is done within
the following files:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="20%">



<p style="margin-top: 1em"><b>screen.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="80%">
</td></tr>
</table>

<p style="margin-left:19%;">Screen updating code, including
handling of line-based entry (for colon commands, searches
etc) as they are typed in, and display-mode stuff (for
parameter displaying, <b>:g/re/p</b> etc).</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="20%">



<p style="margin-top: 1em"><b>cursor.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="80%">
</td></tr>
</table>

<p style="margin-left:19%;">This file contains the single
function <b>cursupdate()</b>, which is responsible for
deciding where the physical screen cursor should be,
according to the position of the logical cursor in the
buffer and the position of the window onto that buffer. This
routine is not very optimal, and will probably disappear in
due course.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="20%">



<p style="margin-top: 1em"><b>defscr.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="80%">
</td></tr>
</table>

<p style="margin-left:19%;">This file contains the default
implementation of the <b>VirtScr</b> class, on top of the
old terminal/system interface.</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="20%">



<p style="margin-top: 1em"><b>status.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="80%">
</td></tr>
</table>

<p style="margin-left:19%;">Functions to update the status
line of a window; there are different functions to display
file information (name, position etc.) and error/information
messages.</p>

<p style="margin-top: 1em">These files deal with specific
areas of functionality:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%">



<p style="margin-top: 1em"><b>find.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="81%">


<p style="margin-top: 1em">Search functions: all kinds of
searches, including character-based and word-based commands,
sections, paragraphs, and the interface to
&ldquo;real&rdquo; searching (which is actually done in
<b>search.c</b>).</p> </td></tr>
<tr valign="top" align="left">
<td width="19%">



<p style="margin-top: 1em"><b>mark.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="81%">


<p style="margin-top: 1em">Provides primitives to record
marks within a <b>Buffer</b>, and to find the marks
again.</p> </td></tr>
<tr valign="top" align="left">
<td width="19%">



<p style="margin-top: 1em"><b>mouse.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="81%">


<p style="margin-top: 1em">Code to handle mice moving the
cursor around and resizing windows.</p></td></tr>
</table>


<p style="margin-top: 1em"><b>param.[ch]&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="17%"></td>
<td width="2%"></td>
<td width="81%">


<p>Code to handle setting of, and access to, parameters.
(These are things like <b>tabstops</b>, <b>autoindent</b>,
etc.)</p> </td></tr>
<tr valign="top" align="left">
<td width="17%">



<p style="margin-top: 1em"><b>pipe.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="2%"></td>
<td width="81%">


<p style="margin-top: 1em">Handles piping through system
commands.</p> </td></tr>
</table>


<p style="margin-top: 1em"><b>preserve.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="50%">


<p>File preservation routines.</p></td>
<td width="31%">
</td></tr>
</table>


<p style="margin-top: 1em"><b>search.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="17%"></td>
<td width="2%"></td>
<td width="81%">


<p>Code for pattern-searching in a buffer, and for
substitutions and global execution. Uses <b>regexp.[ch]</b>
for the actual regular expression stuff.</p></td></tr>
<tr valign="top" align="left">
<td width="17%">



<p style="margin-top: 1em"><b>tags.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="2%"></td>
<td width="81%">


<p style="margin-top: 1em">Routines to handle tags &mdash;
for <b>:tag</b>, <b>-t</b> and <b>^]</b>.</p></td></tr>
<tr valign="top" align="left">
<td width="17%">



<p style="margin-top: 1em"><b>undo.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="2%"></td>
<td width="81%">


<p style="margin-top: 1em">Code to deal with doing and
undoing; i.e. making and unmaking changes to a buffer. This
is one of the more complex and delicate files.</p></td></tr>
</table>


<p style="margin-top: 1em"><b>yankput.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>Code to deal with yanking and putting text, including
named buffers.</p></td></tr>
</table>

<p style="margin-top: 1em">while these files provide
lower-level functions:</p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%">



<p style="margin-top: 1em"><b>alloc.c&nbsp;&nbsp;&nbsp;</b></p> </td>
<td width="50%">


<p style="margin-top: 1em">Memory allocation routines.</p></td>
<td width="31%">
</td></tr>
</table>


<p style="margin-top: 1em"><b>ascii.[ch]&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>Deals with the visual representation of special
characters on the display (e.g. tabs, control chars).</p></td></tr>
</table>


<p style="margin-top: 1em"><b>buffers.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>Routines dealing with the allocation and freeing of
<b>Buffers</b>.</p> </td></tr>
</table>


<p style="margin-top: 1em"><b>fileio.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>File I/O routines; reading, writing, re-editing files.
Also handling of the <b>format</b> parameter.</p></td></tr>
</table>


<p style="margin-top: 1em"><b>flexbuf.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="77%">


<p>Flexible-length character-buffer routines.</p></td>
<td width="4%">
</td></tr>
</table>


<p style="margin-top: 1em"><b>misccmds.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="44%">


<p>Miscellaneous functions.</p></td>
<td width="37%">
</td></tr>
</table>


<p style="margin-top: 1em"><b>movement.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>Code to deal with moving the cursor around in the
buffer, and scrolling the screen etc.</p></td></tr>
</table>


<p style="margin-top: 1em"><b>ptrfunc.[ch]&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>Primitives to handle <b>Posn</b> structures; including
various operators to compare positions in a text buffer.</p></td></tr>
</table>

<p style="margin-top: 1em"><b>regexp.[ch],
regmagic.h&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>Regular-expression stuff, originally written by Henry
Spencer (thanks Henry) and slightly hacked for use within
<b>xvi</b>.</p> </td></tr>
</table>


<p style="margin-top: 1em"><b>signal.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>Handling of terminal-generated signals in an ANSI
environment.</p> </td></tr>
</table>


<p style="margin-top: 1em"><b>virtscr.h&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>Virtual Screen interface definition. This is a new part
of <b>xvi</b>, and is not yet fully completed. When it is
finished, it will provide the ability to implement
&ldquo;native&rdquo; versions of <b>xvi</b> under various
windowing systems, in a clean and wholesome way. Currently
there is a single instance of the <b>VirtScr</b> class,
which is defined on top of the old system/terminal
interface.</p> </td></tr>
</table>


<p style="margin-top: 1em"><b>windows.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="81%">


<p>Code to deal with creating, deleting, resizing
windows.</p> </td></tr>
</table>


<p style="margin-top: 1em"><b>version.c&nbsp;&nbsp;&nbsp;</b></p>

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="19%"></td>
<td width="61%">


<p>Contains only the version string.</p></td>
<td width="20%">
</td></tr>
</table>

<hr>
