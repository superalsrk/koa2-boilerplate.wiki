## 开发流程

使用命令

```
$ npm run dev
```

会同时启动 webpack-server(提供前端静态文件) 和 koa2 服务器, 已加入热更新功能

## 部署流程

使用命令打包React程序

```
$ npm run build
```
+ 全局安装pm2命令, 使用pm2 来启动程序

```
$ pm2 start start.js --name=koa2-boilerplate
```
