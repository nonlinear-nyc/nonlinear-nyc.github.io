[nonlinear.nyc/personal](https://nonlinear.nyc/personal) is the personal site for Nicholas Frota, built with [Hugo](https://gohugo.io/) for knowledge management, creative coding experiments, and digital publishing. It serves as a content-first platform for notes, illustrations, podcasts, and interactive web features, with a modular structure for rapid prototyping and documentation.

> This repo is the **personal site**, served under the subpath `nonlinear.nyc/personal/`.
> The root `nonlinear.nyc` is the Nonlinear Design Studio (new repo, separate).

---

## How paths work here (migration notes)

The site is **not** served at the domain root anymore — it lives under `/personal/`.
This changes how every URL must be written. Two rules:

### 1. Layouts: use `relURL` (never hardcoded `/...`)

Hugo resolves `relURL` against `baseURL`, so it automatically prefixes the
subpath. Always write assets in templates as:

```html
<!-- ✅ correct -->
<link rel="stylesheet" href="{{ "css/reveal/reveal.css" | relURL }}" />
<script src="{{ "js/global/mermaid.min.js" | relURL }}"></script>

<!-- ❌ broken (points to domain root, not /personal/) -->
<link rel="stylesheet" href="/css/reveal/reveal.css" />
```

This is why `config.toml` sets `relativeURLs = true` and
`baseURL = "https://nonlinear.nyc/personal/"`.

### 2. Raw HTML content: prefix with `/personal/`

Pages in `content/` that use raw HTML (e.g. `content/experiments/*.html`)
can't run Hugo templates, so they hardcode the subpath directly:

```html
<!-- ✅ correct -->
<img src="/personal/images/vector/cryboy-1.svg" />

<!-- ❌ broken (points to domain root) -->
<img src="/images/vector/cryboy-1.svg" />
```

Same for SCSS `url()` references to fonts:

```scss
/* ✅ correct */
src: url("/personal/fonts/safiro-medium.woff2");

/* ❌ broken */
src: url("/fonts/safiro-medium.woff2");
```

### Why not just `relativeURLs` alone?

`relativeURLs = true` fixes Hugo-generated links, but it does **not** rewrite
hardcoded absolute paths inside layouts, raw HTML content, or SCSS. Those are
the places that silently break when moving from root to a subpath.

### Checking for leaks

To find absolute URLs that would escape the subpath (point at domain root):

```sh
grep -rhoE '(src|href)="/(?!personal)[a-z]' public/ --include="*.html" | head
```

A clean build shows **zero** matches.

---

## Local development

```sh
hugo server --disableFastRender
# serves at http://localhost:1313/personal/ (baseURL subpath)
```

## Build

```sh
hugo --gc --minify --destination docs
# publishDir = "docs" → served by GitHub Pages at /personal/
```