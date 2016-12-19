目前HTTP的版本：HTTP/1.1
http  
超文本传输协议，明文传输  
端口：80  
连接：简单且无状态  
HTTP请求由三部分组成，是：请求行Request line、消息报头Request header、请求正文body  
   
请求行:  
以一个方法符号开头，以空格分开，后面跟着请求的URI和协议的版本，格式如下：  
Method Request-URI HTTP-Version CRLF  
请求报头：  
Accept 
Accept-Charset  
Accept-Encoding  
Accept-Language  
Authorization  
Host  
User-Agent  

HTTP响应也是由三个部分组成，分别是：状态行、消息报头、响应正文  
响应报头：  
Location  
Server  
WWW-Authenticate  
Content-Encoding  
Content-Language  
Content-Length  
Content-Type  
Last-Modified  
Expires  
  
  
https  
基于http，且需要证书，且收费  
端口：443  
连接：SSL（安全套接字层）+HTTP加密传输、身份认证的网络协议 比http安全。   
客户端-----------https（SSL+HTTP）--------------->web服务器  
客户端<-----------网站证书（含公钥）----------------web服务器  
客户端---------------------SSL加密--------------->web服务器(私钥解密)  
客户端<---------------------SSL加密---------------web服务器  
Request:  
GET https://域名/path.json?parameter=value  
[no cookies]  
Request Headers:  
security: token  
cv: 3xx  
appplatform: 平台  
appname: app名称  
v: 版本  
channel: Normal  
Connection: keep-alive  