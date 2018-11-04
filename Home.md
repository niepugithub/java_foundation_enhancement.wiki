Welcome to the java_foundation_enhancement wiki!

（1）自己动手实现HTTP协议
    HTTP协议是应用层解析内容，只需要按照它的报文的格式封装和解析数据就可以了，具体传输还是使用socket。在NioServer的基础上自己实现简单的HTTP协议。
    因为HTTP协议是在接收数据之后才会用到，所以只需要修改NioServer中的Handler就好了。在修改后的HttpHandler中首先获取到请求报文，并打印出报文的头部，包含首行，请求方法类型，url，和Http版本，最后将接收到的请求报文信息封装到相应报文的主体中返回给客户端。这里的HttpHandler使用了单独的线程来执行，而且把SelectionKey中操作类型的选择也放在了HttpHandelr中。

**浏览器输入：http://localhost:8080**
接收到请求报文是:
GET / HTTP/1.1
Host: localhost:8080
Connection: keep-alive
Cache-Control: max-age=0
User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/61.0.3163.100 Safari/537.36
Upgrade-Insecure-Requests: 1
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,zh-CN;q=0.8,zh;q=0.6,en;q=0.4
Cookie: 