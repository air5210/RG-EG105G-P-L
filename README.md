# 锐捷 ReyeeOS 路由器增强（RG-EG105G-P-L / RG-EW1200G-PRO）



> 给内存只有 121 MB、overlay 3.8~6.1 MB 的锐捷机顶盒级路由器，加一套真正能用的独立管理台。
>
> **支持机型**：`RG-EG210G-E-V2`（内核 4.4 / aarch64 / 内存 231 MB）、
> `RG-EG105G-P-L`（ReyeeOS 2.x / 内核 4.4 / mips musl）、`RG-EW1200G-PRO`（ReyeeOS 1.380 / 内核 3.10 / mips uClibc）。
> 同一份代码 + 同一个部署脚本，按机型档案自动适配。

>

> 不刷机、不替换固件：原厂 80/443 保留，额外在 **5544** 启动 lighttpd + Lua CGI；

> FRP、Trojan、WireGuard、DDNS、防火墙、状态趋势、企业微信/钉钉通知都在一个页面里管理。



## 这是什么



- 一个**旁路管理台**，不是 OpenWrt 固件、不是刷机包；

- 管理 FRPC/FRPS、Trojan 服务端、WireGuard、DDNS、防火墙和通知；

- 闪存只放几十 KB 的压缩包，网页/脚本/二进制运行时释放到 `/tmp`；

- 内置一键还原：删除所有后期改动，保留原厂 80/443 与 SSH。



## 一张图



```mermaid

flowchart LR

  B[浏览器] -->|5544| L[lighttpd]

  L -->|CGI| A[api.lua]

  A -->|读写| C[/etc/adm 加密配置/]

  A -->|调用| S[adm-sys.sh]

  S -->|iptables / 启停| K[系统与内核]

  D[adm-daemon.sh] -->|5s 指标/保活| K

  B2[客户端] -->|frpc / trojan / wg| K

```



## 功能



| 模块 | 能力 |

|---|---|

| 状态 | 真实服务状态、监听端口、设备表、CPU/内存 3/6/12/24h 趋势 |

| FRP | xfrpc **5.11.1004** 内置（与 frp 0.72 的 wireProtocol v2 对齐），支持 tcp/udp/http/https/tcpmux/stcp/xtcp/sudp 与 P2P 回退 |

| Trojan | 自研最小服务端，TLS + SHA224 摘要，Clash 订阅 |

| WireGuard | 主动/被动端、`.conf` 导入、出口节点健康、紧急恢复 |

| 网络 | DDNS、防火墙表格/脚本双模式、命令行 |

| 运维 | 通知、配置加密、导入导出、一键还原 |



## 仓库说明



- **本仓**：二进制发布仓，只放 mipsle 可执行包和校验文件；

- **源码 / 教程 / 部署包**：私有仓 [`RG-EG105G-P-L-src`](https://github.com/air5210/RG-EG105G-P-L-src)

  （如需访问请联系作者）。其中的 `deploy/` 是自包含目录，含 Windows `deploy.bat`/`deploy.ps1`、

  Linux/macOS `deploy.sh` 和预构建 bundle，只下载该目录即可部署。



> 仅用于自己拥有设备的软件改造学习研究，请遵守当地法律法规，禁止用于未授权访问或违规用途。



---



## 二进制清单

| 文件 | 用途 | 大小 | SHA-256 |
|---|---|---|---|
| `bin/xfrpc-bundle-aarch64.tar.gz` | FRP 客户端 **xfrpc 5.11.1004** 静态单文件（aarch64，EG210G-E-V2 用；解压即单个 `xfrpc`） | 2.40 MB | `27f47513170e1f859ae75958d2fff04c5525a959310e72bf7176645655772fef` |
| `bin/xfrpc-bundle-mipsel.tar.gz` | FRP 客户端 **xfrpc 5.11.1004** 静态单文件（mipsel；**需内核带 FPU 模拟**，EW1200G-PRO 可用） | 1.76 MB | `28ba7c8c06e1e81572c8ba4e09b04d918319133d6271a663222a571008855889` |
| `bin/xfrpc-bundle-509982.tar.gz` | xfrpc 5.09.982 动态版（musl 软浮点 + OpenSSL3/libevent2/json-c；**无 FPU 模拟的内核用这个**，如 EG105G-P-L） | 2.03 MB | `a2338007cb974bfa7e0bca8718f23d1215a7a139624aae0024c327c7105050bd` |
| `bin/trojan-bundle.tar.gz` | Trojan 服务端 trojand（Go 自研，TLS+SOCKS5，UPX 压缩，mipsle softfloat） | 1.05 MB | `c9fc3c1ac0940f444998dd76efc9e61a1670371a426f1e5b8d9f6bdb5c648119` |
| `bin/wg-bundle-aarch64.tar.gz` | WireGuard 单二进制 `wg`（wg 1.0.0 / wireguard-go 2026-10，linux/arm64；守护进程与配置工具已合并） | 1.3 MB | `ea0ddb047b1028b668e6885f97806a11311ca43e07658c7d312e82a64be5f2eb` |
| `bin/ld-musl-mipsel-sf.so.1` | musl 动态加载器（**仅 uClibc 固件需要**，如 EW1200G-PRO；EG 系列自带） | 709 KB | `92454195384c0c3aee2c0f535462a8e2b8ebb341071486c61c82e6660cded985` |

> **关于 FRP 版本与浮点 ABI**：项目早期用过官方 frpc 0.58.1 / 0.71.0（15~17 MB），后统一改用
> **xfrpc 5.11.1004**（C 实现，静态单文件 4.7 MB，与 frps 0.72 的 wireProtocol v2 对齐，
> 支持 stcp/xtcp/allowUsers）。mips 静态版用 Debian mipsel 预编译库（含浮点指令）链接，
> **只能跑在内核带 FPU 模拟的机型**；EG105G-P-L 的内核没编模拟器
> （`grep -c fpu_emul /proc/kallsyms` = 0），会自动退回 5.09.982 动态版。
> 官方 frpc 不再内置，需要时请自行从 [fatedier/frp releases](https://github.com/fatedier/frp/releases)
> 下载 `linux_mipsle` 版本。

## 下载方式（必须走 API，raw 直连不通）

国内网络对 `raw.githubusercontent.com` / `objects.githubusercontent.com` 基本不可达，
但 `api.github.com` 通常**直连可用**。

### 推荐：Git Blobs API（大文件也可靠）

Contents API 对 **>1 MB 的文件不返回 content**（`"content": ""`），要用该文件的
**git blob sha** 走 Blobs API：

```sh
# 1) 拿文件的 blob sha（列表里每个条目都带 sha 字段）
curl -s "https://api.github.com/repos/air5210/RG-EG105G-P-L/contents/bin" \
  | python -c "import json,sys; [print(i['name'], i['sha']) for i in json.load(sys.stdin)]"

# 2) 用 blob sha 取内容（返回 JSON，content 为 base64，上限 100 MB）
curl -s "https://api.github.com/repos/air5210/RG-EG105G-P-L/git/blobs/<BLOB_SHA>" \
  | python -c "import json,sys,base64; sys.stdout.buffer.write(base64.b64decode(json.load(sys.stdin)['content']))" \
  > xfrpc-bundle-mipsel.tar.gz

# 3) 校验（务必做）
sha256sum -c checksums.txt
```

### 不推荐：raw 媒体类型

`-H "Accept: application/vnd.github.raw"` 语法上可用，但**部分网络环境的中间设备会污染
这条链路**——实测出现过返回 HTML 错误页、内容被截断（1.3 MB 的文件只下到 986 KB，
SHA-256 完全不符）。如果只能用这个方式，**必须**用 `checksums.txt` 校验，不过就是被污染了。

> 管理台已在下载侧做防护：frp / wg 下载后会验 ELF 头或 `tar tzf`，内容异常直接拒收并提示
> 改用本地上传，不会把坏文件装上设备。

要点：

- 匿名访问限速 60 次/小时/IP；
- 带 PAT 可提高限额（本次批量上传即用 PAT）。

## 配套管理台



所有二进制由路由器上的独立管理台（lighttpd + Lua CGI，端口 5544）统一管理：

trojan / wg / xfrpc 均支持「上传 / URL 下载 / 开机自动拉取」，下载地址填本仓库的

Contents API 链接即可（管理台已适配 `Accept: application/vnd.github.raw` 头）。

