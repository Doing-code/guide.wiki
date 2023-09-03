# Nginx

## 基础篇

### Nginx服务器启停命令

#### Nginx服务的信号控制

1. Nginx中的master和worker进程？

worker负责处理连接，master负责管理worker。

2. Nginx的工作方式？

多进程架构，一个master进程和多个worker进程，worker负责处理连接，master负责管理worker。

3. 如何获取进程的PID？

`ps -ef | grep nginx`

4. 信号有哪些？

| 信号       | 描述                                  |
| -------- | ----------------------------------- |
| TERM/INT | 立即关闭Nginx服务                         |
| QUIT     | 优雅地关闭Nginx服务                        |
| HUP      | 重新读取配置文件，使服务对新配置项生效                          |
| USR1     | 重新打开日志文件，用于日志切割                     |
| USR2     | 平滑升级到最新版本的Nginx                     |
| WINCH    | 所有子进程不再接收处理新连接，等同于给worker进程发送QUIT指令 |

5. 如何通过信号控制Nginx的启停等操作？

`kill -signal PID`：signal即为信号，如TERM、QUIT、WINCH等。PID即为master进程ID。

```shell script
kill -TERM PID
kill -QUIT PID
```

#### Nginx的命令行控制

```shell script
./nginx
./nginx -s stop
./nginx -s reload
./nginx -t
```

#### Nginx服务器版本升级

> https://www.bilibili.com/video/BV1ov41187bq?p=20

版本升级就是将新版本的nginx可执行文件，拷贝旧版本中，然后使用命令在启动一个nginx进程，保留原进程，两者都能对外提供服务，最后将旧nginx服务关闭即可。即可完成版本升级

#### Nginx核心配置文件结构

- 全局块：events和http之外的配置。主要设置Nginx服务器运行的配置指令。

- events：nginx服务与用户的网络连接的配置。

- http：代理、缓存、日志、第三方模块配置...

```conf
worker_processes  1;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;

    server {
        listen       80;
        server_name  localhost;

        location / {
            root   html;
            index  index.html index.htm;
        }

        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }
}
```

更多指令可以参考`https://www.bilibili.com/video/BV1ov41187bq?p=22`

## 进阶篇
  
当server_name被匹配多次时的执行顺序：

1. 精确匹配server_name。

2. 通配符在开始时的匹配server_name。

3. 通配符在结束时的匹配server_name。

4. 正则匹配server_name。

5. default_server，若没有指定default_server则默认找第一个server。

### 静态资源优化配置

#### sendfile

可以理解为零拷贝。

- 语法：sendfile on | off

- 默认值：sendfile off

- 可配置的位置：http、server、location

一般配置到http块即可。

#### tcp_nopush

- 语法：tcp_nopush on | off

- 默认值：tcp_nopush off

- 可配置的位置：http、server、location

提升网络包的传输效率。该值需要在sendfile开启的状态才会生效。

#### tcp_nodeplay

- 语法：tcp_nodelay on | off

- 默认值：tcp_nodelay on

- 可配置的位置：http、server、location

提升网络包传输的实时性。该值需要在keep-alive开启的情况下才会生效。

### 静态资源压缩

> 具体参数配置参考：https://www.bilibili.com/video/BV1ov41187bq?p=51

语法：gzip on | off

根据响应页类型开启gzip压缩功能：`gzip_types application/javascript text/html`

一般`gzip_comp_level 6;`压缩级别设置为6即可。 

Gzip压缩功能配置模板

```conf
gzip on;  			   		 # 开启 Gzip 功能
gzip_types *;		   	 	 # 压缩源文件类型,根据具体的访问资源类型设定
gzip_comp_level 6;	   		 # Gzip 压缩级别
gzip_min_length 1k;          # 进行压缩响应页面的最小长度，content-length
gzip_buffers 4 16K;	         # 缓存空间大小
gzip_http_version 1.1;       # 指定压缩响应所需要的最低 HTTP 请求版本
gzip_vary  on;		         # 往头信息中添加压缩标识
gzip_disable "MSIE [1-6]\."; # 对 IE6 以下的版本都不进行压缩
gzip_proxied  off;           # Nginx 作为反向代理压缩服务端返回数据的条件
```

## 附录

### nginx中配置root和alias的区别

首先root和alias都可以代理静态资源。

- 当使用root时，访问的路径是：root指定的值 + location指定的值。

- 当使用alias时，无论location配置的值是什么，nginx都会转发到alias配置的路径中，与location无关。

### nginx核心功能

静态资源配置、反向代理、负载均衡











