What we need to do (according to stack hehe):
* Get your basic TCP sockets layer running (listen on port/ports, accept client connections and send/receive data).
* Implement a buffered reader so that you can read requests one line (delimited by CRLF) at a time.
* Read the very first line. Parse out the method, the request version and the path.
* Implement header parsing for the "Header: value" syntax. Don't forget unfolding folded headers.
* Check the request method, content type and content size to determine how/if the body will be read.
* Implement decoding of content based on content type.
* If you're going to support HTTP 1.1, implement things like "100 Continue", keep-alive, chunked transfer.
* Add robustness/security measures like detecting incomplete requests, limiting max number of clients etc.
* Shrink wrap your code and open-source it :)

An HTTP server is conceptually simple:
* Open port 80 for listening
* When contact is made, gather a little information (get mainly - you can ignore the rest for now)
* Translate the request into a file request
* Open the file and spit it back at the client

It gets more difficult depending on how much of HTTP you want to support - POST is a little more complicated, scripts, handling multiple requests, etc.



**Writing Hello World in FCGI with C++**
http://chriswu.me/blog/writing-hello-world-in-fcgi-with-c-plus-plus/#running-the-code

**ECHO FCGI**
https://github.com/BlueBrain/FastCGI/blob/master/examples/echo-cpp.cpp

**HTTP Made Really Easy**
A Practical Guide to Writing Clients and Servers
http://www.jmarshall.com/easy/http/

**Beej's Guide to Network Programming**
Using Internet Sockets
http://beej.us/guide/bgnet/output/html/multipage/index.html

**FCGI + Application**
http://althenia.net/fcgicc

**Dobre pytanie na stacku**
What is Common Gateway Interface (CGI)?
http://stackoverflow.com/questions/2089271/what-is-common-gateway-interface-cgi?rq=1

**Dobrze wytłumaczone o co chodzi z samym CGI**
http://www.whizkidtech.redprince.net/cgi-bin/tutorial

**stack, zagubieni ludzie nie umiejący odpalić cgi(my)**
http://stackoverflow.com/questions/28921089/i-have-written-my-own-http-server-and-i-want-to-execute-a-cgi-script-through-thi?rq=1

http://stackoverflow.com/questions/13774727/http-server-call-cgi-progrm?rq=1

**Inna wersja fcgi w C, robi OpenSocket**
https://gist.github.com/batuhangoksu/c583ed272d465ad19a63

**SO_REUSEADDR
http://stackoverflow.com/questions/14388706/socket-options-so-reuseaddr-and-so-reuseport-how-do-they-differ-do-they-mean-t