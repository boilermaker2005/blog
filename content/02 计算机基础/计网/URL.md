URL 全称统一资源定位器，用来唯一定位网络资源。

如：

- `jdbc:mysql://127.0.0.1:3306/DataBase1?characterEncoding=utf8&useSSL=false`
- `https://example.com:443/api/users/42?detail=true`

以 HTTPS URL 为例：

```
https://example.com:443/api/users/42?detail=true
└─┬─┘  └──────┬──────┘└─────┬─────┘└────┬─────┘
 协议       主机和端口      资源路径     查询参数
```

浏览器利用 ‘协议’、‘主机和端口’ 决定如何建立连接。[[TCP IP 五层网络模型#访问网页]]

服务器收到请求，分用到应用层，Tomcat 再根据 ‘资源路径’ 与 ‘查询参数’ 决定