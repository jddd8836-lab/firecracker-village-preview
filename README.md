# 年味小村·放炮模拟器 预览分片仓库

游戏入口（不变）：https://lihaha-firecracker-preview.litepage.site

- `manifest.json`：当前最新版清单（version + core/bg 分片文件名），入口页打开时自动拉取。
- `pack-*.bin.b64.txt`：游戏分片（gzip 包切分后 base64 文本），文件名带版本+hash、不可变；旧分片不要删除，入口页回退逻辑可能用到。
- 发布新版：打包生成新分片与新 manifest → 一起推到 main → 刷新 jsDelivr 缓存并校验 manifest 可达 → 完事。入口页（Litehost）不用再改，用户打开原链接自动是最新版。
