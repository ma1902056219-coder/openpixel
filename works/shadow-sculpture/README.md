[中文](README.md) · [English](../../docs/works.en.md#shadow-sculpture) · [日本語](../../docs/works.ja.md#shadow-sculpture) · [한국어](../../docs/works.ko.md#shadow-sculpture)

# 杂物的影子

[▶ 在线体验](https://ma1902056219-coder.github.io/openpixel/works/shadow-sculpture/) · [源码阅读页](source.html) · [可编辑源码](source.js)

一堆杂物，转 90° 投出两幅画。

![杂物的影子的实际运行画面](poster.webp)

## 操作

在线打开，或下载后用浏览器打开本目录的 `index.html`。

分别点「背靠背」和「面对面」，或点「再转一圈」看影子连续变化。

## 拆开看看

把两张剪影从不同方向投进体素网格，取交集，再去掉不影响投影的小块。可以用来设计双视角谜题。

复制这个目录，在 `source.js` 搜索 `shadow` 找到作品注册，再从对应的绘制和更新函数开始。先改一个颜色或时间参数，保存后刷新观察结果。

作品在浏览器实时绘制。按钮为中文，其他语言的操作说明见页首。作者为喵老弟 [@MarkMFFF](https://x.com/MarkMFFF)，使用和分发请保留 [MIT 许可](LICENSE)及版权声明。
