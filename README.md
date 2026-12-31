# 服务端一键（OpenVPN + frp + 系统优化）

一个脚本三合一：OpenVPN 出站 + frp 入站端口转发 + 系统优化。VPS 上 root 运行，脚本装完服务会启动；装了系统优化的，最后手动重启一次全部生效。换协议 = 重新运行脚本选另一个，旧端口自动回收（代价见文末「重跑换协议」）。

## 开始前准备

先备齐再动手，免得跑一半卡住：

1. **一台 VPS**：Ubuntu / Debian 常规系统（systemd + iptables），能 root 登录。CentOS 等其他系统不在兼容范围，别跑。
2. **FinalShell**：装在本地电脑上，用来连 VPS、粘贴命令、下载文件。
3. **本地 Windows 电脑**：跑节点的这台。
4. **本地客户端包**：含 frpc 文件夹、自启脚本和 OpenVPN 客户端安装包，从交流群获取（群链接在文末）。先解压放好，后面要用。
5. **云安全组**：如果你的 VPS 商家有安全组/防火墙面板，准备好登录进去放行端口（放行表在下面）。没有安全组的商家跳过这项。

## 新手默认选择（不懂就全程回车）

脚本会依次问你这些，新手这样选最稳：

- 装 OpenVPN 吗 / 装 frp 吗 / 装系统优化吗：**直接回车 = 都装**；输入 `n` = 跳过这一项。
- 选协议：**直接回车默认 `1 = TCP`**（OpenVPN TCP + frp TCP），最通用；`2 = UDP/QUIC`（OpenVPN UDP + frp QUIC）延迟低一点，但有些线路 UDP 被限，新手先别选。
- OpenVPN 端口、frp 端口、token：**全部直接回车**，脚本随机生成高位端口和随机 token，不用自己想。
- 检测到旧版安装时：**直接回车 = 保留原来的**，完全不动，最安全。

⚠️ 随机生成的两个端口记下来（屏幕上会打印），后面云安全组放行要用。

## 一键复制（在 VPS 上粘贴运行）

FinalShell 连上 VPS、root 登录后，整段复制粘贴运行：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xiaohu911/pi-node-server-oneclick/main/server.sh)
```

GitHub 直连慢、命令卡住不动时，先按 `Ctrl+C` 停掉，再用镜像源：

```bash
bash <(curl -fsSL https://cdn.jsdelivr.net/gh/xiaohu911/pi-node-server-oneclick@main/server.sh)
```

运行顺序固定，不用分步拼：

1. **先装 OpenVPN 最新稳定版（当前 2.7.10）**：脚本先加 OpenVPN 官方 apt 源（stable）再装，
   系统自带源只有旧版 2.6；官方源未覆盖的系统/架构自动退回系统自带版本。装完会停下来提示复制客户端配置文件 `/root/pi.ovpn`（IP/端口/协议已写好），先按下面「本地 OpenVPN」下载好，再回 FinalShell 按回车继续；
2. **再装 frp**，打印本地 `frpc.toml` 完整全文（无注释，IP/端口/token/协议已填好）并停留提示，按下面「本地 frpc」整段复制覆盖好，再按回车继续；
3. **最后系统优化**（BBR + fq、缓冲 64MiB、MTU 探测、Fast Open、连接队列等，
   写入 `/etc/sysctl.d/99-server-oneclick.conf`，立即生效一部分）。这些术语不懂不用管，脚本自动处理；
4. **不自动重启**：确认上面两份配置都复制好了，自己手动输入 `reboot` 重启 VPS，系统优化重启后全部生效。两个服务都已设开机自启，重启后自动回来。只跳过系统优化时不用重启。

## 云安全组放行表

商家有安全组/防火墙面板的，照表放行；没有安全组的商家跳过。协议选 1（TCP）就放 TCP 列，选 2（UDP/QUIC）就放 UDP 列：

| 端口 | 选 1 TCP 时放行 | 选 2 UDP/QUIC 时放行 | 说明 |
|---|---|---|---|
| OpenVPN 端口（脚本打印的随机口） | TCP | UDP | 出站隧道 |
| frp 端口（脚本打印的随机口） | TCP | UDP | 入站转发控制口 |
| 3389 | TCP | TCP | 远程桌面，见下方提醒 |
| 31400–31409 | TCP | TCP | 节点映射口 |

⚠️ 3389 是远程桌面口，放行到公网前，本地电脑 Windows 账户必须设强密码，不然容易被爆破。不用远程桌面的可以不放行 3389。

## 本地 OpenVPN（在本地电脑上做）

1. 脚本停下来提示复制 `/root/pi.ovpn` 时，**不是复制这行路径文字**：在 FinalShell 里打开文件管理，找到 VPS 上的 `/root/pi.ovpn`，下载到本地电脑；
2. 本地装好客户端包里的 OpenVPN 客户端，把 `pi.ovpn` 导入；
3. 点连接，看到**已连接**才算成功；连不上先查云安全组 OpenVPN 端口放行没、协议 TCP/UDP 对不对；
4. `pi.ovpn` 里含私钥，**不要发给任何人**。

下载好、确认能连后，回 FinalShell 按回车让脚本继续装 frp。

## 本地 frpc（在本地电脑上做）

1. 客户端包解压后，把 frpc 文件夹整个复制到 C 盘根目录，变成 `C:\frpc`；
   再把 `install-frpc-autostart.ps1` 也复制进 `C:\frpc` 文件夹里；
2. 服务端脚本打印 `frpc.toml` 全文并停留时：
   - 只复制开始/结束标记**之间**的内容，标记行本身不要复制；
   - 先把旧的 `C:\frpc\frpc.toml` 复制一份备份（改名 `frpc.toml.bak`）；
   - 用记事本打开 `C:\frpc\frpc.toml`，全选删除，粘贴刚复制的内容，保存；
   - 里面有 token，**不要截图发群**；
   - 覆盖保存好后，回 FinalShell 按回车让脚本继续；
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

## 成功验收（四项都过才算装好）

1. 本地 OpenVPN 显示**已连接**；
2. `C:\frpc\frpc.log` 里没有报错、能看到登录成功；
3. 节点 In / Out 正常（等几分钟让 In 爬上来）；
4. 本地电脑重启一次后，frpc 自动运行、OpenVPN 能正常连上（自启生效）。

哪项不过，先查云安全组放行表对不对，再看对应日志。

## 重跑换协议

换协议 = 重新运行一键命令选另一个，旧端口自动回收。代价先说清：换的时候连接会断、In 会清零重爬；OpenVPN 客户端文件会重新生成，要重新下载 `pi.ovpn` 导入；`frpc.toml` 按新打印的整段复制覆盖。两个客户端配置都要重做一遍。

## 一键卸载（不想用了，快速还原）

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xiaohu911/pi-node-server-oneclick/main/server.sh) uninstall
```

- **会删什么**：运行后先选卸载哪个（`1`=全部回车默认，`2`=只卸载 OpenVPN，`3`=只卸载 frp，`4`=只回滚系统优化；也可以直接带参数 `uninstall openvpn` / `uninstall frp` / `uninstall sysopt`），再确认（输入 `y`，直接回车取消、什么都不动）。确认后一次清理：OpenVPN 服务/配置/客户端文件、frp 服务/程序/配置、系统优化（装时已存原值，卸载按原值还原；旧版装的没存原值，删配置文件后手动 `reboot` 恢复系统默认）、本脚本开的防火墙端口。
- **保留什么**：旧配置备份 `/root/server-oneclick-backup-*` 保留不动；但备份只是留档，**不会自动恢复**旧配置，要恢复得自己手动拷回。
- **卸载后还要做什么**：云安全组手动放行的端口自己去关；本地电脑的 frpc 自启和 OpenVPN 客户端按需自己卸。

## 规则

- 随机端口：20000–59999 高位，避开 31400–31409 和已占用端口；手动端口 1024–65535，同样避开映射口。
- token：回车随机生成，只在运行结果打印；手动填至少 8 位，只用字母、数字和 `. _ -`。
- frp 版本钉住 0.72.1，不追最新，避免更新翻车。
- OpenVPN 双端用最新稳定版 2.7.10：服务端走官方 apt 源 stable，客户端包带官方 MSI；卸载 OpenVPN 时官方源一并清掉。
- frp 只放行映射 3389、31400–31409；云安全组按上面放行表手动放行。
- 脚本不含任何人的 IP、token 或密码，token 运行时在你自己的 VPS 上随机生成。
- 兼容 Ubuntu / Debian 常规系统（systemd + iptables）。

## 高级选项（新手不用看）

- **跳过某一项**：三项各自可跳过，开头逐项问，直接回车 = 装，输入 `n` = 跳过。跳过的不会动它原来的服务和配置；三项全跳直接退出。也可以用环境变量跳过：`SKIP_OPENVPN=1`、`SKIP_FRP=1`、`SKIP_SYSOPT=1`。只装系统优化时不问协议和端口。
- **已有安装检测**：开头自动查 OpenVPN/frp 的运行进程路径、systemd 服务、配置文件
  （含装在 `/opt`、`/usr/local`、`/root` 等其他路径的旧版）。本脚本自己装的直接重跑换协议；
  检测到其他位置的旧装（真在跑或开机自启）会先问你：`1`/回车 = 跳过保留原来的（默认，完全不动），
  `2` = 替换（停掉并禁用旧服务/进程，配置先备份到 `/root/server-oneclick-backup-时间/`，程序文件不删）。
  只剩旧文件残留、没在跑没自启的不拦人，只提示保留不动。
  无人值守可用 `EXISTING_OPENVPN=skip|replace`、`EXISTING_FRP=skip|replace`。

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
