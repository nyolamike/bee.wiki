# BEE
Is a self hosted, open source, intuitive real-time back-end as a service tool that emphasizes structured requests and conventions as a means of making HTTP requests from client to server.

Usually when using bee there is only one end point (the base url) to your server (hive).
When sending a get request there is a base64 encode q parameter that carries the structure of the request, this is usually refereed to as the nectar.
When making a post,update or delete request this nectar is contained in the body of the request.
