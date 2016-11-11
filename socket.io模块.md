## 为什么说这是进阶呢？
### 因为你需要简单了解[json-rpc](https://en.wikipedia.org/wiki/JSON-RPC) ,第2需要配合使用latte_io的前端文件使用


**在你新创建的项目中创建启动文件app.js**
```js
var config = {
    port: 8080, //设置端口号
    io: {//socket.io的配置
	"/test/": { //key为升级为socket.io协议的路径 即127.0.0.1:8080/test/?升级协议或者轮循
		loadPath: "./io", //route对象所在文件夹路径
		reloadTime: 1000  //
	}
    }, 
    
    cpus:1  //设置进程数
}; //启动web服务器的配置
var Server = require("latte_webServer4"); //引入本库
var server = new Server(config); //创建服务器对象
process.latte = server;  //将服务器对象设为公用对象
server.run();  //启动服务器
```

你所设置的事件文件夹(我设置的io)下的文件index.js
```js
(function() {
	this.handle = function(data, callback) {
		//接收前端主动发送
		console.log("client send data:", data);  //hello
                //后端被动返回             
                callback(null, "word");	//返回给前端的数据
                //后端主动发送
                this.Call("test", [1, 2], function(err,data) {
                         //接受前端被动返回
                         console.log("client callback data:", data);//3
                });
	}
	this.method = "test"
}).call(module.exports);
```

前端的代码
```html
<script type="text/javascript" src="latte_io.js"></script>
<script>
var rpcSocket = latte.require("latte_io/rpcSocket"); 
var socket = new rpcSocket("http://127.0.0.1:10065/test"); //创建rpcSocket
//前端主动发送
socket.send("test",["hello"], function(err, data) {
   //接收后端被动返回
   console.log("server callback data:", data); //word
});

socket.Set("test", function(a, b,callback) {
    //接收后端主动发送
    console.log("server callback data:", a, b); //1 2
    //前端被动返回
    callback(null,a+b);
});
</script>
```

