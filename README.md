# foxfm-online-source

FoxFm iOS app 的「在线源插件」分发载体。FoxFm 基座默认**不内置**此插件;用户在 app 内触发"升级"时,`PluginManager` 从本仓的 **Releases** 拉取并校验后装载(on-device JavaScriptCore 运行)。

## 当前内容(v1.0.0)

- `lxsource.kw.bundle.js` —— 酷我(kw)**搜索 / 歌词 / 歌曲信息** 的单文件 IIFE bundle。
- `plugin.json` —— 清单(`id` / `version` / `minAppVersion` / `entry` / `sha256` / `sources`)。

> ⚠️ **不含播放源(musicUrl 自定义源)。** 装上后可搜歌、显示歌词;点播放因无取流源会优雅回落到电台/本地。播放源由用户后续自备。

## 来源与许可

JS 逻辑衍生自 [lyswhut/lx-music-desktop](https://github.com/lyswhut/lx-music-desktop)(Apache-2.0)的 `musicSdk/kw`,经裁剪 + shim 适配为裸 JavaScriptCore 运行。仅供个人 / 研究用途。

## 消费方

FoxFm `PluginDownloader` GET:
```
<repo>/releases/latest/download/plugin.json
<repo>/releases/latest/download/lxsource.kw.bundle.js
```
校验 `sha256.entry` 后原子安装到 `Application Support/Plugins/online-source/`。
