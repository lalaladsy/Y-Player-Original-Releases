# Y Player · 原包版更新通道

这个仓库只做两件事：

1. 存放 **原包版** APK（Releases）
2. 提供原包版应用内更新用的 `update.json`

- 原包版包名：`com.YellowGoose.BaiPiao`
- 正式版（`com.yplayer.app`）有独立仓库：[Y-Player-Releases](https://github.com/lalaladsy/Y-Player-Releases)
- 测试版不在此发布，应用内更新通道不会拉取

## update.json

```json
{
  "stable": {
    "version": "1.0.266",
    "versionCode": 743,
    "apkUrl": "…/Y-PLAYER-1.0.266-original.apk",
    "sha256": "…",
    "notes": "更新说明",
    "editions": [
      { "id": "original", "name": "原包版", "packageName": "com.YellowGoose.BaiPiao", "…": "…" }
    ]
  },
  "beta": { "…": "内部测试版，客户端不读取" }
}
```

- `versionCode` 必须大于用户当前安装版本才会提示更新
- `sha256` 可选；填了会在安装前校验，包不完整直接拒绝
- 客户端固定读 `stable`，测试版永远不会被推送
