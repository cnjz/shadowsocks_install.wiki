完成上述步骤后，使用过程中可能会发现连接速度有时不太令人满意。这就是加速工具们发挥功能的时候了。常用的加速工具有「锐速」、TCP BBR、kcptun，等等。原理虽各不相同，但都是通过一些技术手段，来实现连接和传输速度的提升。

1什么是 BBR

TCP BBR 是 Google 于 2016 年发布的，一种避免网络拥塞的算法。目的是要尽量跑满带宽, 并且尽可能避免排队的情况。

实际使用下来，BBR 的速度提升效果并不比「锐速」（据说已倒闭）、kcptun（多倍发包耗流量）等差。而且 BBR 已植入 Linux 4.9+ 版本的内核中，服务器开启后就能有显著的效果提升。

2安装 BBR

和 2.3 中的步骤一样，首先需要用 SSH 登录 VPS。

`ssh root@<host>`

或者 sudu su

这里依然使用 @teddysun 的一键安装脚本，输入以下命令。

`wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh && chmod +x bbr.sh && ./bbr.sh`

按任意键开始安装，安装需要一段时间，等待一会即可。


安装完成后，脚本会提示需要重启 VPS，输入 y 并回车后重启。

重新使用 SSH 登录 VPS，这时 BBR 应该已经开启了。你可以使用以下两行命令验证一下。

`uname -r`
`lsmod | grep bbr`

如果输出的内核版本为 4.9 以上版本，且返回值有 tcp_bbr 模块的话，说明 bbr 已启动。


至此，整个搭建过程就大功告成了！接下来，尽情地享受自由的网络吧😄