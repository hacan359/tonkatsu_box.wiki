# Kodi 同步

通过本地网络把你的 Kodi 电影库同步到 Tonkatsu Box。电影会与 TMDB 进行匹配，并跟踪观看状态、评分和元数据。

## 会同步哪些内容

| Kodi 数据 | Tonkatsu Box |
|-----------|-------------|
| VideoLibrary 中的电影 | 匹配到 TMDB 的电影 |
| TMDB ID / IMDB ID | 用于匹配 |
| 观看状态（已观看） | 状态“已完成” |
| 部分观看 | 状态“进行中” |
| 未观看 | 状态“计划中” |
| 用户评分（1-10） | 保存为评分 |
| 最后播放日期 | 保存为最后播放日期 |
| 电影合集 | 可选的子收藏（例如“Harry Potter Collection (kodi)”） |
| 元数据 | 保存为用户备注 |

## 要求

* **已在网络上启用远程控制的 Kodi**。两台设备必须在同一 Wi-Fi 或局域网中。
* **TMDB API 密钥**，用于匹配电影。[[设置 TMDB|API-Keys-Setup-ZH]]

## 如何设置 Kodi

在 Kodi 中启用远程控制，以便 Tonkatsu Box 能够连接：

1. 打开 Kodi
2. 进入 **Settings > Services > Control**
3. 启用 **"Allow remote control via HTTP"**
4. 记下**端口**（默认：8080）
5. 可选：设置**用户名**和**密码**

## 如何查找 Kodi 的 IP 地址

你需要运行 Kodi 的设备的本地 IP。两台设备（Kodi 和 Tonkatsu Box）必须在同一 Wi-Fi 或局域网中。

**方法 1，在 Kodi 内查看：**
1. 进入 **Settings > System Information > Network**
2. 屏幕上会显示 **IP address**（例如 `192.168.1.105`）

**方法 2，在 Kodi 设备本机上查看：**
* **Windows：** 打开命令提示符 → 输入 `ipconfig` → 在你的 Wi-Fi 或以太网适配器下查看 **IPv4 Address**
* **Linux：** 打开终端 → 输入 `ip a` 或 `hostname -I`
* **Android（电视盒子上的 Kodi）：** Settings > Network > Wi-Fi > 点击已连接的网络 → IP 地址
* **macOS：** System Preferences > Network → 会显示活动连接的 IP

> **提示：** IP 通常形如 `192.168.x.x` 或 `10.0.x.x`。如果你从手机连接，请确保它与 Kodi 在同一 Wi-Fi 网络中，而不是在移动数据上。

## 如何设置同步

1. 在 Tonkatsu Box 中：进入 **设置 > 集成 > Kodi**
2. 输入 **Host**，即上面找到的 IP 地址（例如 `192.168.1.105`）
3. 输入 **Port**（默认：`8080`）
4. 输入 **Username** 和 **Password**（如果在 Kodi 中设置过）
5. 点击 **Test connection** 验证连接是否正常
6. 选择目标收藏：
   * **Create new collection**，为 Kodi 电影新建一个收藏
   * **Use existing collection**，从下拉菜单中选择
7. 配置同步选项：
   * **Sync interval**，应用检查 Kodi 变化的频率
   * **Sub-collections**，开关此项以根据 Kodi 电影合集创建子收藏
   * **Import ratings**，开关此项以同步 Kodi 评分（1-10 制）
8. 打开**同步开关**开始同步

## 同步如何工作

Tonkatsu Box 会按选定的间隔检查你的 Kodi 库：

1. 从 Kodi 读取电影列表。
2. 通过 Kodi 中存储的 TMDB ID 把每部电影匹配到 TMDB。
3. 如果没有 TMDB ID，则回退到 IMDB ID。
4. 把匹配到的电影添加到所选收藏。
5. 更新观看状态、评分、最后播放日期和备注。

## 首次同步与后续同步

* **首次同步**会用来自 Kodi 的所有电影填充目标收藏
* **后续同步**会更新现有项目，观看状态、评分、最后播放日期和备注都会用 Kodi 的最新数据刷新

## 子收藏

当启用子收藏选项时：

* Kodi 电影合集（例如“Harry Potter”“The Lord of the Rings”）会作为独立的子收藏创建
* 子收藏名称会带有“(kodi)”后缀以示区分
* 属于某个合集的电影会同时出现在主收藏和它的子收藏中

## 评分

当启用导入评分选项时：

* Kodi 用户评分（1-10 制）会同步到 Tonkatsu Box
* 评分始终会被覆盖，以 Kodi 的最新评分为准
* 如果你想在 Tonkatsu Box 中手动管理评分，请关闭此选项

## 顶栏中的状态徽标

当 Kodi 同步已配置并启用时，顶栏中会出现一个小小的 Kodi 图标（仅限桌面端），位于搜索框和设置齿轮之间。

- **彩色**（Kodi 蓝），同步计时器正在运行
- **灰色**，同步已停止
- **闪烁**，此刻正在进行一次同步周期
- **点击**可切换：停止同步计时器或重新启动它
- **悬停**可查看显示当前状态的提示

这样你就能快速看出 Kodi 同步是否处于活动状态，并在无需打开设置的情况下暂停或恢复它。

## 自动停止

如果目标收藏从 Tonkatsu Box 中被删除，Kodi 同步会自动停止。在设置中选择新的目标收藏即可重新启用同步。

## 提示

* 确保 Kodi 和 Tonkatsu Box 在同一本地网络中
* 启用同步前先用 **Test connection**，以便尽早发现配置问题
* 你可以随时更改目标收藏，下一次同步就会使用新的收藏
* 子收藏是一种便捷方式，无需手动分类即可让电影系列保持整齐
* 如果某次同步周期中无法连接到 Kodi，服务会在下一个间隔重试
