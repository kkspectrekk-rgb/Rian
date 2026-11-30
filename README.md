<div align="center">
  <img src="./app/src/assets/rain-icon.png" width="112" height="112" alt="Rain 图标">
  <h1>Rain</h1>
  <p>Windows 桌面音乐播放器 · 多源搜索 · 沉浸歌词 · 本地音乐</p>
  <a href="https://github.com/kkspectrekk-rgb/Rian/releases/latest"><img src="https://img.shields.io/badge/下载-Windows_安装包-ef365c?style=for-the-badge&logo=windows" alt="下载 Windows 安装包"></a>
</div>

## 当前版本：1.1.6 液态玻璃

[前往下载页面](https://github.com/kkspectrekk-rgb/Rian/releases/tag/v1.1.6)，选择 `Rain.1.1.6-liquid-setup.exe`（Windows x64 安装版）。当前程序未签名，Windows 可能提示未知发布者。

源码统一放在 `app/`，不再按版本号重复创建源码目录。1.1.4、1.1.5 和 1.1.6 是连续迭代，详细区别见[版本记录](./CHANGELOG.md)。

## 截图展示

<table>
<tr>
  <td align="center" valign="bottom"><a href="./docs/screenshots/daily-recommendations.png"><img src="./docs/screenshots/daily-recommendations.png" width="180" alt="每日推荐页面显示推荐歌曲列表和网易云音乐连接状态"></a><br>网易云每日推荐</td>
  <td align="center" valign="bottom"><a href="./docs/screenshots/api-settings.png"><img src="./docs/screenshots/api-settings.png" width="180" alt="ChKSz API 设置中的密钥输入框、保存按钮和连接状态"></a><br>配置搜索 API</td>
  <td align="center" valign="bottom"><a href="./docs/screenshots/liquid-glass.png"><img src="./docs/screenshots/liquid-glass.png" width="180" alt="液态玻璃预览和透明度、高光强度滑块"></a><br>液态玻璃外观</td>
</tr>
<tr>
  <td align="center" valign="bottom"><a href="./docs/screenshots/search-sources.png"><img src="./docs/screenshots/search-sources.png" width="180" alt="搜索框旁展开的三个音乐平台选项"></a><br>切换搜索源</td>
  <td align="center" valign="bottom"><a href="./docs/screenshots/equalizer.png"><img src="./docs/screenshots/equalizer.png" width="180" alt="十段均衡器的频率曲线和各频段增益输入框"></a><br>耳机均衡器</td>
  <td align="center" valign="bottom"><a href="./docs/screenshots/playlist-import.png"><img src="./docs/screenshots/playlist-import.png" width="180" alt="我的歌单页面中的分享链接输入框和导入歌单按钮"></a><br>导入歌单</td>
</tr>
</table>

## 功能亮点

| 想做什么 | Rain 可以怎么用 |
| --- | --- |
| **发现音乐** | 配置 ChKSz API 后，在网易云音乐、QQ 音乐和酷狗音乐之间切换，按歌曲、歌手或专辑搜索。登录网易云音乐即可查看每日推荐，推荐列表会缓存到本机。 |
| **整理音乐库** | 粘贴分享长链接即可导入、刷新网易云或 QQ 音乐歌单。本地歌曲支持筛选和批量管理，还能读取封面与歌词。收藏、播放队列和最近播放都可随时查看。 |
| **调音与看词** | 按平台设置音质，用十段均衡器为耳机调整曲线。打开全窗口歌词可查看翻译，播放器会记住翻译的显示偏好。 |
| **调整桌面外观** | 拖动滑块即可预览液态玻璃的透明度与边缘高光，也可恢复不透明外观。播放时，光晕随音频强弱律动，颜色取自封面四边。 |
| **日常播放** | 用自定义快捷键操控播放器，通过悬浮返回、前进与后退或歌曲定位快速导航。还可查看听歌统计、设置托盘与关闭行为，重复启动时只保留一个实例。 |

液态玻璃为风格模拟，不是 iOS 原生光学折射。透明效果受系统和显卡影响，Windows 11 支持时可启用 Acrylic。在线内容和音质取决于平台、账户权限及所配置服务。

## 配置与数据

在线搜索使用 ChKSz API，在软件设置中填写自己的 Key。Key 和登录信息仅在本机使用，不应提交至仓库或公开在截图中。

为兼容旧版，用户数据继续保存在 `%APPDATA%\Aurora Music`。安装版默认缓存位于安装目录的 `RainCache`，可在设置中更改或清理；本地封面与账户设置独立保存。升级时保留用户数据目录，重要数据建议备份。

旧便携版用户请查看 [v1.1.0.1 迁移公告](https://github.com/kkspectrekk-rgb/Rian/releases/tag/v1.1.0.1)。

## 开发

```powershell
cd app
npm ci
npm run dev
```

使用 Electron、React、Vite 和 electron-builder。构建与测试见[开发文档](./docs/DEVELOPMENT.md)。请仅在拥有相应权限的情况下使用音乐服务与内容。
