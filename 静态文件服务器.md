所有http服务器都会有静态文件服务功能
当然我们也不能少吧   
老规矩

**在你新创建的项目中创建启动文件app.js**
```js
var config = {
	port: 8080, //依然是设置端口号
	staticWeb: { //静态文件服务器对象的配置
		paths: { //设置http文件服务器文件所在路径
			"/": "./html"  //key 是对应route的url   value为本地文件夹路径
		}
	}
};
var Server = require("latte_webServer4");//引入本库
var server = new Server(config); //创建服务器对象
process.latte = server; //将服务器对象设为公用对象
server.run(); //启动服务器
```

你所设置的本地文件夹路径下(我设置的html)下的文件index.html

```html
<html>
<body>
hello,world
</body>
</html>
```

按照惯例 打开浏览器:
[http://127.0.0.1:8080/index.html](http://127.0.0.1:8080/index.html)

