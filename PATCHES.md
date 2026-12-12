# 补丁说明 v1.0.47 → v1.0.57

这批改动基于 **v1.0.46 官方包 apktool 反编译**（无源码），全部为 smali 层定点修改，逐版可叠加。
每个版本的 APK 已发布在 fork 的 Releases（tag `v1.0.47` ~ `v1.0.57`），文件名统一为 `YUMI-MUSIC-TV-<version>.apk`。

> 所有修改均未改动包名、签名逻辑与更新检查地址；签名使用自建 keystore，与原包不同，**用户从 1.0.8 升级到这批包需先卸载**。

---

## 1.0.49 快进直接跳片尾（已真机验证）

**文件**：`smali/yumi/music/tv/Mp3Player.smali`

**现象**：单击右键快进 20 秒，界面直接跳到片尾并切歌。日志显示 `seek 目标超尾，钳制 5689901 → 4350125`，而整首文件只有 4.4MB。

**根因**：毫秒 → 字节的码率换算常数写错。

```smali
# 修改前（两处）
mul-int/lit16 v6, v6, 0x1f40    # × 8000，配合后续 /8 等于 bitrate × 1000
# 修改后
mul-int/lit16 v6, v6, 0x3e8     # × 1000，配合 /8 得到 bitrate × 1000 / 8（字节/秒）
```

需要改两处：第 214 行附近的默认码率分支、第 5294 行附近的帧头解析分支。

**结果**：128kbps 从 128000 B/s 修正为 16000 B/s，44 秒算出 670020 字节，落在文件内；日志变为 `seek 重启播放链 target=41860 byte=670020`，进度 00:18 → 00:42 正常。

---

## 1.0.50 长按暂停会自动换源（已真机验证）

**文件**：`smali/yumi/music/tv/PlayerScene.smali`（`preKey` 方法）

**现象**：播放页长按暂停/播放键，歌曲自动重载并换源，本来能听的换完就废了。

**根因**：确定键（键码 0x42 / 0x17）的 `repeatCount >= 6` 被当成"长按换源"，而暂停按钮同样走确定键。

```smali
# 修改前
const/4 v1, 0x6
# 修改后（等于禁用该分支）
const/16 v1, 0x7fff
```

同时把长按快进阈值 `const/4 v6, 0x4` 改为 `const/16 v6, 0xc`，步长 `0x4e20`（20s）改为 `0x2710`（10s），toast 文案同步改成 10 秒。

---

## 1.0.51 / 1.0.52 TV 键盘弹出即被收回

**文件**：`smali/yumi/music/tv/SearchScene$10.smali`、`SearchScene.smali`

**现象**：小米键盘 TV 版弹出后立刻收起，提示"本机没有可用的系统键盘，请用屏幕键盘打拼音"。

**根因**：`showSystemInput` 在 200ms 后用 `postDelayed` 挂了一个检测 Runnable，用 60px 阈值判断键盘是否真的展开，没展开就判定失败并收起。TV 版输入法冷启动慢于 200ms，必然误判。

**修法**：
- 1.0.51：检测阈值 `const/16 v2, 0x3c`（60px）改为 `0x7fff`；实测仍会被收回
- 1.0.52：直接在 `SearchScene$10.run()` 开头插入 `return-void` 整段置空；同时把唤起延时的 `const-wide/16 v3, 0xc8`（200ms）改为 `0x320`（800ms）

---

## 1.0.53 搜索后焦点错位

**文件**：`smali/yumi/music/tv/SearchScene.smali`（`submitIme` 方法）

**现象**：搜索完成、按确定提交后，遥控器焦点跳到结果列表第一首，必须先播放才能用上下左右。

**根因**：`if (songs.size() > 0) focus.setActive(results, 0)`。

**修法**：把该处的 `->results:Lyumi/music/tv/Focus$Zone;` 改为 `->input:Lyumi/music/tv/Focus$Zone;`，焦点回到搜索框。

焦点网络（`build()` 中建立）：`input.down → kb`、`kb.right → hot`、`hot.down → results`、`results.up → hot`、`results.left → kb`、`input.right → mode`、`mode.right → hot`、`mode.down → kb`。

---

## 1.0.54 酷我源整体绕过

**文件**：`smali/yumi/music/tv/Gray.smali`（`resolve` 方法）

**背景**：实测酷我对第三方接口返回兜底假音频。

```bash
curl 'https://antiserver.kuwo.cn/anti.s?type=convert_url&format=mp3&rid=MUSIC_311127589&response=url'
curl 'https://antiserver.kuwo.cn/anti.s?type=convert_url&format=mp3&rid=MUSIC_125802&response=url'
# 三个完全不同的 rid，返回同一个文件：
# .../nf/resource/n1/69/32/588957081.mp3
```

同时在歌单接口里 `total: 211` 但 `validtotal: 0`。

**修法**：在 `resolve()` 的 `if-nez v5, :cond_2` 之后插入 source 判断，`source == "kuwo"` 时直接跳过 `SourceHub.playDirect` 与缓存，直奔 candidates 跨源搜索。

```smali
iget-object v11, p0, Lyumi/music/tv/model/Song;->source:Ljava/lang/String;
const-string v12, "kuwo"
invoke-virtual {v11, v12}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
move-result v11
if-nez v11, :cond_2
```

---

## 1.0.47 导入歌单解析（配合 1.0.54 使用）

**文件**：`smali/yumi/music/tv/ImportParser.smali`

歌单接口 URL 追加 `&pcmp4=1&vipver=MUSIC_9.1.1.2`，否则部分歌单返回空列表。
`kuwo(long)` 方法解析字段：`id`（纯数字 rid）、`name`、`artist`、`album`、`duration`（**字符串秒**，用 `optDouble` 解析）、`albumpic`。

---

## 1.0.55 ~ 1.0.57 原唱判定的尝试与回滚

**问题**：搜索结果歌名、歌手都对，播放出来是翻唱。

**1.0.55 尝试**：`Gray.score()` 里时长差超过 10 秒直接判 0 分淘汰，候选阈值提到 52 分，`aliveBonus()` 把千千/五音/酷我的加成归零。

**1.0.56 结果（失败）**：候选被过度淘汰，列表变空后播放链反复重建，表现为一秒卡一下、声音变调。**该版本已标记为不可用。**

**1.0.57 处理**：用 v1.0.46 原始包解出的 `Gray.smali` **整文件覆盖还原**，评分逻辑回到原厂状态（歌名等同 60 分、包含 36 分；歌手 +26 / -18；时长差超 120 秒 -24），仅保留 `ok()` 的假链排除。

```smali
# Gray.ok()：只有 http 开头且不含下列片段的才算有效直链
const-string v1, "m.kuwo.cn"
const-string v1, "/newh5"
const-string v1, "/download"
const-string v1, "kuwo.cn/client"
```

> **结论：原唱问题目前未解决，不建议按 1.0.55 的思路走。** 下一步方向是在候选阶段做**排除**（剔除带括号的改版、翻唱关键词），而不动评分，避免再次出现候选全空。

---

## 已知未解决

1. **原唱判定** —— 见上，候选评分不能用作淘汰条件。
2. **部分歌曲变速 0.5 / 0.3 倍并伴随卡顿** —— `Mp3Player` 解析 MP3 帧头时未读 MPEG version 位：采样率表按 `{44100, 48000, 32000, 22050}` 直接按下标取值，`index == 3` 时强制 22050，MPEG2 / MPEG2.5 与 AAC 流会被配错 `MediaCodec` 采样率，需要按 version 位重新换算。
3. 上述 1.0.51 ~ 1.0.57 版本除 1.0.49 / 1.0.50 外均**未经真机完整验证**。

---

## 如何取舍

如果要合并，建议顺序：**1.0.49（快进）→ 1.0.50（长按换源）→ 1.0.53（焦点）→ 1.0.52（键盘）→ 1.0.54 + 1.0.47（酷我）**，这五组彼此独立、可单独 cherry-pick。
1.0.55 ~ 1.0.56 请跳过，1.0.57 就是"1.0.46 + 前五组修复"的干净状态。