## 开发流程

开发模式下, webpack-dev-server 会启动另外一个端口(非KOA2的端口) 来提供 js文件

+ 将 `src/public/main.html` 里的资源地址由
```
<script src="assets/vendor.bundle.js"></script>
<script src="assets/main.js"></script>
```

改为

```
<script src="assets/vendor.bundle.js"></script>
<script src="assets/main.js"></script>
```




## 部署流程

