使用 HTTPS 是确保网页内容不被监控和篡改的必要条件。

如果您在用浏览器访问已经部署好的 Curly Turtle 时，发现网址不以 `https://` 开头，且地址栏左方没有锁形图标，则代表您正在使用一个不安全的网络传输协议。请立即停止这样做，并更改 Curly Turtle 或代理服务器的配置，以确保 Curly Turtle 能如您想象地那样工作。

如果您不知道 HTTP 和 HTTPS 代表什么，请阅读[这篇文章](https://gist.github.com/FiveYellowMice/65dca439fdf8f707e713)。

Curly Turtle 是用来绕过 GFW 审查的一个工具，可是如果您在通过明文传输的 HTTP 来使用它， GFW 的审查系统仍然能够通过关键字审查的方式过滤搜索结果。甚至，如果 Curly Turtle 获得了一定的声誉后，其名称也有可能被列入黑名单，那样您将根本无法通过 HTTP 访问 Curly Turtle 。  
通过 HTTP 传输 Curly Turtle 的数据也会使他人（包括黑名单维护者和五毛）知道您部署 Curly Turtle 的地址。

而如果您使用了 HTTPS ，其他人将几乎没有可能获取您在浏览时传送的数据， GFW 也就无法在不封掉整个域名或者 IP 地址的情况下，阻止您使用 Curly Turtle 。事实上它也不会知道您在使用。

--------

为了用 HTTPS ，您需要一个 SSL 证书以及私钥，如果您已经拥有，请使用 `--sslcert` 和 `--sslkey` 的命令行参数，或者在配置文件中加入 `sslcert: ` 和 `sslkey: ` 值来分别指定证书和密钥的文件路径。

如果您没有证书，可以上网搜寻付费的证书销售商，或者使用免费的 Let's Encrypt 。两者在网上都有非常丰富的教程，您可以自己上网查找。  
Let's Encrypt 生成的证书路径为 `/etc/letsencrypt/live/<你的服务器 IP>/fullchain.pem` ，私钥路径为 `/etc/letsencrypt/live/<你的服务器 IP>/privkey.pem` 。

此外，您也可以使用常规的网络服务器程序（如 Apache 和 Nginx ）来配置对 Curly Turtle 的反向代理，不过因为内容较为复杂，这里就不做详细说明了。需要注意的是，如果您这样做，就不需要为 Curly Turtle 配置证书和私钥了，而是在前面的网络服务器程序上配置上，但请最好将 Curly Turtle 设置为只监听本地请求（ `--address 127.0.0.1` ）。

