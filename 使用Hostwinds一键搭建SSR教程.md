转发 https://www.anspoon.com/hostwinds-ssr-7330.html
Hostwinds 是一家美国主机商，成立于 2010 年，国内站长使用较多的是 Hostwinds VPS 主机产品。由于 Hostwinds 美国 VPS 主机采用的是 SSD 硬盘，而且所有方案都有全球 CDN 加速功能，因而也备受用户青睐。 如今 Hostwinds 主机商提供的产品方案也非常丰富，包括虚拟主机、云主机、VPS 主机以及独立主机等。目前 Hostwinds 主要有达拉斯、西雅图两个数据中心，其中西雅图数据中心在国内访问速度最快。现在 Hostwinds 提供免费更换IP，没错，就是免费，随意更换，可以解决服务器 IP 地址中途被封的烦恼（任何厂商都不能保证自己的服务器IP不会被墙，但是可以免费更换，就不成问题了，搬瓦工 和 vultr 目前都是付费更换IP）。

通过 Hostwinds 搭建 SSR 是相对来说不错的选择，今天勺子就讲解下 Hostwinds 搭建 SSR 的步骤和方法。

1、购买 Hostwinds VPS
首先确认不要使用任何代理，网络是什么 IP 就是什么 IP ，不然可能需要人工审核，导致 Hostwinds VPS 购买显示 “Pending” 状态， 不能即时创建服务激活。

1、通过 Hostwinds 购买链接进入 Hostwinds 首页，选择 “VPS” 下的 “Unmanaged VPS” ，这里是最便宜的 VPS (注意千万不要选择页面上 3.29 美元那个，那个是虚拟空间，不是 VPS !!!)。

Hostwinds购买使用教程
2、进入 VPS 选择页面后，根据自己需要的配置选择套餐，一般我们选择最低配置就够用了，然后点击 “Order” 按钮进入信息填写页面，如下所示：

Hostwinds购买使用教程
3、进入信息填写页面后首先填写账号信息，一般是新用户我们填写左边的姓、名、邮箱、密码，然后点击 “Submit” 进入下一步，如下图所示：

Hostwinds购买使用教程
4、页面跳转后填写用户信息，如下图所示：

Hostwinds购买使用教程
5、然后选择购买时间、数据中心 、操作系统，红色部分需要自己选择，绿色一般我们默认，可以按月购买，如下图所示：

Hostwinds购买使用教程
6、默认是自动云备份的，如果不需要去掉勾选， 如下图所示：

Hostwinds购买使用教程
7、然后选择付款方式，一般我们选择支付宝进行付款 （只有国内 IP 访问的时候才有支付宝付款方式），如下图所示：

Hostwinds购买使用教程
8、最后确认价格（不同时期可能价格有些许不同，如果通过前面的购买链接点击购买会有10%的优惠），勾选同意协议，然后点击“Complete Order”按钮进行下单， 如下图所示：

Hostwinds
9、下单完成后订单结果如下图所示：

Hostwinds购买使用教程
2、SSH 连接 Hostwinds
首先你需要通过 SSH 连接 Hostwinds 的 Linux VPS，连接 Linux VPS 需要使用 SSH 工具，这里推荐使用 Xshell 可以复制粘贴命令，Xshell 本身是需要付款的，当然对于个人使用当然是使用免费破解版了，这里提供下载包如下所示：

Xshell 下载地址：

https://vps234.oss-cn-shanghai.aliyuncs.com/download/Xshell-6.0.0086p.zip

下载后解压安装即可。

使用 Xshell 连接 Linux VPS
1、打开 Xshell，点击左上角“文件”-“新建”，打开连接弹出库。

Hostwinds使用教程
2、在 Xshell 弹出框中输入 IP 和端口（如果分配的ip被墙，可以参考免费更换 IP 教程进行更换），端口一般是 22 默认，然后点击确认按钮，如下图所示：

Hostwinds使用教程
3、然后输入用户名 root，勾选记住用户名。

Hostwinds使用教程
4、然后输入密码，勾选记住密码，点击确定。

Hostwinds使用教程
完成以上步骤后就可以看到连接成功的界面，如下图所示：

Hostwinds使用教程
3、在 Hostwinds 上部署 SSR
我们首先输入第一条命令后回车：

SSR 代码：


wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocksR.sh
注意：这是一行命令，中间不要回车

Hostwinds使用教程
等待如图所示之后，我们输入第2条命令，回车：

SSR 代码：


chmod +x shadowsocksR.sh
Hostwinds使用教程
等待如图所示之后，我们输入第3条命令，回车：

SSR 代码：


./shadowsocksR.sh 2>&1 | tee shadowsocksR.log
我们将代码输入完成后便会看到如下图所示，提示我们为 Shadowsocks 服务设置一个个人密码。

Hostwinds使用教程
我们输入完密码后回车，接下来设置 Shadowsocks 服务端口，默认端口号 8989，或者我们输入 1–65535 间的数字都行。

Hostwinds使用教程
我们输入端口号后继续回车，接下来设置 Shadowsocks 加密方式，默认 aes-256-gcm 即可。

Hostwinds使用教程
我们接下来按照上图所示按任意键开始部署 Shadowsocks，我们等待部署结束后就会看到我们所部署的 Shadowsocks 的配置信息。我们需要记下 Shadowsocks 的配置信息：服务器IP（Sever IP）、服务器端口号（Serer Port）、登录密码（Password）和加密方式*（Encryption Method）*，接下来就需要我们下载 Shadowsocks 客户端进行相关配置了！

Hostwinds使用教程
4、Hostwinds 搭建 BBR 加速
虽然 SSR 搭建好了，但是速度还不是很快，要搭建 BBR 才快，下面我们就说说怎么搭建 BBR。

BBR 是 Google 的一款 SSR 加速产品，使用下面的命令就可以实现 BBR 加速，只有 Hostwinds 等少数 KVM VPS 才支持 BBR 加速，这也是勺子推荐选择 Hostwinds 的原因。

安装 BBR：


wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh
注意：这是一行命令，中间不要回车

获取读写权限：


chmod +x bbr.sh
启动 BBR 安装：


./bbr.sh
接着按任意键，开始安装，坐等一会。最后完成后需要重启，根据提示输入：y，重启服务器即可生效

Hostwinds BBR
如果错过了重启步骤，直接输入重启命令命令：


reboot
Hostwinds BBR
重新启动之后，输入 lsmod | grep bbr 如果看到 tcp_bbr 就说明 SSR 已经启动了。


lsmod | grep bbr
5、客户端搭建 SS 代理
各种客户端版本下载地址：各版本shadowsocks客户端下载地址

以 Windows 为例

Hostwinds ssr
（注意：参数设置要与上面设置的保持一致）：

在状态栏右击 shadowsocks，勾选开机启动和启动系统代理，在系统代理模式中选择PAC 模式，服务器->编辑服务器，一键安装 shadowsocks 的脚本默认服务器端口是1024，加密方式是 aes-256-cfb，密码是你设置的密码，ip 是你自己的 VPS ip，保存即可！

PAC 模式 是指国内可以直接访问的站点不用代理，不能直接访问的再走shadowsocks代理~

OK！一键脚本搭建 Shadowsocks 完毕！遨游在 Google 的海洋里吧！

6、Hostwinds 搭建 SSR 总结
以上就是美国 VPS Hostwinds 搭建 SSR 的教程，通过教程可以轻松实现 Hostwinds 搭建 SSR，希望可以帮助需要使用 Hostwinds 搭建 SSR 的朋友。
