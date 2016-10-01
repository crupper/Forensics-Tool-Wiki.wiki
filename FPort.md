#FPort


#####Source:[Get FPort Here](http://www.mcafee.com/us/downloads/free-tools/fport.aspx)


##Description
In order to show a list of opened ports on a system, you could use the command:

    netstat -a

However, if you wanted to see which application opened that port, FPort is the tool for you.  Designed for Windows NT, 2000, and XP, FPort displays the open ports and the executables that opened them. Other information given is the Process ID (PID), the protocol, and the path to the path to the executable.  It used to be downloaded through foundstone.com, however Mcafee now provides the source.



##My Thoughts and Uses
To run FPort, one can simply type `fport` if it has been mapped as a path variable.  Otherwise, navigate to the directory where fport.exe can be found and run that in a command prompt.  FPort does not need any command line arguments.  

    fport.exe

In my own personal use, I used FPort to find out where the executable was that launched the srss process.

