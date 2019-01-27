实际上只要具备上述四个信息，你就可以在自己的任意设备上进行登录使用了。但是为了更好的连接速度，你还需要多做几步。

首先是打开 TCP Fast Open，输入以下命令，意为用 nano 这个编辑器打开一个文件。

`nano /etc/rc.local`

你的「终端」会刷新一下，出现下图。

别慌张，它就是个文本编辑器。用方向键把光标移到最末端，粘贴下面这一行内容，然后按 Ctrl + X 退出。

`echo 3 > /proc/sys/net/ipv4/tcp_fastopen`

输入“Y”并回车确认退出。

然后依法炮制，输入：

`nano /etc/sysctl.conf`

在文末加上下面的内容，保存退出。

`net.ipv4.tcp_fastopen = 3`

再打开一个 Shadowsocks 配置文件。

`nano /etc/shadowsocks.json`

把其中 “fast_open” 一项的 false 替换成 true。

`"fast_open":true`


保存退出。最后，输入以下命令重启 Shadowsocks。

/etc/init.d/shadowsocks restart
