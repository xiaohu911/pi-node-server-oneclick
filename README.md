# 服务端一键（OpenVPN + frp + 系统优化）

一个脚本三合一。VPS 上 root 运行，跑完自动装好并启动。换协议 = 重新运行脚本选另一个，旧端口自动回收。

## 一键复制（在 VPS 上粘贴运行）

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xiaohu911/pi-node-server-oneclick/main/server.sh)
```

GitHub 直连慢时可用镜像源：

```bash
bash <(curl -fsSL https://cdn.jsdelivr.net/gh/xiaohu911/pi-node-server-oneclick@main/server.sh)
```

## 一键卸载（不想用了，快速还原）

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xiaohu911/pi-node-server-oneclick/main/server.sh) uninstall
```

运行后先选卸载哪个（`1`=全部回车默认，`2`=只卸载 OpenVPN，`3`=只卸载 frp，`4`=只回滚系统优化；也可以直接带参数 `uninstall openvpn` / `uninstall frp` / `uninstall sysopt`），再确认（输入 `y`，直接回车取消、什么都不动），确认后一次清理：OpenVPN 服务/配置/客户端文件、frp 服务/程序/配置、系统优化（装时已存原值，卸载按原值还原；旧版装的没存原值，删配置文件后手动 `reboot` 恢复系统默认）、本脚本开的防火墙端口。旧配置备份 `/root/server-oneclick-backup-*` 保留不动；云安全组手动放行的端口自己去关。


## 怎么跑

顺序固定，不用分步拼：

1. **先装 OpenVPN 最新稳定版（当前 2.7.10）**：脚本先加 OpenVPN 官方 apt 源（stable）再装，
   系统自带源只有旧版 2.6；官方源未覆盖的系统/架构自动退回系统自带版本。装完提示复制客户端配置文件 `/root/pi.ovpn`（存档地址打印在屏幕上，
   IP/端口/协议已写好），复制好按回车继续；
2. **再装 frp**，打印本地 `frpc.toml` 完整全文（无注释，IP/端口/token/协议已填好）并停留提示，整段复制覆盖本地 `C:\frpc\frpc.toml` 就能直接用，不用改任何地方，复制覆盖好按回车继续；
3. **最后系统优化**（BBR + fq、缓冲 64MiB、MTU 探测、Fast Open、连接队列等，
   写入 `/etc/sysctl.d/99-server-oneclick.conf`，立即生效一部分）；
4. **不自动重启**：先看完打印的 frpc.toml 配置、复制好 `/root/pi.ovpn`，确认没问题后
   自己手动输入 `reboot` 重启，系统优化重启后全部生效。两个服务都已设开机自启，重启后自动回来。

- **三项各自可跳过**：开头逐项问「装 OpenVPN 吗 / 装 frp 吗 / 装系统优化吗」，
  直接回车 = 装，输入 `n` = 跳过。跳过的不会动它原来的服务和配置；
  只跳系统优化时不用重启；三项全跳直接退出。也可以用环境变量跳过：
  `SKIP_OPENVPN=1`、`SKIP_FRP=1`、`SKIP_SYSOPT=1`。
- **先检测已有安装**：开头自动查 OpenVPN/frp 的运行进程路径、systemd 服务、配置文件
  （含装在 `/opt`、`/usr/local`、`/root` 等其他路径的旧版）。本脚本自己装的直接重跑换协议；
  检测到其他位置的旧装（真在跑或开机自启）会先问你：`1`/回车 = 跳过保留原来的（默认，完全不动），
  `2` = 替换（停掉并禁用旧服务/进程，配置先备份到 `/root/server-oneclick-backup-时间/`，程序文件不删）。
  只剩旧文件残留、没在跑没自启的不拦人，只提示保留不动。
  无人值守可用 `EXISTING_OPENVPN=skip|replace`、`EXISTING_FRP=skip|replace`。
- 开头选协议：`1 = TCP`（OpenVPN TCP + frp TCP），`2 = UDP/QUIC`（OpenVPN UDP + frp QUIC）。
  只装系统优化时不问协议和端口。
- 端口和 token：直接回车 = 随机高位端口 / 随机 token，也可以手动填自己的。

## 规则

- 随机端口：20000–59999 高位，避开 31400–31409 和已占用端口；手动端口 1024–65535，同样避开映射口。
- token：回车随机生成，只在运行结果打印；手动填至少 8 位，只用字母、数字和 `. _ -`。
- frp 版本钉住 0.72.1，不追最新，避免更新翻车。
- OpenVPN 双端用最新稳定版 2.7.10：服务端走官方 apt 源 stable，客户端包带官方 MSI；卸载 OpenVPN 时官方源一并清掉。
- frp 只放行映射 3389、31400–31409；云安全组如有，手动放行打印的端口（另加 TCP 3389、31400–31409）。
- 换协议重跑后，OpenVPN 客户端文件会重新生成，要重新复制；frpc.toml 按新打印的整段复制覆盖。
- 脚本不含任何人的 IP、token 或密码，token 运行时在你自己的 VPS 上随机生成。
- 兼容 Ubuntu / Debian 常规系统（systemd + iptables）。

## frpc 客户端三步（在本地电脑上做）

1. frpc 文件夹整个复制到 C 盘根目录，变成 `C:\frpc`；
   再把 `install-frpc-autostart.ps1` 也复制进 `C:\frpc` 文件夹里；
2. 服务端脚本打印的 `frpc.toml` 整段复制，覆盖 `C:\frpc\frpc.toml`；
3. 运行 `C:\frpc\install-frpc-autostart.ps1`，两种方案选一种：
   - **方案一（右键运行）**：打开 `C:\frpc` 文件夹，右键
     `install-frpc-autostart.ps1` → 使用 PowerShell 运行（有「以管理员身份运行」
     就选它）；弹出用户账户控制提示点「是」。若右键运行被执行策略拦下
     （报「在此系统上禁止运行脚本」），改用下面的方案二一行命令。
   - **方案二（一行命令）**：点开始菜单，搜索 `PowerShell`，在搜索结果里右键
     `Windows PowerShell` → 以管理员身份运行；弹出用户账户控制提示点「是」。
     PowerShell 窗口打开后，把下面这一行整行复制、粘贴到窗口里，按回车：

     ```powershell
     powershell -ExecutionPolicy Bypass -File C:\frpc\install-frpc-autostart.ps1
     ```

   - 这一行带了 `-ExecutionPolicy Bypass`，就是绕过 Windows 的脚本执行策略拦截，
     整行复制运行即可，不用再改执行策略，也不会再报「在此系统上禁止运行脚本」。
   - 看到「装好了：frpc 已后台启动，开机自动运行，无窗口」就是装成功了，
     日志在 `C:\frpc\frpc.log`。

## frp 服务端常用操作命令（在 VPS 上运行）

```bash
systemctl status frps --no-pager   # 执行查看 frps 服务状态：看它在不在跑、有没有报错
systemctl restart frps             # 执行重启 frps 服务：改完服务端配置后用它生效
systemctl stop frps                # 执行停止 frps 服务：停了端口转发就断
systemctl start frps               # 执行启动 frps 服务：停掉后重新打开
tail -n 50 /var/log/frps.log       # 执行查看 frps 日志最后 50 行：排查连不上时看
```

## 说明

仅供交流学习使用，请遵守当地法律法规，使用后果自行承担。

交流群：https://t.me/pinode0
