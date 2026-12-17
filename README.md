# 小鸡辅助更新包 CDN 分发

配合 jsDelivr 加速 GitHub Release 更新包下载。每个版本一个 git tag，tag 下存放该版本的全量精简包与增量三件套。

URL 格式：
- 精简全量包：`https://cdn.jsdelivr.net/gh/bin-g-ice/xiaoji-cdn@vX.Y.Z/xiaoji_vX.Y.Z_win64.zip`
- 清单：`https://cdn.jsdelivr.net/gh/bin-g-ice/xiaoji-cdn@vX.Y.Z/manifest_vX.Y.Z.json`

单文件需 < 20MB（jsDelivr 限制），全量包为「exe + 变化文件」精简包，非 170MB 完整包。
