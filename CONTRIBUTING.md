# Contributing

```bash
npm install
npm run dev        # open the extension in Raycast
npm test           # unit tests for the API mapping and round logic
npm run lint
npm run build
```

The extension is laid out as:

- `src/api` — ESPN requests (`espn.ts`) and their mapping to the extension's types (`index.ts`)
- `src/lib` — round grouping, results and points (`match.ts`), club names (`clubs.ts`), live refresh (`refresh.ts`)
- `src/*.tsx` — the commands; `src/widgets` — the widgets

The Raycast Store copy of the extension lives in [raycast/extensions](https://github.com/raycast/extensions/tree/main/extensions/super-lig), without `test/`, the `test` script, `tsx`, `LICENSE` and this file, which the Store doesn't take.
