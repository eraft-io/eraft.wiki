### 跑一个图数据库感性认识一下

nebula 软件依赖 (都在 GitHub 上有开源)

- nebula-docker-compose >> 33be856343dd9eaa7b281f2e6136c81a97a34719
- nebula-http-gateway >> 66458893805a03dab57dd838e1a71a94ffa80311
- nebula-importer >> ca510f9d4dd218f7824ee856ffb8d2a911617296
- nebula-studio >> 0131eccbf4c54698086fbaa252a97360dc7dcad6

运行的一些指南

**nebula-docker-compose**

docker-compose.yaml 改一下
```
--- a/docker-compose.yaml
+++ b/docker-compose.yaml
@@ -323,3 +323,4 @@ services:

 networks:
   nebula-net:
+    external: true
```

**nebula-http-gateway 和 nebula-importer**

直接运行 go 编译后的 bin 文件

**nebula-studio**

[https://github.com/vesoft-inc/nebula-studio/tree/v2](https://github.com/vesoft-inc/nebula-studio/tree/v2)

登录

172.23.161.106 (本机host ip):9669

root

nebula

