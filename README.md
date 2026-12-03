# Formfill

Fill in scanned PDF forms in the browser. Drop a PDF, click to place text and X marks on the pages, stretch the text so each letter lands in its own box, and download a flattened copy.

Formfill is for forms that have no fillable fields, such as a scanned or printed-and-scanned application. It is a client-only React and TypeScript app. There is no server.

## Features

- **Text fields.** Letter spacing works per character: each letter is centered in its own cell, on screen and in the exported PDF.
- **X marks.** Click a single box to tick it.
- **Snap to boxes.** Formfill finds the boxes on the page and snaps a new field to the row you click. Turn snapping off to place fields freely.
- **Edit as you go.** Move, resize and delete fields. Copy and paste a field, and undo and redo. Zoom, pan and pinch work on desktop and on phones.
- **Field list and properties.** The side panel lists every field in reading order and shows the settings of the selected one.
- **Long files.** Pages load lazily and free their memory when they leave the screen, so memory stays flat however far you scroll.
- **Flattened export.** The download is saved as `<name>-filled.pdf`, with the fields drawn into the pages.
- **Sample form.** The landing screen has a sample form to try.

### Shortcuts

| Key                  | Action                             |
| -------------------- | ---------------------------------- |
| `T` / `X`            | Choose the text / X tool           |
| `Esc`                | Deselect                           |
| `⌘Z` / `⇧⌘Z` or `⌘Y` | Undo / redo                        |
| `⌘C` / `⌘V`          | Duplicate a field under the cursor |
| `⌘S`                 | Download the filled copy           |

On Windows and Linux, use `Ctrl` instead of `⌘`.

## Privacy

Your PDF never leaves the browser. Nothing is uploaded or saved, and the app makes no network calls once it has loaded.

## Getting started

You need Node 22.12 or newer and [pnpm](https://pnpm.io) 10.

```sh
pnpm install
pnpm start
```

### Commands

| Command        | What it does                                                |
| -------------- | ----------------------------------------------------------- |
| `pnpm start`   | Dev server                                                  |
| `pnpm check`   | Typecheck, lint, format check and tests (run before a PR)   |
| `pnpm lint`    | Lint and auto-fix                                           |
| `pnpm format`  | Format with Prettier                                        |
| `pnpm test`    | All tests. `pnpm test src/path/File.test.tsx` runs one file |
| `pnpm build`   | Typecheck and production build into `dist/`                 |
| `pnpm preview` | Serve the production build                                  |

## How it works

- **Rendering** uses [pdf.js](https://mozilla.github.io/pdf.js/). Pages load lazily and are drawn on canvases only while they are near the screen.
- **Export** uses [pdf-lib](https://pdf-lib.js.org/) in a web worker, so the page stays responsive. The font is embedded so the PDF matches the preview.
- **Fields** are stored in PDF user space (points, y up, origin bottom-left). The editor state is a reducer with undo and redo.
- **Snapping** uses field detection in `src/detection/`. Each page is rendered to an image, analysed in a web worker, and the boxes found are grouped into rows. Detection is pure code and is unit-tested on synthetic images.
- **Responsive.** Below 768 px the tool rail becomes a bottom bar and the properties panel becomes a bottom sheet. This is mostly CSS.

[CLAUDE.md](CLAUDE.md) has the full architecture notes and coding practices.

### Project layout

```text
src/
  components/   React components (ui, Editor, Dropzone, LoadingScreen)
  detection/    Box detection and field parsers
  state/        Items, reducer, editor context
  utilities/    Pure helpers and integrations (pdf.js, pdf-lib, geometry)
  workers/      Field detection and export web workers
  styles/       Global styles and breakpoints
```

## Deployment

A push to `main` runs `.github/workflows/deploy.yml`. It runs `pnpm check`, builds with `BASE_PATH=/<repo>/` and publishes `dist/` to GitHub Pages.

## Known limits

- Pages are assumed to be unrotated.
- Files above 50 MB show a warning but are not blocked. Export runs in the tab's memory.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Who looks after the project is in [OWNERS.md](OWNERS.md).
