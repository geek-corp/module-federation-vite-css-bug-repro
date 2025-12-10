# Module Federation Vite CSS Bug Reproduction

This is a minimal reproduction repository for the bug where CSS assets are not included in `mf-manifest.json` when using `@module-federation/vite` version `1.9.3`.

## Steps to Reproduce

1. Install dependencies:
```bash
npm install
```

2. Build the project:
```bash
npm run build
```

3. Check the generated manifest:
```bash
cat dist/mf-manifest.json | grep -A 2 "css"
```

## Expected Behavior (with version 1.8.1)

The CSS should appear in the manifest:
```json
"css":{"async":[],"sync":["assets/style-[hash].css"]}
```

## Actual Behavior (with version 1.9.3)

The CSS array is empty:
```json
"css":{"async":[],"sync":[]}
```

## Workaround

Downgrade to version `1.8.1`:
```bash
npm install --save-dev @module-federation/vite@1.8.1
npm run build
```

## Files

- `src/App.tsx` - React component that imports CSS
- `src/index.css` - CSS file that should appear in manifest
- `vite.config.ts` - Vite configuration with Module Federation
- `package.json` - Dependencies (currently using 1.9.3)

