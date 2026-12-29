# ssg

[English](README.md) | 简体中文

纯 Lin 静态站点生成器（要求 Lin `>=0.22.0`），内置 TOML/YAML Frontmatter 解析、`lin-community/markdown` Markdown 渲染与 `lin-community/highlight` 代码块语法高亮、`grove.tmpl` 布局模板、SHA-256 增量构建、`std.fs.Lstat` 防符号链接穿越，以及 RSS 2.0 / Atom 1.0 / Sitemap 0.9 生成。

## 安装

```toml
[dependencies]
"lin-community/ssg" = ">=0.1.5"
```

需要 Lin `>=0.22.0-rc.1`。`0.1.5` 同步更新依赖（`markdown 0.1.8`、`highlight 0.2.2`、`grove 0.8.2`），并优化了零拷贝 Frontmatter 切片解析、单遍订阅源链接校验与 XML 转义、规范相对路径快路径以及默认首页直写渲染。

## 特性

- **TOML（`+++`）与 YAML（`---`）Frontmatter**：支持双/单引号字符串、转义、注释、行内与多行数组、CRLF/LF 行尾以及字节数硬上限。
- **Markdown 与语法高亮**：基于 `markdown` 渲染 CommonMark/GFM，并通过 `highlight` 对围栏代码块（含引用块和列表内的嵌套代码块）进行 XSS 安全语法高亮。
- **`grove.tmpl` 布局模板**：内置 `Lin Cyan Editorial` 亮/暗双主题样式，支持自定义 `templates/page.html` 与 `templates/index.html` 覆盖。
- **增量构建**：在 `.ssg-cache.json` 中记录源码、模板与配置的 SHA-256 摘要，二次构建跳过未变更页面（`pagesSkipped > 0`）。
- **路径与符号链接防护**：拦截 `..` 路径穿越、绝对路径、盘符前缀、反斜杠与控制字符，并对全部路径分量执行 `std.fs.Lstat` 拒绝符号链接。
- **订阅源生成**：输出经过 XML 1.0 严格转义的 `rss.xml`（RSS 2.0）、`atom.xml`（Atom 1.0）与 `sitemap.xml`（Sitemap 0.9）。

## 快速开始

```lin
import ssg

fun Main() {
	let cfg = ssg.SiteConfig{
		srcDir: "site/src"
		outDir: "site/dist"
		baseUrl: "https://example.com"
		title: "我的 Lin 博客"
		description: "纯 Lin 构建"
	}
	match ssg.BuildSite(cfg) {
		.Ok(report) => PrintLn("已构建=" + report.pagesBuilt.ToString() + " 已跳过=" + report.pagesSkipped.ToString())
		.Err(e) => PrintLn("错误: " + e.ToString())
	}
}
```

## 公开 API

- `SsgErrorKind`（`InvalidConfig`、`InvalidFrontmatter`、`UnsafePath`、`LimitExceeded`、`Io`）、`SsgError`
- `SsgLimits`（`maxPages: I64 = 5000`、`maxPageBytes: I64 = 4194304`）
- `SiteConfig`、`PageMeta`、`ParsedPage`、`FeedItem`、`BuildReport`
- `BuildSite(cfg: SiteConfig) -> BuildReport ! SsgError`
- `ParseFrontmatter(src: String) -> ParsedPage ! SsgError`
- `RenderMarkdownWithHighlight(md: String, theme: highlight.HighlightTheme, maxBytes: I64) -> String ! SsgError`
- `DefaultThemeCss() -> String`
- `RenderRss2(cfg: SiteConfig, items: List[FeedItem]) -> String ! SsgError`
- `RenderAtom(cfg: SiteConfig, items: List[FeedItem]) -> String ! SsgError`
- `RenderSitemap(baseUrl: String, paths: List[String]) -> String ! SsgError`

## 性能基准（Performance Baselines）

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms .`）上实测：

| 基准用例 | `0.1.4` 基线 | `0.1.5` 优化后 | 加速比 | 内存 / 分配次数（`0.1.4` -> `0.1.5`） |
| :--- | :---: | :---: | :---: | :---: |
| `BenchParseFrontmatter` | `7.0 us`（`24.1 MB/s`） | `1.6 us`（`109.0 MB/s`） | **4.38×** | `1.5 KB / 50a` -> `136 B / 2a` |
| `BenchRenderRss100` | `77.8 us` | `40.1 us` | **1.94×** | `71.1 KB / 4a` -> `39.5 KB / 3a` |
| `BenchRenderSitemap500` | `128.9 us` | `34.7 us` | **3.71×** | `94.4 KB / 4a` -> `35.9 KB / 3a` |
| `BenchBuildSmallSite` | `634.4 us` | `251.8 us` | **2.52×** | `251.8 KB / 1,247a` -> `125.2 KB / 275a` |

## 已知限制（Known Limitations）

- 不包含 JS/CSS 打包器与热重载开发服务器。
- Frontmatter 解析器聚焦常用扁平字段（`title`、`slug`、`date`、`summary`/`description`、`tags` 字符串数组），不支持任意深度嵌套的 YAML/TOML 表。
- 在 Linux 平台上，`std.fs.File.Sync()` 的落盘语义取决于所使用的 Lin 运行时版本。

## 相关链接

- Lin 官方语言仓库：https://github.com/linlang-dev/lin
- 许可证：Apache-2.0
