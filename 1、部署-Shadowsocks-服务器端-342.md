这里使用 teddysun 的一键安装脚本。

以下是3条命令，每次输入一行、回车，等待屏幕上的操作完成后再输入下一条。

`` wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks.sh
chmod +x shadowsocks.sh
./shadowsocks.sh 2>&1 | tee shadowsocks.log``

最后一步输完，你应该会看到下图中内容──是要你为 Shadowsocks 服务设置一个个人密码。
输好回车后会让你选择一个端口，输入 1–65535 间的数字都行。
之后可以选择加密方式，这个就看个人喜好了，默认是 aes-256-gcm。
遵照上图指示，按任意键开始部署 Shadowsocks。这时你什么都不用做，只需要静静地等它运行完就好。结束后就会看到你所部署的 Shadowsocks 的配置信息。
记住其中黄框中的内容，也就是服务器 IP、服务器端口、你设的密码和加密方式。

