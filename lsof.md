#lsof


#####Source:


##Description


##My Thoughts and Uses


Here is an example output from `lsof -n`:

    COMMAND    PID       USER   FD      TYPE     DEVICE SIZE/OFF       NODE NAME
    init         1       root  cwd       DIR        8,1     4096          2 /
    init         1       root  rtd       DIR        8,1     4096          2 /
    init         1       root  txt       REG        8,1   190432     927934 /sbin/init
    init         1       root  mem       REG        8,1    47040     918484 /lib/i386-linux-gnu/libnss_files-2.15.so
    init         1       root  mem       REG        8,1    42652     918488 /lib/i386-linux-gnu/libnss_nis-2.15.so
    init         1       root  mem       REG        8,1    92016     918478 /lib/i386-linux-gnu/libnsl-2.15.so
    ksoftirqd    3       root  txt   unknown                                /proc/3/exe
    migration    6       root  cwd       DIR        8,1     4096          2 /
    migration    6       root  rtd       DIR        8,1     4096          2 /
    migration    6       root  txt   unknown                                /proc/6/exe
    watchdog/    7       root  cwd       DIR        8,1     4096          2 /
    watchdog/    7       root  rtd       DIR        8,1     4096          2 /
    watchdog/    7       root  txt   unknown                                /proc/7/exe
    cpuset       8       root  cwd       DIR        8,1     4096          2 /
    cpuset       8       root  rtd       DIR        8,1     4096          2 /
    cpuset       8       root  txt   unknown                                /proc/8/exe
    khelper      9       root  cwd       DIR        8,1     4096          2 /
    khelper      9       root  rtd       DIR        8,1     4096          2 /
    khelper      9       root  txt   unknown                                /proc/9/exe
    kdevtmpfs   10       root  cwd       DIR        0,5     4240          3 /
    kdevtmpfs   10       root  rtd       DIR        0,5     4240          3 /
    kdevtmpfs   10       root  txt   unknown                                /proc/10/exe
    netns       11       root  cwd       DIR        8,1     4096          2 /
    netns       11       root  rtd       DIR        8,1     4096          2 /
    netns       11       root  txt   unknown                                /proc/11/exe
    sync_supe   12       root  cwd       DIR        8,1     4096          2 /
    
