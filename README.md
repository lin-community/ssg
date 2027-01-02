# ssg

English | [简体中文](README.zh-CN.md)

Pure-Lin static site generator (`>=0.22.0`) with TOML/YAML frontmatter, Markdown rendering via `lin-community/markdown`, syntax highlighting via `lin-community/highlight`, `grove.tmpl` layouts, SHA-256 incremental builds, `std.fs.Lstat` symlink/traversal guards, and RSS 2.0 / Atom 1.0 / Sitemap 0.9 generation.

## Installation

```toml
[dependencies]
"lin-community/ssg" = ">=0.1.7"
```

Requires Lin `>=0.22.0`. `0.1.7` aligns dependencies (`grove 0.9.0`, `highlight 0.2.4`, `markdown 0.1.10`), splits the incremental builder into cohesive modules (`src/cache.lin`, `src/builder_helpers.lin`, `src/builder.lin`), and reduces steady-state build allocations.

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

Verified on `Lin 0.22.0` (`aarch64-macos`, `lin bench --opt speed --time 100ms --samples 3 .`):

| Benchmark | `0.1.6` Pre-Opt | `0.1.7` Optimized | Delta | Memory / Allocs |
| :--- | :---: | :---: | :---: | :---: |
| `BenchParseFrontmatter` | `1.9 us` | `1.6 us` (`105.4 MB/s`) | **-16.0%** | `136 B / 3a` |
| `BenchRenderRss100` | `49.8 us` | `46.3 us` | **-7.1%** | `39.5 KB / 3a` |
| `BenchRenderSitemap500` | `47.1 us` | `42.5 us` | **-9.7%** | `35.9 KB / 3a` |
| `BenchBuildSmallSite` | `308.4 us` | `271.3 us` | **-12.0%** | `123.7 KB / 264a` |

## Known Limitations

- No JS/CSS bundler or live-reload dev server.
- Frontmatter parser supports flat metadata keys (`title`, `slug`, `date`, `summary`/`description`, and `tags` string arrays) rather than arbitrary nested YAML/TOML tables.
- On Linux, `std.fs.File.Sync()` durability semantics depend on the underlying Lin runtime version.

## Links

- Official Lin language repository: https://github.com/linlang-dev/lin
- License: Apache-2.0
