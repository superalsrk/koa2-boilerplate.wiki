## 开发流程

> 注意: 目前修改main.html是一个临时方案, 以后会修改成根据NODE_ENV自动判断引用哪个host的js

开发模式下, webpack-dev-server 会启动另外一个端口(非KOA2的端口) 来提供 js文件

+ 将 `src/public/main.html` 里的资源地址由
```
<script src="assets/vendor.bundle.js"></script>
<script src="assets/main.js"></script>
```

改为

```
<script src="http://localhost:9000/assets/vendor.bundle.js"></script>
<script src="http://localhost:9000/assets/main.js"></script>
```

+ 启动 `dev-server` 用以热部署react的代码
```
npm run dev
```

+ 启动 koa2 接口服务器(也可以用nodemon来启动)

```
node start.js
```



## 部署流程

+ 确保 `src/public/main.html` 引用的为当前host下的文件
+ 打包
```
npm run build
```
+ 全局安装pm2命令, 使用pm2 来启动程序

```
pm2 start start.js
```
