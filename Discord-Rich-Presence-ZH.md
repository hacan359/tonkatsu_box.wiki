# Discord Rich Presence

在 Discord 状态中显示你当前正在查看的内容。仅限桌面端（Windows、Linux、macOS）。

## 两种模式

Discord Rich Presence 有两种工作模式：

1. **收藏模式**（默认）。显示你当前在应用中查看的项目。
2. **RetroAchievements 同步**。把你的 RA 活动推送到 Discord：游戏名称、游戏内状态、成就进度。

## 收藏模式

当你打开某个项目详情卡片时，Discord 状态会自动更新。状态会把项目自己的封面作为大图显示，游戏封面、电影海报或漫画封面，而 Tonkatsu Box 徽标则放在角落的小图标里。封面为本地文件的自定义项目会改为显示徽标：Discord 只能显示位于互联网上的图片。

### 游戏
```
Playing Final Fantasy VII
PS1 (1997) · 45/120 · Beaten
02:15 elapsed
```
关联到 RetroAchievements 的游戏会显示 RA 图标，并附带成就数量和奖章状态。

### 动画
```
Watching Attack on Titan
Episode 15 / 24
01:30 elapsed
```

### 电影
```
Watching Inception
Movie · 148 min (2010)
00:45 elapsed
```

### 电视剧
```
Watching Breaking Bad
S02E05
03:20 elapsed
```

### 漫画
```
Reading One Piece
Chapter 450 / 1100
00:15 elapsed
```

### 视觉小说
```
Reading Steins;Gate
Visual Novel (2009)
02:00 elapsed
```

## RetroAchievements 同步模式

启用后，应用每 30 秒检查一次你的 RetroAchievements 资料，并在 Discord 中显示你的模拟器活动：

```
Kingdom Hearts (PlayStation 2)
World: Agrabah | Sora • Donald • Goofy | Dalmatians 48/99 | Normal · 12/67
```

- **第 1 行**：游戏标题和平台（从 RA 游戏信息获取）
- **第 2 行**：来自模拟器的游戏内 Rich Presence 字符串，加上成就进度
- **大图**：Tonkatsu Box 徽标
- **小图**：RetroAchievements 图标

当模拟器未运行时，Discord 状态会自动清除。

当 RA 同步处于活动状态时，在应用中打开项目卡片**不会**覆盖 Discord 状态。RA 始终优先。

### 如何启用 RA 同步

1. 在 **设置 > API 密钥** 中填写你的 RetroAchievements 凭据
2. 在 **设置 > 外观** 中启用 **Discord Rich Presence**
3. 下方会出现一个新开关 **同步 RetroAchievements**。将其打开。

只有在 Discord Rich Presence 已开启且已设置 RA 凭据时，该开关才会出现。

## 如何启用

1. 打开**设置**
2. 滚动到**集成**部分
3. 打开 **Discord Rich Presence** 开关

该开关仅在桌面平台上可见。在 Android 上会被隐藏。

## 工作原理

- **收藏模式**：打开项目详情卡片时显示状态，离开时清除
- **RA 同步模式**：每 30 秒检查一次你的 RA 资料并更新状态
- 如果 Discord 未运行，则什么也不会发生，也不会报错
- 如果 Discord 在应用之后启动，它会自动重新连接
- 相同项目或相同的 RA 状态不会重复发送更新

## RetroAchievements 集成（收藏模式）

对于关联到 RetroAchievements 的游戏：

- 状态角落会出现小小的 **RA 图标**
- 显示成就进度：`45/120`
- 显示奖章状态：**Beaten** 或 **Mastered**
- 把鼠标悬停在 RA 图标上可看到奖章提示

![RA SYCN](https://github.com/user-attachments/assets/44ee0b2b-0415-4259-b067-73b4a0c301cb)

没有 RA 关联的游戏不显示小图标。

## 顶栏中的状态徽标

当 Discord Rich Presence 启用时，顶栏中会出现一个小小的 Discord 图标（仅限桌面端），位于搜索框和设置齿轮之间。

- **彩色**（Discord 蓝紫色）。已连接。
- **灰色**。未连接，Discord 可能未运行。
- **点击**可断开或重新连接。
- **悬停**会显示提示，说明当前状态以及 RA 同步是否开启。

这样你就能一眼看出 Discord 是否已连接，无需打开设置即可开关它。

## 要求

- Discord 必须运行在同一台电脑上。
- 应用在本地连接 Discord，这一过程无需联网。
- 你不需要在应用内登录 Discord，它会使用已在运行的客户端。
- RA 同步模式还需要在设置中保存 RetroAchievements 凭据。
