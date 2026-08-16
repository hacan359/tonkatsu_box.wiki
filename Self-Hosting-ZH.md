# 自托管（Web）

在自己的机器或家庭服务器上以浏览器方式运行 Tonkatsu Box。一个 Docker 容器负责提供应用，并把数据库、封面缓存和 API 密钥都保存在服务器上，因此局域网内的所有设备共用同一个库。

这就是同一个应用，而非精简版：收藏、搜索、剧集追踪器、等级列表、心情格、统计、导入与导出的表现与桌面端完全一致。

## 环境要求

* 装有 Docker Compose 的 Docker

仅此而已 - Web 应用在容器内编译，你的机器上无需安装 Flutter。

## 安装与运行

```bash
git clone https://github.com/hacan359/tonkatsu_box.git
cd tonkatsu_box
docker compose up -d --build
```

首次构建需要几分钟。随后访问：

```
http://<服务器IP>:8080
```

## 配置（可选）

把 `.env.example` 复制为 `.env`，与 `docker-compose.yml` 放在一起，按需取消注释。没有 `.env` 时一切使用默认值。

| 变量 | 默认值 | 作用 |
|------|--------|------|
| `TONKATSU_DATA_PATH` | `./data` | 宿主机上存放服务器全部数据的目录 |
| `TONKATSU_PORT` | `8080` | Web 界面监听的端口 |
| `PUID` / `PGID` | `1000` / `1000` | 数据目录中文件的属主 |
| `TONKATSU_KEY_*` | - | API 密钥，例如 `TONKATSU_KEY_TMDB` |

密钥也可以在应用内填写（**设置 → API 密钥**），它们保存在服务器的 `data/keys.json` 中。通过 `.env` 设置的密钥会覆盖 `keys.json`。

访问外部目录的是服务器而非你的浏览器：容器会附上真实凭据和正确的 user agent，因此没有任何密钥会进入浏览器标签页，也不会遇到 CORS 问题。

## 文件

| 路径 | 说明 |
|------|------|
| `.env` | 你的本地配置（不提交） |
| `data/tonkatsu_box.db` | 数据库 |
| `data/keys.json` | 应用内填写的 API 密钥 |
| `data/images/` | 封面缓存 |
| `data/snapshots/` | 迁移前自动创建的数据库快照 |

## 备份

在容器停止时复制 `data/` 目录，这就是完整备份。Web 界面里也有 **设置 → 备份**，会把可移植的归档下载到你当前浏览所用的设备上。参见 [[数据、同步与备份|Data-Sync-Backup-ZH]]。

## 更新

```bash
git pull
docker compose up -d --build
```

待执行的数据库迁移会在启动时运行；在此之前会先把旧数据库的快照保存到 `data/snapshots/`。

## HTTPS 与自定义域名（可选）

在前面加一层 Caddy 即可获得 `https://tonkatsu.box`、HTTP/2 以及 PWA 安装支持：

```bash
# .env：TONKATSU_DOMAIN=tonkatsu.box（默认），TONKATSU_PORT 保持 8080
docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d
```

1. 把域名指向服务器：在路由器 DNS 中添加记录，或在每台设备的 `hosts` 中写入 `<服务器IP> tonkatsu.box`。
2. 每台设备信任一次 Caddy 的本地根证书 - 文件位于 `data/caddy/caddy/pki/authorities/local/root.crt`（Windows：双击 → 安装证书 → 受信任的根证书颁发机构）。

不做这些普通 HTTP 也能正常工作 - Caddy 是附加项，而非必需。

## 浏览器中不可用的功能

以下功能需要桌面端或 Android 应用：

* **VGMaps**（需要 WebView2，仅 Windows）
* **Discord Rich Presence**
* **Kodi 同步**
* **手柄导航**
* **设备间局域网同步**
* **用户配置** - 服务器上只有一个库
* **自定义数据目录** - 改用 `TONKATSU_DATA_PATH`
* **收藏大图**

其余功能与桌面端一致。

## 说明

* Web 版没有账号和密码。请只在局域网内开放 - 不要暴露到公网。
* 浏览器端完全没有数据库：每一次读写都是对服务器的调用，因此两台设备不会出现数据不一致。
