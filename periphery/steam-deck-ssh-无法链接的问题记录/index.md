# Steam Deck Ssh 无法链接的问题记录


## 问题表现

开启 Steam Deck SSH 后，局域网其他设备无法连接：

```bash
$ ssh deck@192.168.200.169
Connection closed by 192.168.200.169 port 22
```

开启 SSH 调试：

```bash
$ ssh -vvv deck@192.168.200.169
```

停在：

```text
Local version string SSH-2.0-OpenSSH_10.0p2 Debian-7

kex_exchange_identification:
Connection closed by remote host
```

表现特点：

- 22 端口正常开放  `telnet 192.168.200.169 22`
- nc 检测  `nc -v 192.168.200.169 22`  的 结果是 `22 (ssh) open`
- Steam Deck 本机连接自己，  可以正常进入 SSH 指纹确认流程。
- SSH 服务日志  `journalctl -u sshd` 没有明显错误, 说明 sshd 服务正常，问题发生在 SSH 握手进入认证之前。


## 解决方案

问题最终定位为 **Decky Loader 中安装的 Clash 插件影响了 Steam Deck 网络环境**。

处理方式：

停止相关服务：

```bash
sudo systemctl stop decky-loader
```

*我为什么使用命令来关闭呢，因为我在steam mode下打不开decky的页面，点击了就会死机。*

如果有 Clash 独立服务：

```bash
sudo systemctl stop clash
```

停止后重新测试：

```bash
ssh deck@192.168.200.169
```

SSH 恢复正常。

原因是 Decky Loader 版本不匹配，同时运行 Clash 后，Clash 的网络代理功能修改了 Steam Deck 的网络规则（可能涉及 nftables、透明代理、路由规则等），导致 SSH 连接在握手阶段异常断开。



---

> 作者: Aincvy  
> URL: https://fantasyplayer.link/periphery/steam-deck-ssh-%E6%97%A0%E6%B3%95%E9%93%BE%E6%8E%A5%E7%9A%84%E9%97%AE%E9%A2%98%E8%AE%B0%E5%BD%95/  

