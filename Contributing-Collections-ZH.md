# 贡献收藏

任何人都可以向 [tonkatsu-collections](https://github.com/hacan359/tonkatsu-collections) 仓库贡献预制的收藏。你的收藏将通过 [[浏览在线收藏|Browse-Collections-ZH]] 功能提供给所有 Tonkatsu Box 用户。

## 简单方式

1. 在 Tonkatsu Box 中构建你的收藏
2. 导出它（**菜单 > 导出**，轻量版选 `.xcoll`，完整版选 `.xcollx`）
3. Fork [tonkatsu-collections](https://github.com/hacan359/tonkatsu-collections) 仓库
4. 把文件放到正确的文件夹里（见下文）
5. 创建 Pull Request
6. CI 会自动校验你的文件
7. 合并完成！

## 收藏应放在哪里

| 类型 | 位置 |
|------|----------|
| 特定平台（所有 SNES 游戏、最佳 NES RPG） | `platforms/{platform}/your-collection.xcoll` |
| 电影 / 电视剧 / 动画 | `media/{type}/your-collection.xcoll` |
| 跨平台 / 混合媒体 | `curated/your-collection.xcoll` |

## 规则

1. **一个收藏 = 一个文件**，不要在一个 PR 中编辑多个收藏
2. **不要编辑 index.json**，它由 CI 自动生成
3. **使用正确的文件夹**，见上表
4. **文件名必须使用 kebab-case**，例如 `best-rpgs.xcoll`，而不是 `Best RPGs.xcoll`
5. **从 Tonkatsu Box 导出**，这样能保证格式有效

## 文件格式

两种格式都接受：

* **`.xcoll`**（轻量），只包含项目 ID 和元数据，文件体积小
* **`.xcollx`**（完整），包含封面图片和看板布局，导入时可离线使用

完整的文件规范见 [RCOLL_FORMAT.md](https://github.com/hacan359/tonkatsu_box/blob/main/docs/RCOLL_FORMAT.md)。

## 添加新平台

如果你的平台还没有文件夹：

1. 创建 `platforms/{platform-id}/`
2. 添加一个 `_platform.json` 文件：

```json
{
  "id": "platform-id",
  "name": "Full Platform Name",
  "shortName": "SHORT",
  "igdbId": 123
}
```

3. 添加你的 `.xcoll`/`.xcollx` 文件

在仓库的 [docs/IGDB_PLATFORMS.md](https://github.com/hacan359/tonkatsu-collections/blob/main/docs/IGDB_PLATFORMS.md) 中查找 IGDB 平台 ID。

## 添加新媒体类型

1. 创建 `media/{type-id}/`
2. 添加一个 `_media.json` 文件：

```json
{
  "id": "type-id",
  "name": "Type Name",
  "shortName": "Short",
  "source": "TMDB"
}
```

3. 添加你的 `.xcoll`/`.xcollx` 文件

## CI 校验

每个 Pull Request 都会被自动校验：

* 文件格式（必须是 XcollFile v2）
* 必填字段：`name`、`author`、`created`
* 每个项目必须有 `media_type` 和 `external_id`
* 无重复项目
* 文件名为 kebab-case
* ZIP 文件：检查路径穿越、大小限制和内容有效性

合并后，`index.json` 会自动重新生成。

## 收藏创意

* 某个特定年代的最佳游戏（80 年代、90 年代、2000 年代）
* 特定题材（银河恶魔城、清版射击、格斗游戏）
* 地区独占（仅日本、仅 PAL）
* 具备特定功能的游戏（合作、四人、连线电缆）
* 个人“最佳”清单
* 挑战合集（2026 年通关这 12 款游戏）
* 最佳科幻电影、恐怖电视剧、吉卜力工作室影片

## 有疑问？

在收藏仓库上开一个 [issue](https://github.com/hacan359/tonkatsu-collections/issues)。

## 另见

* [[浏览在线收藏|Browse-Collections-ZH]]，从应用中下载收藏
* [[导入 / 导出|Import-Export-ZH]]，导出你的收藏
