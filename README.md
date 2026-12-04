# YUMI MUSIC TV · 更新源

安卓电视 / 机顶盒音乐播放器（Android 4.2+，包名 `yumi.music.tv`）。

本仓库只用于 **在线检查更新** 的托管，不存放源码：

- `update.json`：版本描述（versionCode / versionName / size / md5 / url / changelog）
- `YUMI-MUSIC-TV.apk`：对应版本安装包

客户端默认检查：

```
https://github.com/z915088581/yumi-music-tv/releases/latest/download/update.json
```

发布新版本时：打新 tag → 上传新 APK（文件名保持 `YUMI-MUSIC-TV.apk`）与新的 `update.json` → 设为 latest，旧版本客户端即可收到更新。

## 版本

| 版本 | 说明 |
| --- | --- |
| 1.0.1 | 新增在线检查更新、下载进度条、授权安装 |
| 1.0.0 | 首个 TV 版：五音源、跨源换源、遥控器全键 |
