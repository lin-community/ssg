# ssg

English | [简体中文](README.zh-CN.md)

Pure-Lin static site generator (`>=0.22.0`) with TOML/YAML frontmatter, Markdown rendering via `lin-community/markdown`, syntax highlighting via `lin-community/highlight`, `grove.tmpl` layouts, SHA-256 incremental builds, `std.fs.Lstat` symlink/traversal guards, and RSS 2.0 / Atom 1.0 / Sitemap 0.9 generation.

## Installation

```toml
[dependencies]
"lin-community/ssg" = "0.1.3"
```

Recent `0.1.3` updates align dependencies with `grove >=0.7.0`, `markdown >=0.1.4`, `highlight >=0.2.0`, and Lin `>=0.22.0`, and stream `XmlEscapeTo` and joined feed URLs with pre-sized builders.

## Features

- **TOML (`+++`) and YAML (`---`) Frontmatter**: supports quoted strings, escapes, comments, inline/block arrays, CRLF/LF line endings, and strict byte limits.
- **Markdown + Syntax Highlighting**: renders CommonMark/GFM with `markdown` and highlights fenced code blocks (including nested blocks inside blockquotes and lists) using `highlight`.
- **`grove.tmpl` Layouts**: ships with a clean `Lin Cyan Editorial` light/dark default theme and supports custom `templates/page.html` / `templates/index.html` overrides.
- **Incremental Builds**: caches SHA-256 content/template/config digests in `.ssg-cache.json` and skips unchanged pages (`pagesSkipped > 0`).
- **Path & Symlink Safety**: validates slugs and relative paths against traversal (`..`), absolute paths, NUL/control bytes, and checks every path component with `std.fs.Lstat` to reject symbolic links.
- **Syndication Feeds**: generates XML-escaped `rss.xml` (RSS 2.0), `atom.xml` (Atom 1.0), and `sitemap.xml` (Sitemap 0.9).

## Quick Start

```lin
import ssg

fun Main() {
	let cfg = ssg.SiteConfig{
		srcDir: "site/src"
		outDir: "site/dist"
		baseUrl: "https://example.com"
		title: "My Lin Blog"
		description: "Built with pure Lin"
	}
	match ssg.BuildSite(cfg) {
		.Ok(report) => PrintLn("built=" + report.pagesBuilt.ToString() + " skipped=" + report.pagesSkipped.ToString())
		.Err(e) => PrintLn("error: " + e.ToString())
	}
}
```

## Public API

- `SsgErrorKind` (`InvalidConfig`, `InvalidFrontmatter`, `UnsafePath`, `LimitExceeded`, `Io`), `SsgError`
- `SsgLimits` (`maxPages: I64 = 5000`, `maxPageBytes: I64 = 4194304`)
- `SiteConfig`, `PageMeta`, `ParsedPage`, `FeedItem`, `BuildReport`
- `BuildSite(cfg: SiteConfig) -> BuildReport ! SsgError`
- `ParseFrontmatter(src: String) -> ParsedPage ! SsgError`
- `RenderMarkdownWithHighlight(md: String, theme: highlight.HighlightTheme, maxBytes: I64) -> String ! SsgError`
- `DefaultThemeCss() -> String`
- `RenderRss2(cfg: SiteConfig, items: List[FeedItem]) -> String ! SsgError`
- `RenderAtom(cfg: SiteConfig, items: List[FeedItem]) -> String ! SsgError`
- `RenderSitemap(baseUrl: String, paths: List[String]) -> String ! SsgError`

## Performance Baselines

Measured historically with `lin bench . --samples 5 --time 200ms` on `aarch64-macos` (package now requires Lin `>=0.22.0`):

| Benchmark | Median | Mean | Throughput | B/op | Allocs/op |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `BenchParseFrontmatter` | `34.3 us` | `36.4 us` | `5.0 MB/s` | `1.5 KB` | `51` |
| `BenchRenderRss100` | `1.6 ms` | `1.6 ms` | `-` | `214.3 KB` | `1623` |
| `BenchRenderSitemap500` | `1.9 ms` | `2.0 ms` | `-` | `229.7 KB` | `2017` |
| `BenchBuildSmallSite` | `4.3 ms` | `4.6 ms` | `-` | `295.6 KB` | `1910` |

## Known Limitations

- No JS/CSS bundler or live-reload dev server.
- Frontmatter parser supports flat metadata keys (`title`, `slug`, `date`, `summary`/`description`, and `tags` string arrays) rather than arbitrary nested YAML/TOML tables.
- On Linux, `std.fs.File.Sync()` durability semantics depend on the underlying Lin runtime version.

## Links

- Official Lin language repository: https://github.com/linlang-dev/lin
- License: Apache-2.0
