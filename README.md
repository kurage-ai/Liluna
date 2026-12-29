<p align="center">
  <img src="images/cover.jpg" alt="Liluna，安卓本地音乐播放器" width="100%">
</p>

<p align="center">
  <b>简体中文</b> · <a href="readme/README.zh-TW.md">繁體中文</a> · <a href="readme/README.en.md">English</a> · <a href="readme/README.ja.md">日本語</a> · <a href="readme/README.ko.md">한국어</a>
</p>

<p align="center">
  <b>Liluna 是一个安卓本地音乐播放器，播放你存在手机里的专辑和歌曲。</b><br>
  免费，没有广告，不收集任何数据。
</p>

<p align="center">
  <a href="#下载">下载</a> · <a href="#能做什么">能做什么</a> · <a href="#它没有什么">它没有什么</a> · <a href="#权限和隐私">权限和隐私</a> · <a href="https://github.com/kurage-ai/Liluna/issues/new/choose">反馈问题</a>
</p>

## 下载

**[下载 Liluna-0.1.0-beta.1.apk](https://github.com/kurage-ai/Liluna/releases/download/v0.1.0-beta.1/Liluna-0.1.0-beta.1.apk)**

打不开或者下载慢，就用[百度网盘](https://pan.baidu.com/s/10ntIFm6mQijEW4j_lKvPjw?pwd=vfsp)，提取码 `vfsp`。

这是第一个公测版。以后的版本也都放在 [Releases](https://github.com/kurage-ai/Liluna/releases) 和网盘里。

- 需要安卓 7.0 以上，64 位（arm64）手机
- 安装包约 29 MB
- 有新版本时直接盖着装，曲库、歌单和听歌记录都会保留

## 截图

<p align="center">
  <img src="images/players.jpg" alt="三种播放页：标准、沉浸封面、黑胶唱片" width="32%">
  <img src="images/lyrics.jpg" alt="逐字歌词" width="32%">
  <img src="images/pages.jpg" alt="主页、专辑、资料库" width="32%">
</p>
<p align="center">
  <img src="images/signal-path.jpg" alt="音频路径" width="32%">
  <img src="images/equalizer.jpg" alt="十段均衡器" width="32%">
  <img src="images/stats.jpg" alt="听歌统计" width="32%">
</p>
<p align="center">
  <img src="images/glass.jpg" alt="液态玻璃" width="32%">
  <img src="images/light-dark.jpg" alt="浅色和深色" width="32%">
  <img src="images/artists.jpg" alt="艺术家页" width="32%">
</p>

## 能做什么

**支持的格式**

- 无损：FLAC、ALAC、WAV、AIFF
- DSD：DSF、DFF、SACD ISO
- 有损：MP3、AAC、OGG、OPUS

DSD 会转成 88.2 或 176.4 kHz 的 PCM 播放。用 DST 压缩过的 DFF 和 SACD 镜像目前放不了。

**播放页和歌词**

- 三种播放页：标准、沉浸封面、会转的黑胶唱片，背景颜色取自封面
- 歌词逐字高亮，支持翻译；只有逐句时间的 .lrc 会自动估出每个字的时间
- 点一句就从那句开始放，歌词快了慢了可以单独调

**声音**

- 十段均衡器，±12 dB，直接拖曲线，也有现成的预设
- 音频路径：正在放的歌经过了哪些处理、有没有被系统重采样，都直接写出来
- ReplayGain 音量平衡，按歌曲或按专辑
- 无缝播放、淡入淡出、变速不变调、睡眠定时

**整理**

- 自动按专辑和艺术家整理，合作的歌会分别算到每个人名下
- 搜索支持拼音首字母，「晴天」打 qt 就能找到
- 改歌名、专辑名，换封面，排除不想看到的文件夹
- 歌单可以导入和导出 M3U，歌单、听歌记录和设置每周自动备份
- 听歌统计，可以看今天、7 天、本月、今年和全部

界面有简体中文、繁体中文、英语、日语和韩语。

## 它没有什么

- 没有在线曲库，不能搜歌、下歌，只放手机里已有的文件
- 不会联网找歌词，读的是内嵌歌词和同名的 .lrc 文件
- 不支持 APE、WV，也不支持 CUE 分轨
- 没有按文件夹浏览

## 权限和隐私

| 权限 | 用来做什么 | 必需 |
|---|---|---|
| 音乐和音频 | 扫描和播放手机里的音乐 | 是 |
| 所有文件访问 | 读 .lrc 歌词和 SACD 镜像，把改过的歌曲信息写回文件 | 否 |
| 通知 | 在通知栏和锁屏显示播放控制 | 否 |
| 后台不受限制 | 避免锁屏后系统中断播放 | 否 |

联网只用来找艺术家的照片（Apple Music、网易云音乐和 Deezer），只会发送艺术家的名字，可以在设置里关掉。听歌记录只存在手机里。

## 反馈

公测版肯定还有没发现的问题。遇到了请[在这里告诉我](https://github.com/kurage-ai/Liluna/issues/new/choose)，写上机型和系统版本，我找起来会快很多。

这里的内容所有人都能看到，请不要写手机号、邮箱这类个人信息。

## 说明

这个仓库只放说明和安装包，Liluna 不开放源代码。用到的第三方组件写在 App 的「关于 › 第三方许可」里。

截图里的专辑封面和艺术家照片，版权归各自的所有者。

设计与制作 · 海月藍 和 Claude
