# Contributing

Thanks for helping with Formfill. This page covers how to set up, what to run, and what a good change looks like. [README.md](README.md) explains what the app does. [CLAUDE.md](CLAUDE.md) holds the architecture notes and the full coding practices, so read it before a larger change.

## Set up

You need Node 22.12 or newer and pnpm 10.

```sh
pnpm install
pnpm start
```

## Making a change

1. Branch from `main`. Use a short name that says what the change does.
2. Keep the change small and about one thing. Do not mix refactors with fixes.
3. Add or update tests (see below).
4. Run `pnpm check` and fix everything it reports. It runs typecheck, lint, format check and tests. The deploy workflow runs the same command, so a failing check also blocks a release.
5. Open a pull request.

### Commit messages

Write a short summary in the imperative mood. The history uses `feat:` and `chore:` prefixes, and you can keep using them. Explain why in the body when it is not obvious.

### Pull requests

- Say what changed and why, in plain words.
- Say how you tested it. For anything the unit tests cannot cover (rendering, placement, export, touch and phone behavior), say which browser and device you tried it in.
- Add screenshots or a short recording for visible changes.

## Code style

The full list is in [CLAUDE.md](CLAUDE.md#coding-practices). ESLint and Prettier enforce most of it: run `pnpm lint` and `pnpm format` to fix what they can. The points people trip over most:

- Explicit return types on every function. No `any`. `Array<T>`, not `T[]`.
- Named exports. No default exports except for lazy-loaded modules.
- No nested ternaries. Use early returns.
- Components are `React.FC<Props>`, one PascalCase file per component, with the `styles` object (`@emotion/css`) at the bottom of the file. No CSS files.
- Keep `useEffect`, `useMemo` and `useCallback` to a minimum. Derive values while rendering.
- Every icon-only button has an `aria-label`.
- Comments only for non-obvious constraints. A TODO must link to an issue.

## Tests

- Vitest and Testing Library. Put the test next to the code as `Name.test.ts(x)`.
- One top-level `describe` named after the unit. Write `it` descriptions like a specification.
- Query like a user: by role, label or text. Use `userEvent`, not `fireEvent`.
- Test pure functions and reducers directly. Detection, geometry and the editor reducer are pure on purpose.
- pdf.js cannot render in jsdom, so the canvas path is checked in a real browser.

Run one file with `pnpm test src/path/File.test.tsx`, or watch mode with `pnpm test:watch`.

## Things to know before you start

- **Check changes in a real browser.** Unit tests do not render PDFs. Open the sample form, place text and X marks, zoom, undo, download and open the result. For layout work, also try a phone-sized window.
- **Keep zoom cheap.** Do not add layout or scroll work to every zoom tick. [CLAUDE.md](CLAUDE.md) explains how zoom and pinch are kept smooth.
- **Keep memory flat.** Pages that leave the screen must free their canvas. Check long files after a change to page rendering.
- **Keep the dependency list small.** The app is lightweight on purpose. Explain in the pull request why a new package is needed.
- **Privacy.** Do not add anything that sends a user's PDF, or data from it, off the device. The app has no server and makes no network calls once loaded.

## Reporting a problem

Open a GitHub issue. Include the browser and device, the steps that lead to the problem, and what you expected. If the problem depends on a particular PDF, say what kind of form it is. Do not attach a PDF that has personal data in it.

## Who to ask

See [OWNERS.md](OWNERS.md).
