[中文](README.md) · [English](../../docs/works.en.md#stop-time-vfx) · [日本語](../../docs/works.ja.md#stop-time-vfx) · [한국어](../../docs/works.ko.md#stop-time-vfx)

# 时间停止

[▶ 在线体验](https://ma1902056219-coder.github.io/openpixel/works/stop-time-vfx/) · [源码阅读页](source.html) · [可编辑源码](source.js)

雨滴全停在半空，只有钟表还在走。

![时间停止的实际运行画面](poster.webp)

## 操作

在线打开，或下载后用浏览器打开本目录的 `index.html`。

在工作台里重播或暂停，用「◀ 帧」「帧 ▶」逐帧看，也可以点帧表。

## 拆开看看

拆开世界时间和效果时间。暂停雨滴等场景元素的时钟，同时让钟面继续播放；再做局部灰度和碎裂。

复制这个目录，在 `source.js` 搜索 `timestop` 找到作品注册，再从对应的绘制和更新函数开始。先改一个颜色或时间参数，保存后刷新观察结果。

作品在浏览器实时绘制。按钮为中文，其他语言的操作说明见页首。作者为喵老弟 [@MarkMFFF](https://x.com/MarkMFFF)，使用和分发请保留 [MIT 许可](LICENSE)及版权声明。
