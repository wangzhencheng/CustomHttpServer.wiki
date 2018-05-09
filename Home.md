Welcome to the CustomHttpServer wiki!

使用Socket简单模拟了Http1.1的get和post。
可以将核心代码添加到普通main函数或者android的APP中运行，让PC和Android手机成为轻量级服务器。
同时可以作为一个jar打包到自己的普通Java项目中，提供类似于web后台的服务接口，默认可跨域，从而可以更简单的开发和调试html，为html开发java客户端提供一个基础Service。
目前仅供测试学习。
//添加自定义handler并启动 可以指定端口号
new SocketHttpHelper()
    .addHandlerByClass(HomeHandler.class)
    .start();