# ssg

English | [简体中文](README.zh-CN.md)

Pure-Lin static site generator (`>=0.22.0`) with TOML/YAML frontmatter, Markdown rendering via `lin-community/markdown`, syntax highlighting via `lin-community/highlight`, `grove.tmpl` layouts, SHA-256 incremental builds, `std.fs.Lstat` symlink/traversal guards, and RSS 2.0 / Atom 1.0 / Sitemap 0.9 generation.

## Installation

```toml
[dependencies]
"lin-community/ssg" = ">=0.1.5"
```

Requires Lin `>=0.22.0-rc.1`. `0.1.5` aligns dependencies (`markdown 0.1.8`, `highlight 0.2.2`, `grove 0.8.2`) and adds zero-copy frontmatter slicing, single-pass feed link validation/XML escaping, canonical relative-path fast paths, and direct default index rendering.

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

Verified on `Lin 0.22.0-rc.1` (`aarch64-macos`, `lin bench --opt speed --samples 5 --time 200ms .`):

| Benchmark | `0.1.4` Baseline | `0.1.5` Optimized | Speedup | Memory / Allocs (`0.1.4` -> `0.1.5`) |
| :--- | :---: | :---: | :---: | :---: |
| `BenchParseFrontmatter` | `7.0 us` (`24.1 MB/s`) | `1.6 us` (`109.0 MB/s`) | **4.38×** | `1.5 KB / 50a` -> `136 B / 2a` |
| `BenchRenderRss100` | `77.8 us` | `40.1 us` | **1.94×** | `71.1 KB / 4a` -> `39.5 KB / 3a` |
| `BenchRenderSitemap500` | `128.9 us` | `34.7 us` | **3.71×** | `94.4 KB / 4a` -> `35.9 KB / 3a` |
| `BenchBuildSmallSite` | `634.4 us` | `251.8 us` | **2.52×** | `251.8 KB / 1,247a` -> `125.2 KB / 275a` |

## Known Limitations

- No JS/CSS bundler or live-reload dev server.
- Frontmatter parser supports flat metadata keys (`title`, `slug`, `date`, `summary`/`description`, and `tags` string arrays) rather than arbitrary nested YAML/TOML tables.
- On Linux, `std.fs.File.Sync()` durability semantics depend on the underlying Lin runtime version.

## Links

- Official Lin language repository: https://github.com/linlang-dev/lin
- License: Apache-2.0
