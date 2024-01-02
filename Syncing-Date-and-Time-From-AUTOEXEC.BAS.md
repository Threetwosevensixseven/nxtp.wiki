Although you can use nxtp to manually set your date and time anytime, you can move to the next level by telling your Next to do it every time you boot NextZXOS.

`AUTOEXEC.BAS` is explained in detail in your Next manual. If you already have an `AUTOEXEC.BAS` program, edit it to add a new nxtp line, and save it.

If you have never used `AUTOEXEC.BAS`, do the following:

1. Find out your timezone code from [this wiki article](https://github.com/Threetwosevensixseven/nxtp/wiki/Timezone-Codes).
1. Boot your Next into NextZXOS.
1. Select `NextBASIC` from the main menu.
1. Type this program, substituting your real timezone code (with no spaces) instead of `MYTIMEZONECODE`:

<pre>
 10 .nxtp time.nxtel.org 12300 -z=MYTIMEZONECODE
 20 GO TO 10000
999 SAVE "c:/NextZXOS/autoexec.bas" LINE 0
</pre>

5. Type this line at the prompt to save your `AUTOEXEC.BAS` program:

<pre>
GOTO 999
</pre>

6. Reboot your Next.

Did it work? If not, raise a github [issue](https://github.com/Threetwosevensixseven/nxtp/issues), or post in the ZX Spectrum Next [FaceBook group](https://www.facebook.com/groups/specnext/) or [forum](https://www.specnext.com/forum/).

By default, `AUTOEXEC.BAS` program stay in memory after executing. If you wanted to clear the program then you could add `ERASE` as the last line.

If you ever wanted to skip autorunning your `AUTOEXEC.BAS`, you can hold BREAK (pr CAPS+SPACE on rubber keyboard, or ESCAPE on ps/2) while resetting or powering on. The program will still be loaded, but will not autorun.

nxtp raises ZX BASIC error reports if any errors are encountered. This lets you use `ON ERROR` creatively to handle the error. For example you could try running nxtp a second time. If you wanted to ignore any errors and carry on with the rest of your `AUTOEXEC.BAS`, you could do something like this:

<pre>
 10 ON ERROR GO TO 30
 20 .nxtp time.nxtel.org 12300 -z=MYTIMEZONECODE
 30 ON ERROR
 40 REM do other things here...
 50 ERASE
999 SAVE "c:/NextZXOS/autoexec.bas" LINE 0
</pre>
