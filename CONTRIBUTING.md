# Contributing

This repository holds the published site for Timur's digital garden. Most content is added
through the [Digital Garden Obsidian Plugin](https://github.com/oleeskild/Obsidian-Digital-Garden);
this guide covers the cases where you edit the repository directly.

## Prerequisites

- **Node.js 22.x** (see `engines` in [`package.json`](package.json))
- An Obsidian vault with the Digital Garden plugin configured to push to this repo
  (only needed if you publish from Obsidian rather than editing files here)

## Adding or editing notes

Notes are Markdown files in [`src/site/notes/`](src/site/notes/). Each note uses JSON
frontmatter:

```json
---
{
  "dg-publish": true,
  "permalink": "/npc-name/",
  "tags": ["npc"]
}
---
```

- `dg-publish: true` is **required** for the note to be published.
- `permalink` sets the URL. If omitted, Eleventy derives one from the filename slug.
- Add the `gardenEntry` tag to the note you want to serve as the **home page** (`/`). Only one
  note should carry this tag — currently
  [`The golden Egg - The diplomats Journal.md`](src/site/notes/The%20golden%20Egg%20-%20The%20diplomats%20Journal.md).
- To organise notes into folders, either place the `.md` inside a subfolder of
  `src/site/notes/` or set a `dg-path` frontmatter value (e.g. `NPCs/Chapter 1`).
- All per-note feature flags (`dgShowBacklinks`, `dgShowToc`, `pinned`, `hide`, …) are listed
  in the [README](README.md#per-note-feature-flags).

### Images

Place user images in [`src/site/img/user/`](src/site/img/user/) and reference them from notes
as `/img/user/<filename>` (URL-encode spaces, e.g. `%20`). Resize with the `|width` syntax:

```markdown
![[Pasted image 20251126195659.png|400]]
```

Non-SVG images are automatically optimised to WebP/JPEG at multiple widths. Set
`USE_FULL_RESOLUTION_IMAGES=true` in `.env` to disable this.

### Wikilinks

Link between notes with Obsidian wikilink syntax — the build resolves them:

```markdown
See [[Naola Windthorn]] and [[Sunsteel Plaza|the plaza]].
```

Unresolved links (no matching note) render as `is-unresolved` and point to `/404`.

## Running locally

```bash
npm install
npm run start      # dev server + live reload at http://localhost:8080
```

Always build before pushing if you've touched config or styles:

```bash
npm run build      # writes ./dist (gitignored)
```

## Styling

Override CSS variables or add rules inside the `body { … }` block in
[`src/site/styles/custom-style.scss`](src/site/styles/custom-style.scss). Do not edit
`digital-garden-base.scss` or `obsidian-base.scss` — those are managed by template updates
(see [`plugin-info.json`](plugin-info.json)) and your changes would be overwritten.

To change the Obsidian theme, set `THEME` and `BASE_THEME` in `.env` and run `npm run start`
(which re-fetches the theme via `get-theme`).

## Custom build hooks

Three files exist specifically for your own code, kept out of template updates:

- [`src/helpers/userSetup.js`](src/helpers/userSetup.js) — register extra `markdown-it` or
  Eleventy plugins here instead of editing `.eleventy.js`.
- [`src/helpers/userUtils.js`](src/helpers/userUtils.js) — add custom computed data returned
  to templates via `userComputed`.
- [`src/site/_includes/components/user/`](src/site/_includes/components/) — drop `.njk`
  partials into `index/<slot>/`, `notes/<slot>/`, or `common/<slot>/` to inject markup into
  the `head`, `header`, `beforeContent`, `afterContent`, and `footer` slots. See
  [`src/site/_data/dynamics.js`](src/site/_data/dynamics.js) for the slot list.

## Commit conventions

This repo does not enforce a commit message format. Keep messages short and descriptive, e.g.
`Add NPC: Naola Windthorn` or `Tweak content max-width`. Note that the Digital Garden plugin
commits content with the message `Published multiple files` or `Delete content …` — this is
expected and not something to change.

## Pull requests

1. Create a branch off `main` (or push content from Obsidian, which commits directly).
2. Run `npm run build` to confirm the site still builds.
3. Open a PR describing what changed.

If you change `src/site/notes/` only, the build is the only check that matters. If you touch
`.eleventy.js`, the helpers, or the SCSS, please verify the dev server and a production build.

## Template updates

This site is based on [`oleeskild/digitalgarden`](https://github.com/oleeskild/digitalgarden).
When updating the template, the plugin uses [`plugin-info.json`](plugin-info.json) to know
which files it owns. Files in `filesToAdd` / `filesToModify` may be overwritten on update, so
keep your customisations in the dedicated `user*` hooks and `custom-style.scss`.

## Need help?

- Plugin docs: [dg-docs.ole.dev](https://dg-docs.ole.dev/)
- Plugin issues: [oleeskild/Obsidian-Digital-Garden](https://github.com/oleeskild/Obsidian-Digital-Garden/issues)
