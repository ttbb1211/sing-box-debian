# sing-box-debian

Debian / Ubuntu 一键搭建 **vless-reality + hysteria2**，systemd 管理，支持 x86 与 ARM。

姊妹项目：[sing-box-onekey](https://github.com/ttbb1211/sing-box-onekey)（Alpine / OpenRC 专版）。
两者**命令名一致**（`sb`）、**目录与服务名完全隔离**（`/etc/sb-onekey` + `sb-onekey.service`），
与同机已有的其他 sing-box 部署互不影响。

**版本与改动记录：[Releases](https://github.com/ttbb1211/sing-box-debian/releases)** · [全部提交](https://github.com/ttbb1211/sing-box-debian/commits/main)

---

## 为什么有这个项目

onekey 只能跑 Alpine，而实际手上的 VPS 大多是 Debian/Ubuntu。本脚本**复用 onekey 的全部业务逻辑**
（配置生成、证书、分享链接、交互菜单、doctor 体检、备份回滚），只替换平台层：

| 层 | onekey（Alpine） | 本项目（Debian） |
|---|---|---|
| 包管理 | `apk add` | `apt-get install -y` |
| init | OpenRC（`/etc/init.d` + `rc-service`） | systemd（`.service` unit + `systemctl`） |
| nginx 站点目录 | `/etc/nginx/http.d` | `/etc/nginx/conf.d` |
| 模块持久化 | `/etc/modules` + `rc-update` | `/etc/modules-load.d` + `systemd-sysctl` |
| 运行时依赖 | 需 `gcompat`（glibc 二进制跑在 musl 上） | 原生 glibc，**无需兼容层** |
| 日志 | `/var/log/sb-onekey.log` | `journalctl -u sb-onekey` |

适配层用**同名函数**接管 `rc-service` / `rc-update`，主体 1900 行代码一行未改 —— 减少引入新 bug 的面。

---

## 支持范围

| 项 | 范围 |
|---|---|
| 系统 | Debian 10 / 11 / 12 / 13、Ubuntu 20.04 / 22.04 / 24.04 |
| init | systemd |
| 架构 | `x86_64`(amd64)、`aarch64`(arm64)、`armv7`、`armv6`、`i386` |
| 协议 | vless-reality（xtls-rprx-vision）+ hysteria2 + Cloudflare CDN（vless-ws-tls，可选） |
| 证书 | `steal`（借用大厂证书 + hy2 自签，默认）/ `own`（自有域名 + Let's Encrypt 真证书）/ CF CDN 回源自签 ECDSA |

---

## 安装

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/ttbb1211/sing-box-debian/main/sing-box-debian.sh)
```

非交互：

```bash
# 只装 vless-reality
PROTOCOLS=vless bash sing-box-debian.sh

# 全参数
PROTOCOLS=vless,hy2 VLESS_PORT=443 HY2_PORT=8443 SNI=www.example.com NODE_NAME=hk-1 bash sing-box-debian.sh
```

安装完脚本自身会被装成命令 `sb`：

```bash
sb            # 交互菜单
sb -n         # 查看节点信息与分享链接
sb -e         # 修改配置（端口 / SNI / 节点名）
sb -p         # 增减协议
sb -v         # 升级 sing-box 内核
sb -b         # 开启 BBR（含持久化）
sb doctor     # 体检
sb domain     # 一键自建伪装站点（签 LE 证书 + nginx 回落 + 改配置 + 出链接）
sb -r         # 删除节点（保留 sb 命令）
sb uninstall  # 彻底卸载（节点 + sb 命令一起删）
sb -u         # 升级脚本自身（只换 sb 命令，不动节点）
```

> ⚠️ **v1.5.0 起 `-u` 的含义变了**：现在是「升级脚本自身」，卸载改成完整的 `sb uninstall`。
> v1.4.6 及更早的机器升级请用 `sb -U`（旧版的 `-U` 才是升级），别敲 `sb -u`，那会卸掉节点。

---

## own 模式：让 hy2 链接不再需要 pin

默认 `steal` 模式用自签证书，hysteria2 的分享链接必须带 `pinSHA256`（或 `insecure=1`），
换客户端、换设备时容易漏参数导致连不上。

`sb domain` 走 `own` 模式：用自己的域名签 Let's Encrypt 真证书，nginx 提供本地回落站，
reality 的 `handshake` 指向 `127.0.0.1:8001`，hy2 直接读同一张 LE 证书。这样链接就是干净的：

```
hysteria2://<password>@<ip>:<port>?sni=你的域名#节点名
```

**不需要 `hpkp`，也不需要 `insecure=1`**，任何客户端导入即可用。

配套注意：

- 域名必须是**灰云（DNS only）**直接解析到本机，橙云（代理）会导致 ACME HTTP-01 失败
- 80 端口需放行（ACME 验证 + 回落站前置）
- `acme.sh` 续期钩子会自动调 `sb reload-cert`（nginx reload + 重启 sing-box），证书到期前自动换新
- 签发 CA **固定 Let's Encrypt**（`--server letsencrypt`，2026-11-29 起）：不跟随 acme.sh 出厂默认（ZeroSSL），避开 ZeroSSL 对新域名的 order 卡死；已有证书续期仍跟随各自记录的 CA，不受影响

**443 归谁，按 `VLESS_PORT` 决定**（v1.3 起）：

| `VLESS_PORT` | 443 归 | 结果 |
|---|---|---|
| `443` | Reality | nginx 只监听 80 + `127.0.0.1:8001`，浏览器访问域名走 Reality 回落看到站点 |
| `≠443` | nginx | nginx 额外 `listen 443 ssl` 直接提供伪装站，浏览器访问域名正常打开 |

早期版本在 `VLESS_PORT≠443` 时把 80 无条件 301 到空着的 443，浏览器会卡在「此网站不支持安全连接」。升级后重跑 `sb domain` 即可修好；443 被别的进程占着会自动跳过，只影响伪装不影响节点。

---

## Cloudflare CDN 节点（v1.4 起，可选）

给一个已经在跑的节点**加一条走 Cloudflare 的链路**：`vless + ws + tls`。和 reality / hy2 并存，
共用同一个 UUID，三份链接同时可用。适合「直连 IP 被墙、但 CF 还能通」的情况。

```
客户端 → CF 边缘（优选入口域名）→ 回源本机 CF_PORT
```

装的时候选协议 `4`（只装 CF）或 `5`（三个都装），也可以事后补装：

```bash
# 全新安装只装 CF
PROTOCOLS=cf CF_DOMAIN=cf-node.example.com CF_PORT=2053 bash sing-box-debian.sh

# 给已装好的节点补装（也可用来改参数）
sb -e ENABLE_CF=1 CF_DOMAIN=cf-node.example.com
sb -e CF_OPT_HOST=www.shopify.com      # 换优选入口
sb -e CF_PORT=2083 CF_PATH=/vless-ws   # 换回源端口 / WS 路径
sb -e ENABLE_CF=0                      # 关掉，reality / hy2 不受影响
```

**三个必须做对的点：**

| 项 | 要求 |
|---|---|
| DNS | 该域名指向本机 IP，**橙云（Proxied）**；和 `own` 模式的灰云要求正好相反 |
| 回源端口 | 只能从 CF 支持的 6 个里挑：`443` / `2053` / `2083` / `2087` / `2096` / `8443`。**不等于 443 时**要在 CF 加一条 Origin Rule：`starts_with(http.host, "cf-")` → `Destination Port = 你选的端口`（CF 默认回源到 443）。域名用 `cf-` 前缀可一次配好、以后换域名不用再动 CF |
| SSL 模式 | `Full`。回源证书是本脚本自签的 ECDSA（10 年），`Full (strict)` 会报 526 |

### 本机 443 被占用怎么办

宝塔、nginx 多站点这类机器，443 抢不到。用 **`CF_PUB_PORT`** 把「对外端口」和「回源端口」拆开：

```bash
sb -e CF_PORT=2053 CF_PUB_PORT=443
```

- 本机只监听 **2053**（`CF_PORT`），443 留给别的服务
- 生成的链接里写的是 **443**（`CF_PUB_PORT`），客户端感知不到非标端口
- 但必须在 CF 加一条 **Origin Rule**，否则 CF 收到 443 会照旧回源到源站的 443：

```
Rules → Origin Rules → Create rule
  Hostname  starts_with  "cf-"
  Destination Port → Rewrite to 2053
```

`CF_PUB_PORT` 留空时等于 `CF_PORT`（老配置行为不变）。`sb doctor` 会额外检查这条链路：报 `52x` 就是 Origin Rule 没生效。

> 反过来，如果本机 443 是空着的，直接 `CF_PORT=443` 最简单 —— 不用配 Origin Rule，少一个失败点。

### 换域名不用重配 Origin Rule（推荐一次做对）

Origin Rule 的 Hostname 条件别写死单个域名，改用**前缀通配**，以后换域名只改服务器、不动 CF：

```
Hostname  starts_with  "cf-"
Destination Port → Rewrite to 2053
```

之后**凡走 CF 的域名一律加 `cf-` 前缀**（如 `cf-syd1.example.com`、`cf-kr.example.com`），
换域名只需三步：

```bash
# ① CF 加一条橙云 A 记录：cf-xxx.example.com → 源站 IP
# ② 源站换域名重签证书（不动端口、不动路径）
sb -e CF_DOMAIN=cf-xxx.example.com
# ③ 重新出链接，完事
```

> 为什么不用 `matches`：那是付费运算符，免费版报 `not entitled: the use of operator Matches is not allowed`。
> `starts_with` 免费可用，效果一样。

**优选入口**内置 6 选 1（装完可用 `sb -e` 的第 13 项随时换）：

| # | 入口 | 段 | 说明 |
|---|---|---|---|
| 1 | `www.visa.com.hk` | `104.18.21.*` | 企业级 · 三网最优（默认） |
| 2 | `www.shopify.com` | `172.64.145.*` | 企业级 · 独立段 |
| 3 | `www.udacity.com` | `172.64.145.*` | 企业级 · 同段备选 |
| 4 | `time.is` | `104.26.*` | 免费段 · 国内常用 |
| 5 | `www.digitalocean.com` | `104.19.*` | 免费段 · 另一方向 |
| 6 | 手动输入 | — | 支持 CloudflareST 自测出来的优选 IP |

生成的链接长这样，换入口只改 `@` 后面那段，其余不动：

```
vless://<UUID>@www.visa.com.hk:2053?encryption=none&security=tls&sni=cf-node.example.com&fp=chrome&alpn=http%2F1.1&type=ws&host=cf-node.example.com&path=%2Fvless-ws#节点名 CF
```

排障用 `sb doctor`：会单独检查 `cf-ws` 端口监听、自签证书 CN 是否对得上域名，
以及经 CF 回源的返回码 —— 报 `52x` 就是 CF 连不上源站，多半是 Origin Rule 的端口没设。

---

## 安全说明

- 配置目录 `/etc/sb-onekey` 权限 700，`config.json` 与 `params.env` 权限 600
- 不写入任何第三方脚本的目录，卸载时只删自己创建的文件
- `steal` 模式的 reality 密钥、hy2 自签证书均在本地生成，不上传任何地方

---

## License

MIT
