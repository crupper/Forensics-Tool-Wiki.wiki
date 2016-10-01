#Wireshark


#####Source: [Download Here](https://www.wireshark.org/#download).

![wireshark](http://cdn.ttgtmedia.com/digitalguide/images/Misc/WiresharkSS3_lg.png)


##Description
Wireshark is a network analyzer that is available on Windows, Macintosh, and Linux.  It intercepts and logs traffic across the network. It is capable of decoding the raw data and showing the values in a table near the bottom of the window. It has a very powerful filter that can be used to sift through a plethora of packets.

##My Thoughts and Uses

One of my favorite things about Wireshark is the functionality of following a TCP stream.  Since TCP communicates by sending SYN, and receiving ACK, Wireshark is able to string these together and deliver something that is much more human readable than the bits and pieces from packets.  This has been tremendous in forensics. One instance that I used Wireshark and following a TCP stream was detecting an IRC bot that had control of a computer.  I was able to follow a conversation between two Romainians about their plans on how to use it.  IRC is in plain text, and was clearly visible thanks to the TCP stream that Wireshark provided.

![follow tcp stream](https://github.com/crupper/Forensics-Tool-Wiki/blob/master/stream_TCP.png)

##Resources and more information:

[A great Wireshark tutorial](https://www.concise-courses.com/security/wireshark-basics/).