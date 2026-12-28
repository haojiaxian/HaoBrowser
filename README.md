# Hao 浏览器

Windows 桌面浏览器，Chromium 内核，无捆绑、无广告、不改主页和默认搜索引擎。

- 下载页：https://haojiaxian.github.io/HaoBrowser/
- 手机版（安卓）：https://haojiaxian.github.io/HaoBrowser/dl/HaoBrowser-Android-v1.0.apk

## 版本

当前 **v1.5.3**（Windows 10/11 64 位，约 163 MB）

- 系统级安装：装进 `C:\Program Files\Hao 浏览器`，写入系统卸载登记，「设置 → 应用」可查可卸
- 卸载默认保留书签、历史与设置（`%APPDATA%\Hao浏览器`），只有加 `/purge` 才清数据
- **HAO 工作**（侧栏切「HAO 工作」）：能让它打开程序 / 网页 / 文件夹、列目录、找文件、读文本，把笔记与计划写进 `文档\HAO工作`；每步动作单独列出，不执行命令行，写操作不越出工作目录
- **Hao AI 助手**（Ctrl+J）：右侧边栏，填自己的 OpenAI 兼容 Key 即可对话 / 总结当前网页 / 译成中文；Key 存在 %APPDATA%\Hao浏览器\data\ai.json，只在本机
- **整页翻译**：外语网页自动翻成中文，顶部翻译条可「显示原文 / 重新翻译 / 此站不自动翻译」；工具栏「文A」或 Alt+T 手动翻。传统机器翻译（Google / 微软 / MyMemory 自动选），不用 Key，也不是 AI 翻译- 下载面板显示速度与剩余时间，点整行直接打开文件；右键定位到文件夹
- Ctrl+F 页内查找、Ctrl+Shift+T 恢复刚关的标签、Ctrl+J 侧栏、Ctrl+D 收藏
- 「更多 → 流畅度」：流畅模式（关动态壁纸与模糊）、极速模式（去帧率上限，重启生效）；默认开 GPU 光栅化与零拷贝
- 多标签、书签、历史、下载管理、无痕窗口、右键菜单、快捷键
- 浅色 / 深色 / 跟随系统三档主题，Edge 风格设置页

## 下载

安装包体积超过单文件发布上限，因此按 10 MB 切片放在 `dl/v153/` 下（每个版本一个目录，避免 CDN 缓存旧分片）：

```
dl/v153/setup.p1 … dl/v153/setup.p17   合计 170,478,975 字节
SHA256 478D5E0DFF29FA1C8BB9D1282AD4DB59A04EF422D158DD7BFAEFE98ED84A1D5E
```

下载页会用浏览器的 fetch 依次取片、在内存里拼回一个完整 exe 再保存，等于单个 exe 下载。也可直接去 Release 取整包：
https://github.com/haojiaxian/HaoBrowser/releases

## 安装

1. 下载 `Hao浏览器_安装包_v1.5.3.exe`
2. 双击，UAC 提示点「是」
3. 点「立即安装」，一分钟装好，桌面与开始菜单出现「Hao 浏览器」

## HAO 工作

侧栏顶部有两个标签：`对话` 和 `HAO 工作`。切到工作模式后直接说人话，比如「打开计算器」「把桌面的东西列出来」。

没填 API Key 时是<b>本地指令</b>模式，认固定说法：打开 + 程序/网址、看看桌面、找文件 X、写笔记 X、新建文件夹 X。填了 Key（侧栏 ⚙ 里有 DeepSeek / 硅基流动 / OpenAI / Kimi 预设）才听得懂随便说的话。

可以做这些事（都在主进程里执行，模型只负责下指令）：

| 动作 | 说明 |
| --- | --- |
| open_url | 用默认浏览器打开网址 |
| open_app | 按名字在开始菜单 / Program Files 里找程序并打开 |
| open_path | 打开文件或文件夹（支持 桌面 / 下载 / 文档 这类中文路径） |
| list_dir | 列出目录内容 |
| search_files | 在桌面、文档、下载、图片里按名字找文件 |
| read_text | 读文本文件（≤ 4 MB） |
| write_note | 在 `文档\HAO工作` 写文本笔记 |
| create_folder | 在 `文档\HAO工作` 建文件夹 |

## 卸载

「设置 → 应用 → 已安装的应用」→ Hao 浏览器 → 卸载。
