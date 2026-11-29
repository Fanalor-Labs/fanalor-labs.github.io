# Fanalor Labs

The organization site for [Fanalor Labs](https://github.com/Fanalor-Labs), served at **https://fanalor.dev**.

It is a static site: HTML, one stylesheet, and self-hosted IBM Plex (SIL Open Font License, see `fonts/OFL.txt`). There is no build step. GitHub Pages serves this repository from the `main` branch root. `.nojekyll` keeps Jekyll from processing the files. `CNAME` sets the custom domain to `fanalor.dev`.

The look matches the [Fanalor Engine site](https://github.com/Fanalor-Labs/Fanalor-Engine/tree/main/website): navy `#01102e`, amber `#f6860a` and `#ffc85a`, IBM Plex, and the lighthouse logo.

## Languages

English is the default, at `/`. Spanish (Spain) is at `/es/`. Each page is static HTML. The header has an EN / ES switcher, and both versions advertise each other with `hreflang`. `sitemap.xml` lists both URLs.

| Page | English | Spanish |
| --- | --- | --- |
| Home | `/` (`index.html`) | `/es/` (`es/index.html`) |
| Not found | `/404.html` | `/es/404.html` |

GitHub Pages uses the root `404.html` for unknown URLs. That file includes both languages, with links home. Asset paths are root-relative (`/css/site.css`, `/assets/logo.png`) so the 404 still loads its stylesheet when the missing URL is nested.

## Preview locally

From the repository root:

```sh
python3 -m http.server 8080
```

Open http://127.0.0.1:8080/ and http://127.0.0.1:8080/es/ . Opening the HTML files from disk will not resolve the root-relative paths.

## Add a project

Projects are repeated cards, not a generated list, so the pages work with no JavaScript. Add the same project in both languages, in the same order:

1. In `index.html`, duplicate an `<li>` inside `<ul class="projects">`. The comment above that list is the template.
2. Do the same in `es/index.html`, with the Spanish copy. Keep the proper names (Fanalor Engine, wgpu, winit, MIT) and translate the sentences.
3. Give the card a short kicker, a heading, one paragraph, and links. Use `class="btn primary"` for the main link and `class="btn"` for the repository. Put the project name in the visually hidden `<span class="sr-only">` so the link has a unique accessible name.
4. A project that is not ready yet gets `<p class="badge">Coming soon</p>` on the English page and `<p class="badge">Próximamente</p>` on the Spanish page, inside `.card-top`.

The grid wraps on its own. No stylesheet change is required for another card.

New HTML pages, if you add any, need a matching file under `es/`, `hreflang` links both ways, and a pair of `<url>` entries in `sitemap.xml`.

## Logo and social image

`assets/logo.png` is the lighthouse mark from the engine site. The header, the favicon files, and `assets/og.png` (1200×630, for Open Graph and Twitter) are that logo. `assets/og.png` places it on the site background so link previews have a landscape image.
