* WSGI is an interface specification by which **server** and **application** communicate
* HTTP is a protocol for producing a response to a request. That's it. It's really a very small thing.
  * There are **Common Gateway Interface (CGI)** scripts which can respond to HTTP requests by "fire off a new process for each request" ( python cgi module : https://docs.python.org/3/library/cgi.html) 
 
  * A _**WSGI server**_ (meaning WSGI compliant) only receives the request from the client, pass it to the application and then send the response returned by the application to the client
  * A _**WSGI application**_ (meaning WSGI compliant) is just a _callable_ with a well-defined signature so that you can host the application with any web server that understands the WSGI protocol.
  
WSGI 101:
https://wsgi.readthedocs.io/en/latest/learn.html


  ![wsgi](https://uploads.toptal.io/blog/image/91961/toptal-blog-image-1452784558794-7851992813e17ce0d5ca9802cf7ac719.jpg)