---
layout: post
title:  "HTTP 请求头是怎样从 nginx 传递到应用的（译）"
date:   2017-12-31 08:00:00 +0800
categories: computer
tag: [computer]
---

## 译者注

原文：[How HTTP headers get passed from nginx to your Ruby app](https://www.honeybadger.io/blog/how-cookies-and-other-http-headers-get-passed-from-nginx-to-rack-and-into-rails/)，作者 Starr Horne，发表于 2015 年 12 月。

文章以 Ruby（Rack / Rails）为例，解释了一个常见的疑问：为什么应用里拿到的请求头都叫 `HTTP_USER_AGENT`、`HTTP_ACCEPT` 这样的名字，并且放在一个“环境变量”哈希里？答案要追溯到 CGI。这个机制并不限于 Ruby，Python 的 WSGI、PHP 的 `$_SERVER` 都是同样的命名方式。

<!-- more -->

## 正文

如今几乎所有的 Web 开发都使用框架。无论你用的是 Rails、Sinatra 还是 Lotus，都不需要真正去考虑 Cookie 和其他请求头是如何从 nginx 或 Apache 传到应用服务器、再进入你的应用的，它们自然就到了。

下面我们更深入地看一看这个过程。因为请求头的故事里，其实包含了不少关于 Web 历史的有趣信息。

### 什么是 HTTP 请求头

浏览器每次发起请求时，都会附带一些被称为 HTTP 头（HTTP headers）的信息，其中包括 Cookie、用户代理（User-Agent）信息、缓存信息等大量有用的内容。

在浏览器开发者工具中查看一个请求，就能看到发送了哪些请求头。可以看到，请求头并没有什么特别之处，它们只是按特定格式排列的文本：

```http
GET / HTTP/1.1
Host: localhost:9000
Connection: keep-alive
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_2) ...
Cookie: session_id=abc123
```

（译注：原文此处是一张开发者工具的截图，这里换成了等价的原始请求文本。）

### 请求头并不是这样传给应用的

如果你写过 Rack 应用，应该见过 `env` 哈希，它包含了应用的环境变量。查看它的内容会发现，除了常规的系统环境变量之外，它还包含了所有的请求头：

```ruby
# config.ru
run lambda { |env| [200, {"Content-Type" => "text/plain"}, [env.inspect]] }

# 输出：
# { "HTTP_HOST"=>"localhost:9000", "HTTP_CONNECTION"=>"keep-alive", "HTTP_PRAGMA"=>"no-cache", "HTTP_CACHE_CONTROL"=>"no-cache", "HTTP_ACCEPT"=>"text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8", "HTTP_UPGRADE_INSECURE_REQUESTS"=>"1", "HTTP_USER_AGENT"=>"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_2) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/47.0.2526.106 Safari/537.36", ... }
```

但 nginx 并不是通过环境变量把请求头传给应用的。

### 应用服务器

现在大多数 Ruby Web 应用都运行在 Unicorn 这样的应用服务器中。应用服务器不是由 nginx 启动的，所以 nginx 无法设置它们的环境变量。

那么请求头是如何从 nginx 传到 Unicorn 的呢？很简单：nginx 把请求转发给应用服务器时，发送的是完整的请求，包括所有请求头。

为了演示这一点，我写了一个简单的“应用服务器”，它把 nginx 发来的所有内容输出到标准输出：

```ruby
require "socket"

# 创建 socket，并把它“保存”到文件系统中
server = UNIXServer.new('/tmp/socktest.sock')

# 等待连接（来自 nginx）
socket = server.accept

# 从 socket 中读取所有内容
while line = socket.readline
  puts line.inspect
end

socket.close
```

如果把 nginx 配置为连接这个服务器而不是 Unicorn，你就能准确看到发给应用服务器的是什么：就是一个普通的 HTTP 请求，请求头一应俱全。

关于如何编写一个简单的上游应用服务器，可以参考作者另一篇介绍 Unix socket 的文章。

### 那为什么还要用环境变量

1993 年，NCSA 发布了一份名为“通用网关接口”（Common Gateway Interface，简称 CGI）的规范。

这是一种让 Apache 这类服务器执行磁盘上任意程序来生成动态网页的方式。用户请求一个页面时，Apache 会真的启动一个子进程运行某个程序，由它生成结果。因为是 Apache 直接启动这些程序，所以它可以设置程序的环境变量。

CGI 标准规定，HTTP 请求头以环境变量的形式传入。为了避免与已有的环境变量重名，规范要求在名称前加上 `HTTP_` 前缀。

于是就得到了一组这样的环境变量：

```bash
HTTP_ACCEPT="text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8"
HTTP_ACCEPT_CHARSET="ISO-8859-1,utf-8;q=0.7,*;q=0.7"
HTTP_ACCEPT_ENCODING="gzip, deflate"
HTTP_ACCEPT_LANGUAGE="en-us,en;q=0.5"
HTTP_CONNECTION="keep-alive"
HTTP_HOST="example.com"
HTTP_USER_AGENT="Mozilla/5.0 (Windows NT 6.1; WOW64; rv:5.0) Gecko/20100101 Firefox/5.0"
```

如今几乎没有人再用 CGI 做新项目了，但把 HTTP 请求头存成环境变量的做法仍然非常普遍，尽管有时它们只是“假的”环境变量。

### 应用服务器如何模拟环境变量

应用服务器从原始 HTTP 请求中解析出请求头。那么它们是怎么进入环境变量的呢？是应用服务器自己放进去的。

我在 WEBrick 的源码里找了一下，找到了直接证据：

```ruby
self.each{|key, val|
  next if /^content-type$/i =~ key
  next if /^content-length$/i =~ key
  name = "HTTP_" + key
  name.gsub!(/-/o, "_")
  name.upcase!
  meta[name] = val
}
```

最终，这些“假的”环境变量会与其他真正的环境变量合并在一起，传入你的 Rack 应用，再传给 Rails，而 Rails 又会把它们从环境变量哈希中取出来。

## 译者补充

### 1. 请求头的命名转换规则

上面 WEBrick 的代码对应的是 CGI 规范（[RFC 3875](https://www.rfc-editor.org/rfc/rfc3875) 第 4.1.18 节）中的转换规则：

- 加上 `HTTP_` 前缀；
- 把 `-` 替换为 `_`；
- 全部转为大写。

例如 `X-Request-Id` 会变成 `HTTP_X_REQUEST_ID`。

`Content-Type` 和 `Content-Length` 是例外：CGI 规范把它们定义为专门的元变量 `CONTENT_TYPE` 和 `CONTENT_LENGTH`，不加 `HTTP_` 前缀，所以代码里跳过了这两个请求头。

### 2. 这套约定的延续

CGI 之后出现的网关接口都沿用了这套命名约定：

| 接口 | 语言 | 请求头的位置 |
| --- | --- | --- |
| CGI | 任意 | 真实的进程环境变量 |
| FastCGI | 任意 | 通过 FastCGI 协议传递的参数（`FCGI_PARAMS`） |
| Rack | Ruby | `env` 哈希 |
| WSGI（PEP 3333） | Python | `environ` 字典 |
| PHP | PHP | `$_SERVER` 数组 |

这也是为什么在 nginx 的 `fastcgi_params` 文件里能看到 `SCRIPT_NAME`、`QUERY_STRING`、`REQUEST_METHOD` 这些 CGI 变量名。

### 3. 用 nginx 复现文中的实验

文中没有给出 nginx 配置，下面是一个最小示例：

```nginx
upstream socktest {
    server unix:/tmp/socktest.sock;
}

server {
    listen 8080;

    location / {
        proxy_pass http://socktest;
    }
}
```

运行时会看到，nginx 转发给上游的请求和浏览器发来的请求并不完全一样：

- `proxy_http_version` 默认是 `1.0`，所以请求行是 `GET / HTTP/1.0`；
- `Host` 默认被改写为 `$proxy_host`（这里是 `socktest`），`Connection` 默认被改写为 `close`；
- 如果需要把原始的 Host 和客户端 IP 传给应用，需要显式配置 `proxy_set_header Host $host;`、`proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` 等。

### 4. 命名转换带来的安全问题

把请求头映射成环境变量名，会带来两个需要注意的问题：

- **名称冲突**：`X-Forwarded-For` 和 `X_Forwarded_For` 转换后都是 `HTTP_X_FORWARDED_FOR`，客户端可以借此伪造或覆盖代理设置的请求头。因此 nginx 默认会忽略名称中带下划线的请求头（`underscores_in_headers off`）。
- **httpoxy 漏洞**（CVE-2016-5385 等，2016 年披露）：客户端发送 `Proxy` 请求头，在 CGI 类环境中会变成 `HTTP_PROXY`，而很多 HTTP 客户端库会把 `HTTP_PROXY` 环境变量当作出站代理配置，导致应用的出站请求被转发到攻击者的服务器。通用的缓解方式是在 nginx 中清除这个请求头：`proxy_set_header Proxy "";` 或 `fastcgi_param HTTP_PROXY "";`。
