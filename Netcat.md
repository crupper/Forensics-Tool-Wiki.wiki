#Netcat


#####Source: 
For Windows, I would recommend getting Ncat from the Nmap suite. [It can be found here](https://nmap.org/ncat/).

For Linux, nc is the default application.  However, here is a [source](https://sourceforge.net/projects/nc110/files/).


##Description
From the [source](http://nc110.sourceforge.net/): 
> Netcat is a simple Unix utility which reads and writes data across network connections, using TCP or UDP protocol... In the simplest usage, "nc host port" creates a TCP connection to the given port on the given target host.

Netcat is designed for two way communication.  There is a listener and a sender, although the roles can be switched depending on the way the command is input.  

##My Thoughts and Uses

####The syntax for netcat is very simple: 
To Listen:

    nc -l -p [port]

To Send data:

    nc [host] [port]

Netcat is the poor man's FTP.  It is a remarkable tool that is very useful for forensics.


##Resources and more information:

[Here is a 30-page paper on installing and operating netcat](http://scitechconnect.elsevier.com/wp-content/uploads/2013/09/Introduction-to-Netcat.pdf).

[A useful tutorial](http://www.binarytides.com/netcat-tutorial-for-beginners/).
