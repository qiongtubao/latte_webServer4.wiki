在你新创建的项目中创建启动文件app.js
```js
var config = {
    port: 8080, //设置端口号
    rpc: {
         loadPath:"./rpc"
    },
    web: {
        loadPath:"./web"
    },
    cpus:2  //设置进程数  关键开启2个进程
}; //启动web服务器的配置
var Server = require("latte_webServer4"); //引入本库
var server = new Server(config); //创建服务器对象
process.latte = server;  //将服务器对象设为公用对象
//server.run();  //启动服务器
server.doMaster(function() {
    //主进程直接启动
    server.run();
});
server.doSlave(function() {
    server.rpc.Call("port", function(err,port) {
        //子进程先访问查询端口
        server.config.port = port;
        server.run();
    });
});
```

编写rpc/port.js文件  控制下port
```js
(function(){
    var port = 8080;
    this.master = function(callback) {
        if(this.port) {
            this.port  = ++port;
        }
        callback(null, this.port);
    }
}).call(module.exports);
```

编写web/test.js  查看下进程id
```js
(function(){
   this.path = "/test"
   this.get = function(req, res) {
      res.send("pid" + process.pid);
   }
}).call(module.exports);
```

nginx配置文件中添加这一段
```config
http {
	map $http_upgrade $connection_upgrade {
		default upgrade;
		"" close;
	}
	upstream websocket {
		ip_hash;
		server localhost: 8081;
		server localhost: 8082;
	}
	server {
		listen:   8080;
		server_name localhost;
		location / {
			proxy_pass http://websocket;
			proxy_set_header X-Real-IP $remote_addr;
			proxy_set_header Host $host;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_http_version 1.1;
			proxy_set_header Upgrade $http_upgrade;
			proxy_set_header Connection "upgrade";
		}
	}
}
```

打开浏览器 [http://127.0.0.1:8080/test](http://127.0.0.1:8080/test)
