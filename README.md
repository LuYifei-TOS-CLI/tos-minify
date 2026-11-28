# minify for TerraMaster TOS

在终端运行 minify，缩减 HTML、CSS、JavaScript、SVG 和 JSON 文件的体积。上游开发者为 Taco de Wolff，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-minify/releases)

```sh
minify -o report.min.json report.json
```

示例把 JSON 报表压缩到另一个文件，源文件可继续保留。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/tdewolff/minify/releases/tag/v2.25.0) · [对应版本源码](https://github.com/tdewolff/minify/tree/v2.25.0)
