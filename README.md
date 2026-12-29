# ColorOS Live Lyrics Bridge

<p align="center">
  <img src="GIF.gif" alt="ColorOS lock-screen lyrics demo" width="360">
</p>

## 简体中文

为 ColorOS / OPlus 原生锁屏与 AOD 歌词页面提供完整时间轴、逐字高亮、翻译、样式与兼容
增强。它不是悬浮窗；歌词界面仍由 SystemUI 绘制。

### v5.3.0

新增“标题显示歌词”设置：流体云卡片、控制中心媒体面板、锁屏与通知栏卡片的标题，可以分别选择显示当前歌词，还是显示歌名和歌手。三个开关默认开启，升级后显示效果不变；控制中心的开关从下一首歌起生效，锁屏歌词页不受影响。无需更新 Provider。可直接覆盖升级。

### v5.2.2

修复部分歌词行在锁屏上只占位置、不显示文字，例如开头的歌名和制作信息行、相隔很近的短句；中文、日文、韩语等逐字歌词的句中空格恢复显示。同期商店更新 11 个 Provider（10 个专属播放器与通用播放器 1.1.9），改为由同一份歌词生成原文、逐字和翻译。建议先更新 Bridge，再更新 Provider。可直接覆盖升级。

### v5.2.1

适配 ColorOS 17.0.2：系统界面插件重新混淆后，动态封面与锁屏歌词光晕随封面取色恢复工作；17.0.1 及更早的系统走与 5.2.0 相同的路径。修复 ColorOS 17 上酷我音乐沉浸卡片封面退回默认纯色，以及在锁屏卡片拖动进度后歌词消失、要暂停再继续才恢复的问题。启动日志保留每个 Hook 的安装记录。同期商店更新 11 个专属播放器 Provider，修复冷启动时偶发被系统插件包误判而整个 Provider 不生效。可直接覆盖升级。

### v5.2.0

修复网易云音乐等播放器开启蓝牙/车载/状态栏歌词时被误判为切歌、导致锁屏歌词与动态封面每句中断的问题（先看 media ID 与时长，再看文字）。播放中的逐字小偏差会在几秒内平滑对齐，不再保持到暂停或切歌。Provider 确认无词时立即撤下锁屏歌词（包括系统自己的逐行歌词），调试日志不再输出歌词正文。同期商店更新通用播放器 Provider 1.1.7（按播放器的歌词偏移与单首微调、恢复自动获取、歌词加载提速）。可直接覆盖升级。

### v5.1.3

修复部分设备更新到 5.1.2 后开机阶段 SystemUI 反复崩溃（`libdexkit.so` 中的 SIGABRT）：DexKit 升级到 2.3.0，修复其线程池在高负载下自我等待导致的中止。同期商店更新 QQ 音乐 Provider 1.2.4（修复 QQ 音乐 21.0 与部分歌曲翻译缺失）。可直接覆盖升级。

### v5.1.2

修复锁屏动态封面“时灵时不灵”：网易云开启蓝牙/车载歌词时动态封面播放几秒即被停掉、封面 Provider 被系统清理后不再出现等问题，连接与渲染失败会自动重试。商店新增“用其他应用安装”，已安装插件签名与商店不同时也可走下载安装流程。同期商店更新动态封面 Provider 1.0.7、椒盐音乐 1.1.4、通用播放器 1.1.6。可直接覆盖升级。

### v5.1.1

修复网易云音乐等播放器中，逐字歌词与系统显示歌词写法不同（例如逐字歌词把词替换为 `***`）时锁屏出现空白占位行、该行不显示的问题：系统歌词行改为按时间对齐绑定逐字行。本次没有 Provider 更新，可直接覆盖升级。

### v5.1.0

新增 TTML 对唱左右分侧、优化换行动效，并支持光锥 GO 的翻译按钮；首页增加捐赠入口。光锥 Provider 1.1.4 支持 TTML 与 GO，通用 Provider 1.1.5 新增酷狗、TTML 优先及歌词格式标签。Apple Music 官方来源需要订阅，付费账号的官方取词尚未进行设备验证。ColorOS 16 的新换行路径仍需设备验证。

### v5.0.0

大版本更新。Bridge 新增独立的管理应用（首页、商店、外观、状态四个标签，可隐藏的桌面图标与首次设置清单）和 Provider 商店：Provider 不再随 Bridge Release 附带，改为在商店中按各自版本安装和更新，目录与 APK 都经过签名校验，再交给系统安装器安装。商店显示每个 Provider 是否已在 LSPosed 中启用，专属 Provider 可在卡片上一键申请播放器作用域。状态页按功能显示是否生效及原因，并提供默认关闭的 60 秒短时诊断。自绘、字符上浮、封面取色和翻译按钮在多次出错时会单独暂停并回退到官方效果。Metrolist 不再提供专属 Provider，建议改用通用播放器 Provider。本版同时适配 ColorOS 17.0.1.x，修复部分机型歌词光晕随封面取色异常与字符上浮的高度限制，通用播放器 Provider 1.1.4 提升了歌词匹配准确性并修复已知问题。可直接覆盖升级。

### v4.5.4

锁屏歌词行位修复。方括号开头的歌词不再被系统原生解析吞掉——此前会让后续每句在原生列表与自绘模型之间相差一行，表现为先失去实时高光、随后当前行偏移到歌词区上边界；自绘的测量与文字匹配同时改为读取已提交的原生行绑定。网易云音乐 Provider 升至 1.2.2，对乱序或超出曲目时长的官方显示歌词回退到解码时间轴。其余 13 个歌词 Provider 与动态封面 Provider 1.0.6 内部版本不变，可直接覆盖升级。

### v4.5.3

realme UI7 锁屏歌词稳定性更新。修复切歌、展开歌词和亮屏时先短暂显示官方渲染的问题；修复设置页回执导致的
SystemUI 异常；适配 UI7 歌词行字段布局，修复字符上浮动画切换实时行时的整体下沉，并通过完整列表与真实绑定的统一交接消除切歌歌词残留。最终正式签名 RC4 已由用户确认测试通过、切换无残留。14 个歌词 Provider 与
动态封面 Provider 1.0.6 代码不变，可从 v4.5.2 直接覆盖升级。

### v4.5.2

Bridge 兼容与发布构建更新。同一 SystemUI / SystemUIPlugin 版本号不再当成同一份二进制；正式包启用 R8。14 个歌词 Provider 与动态封面 Provider 1.0.6 代码不变，可从 v4.5.1 直接覆盖升级。

- 跨机型封面：RUS 参数、沉浸式封面写入、C17 角色、封面色和 metadata 入口按唯一日志或类型定位，核对过的混淆字母只做回退。
- 正式 Bridge APK 使用 R8 压缩代码并收缩资源。`kotlin.coroutines.Continuation` 保留原名，避免封面流绑定被改名打断。

### v4.5.1

动态封面 Provider 升至 1.0.6；Bridge 与 14 个歌词 Provider 功能同 v4.5.0，可直接覆盖升级。

- 本地动态封面导入：在动态封面 Provider 的手动绑定页填写专辑名后导入自己的视频（1 秒至 2 分钟）。方形
  1080 以内的 SDR H.264 保留原画质，其余居中裁剪为方形并压缩到 1080、30 帧以内，按内容哈希私有保存，
  锁屏使用时不联网。
- 手动搜索改读所选市场的 Apple Music 网页专辑区，修复 US 等市场搜不到专辑；同名多版本新增“多个版本”
  状态，宽松档自动选择；修复《=》《÷ (Deluxe)》等符号名专辑无法绑定或互相串扰。

### v4.5.0

整合 v4.4.0 之后的 C17 Preview、C16 Artwork 与 C17 Artwork Preview / Preview1 / Preview2，可从
v4.4.0 或任一预览版直接覆盖升级。

- ColorOS 17 适配：插件 ClassLoader 工厂入口、沉浸式歌词行号/缩放中心/行模糊（PR #48）、官方字体
  变化后重新测量、酷我 C17 歌词保留（#46）、翻译按钮刷新、酷狗概念版歌词门禁、动作规则恢复。
- 动态封面（可选）：安装同一 Release 中的动态封面 Provider 1.0.5 并在 Bridge 中授权后，锁屏小封面、
  大封面与 C17 全屏镜像背景播放方形动态封面；Apple Music 与可选网易云来源并发查找、AM 优先；静态与
  动态封面柔和淡入淡出；新增 10–30 fps 帧率设置，调低更省电；可选播放时保持亮屏；手动绑定、缓存
  上限、脱敏诊断与商店连通性测试。
- 外观：C17 光晕跟随封面取色；修复英文单词从中间换行；普通逐行进度快速切句更稳。
- 锁屏流畅度：去掉逐帧锁屏状态跨进程查询与翻译按钮扫描卡顿，字符上浮绘制开销下降约 20%。
- Provider：全部版本号加一；13 个专属 Provider 不再显示桌面图标（更新后重启桌面旧图标才会消失）；
  通用播放器 Provider 1.1.2 修复 C17 加载失败，并放开除酷我外的官方播放器——**同一播放器只开一个
  Provider**，专属与通用二选一，同时开启会互相覆盖 `lyricInfo`。

### v4.4.0

- Provider 只追加 `lyricInfo`：LX、Poweramp、Apple Music、Metrolist、酷狗、网易云、QQ 音乐不再
  重建 metadata、不再重绘封面，锁屏与 AOD 封面与关闭模块时一致；KuWo 改用同一共享实现。
- 酷狗：切歌不再先闪官方渲染；歌词文件名与播放信息不一致的歌曲不再整首回落官方渲染；
  多歌手署名中的连字符名字不再被拆错；歌词开头不再出现空白占位行。
- 通用播放器 Provider 1.1.0：识别换曲时的撕裂 metadata；新增「进度粒度粗时自动逐行」；
  近期歌词补全 App 未运行期间的曲目。
- Bridge 行号时钟对齐：官方当前行与逐字填充共用同一平滑时钟，行边界不再回跳。

### v4.3.2

- 彻底根治状态栏与控制中心媒体卡片按钮错位：Bridge 永不修改 QS 规则表（args[1]），无论 QQ 音乐还是通用 Provider（SaltPlayer、LX 等）接入的播放器，控制中心按钮 100% 保持系统和播放器原生排版，绝不错位、不丢失关闭按钮。
- 翻译按钮锁屏态门禁与即时刷新：仅在锁屏状态下激活注入，解锁进入桌面瞬间自动平滑撤出；修复内部重绑机制复合 Key 传递，灭屏与解锁瞬间即时刷新，无需切歌或暂停。
- 收紧翻译按钮门禁：仅在播放器确实由 Provider 服务且当前曲目包含翻译时才允许展示翻译按钮，未适配播放器或无翻译歌曲严格保持 100% 原生。

### v4.3.1

- 修复 QQ 音乐媒体卡控制按钮错位：不再为该播放器强制 OPlus Rule0 或重新下发规则表，保留
  系统原生按钮行；翻译按钮继续通过收藏槽原地替换呈现。
- 翻译按钮接入增强：既无 `PlaybackState.CustomAction` 也无 OPlus heart 的播放器，由 Bridge 合成
  framework 同类型动作兜底，点击仍在 Bridge 内处理。
- 歌词时钟平滑：播放中小于 600 ms 的位置偏差按本地时钟修正处理，不再误判为跳变或回退。
- KuWo Provider 1.2.0 (3)：只往宿主 metadata 追加 `lyricInfo`，不再重建 metadata、不再改写
  封面通道（删除联网补封面与 240px 重绘），锁屏封面与歌词同时正确。
- 仍包含 v4.3.0 的字符上浮动画（默认关闭，幅度 0–200% 可调）；Bridge 继续只作用于
  `system` 和 `com.android.systemui`，不进入播放器进程、不创建额外 MediaSession。

### 使用条件

- 已 Root，并安装支持 **libxposed API 102** 的 LSPosed / LSP 管理器；建议 LSPosed 2.2.0+。
- 系统本身包含 ColorOS / OPlus 原生锁屏歌词页面。
- 5.0 在 ColorOS 17（PJZ110）上完成设备验收，SystemUI 16.99.12 / 17.99.02 的其他已知构建做了静态兼容核对；系统和播放器大版本更新可能需要重新适配。

### Provider 矩阵

| 播放器 | 额外模块 | 能力 |
|---|---|---|
| Salt Player | `Provider-Salt` | 逐字、翻译 |
| ConePlayer / GP / GO | `Provider-Cone` | 完整时间轴、翻译、TTML 对唱 |
| 酷我 | `Provider-KuWo` | 官方 payload 追加逐字/翻译 |
| LX / Walnut | `Provider-LX` | 逐字、翻译、蓝牙身份与封面兼容 |
| Poweramp | `Provider-Poweramp` | sidecar / 内嵌歌词、翻译 |
| 酷狗 / 概念版 | `Provider-KuGou` | 官方 payload 追加逐字/翻译 |
| QQ 音乐官方版 | `Provider-QQ` | QRC 逐字、翻译 |
| 网易云 / 荣耀 / 9.0.40 | `Provider-NetEase` | 官方追加或构造逐字/翻译 |
| Apple Music | `Provider-Apple` | TTML 逐字、翻译 |
| Spotify | `Provider-Spotify` | 逐行/逐字，不支持翻译 |
| 汽水音乐 | `Provider-QiShui` | TrackLyric / 缓存逐字、翻译 |
| 通用播放器 | `Provider-Universal` | 在设置 App 中选择目标播放器；system_server MediaSession 补全 |
| Readify AI | `Provider-Readify` | Readify 3.1.0 的事件驱动 TTS 句子窗口 |

### 通用播放器 Provider

`Provider-Universal 1.1.5 (7)` 为没有专属适配、但能创建 Android `MediaSession` 的播放器提供
受控的歌词补全。它只在 `system_server` 运行；用户必须在设置 App 中主动选择目标包，未选择的音乐、
视频和其他媒体 App 不会被观察或写入歌词。

安装后打开 **Universal Player Provider**，选择播放器并配置歌词来源、逐字、翻译、原始歌词和诊断。
它保留宿主 metadata，只向选中且活跃的会话附加标准 `MediaMetadata["lyricInfo"]`；Bridge 继续只在
`system` 与 `com.android.systemui` 中提供 SystemUI 外观、AOD 和翻译按钮增强。不要对同一播放器同时
使用专属 Provider 与通用 Provider。

使用通用 Provider 时关闭蓝牙歌词、车载歌词或其他会用当前歌词覆写媒体标题的功能，否则首曲匹配、
缓存与切歌识别可能不可靠。反馈时仅提供脱敏日志、目标包名和复现步骤，不要上传完整歌词、cookie、
token 或私人媒体路径。

### 安装与升级

1. 安装 `ColorOS-Live-Lyrics-Bridge-v5.3.0.apk`，Bridge 作用域只保留 `system` 与
   `com.android.systemui`。
2. 打开 Bridge，在“商店”中安装自己使用的 Provider；专属 Provider 可在卡片上申请作用域，
   在 LSPosed 中只勾选对应播放器；通用 Provider 在其设置 App 中选择目标播放器。
3. 不要让旧 Provider 与当前专属 Provider 同时 hook 一个播放器；通用 Provider 使用时关闭
   蓝牙歌词、车载歌词或其他会覆盖媒体标题的功能。
4. 重启播放器和 SystemUI；首次安装或改变 scope 后建议重启设备。

[3.8.x → 4.0 迁移指南](https://github.com/Andrea-lyz/ColorOS-Live-Lyrics-Bridge/blob/4.0/docs/4.0/MIGRATION-3.8-TO-4.0.zh-CN.md)

本项目不分发词幕 Provider。需要词幕时请从
[LyricProvider 原项目](https://github.com/tomakino/LyricProvider) 获取，并向原项目反馈
词幕显示/产品问题。

### 排错

出现问题时提供机型、ROM/SystemUI 版本、播放器版本、Bridge/Provider 版本、LSPosed
scope、复现步骤和脱敏日志。不要上传 token、cookie、完整私人歌词或个人媒体路径。

[源码与详细文档](https://github.com/Andrea-lyz/ColorOS-Live-Lyrics-Bridge) ·
[问题反馈](https://github.com/Andrea-lyz/ColorOS-Live-Lyrics-Bridge/issues)

---

## English

Enhances the native ColorOS / OPlus lock-screen and AOD lyric page with complete timelines,
word-by-word highlighting, translations, appearance controls, and compatibility handling. It is
not a floating overlay; SystemUI still owns the lyric surface.

### v5.3.0

Adds "Lyrics in media titles": choose separately for the Fluid Cloud card, the Control Center media panel, and the lock screen and notification card whether the title shows the current lyric or the song and artist. All three switches are on by default, so nothing changes after the update. The Control Center switch takes effect from the next song; the lock screen lyrics page is not affected. No Provider update is needed. Update in place.

### v5.2.2

Fixes some lyric rows that took up space on the lock screen but showed no text, such as title and credit rows at the start and short rows close together, and brings back missing spaces inside word-by-word rows, for example in Chinese, Japanese and Korean lyrics. Store updates in the same period: 11 Providers (10 dedicated player Providers and Universal Player Provider 1.1.9) now build the lyric, word timing and translation from one source. Update Bridge first, then the Providers. Update in place.

### v5.2.1

Adapts to ColorOS 17.0.2: after the SystemUI plugin was re-obfuscated, animated artwork and the cover-colored lock-screen lyric glow work again; ColorOS 17.0.1 and earlier take the same path as 5.2.0. Fixes, on ColorOS 17, the KuWo Music immersive card falling back to a plain default cover, and lyrics disappearing after a seek on the lock-screen card until pause and resume. Startup logs keep one install line per hook. Store updates in the same period: 11 dedicated player Providers, fixing a cold-start race where a system plugin package made the whole Provider unload. Update in place.

### v5.2.0

Fixes lock-screen lyrics and animated artwork breaking on every line when a player such as NetEase Cloud Music has Bluetooth, car or status-bar lyrics on and was taken for a track change (the media ID and duration are now checked before the text). Small word-timing drifts during playback now converge smoothly within seconds instead of lasting until a pause or skip. A Provider's confirmed "no lyric" removes the lock-screen lyric at once, including the system's own line lyrics, and debug logs no longer contain lyric text. Store update in the same period: Universal Player Provider 1.1.7 (per-player lyric offset and per-song fine-tune, restore automatic lyrics, faster lyric loading). Update in place.

### v5.1.3

Fixes repeated SystemUI crashes during boot on some devices after updating to 5.1.2 (SIGABRT in `libdexkit.so`): DexKit is updated to 2.3.0, which fixes a thread pool joining itself under load. Store update in the same period: QQ Music Provider 1.2.4 (missing translations on QQ Music 21.0 and on some songs). Update in place.

### v5.1.2

Fixes lock-screen motion covers that came and went: with NetEase Bluetooth/car lyrics on, a playing motion cover stopped after a few seconds, and after the system stopped the artwork Provider the cover did not return. Connection and render failures now retry automatically. The Store adds "install with another app", and a plugin signed differently from the store version can still go through the download-and-install flow. Store updates in the same period: Dynamic Artwork Provider 1.0.7, Salt 1.1.4, Universal 1.1.6. Update in place.

### v5.1.1

Fixes a blank placeholder row on the lock screen when the word-timed lyric and the system display lyric spell a line differently (for example NetEase censoring a word as `***`): system lyric rows now bind to the time-aligned word-timed line. No Provider updates; update in place.

### v5.1.0

Adds TTML duet sides, smoother line changes, the 光锥 GO translation button and a donation card on Home. Cone Provider 1.1.4 adds TTML and GO support; Universal Provider 1.1.5 adds KuGou, TTML-first and lyric-format labels. The official Apple Music source needs a subscription and has not yet been device-verified with a subscribed account. The new ColorOS 16 line-change path also awaits device verification.

### v5.0.0

A major update. The Bridge gains its own management app (Home, Store, Appearance and Status tabs, a launcher icon that can be hidden, and a first-run setup checklist) and a Provider store: Providers no longer ship inside the Bridge Release but are installed and updated from the store at their own versions, with the catalog and every APK signature-checked before the system installer takes over. The store shows whether each Provider is enabled in LSPosed, and dedicated Providers can request their player scope from their card. The Status tab shows per feature whether it is in effect and why, with an optional 60-second diagnostic session (off by default). Custom drawing, character lift, cover colour and the translation button pause on their own after repeated failures and fall back to the official look. Metrolist no longer has a dedicated Provider; the Universal Player Provider is the suggested replacement. This release also adapts to ColorOS 17.0.1.x, fixes the lyric glow following the cover colour incorrectly on some devices and a character-lift height cap, and Universal Player Provider 1.1.4 matches lyrics more accurately and fixes known issues. Update in place.

### v4.5.4

A lock-screen lyric row-alignment fix. A bracket-prefixed lyric is no longer consumed by the vendor's native parser, which previously shifted every later line by one between the native list and the custom model: the following line lost its live highlight and the live row drifted to the top edge of the lyric area. Custom measurement and matching now read the committed native row binding. The NetEase Provider moves to 1.2.2 and falls back to the decoded timeline for out-of-order or out-of-track display lyrics. The other 13 lyric Providers and Dynamic Artwork Provider 1.0.6 keep their internal versions; update in place.

### v4.5.3

A lock-screen lyric stability update: fixes the brief official-renderer flash on realme UI7 track changes, lyric expansion and screen wake; settings-receipt exceptions; UI7 row layout; and the character float-up dip. Complete native-list and real-binding handoffs prevent isolated outgoing lyric rows, and host-signature discovery keeps the release R8 renderer active. The user accepted the final signed RC4 with satisfactory track transitions and no lyric residue. The 14 lyric Providers and Dynamic Artwork Provider 1.0.6 are unchanged; update in place from v4.5.2.

### v4.5.2

A Bridge compatibility and release-build update. Identical SystemUI / SystemUIPlugin version numbers are no longer treated as the same binary, and the release APK is shrunk with R8. The 14 lyric Providers and Dynamic Artwork Provider 1.0.6 are unchanged. Update in place from v4.5.1.

- Cross-device covers: RUS parameters, the immersive album writer, C17 roles, cover color, and the metadata entry are located from unique logs or types. Reviewed obfuscated letters are only a fallback.
- The release Bridge APK minifies code and shrinks resources with R8. `kotlin.coroutines.Continuation` keeps its original name so cover-flow binding is not broken by renaming.

### v4.5.1

Dynamic Artwork Provider moves to 1.0.6; Bridge and the 14 lyric Providers behave as in v4.5.0 and update
in place.

- Local motion-cover import: on the Dynamic Artwork Provider's manual binding page, enter the album name and
  import your own video (1 second to 2 minutes). A square SDR H.264 up to 1080 keeps its original picture;
  anything else is centre-cropped and compressed to 1080 and 30 fps, kept privately by content hash, and
  used on the lock screen without going online.
- Manual search reads the selected storefront's Apple Music album shelf, fixing albums missing from US and
  similar searches; same-titled editions get a "Several editions" status with an automatic pick at Loose;
  symbol-named albums such as "=" and "÷ (Deluxe)" bind and stay apart.

### v4.5.0

Folds the C17 Preview, C16 Artwork, and C17 Artwork Preview / Preview1 / Preview2 released after v4.4.0
into a stable release; update in place from v4.4.0 or any preview.

- ColorOS 17 support: plugin ClassLoader factory entry, immersive row index / scale pivot / row blur
  (PR #48), re-measuring on official typeface changes, KuWo C17 lyric retention (#46), translation-button
  refresh, the KuGou Lite lyric gate, and action-rule restoration.
- Dynamic artwork (optional): install Dynamic Artwork Provider 1.0.5 from the same Release and authorize
  it in Bridge to play square motion covers on the small and large lock-screen covers and the C17
  mirrored full-screen background; concurrent Apple Music and optional NetEase lookup with AM priority;
  soft static/motion cross-fades; a new 10–30 fps frame-rate setting (lower saves battery); optional
  keep-awake; manual binding, cache limit, redacted diagnostics, and a storefront reachability test.
- Appearance: C17 glow can follow the artwork color; English words no longer break mid-word; smoother
  fast line changes with line-timed progress.
- Lock-screen smoothness: no per-frame cross-process keyguard query, no translation-scan stalls, and
  about 20% cheaper character float-up drawing.
- Providers: every version moves up by one; the 13 dedicated Providers no longer show a home-screen
  icon (the old icon disappears after a launcher restart); Universal Player Provider 1.1.2 fixes the C17
  load failure and opens the official players except KuWo — **enable only one Provider per player**,
  dedicated or Universal, as both write `lyricInfo` and overwrite each other.

### v4.4.0

- Append-only `lyricInfo`: the LX, Poweramp, Apple Music, Metrolist, KuGou, NetEase, and QQ Music
  Providers no longer rebuild metadata or redraw artwork, so lock-screen and AOD artwork matches the
  module-disabled state; KuWo moves onto the same shared implementation.
- KuGou: no official-renderer flash on track switch, no whole-song fallback when the lyric file name
  disagrees with the playing metadata, correct titles for hyphenated names in multi-artist credits,
  and no empty row at the start of the lyrics.
- Universal Player Provider 1.1.0: torn-metadata detection on track switch, the new
  **Line lyrics for coarse clocks** setting, and recent-lyrics backfill for tracks played while the
  app was not running.
- Bridge line clock alignment: the official current row and the word fill share one smooth clock,
  so line boundaries no longer jump back.

### v4.3.0

- The 12 dedicated Providers, Universal Player Provider, and Readify TTS Provider continue to use
  libxposed API 102 and static scope. Universal Provider enriches standard `lyricInfo` from
  `system_server` for user-selected apps.
- An optional Salt Player-style character float-up effect moves unsung graphemes below the baseline
  and returns them along a cosine step as the reveal front passes; it stays synchronized with the
  existing word reveal, feather, and glow.
- **Character float amount** supports 0–200%. Ordinary LRC-style lyrics receive the same whole-line
  front when **Line-timed lyric progress** is enabled.
- Wrapped multi-segment rows now sum revealed advances for one continuous front. A lift draw failure
  safely falls back and emits a `CHAR_LIFT_UNAVAILABLE` diagnostic.
- Bridge remains limited to `system` and `com.android.systemui`; no player-process Bridge hook,
  additional MediaSession, or legacy private lyric transport is restored.

### Requirements

- Root and an LSPosed/LSP manager with **libxposed API 102** support; LSPosed 2.2.0+ is recommended.
- A ColorOS/OPlus ROM that already includes the native lock-screen lyric page.
- 5.0 is device-accepted on ColorOS 17 (PJZ110), with static compatibility checks for other known SystemUI 16.99.12 / 17.99.02 builds; major system/player updates can require renewed support.

### Provider matrix

Salt, Cone/GP/GO, KuWo, LX/Walnut, Poweramp, KuGou/Concept, QQ Music, NetEase/Honor/
modified 9.0.40, Apple Music, Spotify, QiShui, Universal Player, and Readify AI are separate Provider
apps, installed and updated from the Bridge store. Universal Player selects its target apps in its settings UI and runs from `system_server`.

### Universal Player Provider

`Provider-Universal 1.1.5 (7)` supplies controlled lyric enrichment for players without a dedicated
adapter that still create an Android `MediaSession`. It runs only in `system_server`; users explicitly
select target packages in its settings UI, while unselected music, video, and other media apps are
not observed or written with lyrics.

Open **Universal Player Provider** after installation to select players and configure lyric sources,
word timing, translations, raw lyrics, and diagnostics. It preserves host metadata and appends only
standard `MediaMetadata["lyricInfo"]` to a selected active session. Bridge remains limited to `system`
and `com.android.systemui` for SystemUI styling, AOD, and translation controls. Do not enable a
dedicated Provider and Universal Provider for the same player.

Disable Bluetooth, car-lyrics, or similar features that overwrite media titles with current lyric
lines while using Universal Provider; otherwise first-track matching, caching, and track-change
recognition can be unreliable. Reports should contain sanitized logs, the selected package, and
reproduction steps, never complete lyrics, cookies, tokens, or personal media paths.

### Install and upgrade

1. Install `ColorOS-Live-Lyrics-Bridge-v5.3.0.apk`; keep only `system` and
   `com.android.systemui` in Bridge scope.
2. Open the Bridge and install your Provider from the **Store**. A dedicated Provider can request its
   scope from its card (select only its player in LSPosed); Universal Provider selects target apps in its UI.
3. Do not let an old Provider and the current dedicated Provider hook the same player. Disable Bluetooth,
   car-lyrics, or similar media-title-overwrite features while using Universal Provider.
4. Restart the player and SystemUI; reboot after the first install or a scope change.

[3.8.x → 4.0 migration guide](https://github.com/Andrea-lyz/ColorOS-Live-Lyrics-Bridge/blob/4.0/docs/4.0/MIGRATION-3.8-TO-4.0.md)

Lyricon Providers are distributed by the
[original LyricProvider project](https://github.com/tomakino/LyricProvider). Report Lyricon
display/product issues there.

For a useful issue, include device/ROM/SystemUI/player versions, Bridge/Provider versions and
scopes, reproduction steps, and sanitized logs. Never upload tokens, cookies, complete private
lyrics, or personal media paths.

[Source and documentation](https://github.com/Andrea-lyz/ColorOS-Live-Lyrics-Bridge) ·
[Report an issue](https://github.com/Andrea-lyz/ColorOS-Live-Lyrics-Bridge/issues)

### Support

<p align="center">
  <img src="PY_QR.png" alt="WeChat and Alipay support QR code" width="600" height="400">
</p>

### 致谢 / Acknowledgements

感谢 [Lyrico](https://github.com/Replica0110/Lyrico) 与
[Lyrico-Plugins](https://github.com/Replica0110/Lyrico-Plugins) 在本地音乐元数据、歌词管理和
插件化歌词源方面提供的开源工作与启发。 Thanks to Lyrico and Lyrico-Plugins for their open-source
work and inspiration around local music metadata, lyric management, and plugin-based lyric sources.
