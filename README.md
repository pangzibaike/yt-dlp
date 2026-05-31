# yt-dlp Downloader (BAT Edition)

一个基于 yt-dlp 的 Windows 批处理脚本。

无需记忆复杂命令。

无需手动输入一长串参数。

双击运行，输入链接，选择格式，即可开始下载。

---

## 功能特点

✔ 自动创建视频目录

✔ 自动显示可用视频格式

✔ 手动选择 Format ID

✔ 自动下载最佳音频

✔ 自动合并音视频

✔ 自动保存封面图片

✔ 自动保存视频简介

✔ 自动使用 MKV 封装格式

✔ 自动按日期+标题命名

---

## 使用效果

运行脚本后：

```text
请输入视频链接：
https://www.youtube.com/watch?v=xxxxxxxx

======== 可用格式 ========

137  mp4  1080p
136  mp4   720p
135  mp4   480p

视频 format_id：
137

开始下载...
```

下载完成后：

```text
video/
├── 20260531_Video Title.mkv
├── 20260531_Video Title.jpg
└── 20260531_Video Title.description
```

---

## 环境要求

### 1. yt-dlp

下载：

https://github.com/yt-dlp/yt-dlp/releases

将 `yt-dlp.exe` 放到脚本目录即可。

---

### 2. FFmpeg

yt-dlp 合并音视频需要 FFmpeg。

下载：

https://ffmpeg.org/download.html

确保：

```text
ffmpeg.exe
ffprobe.exe
```

能够被系统识别。

---

### 3. Node.js

部分 YouTube 视频需要：

```bash
--js-runtimes node
```

因此需要安装 Node.js。

下载：

https://nodejs.org/

安装完成后：

```cmd
node -v
```

能够正常显示版本号即可。

---

### 4. 代理软件（可选）

脚本默认使用：

```text
http://127.0.0.1:10808
```

作为 HTTP 代理。

例如：

* Clash
* Mihomo
* V2RayN
* Nekoray

如果你的代理端口不是 10808，请修改脚本中的：

```bat
--proxy http://127.0.0.1:10808
```

---

## 使用方法

1. 下载本项目

2. 安装依赖

   * yt-dlp
   * FFmpeg
   * Node.js

3. 启动代理

4. 双击运行：

```text
download.bat
```

5. 输入视频链接

6. 选择 Format ID

7. 等待下载完成

---

## 为什么要手动选择 Format？

YouTube 通常会提供多个版本：

* 360P
* 480P
* 720P
* 1080P
* 1440P
* 4K

不同格式：

* 编码不同
* 分辨率不同
* 文件大小不同

手动选择可以获得更高的灵活性。

例如：

```text
137 = 1080P H.264
248 = 1080P VP9
299 = 1080P60
```

根据需求自行选择。

---

## 常见问题

### 无法获取视频信息

请检查：

* 网络是否正常
* 代理是否启动
* yt-dlp 是否为最新版

更新：

```cmd
yt-dlp -U
```

---

### 提示找不到 ffmpeg

安装 FFmpeg。

并确认：

```cmd
ffmpeg -version
```

可以正常执行。

---

### YouTube 要求登录

部分视频需要：

* Cookie
* 登录状态

可参考 yt-dlp 官方文档导入浏览器 Cookie。

---

## 免责声明

本项目仅用于学习 yt-dlp 的使用方法。

请遵守当地法律法规以及网站服务条款。

用户需自行承担使用本项目产生的一切责任。
