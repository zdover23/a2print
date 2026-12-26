"a2print" is a script that makes it possible to print from AppleWin to PDF in Linux.
This makes it possible to get output from The Print Shop that can be used to print
on modern 2020s printers.

Run "a2print" in a terminal window with the following command:

./a2print --no-print

a2print will remain running in the window. Do not close the window.

Run The Print Shop or AppleWorks in AppleWin. Print normally.
When you print, the terminal window running a2print will show output
something like this:

Receiving a print job...
  (AppleWin still has the file open, but nothing has arrived for 30 seconds, so the job is taken as finished)
Print job received (738 bytes)
  (ImageWriter printer codes)
  1 page saved to a2print-jobs/applewin-20261218-082035.pdf

a2print waits for thirty seconds after the print job is finished
before it determines that the job is done. Do not close the terminal
window running a2print until at least thirty seconds have passed.

Compiling it Yourself
---------------------
Run the following command:

g++ -std=c++17 -O2 -o a2print a2print.cpp

This will compile the a2print program. When it has compiled, you can
run a2print with the command at the top of this file.


Other
-----
README.txt file written 18 Dec 2026.

a2print written by Claude, with extensive coaching from a human being
over a period of a week.
a2print was tested with The Print Shop and with AppleWorks.
The woz-a-day collection disk image is the best one to use
("The Print Shop side A.woz" and "The Print Shop side B.woz".)
Other disk images of The Print Shop were found to have corrupted
font files, and the Gs in the RSVP font printed weird. 

Send feedback to dover1909@gmail.com.

