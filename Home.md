Xvi is a portable multi-window version of the UNIX editor `vi' by Chris Downey and John Downey,
derived from "STEVIE" in the 1980s.

The program was originally developed for the Atari ST,
but has been ported to UNIX, MS-DOS, OS/2 and QNX as well.
In spite of its name, there is, as yet, no X-Windows-specific version of it.

It uses text windows separated by
horizontal status lines on character mode displays and the windows may
represent different files being edited, or different views on to the
same file.

Xvi is the full-feature vi clone with the smallest program size and memory use.

Program size under x86 Linux:

              Text   Data    BSS    Total   Running
    xvi      99071   6748   3592   109447   1572 KB
    elvis   274083  21272  14420   309775   1800 KB
    nvi	    339552   6336   6556   352444   1732 KB
    vile    389660   5920  41004   436584   3116 KB
    vim    1196120  67820  24408  1288348   6412 KB

There are two smaller vi's: "iv" and the one built into busybox, but they only implement the basic commands.

## Other documents
The source tarball contains the following documents; I have only included here the most
important ones.
* [[Summary of Differences between Vi and Xvi]]
* [[Notes on the Xvi Source Code]]
* The [[UNIX Manual page for xvi]], which contains the "Summary of differences".

## Source code
You can download the source code from [GitHub](http://github.com/martinwguy/xvi)

## Third-party executables and old source code
See the [[xvi executables on the web]] page.

## Fame
xvi is mentioned in
* Eric S Raymond's [The Art of Unix Programming](http://www.catb.org/~esr/writings/taoup/) in [section 15](http://www.catb.org/~esr/writings/taoup/html/ch15s02.html#vi_literacy)
* comp.editors' "[vi editor FAQ](http://www.faqs.org/faqs/editor-faq/vi/part1/) at section 1.5
* Baruch Promislow's "[vi Editor FAQ](http://www.cis.ksu.edu/~bhoward/vi)" at [section 1.5](http://www.cis.ksu.edu/~bhoward/vi/vi10.html#15).
* Kent Nassen's [Vi Information & Resources](http://www-personal.umich.edu/~knassen/vi/vi.html)
* Thomer M. Gil's "[Vi Lovers Home Page](http://thomer.com/vi/vi.html)"