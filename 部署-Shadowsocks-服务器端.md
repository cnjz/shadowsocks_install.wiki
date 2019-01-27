这里使用 teddysun 的一键安装脚本。

以下是3条命令，每次输入一行、回车，等待屏幕上的操作完成后再输入下一条。

`` wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks.sh``
`` chmod +x shadowsocks.sh``
`` ./shadowsocks.sh 2>&1 | tee shadowsocks.log``

最后一步输完，你应该会看到下图中内容──是要你为 Shadowsocks 服务设置一个个人密码。