# Hao 浏览器

Windows 桌面浏览器，Chromium 内核，无捆绑、无广告、不改主页和默认搜索引擎。

- 下载页：https://haojiaxian.github.io/HaoBrowser/
- 手机版（安卓）：https://haojiaxian.github.io/HaoBrowser/dl/HaoBrowser-Android-v1.0.apk

## 版本

当前 **v1.3.0**（Windows 10/11 64 位，约 163 MB）

- 系统级安装：装进 `C:\Program Files\Hao 浏览器`，写入系统卸载登记，「设置 → 应用」可查可卸
- 卸载默认保留书签、历史与设置（`%APPDATA%\Hao浏览器`），只有加 `/purge` 才清数据
- **Hao AI 助手**（Ctrl+J）：右侧边栏，填自己的 OpenAI 兼容 Key 即可对话 / 总结当前网页 / 译成中文；Key 存在 %APPDATA%\Hao浏览器\data\ai.json，只在本机
- 多标签、书签、历史、下载管理、无痕窗口、右键菜单、快捷键
- 浅色 / 深色 / 跟随系统三档主题，Edge 风格设置页

## 下载

安装包体积超过单文件发布上限，因此按 10 MB 切片放在 `dl/` 下：

```
dl/setup.p1 … dl/setup.p17   合计 170,456,120 字节
SHA256 E329B8CF28212E88D9AF7ACE0555742866DF6349BB061F93CD6CA6B98EEBABCD
```

下载页会用浏览器的 fetch 依次取片、在内存里拼回一个完整 exe 再保存，等于单个 exe 下载。也可直接去 Release 取整包：
https://github.com/haojiaxian/HaoBrowser/releases

## 安装

1. 下载 `Hao浏览器_安装包_v1.3.0.exe`
2. 双击，UAC 提示点「是」
3. 点「立即安装」，一分钟装好，桌面与开始菜单出现「Hao 浏览器」

## 卸载

「设置 → 应用 → 已安装的应用」→ Hao 浏览器 → 卸载。
