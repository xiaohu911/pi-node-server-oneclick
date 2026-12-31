# 服务端一键（OpenVPN + frp + 系统优化）

一个脚本装三样：OpenVPN 出站 + frp 入站端口转发 + 系统优化。在 VPS 上用 root 运行，新手全程回车就行。

## 第一步：安装 FinalShell 并连接 VPS

1. 本地电脑下载安装 FinalShell，打开它；
2. 点左上角文件夹图标 → 新建 SSH 连接；
3. 填 VPS 的 IP、端口（默认 22）、用户名 `root`、密码，保存；
4. 双击打开保存好的服务器，连上后看到命令行提示符，就是连好了。

本地还要备好客户端包（frpc 文件夹、自启脚本、OpenVPN 客户端安装包，从交流群获取），解压放好，后面要用。

## 第二步：运行脚本

在 FinalShell 里整段复制粘贴这一条命令，回车：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xiaohu911/pi-node-server-oneclick/main/server.sh)
```

GitHub 直连慢、卡住不动时，先按 `Ctrl+C` 停掉，再用镜像源：

```bash
bash <(curl -fsSL https://cdn.jsdelivr.net/gh/xiaohu911/pi-node-server-oneclick@main/server.sh)
```

## 第三步：脚本每一步会问什么（新手全程回车）

脚本跑起来后依次问你，不懂就直接回车：

1. **装 OpenVPN 吗 / 装 frp 吗 / 装系统优化吗**：直接回车 = 都装；输入 `n` = 跳过这一项；
2. **检测到旧版安装时**：直接回车 = 保留原来的，完全不动，最安全；
3. **选协议**：直接回车默认 `1 = TCP`，最通用；`2 = UDP/QUIC` 延迟低一点，但有些线路 UDP 被限，新手先别选；
4. **OpenVPN 端口、frp 端口、token**：全部直接回车，脚本随机生成，不用自己想。

问完脚本开始自动安装，顺序固定：

5. **先装 OpenVPN**，装完会停下来，提示客户端配置文件在 `/root/pi.ovpn`。这时在 FinalShell 里打开文件管理，把 `/root/pi.ovpn` 下载到本地电脑（不是复制这行路径文字），导入本地 OpenVPN 客户端，点连接看到已连接。`pi.ovpn` 含私钥，不要发给任何人。下载好后回 FinalShell 按回车继续；
6. **再装 frp**，装完会打印本地 `frpc.toml` 全文并停下来。把开始/结束标记之间的内容整段复制（标记行不要复制），覆盖本地 `C:\frpc\frpc.toml`：先把客户端包的 frpc 文件夹整个复制到 C 盘根目录变成 `C:\frpc`，再用记事本打开 `C:\frpc\frpc.toml`，全选删除、粘贴、保存。里面有 token，不要截图发群。覆盖好后回 FinalShell 按回车继续；
7. **最后装系统优化**，全自动，不用管；
8. **全部装好了**：脚本最后打印结果。装了系统优化的，自己手动输入 `reboot` 重启一次 VPS 全部生效，服务都已设开机自启，重启后自动回来。没装系统优化不用重启。

## 第四步：本地 frpc 开机自启

本地电脑点开始菜单，搜索 `PowerShell`，右键 `Windows PowerShell` → 以管理员身份运行，弹出提示点「是」。窗口打开后整行复制粘贴，回车：

```powershell
powershell -ExecutionPolicy Bypass -File C:\frpc\install-frpc-autostart.ps1
```

看到「装好了：frpc 已后台启动，开机自动运行，无窗口」就是成功了。这一行带 `-ExecutionPolicy Bypass`，是绕过 Windows 脚本拦截的，不会再报「在此系统上禁止运行脚本」。

## 装好怎么确认

1. 本地 OpenVPN 显示已连接；
2. `C:\frpc\frpc.log` 没有报错、能看到登录成功；
3. 节点 In / Out 正常，等几分钟让 In 爬上来。

## 换协议

重新运行第二步的命令，选另一个协议就行，旧端口自动回收。代价：换的时候连接会断、In 清零重爬，`pi.ovpn` 要重新下载导入，`frpc.toml` 要按新打印的重新复制覆盖。

## 卸载还原

不想用了，在 FinalShell 里运行：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xiaohu911/pi-node-server-oneclick/main/server.sh) uninstall
```

先选卸载哪个（直接回车 = 全部），再输入 `y` 确认；直接回车取消，什么都不动。

## 说明

- 兼容 Ubuntu / Debian 常规系统，用 root 运行；
- frp 版本钉住 0.72.1，OpenVPN 装最新稳定版；
- 脚本不含任何人的 IP、token 或密码，token 在你自己的 VPS 上随机生成；
- 仅供交流学习使用，请遵守当地法律法规，使用后果自行承担。

交流群：https://t.me/pinode0
