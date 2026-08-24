# AeroBeat Web Assembly Template

Use this template for `aerobeat-web-assembly`, the browser app composition and deployable product shell.

## Responsibility

Assembly owns the SPA root, service registration, dependency selection, integration tests, product demos, deployable builds, and release artifact wiring. It composes public exports from other `@aerobeat/web-*` packages. It does not own domain implementations, reusable UI components, shared contracts, vendor internals, or public documentation publishing.

## Folder Shape

```text
/
  README.md
  LICENSE.md
  .gitignore
  package.json
  package-lock.json
  index.html
  vite.config.js
  src/
    index.js
  test/
    setup/
  demo/
  scripts/
    build-release.js
    submit-release-to-github.js
  fixtures/
  assets/
  docs/
    decisions/
  .github/
    workflows/
  .plans/
  .beads/
  node_modules/
```

Assembly is the app exception: `node_modules`, app-level tests, demos, and Vite config live at the repo root. It does not use `.testbed/` as the primary dependency environment.

## Vite and Release Posture

Use Vite as the preferred app bundler and release artifact builder. Early release scripts must prove the raw `0.0.1` artifact path first:

1. `build-release` creates a raw, unminified proof artifact.
2. `submit-release-to-github` proves GitHub release submission wiring.
3. Later plans may add minified artifacts.
4. Future bytecode artifacts are machine-dependent and must not block the raw proof.

## Public Imports

Assembly may wire concrete services, but it must import other repos only through declared public `@aerobeat/web-*` exports. Do not reach into sibling `src/internal`, testbeds, or vendor-native object graphs.

## JavaScript Posture

- Use JavaScript, native ES modules, `// @ts-check`, and JSDoc.
- Every public service shape, event payload, state structure, and exported value needs JSDoc.
- Do not use `any`, star-shaped JSDoc escapes, or undocumented escape hatches.

## Web Component Rules

Assembly composes app screens and product flows from named `aero-*` Web Components owned by `aerobeat-web-ui` or a more specific UI repo. Do not create one-off visible controls in assembly.

## Browser Validation

Playwright checks must fail on unexpected console warnings and errors. App-level browser validation belongs at the assembly root.

When assembly hosts mobile or remote validation, `npm run dev` or a future `npm run testbed:serve` must document host binding, port policy, cache-busting/version display, QR/link output, and HTTPS or secure-context behavior for Tailscale devices.

## Validation

Run these commands before handoff:

```bash
npm run check
npm test
npm run test:browser
npm run build-release
```
