# Pull Request Draft for `react/react`

## Title

```text
[React] Add useGlobalState and useGlobalSelector hooks for shared client state
```

---

## Body

```markdown
## Summary

Adds two new client-side hooks—`useGlobalState` and `useGlobalSelector`—to `react` for lightweight, selector-based shared state across components without requiring Context provider boilerplate or introducing new Fiber dispatcher methods.

### Motivation

Apps frequently need fine-grained shared state where components subscribe only to the specific slice or derived value they read. Composing `useSyncExternalStore` with memoized path selectors lets components share a single external store with batched microtask notifications, immutable nested updates, and minimal re-renders while working across every renderer that supports `useSyncExternalStore` (with no breaking changes to the `Dispatcher` interface or custom renderers).

### API Overview

- **`useGlobalState(selector, initialValue?)`**
  - Subscribes to a path selector string (e.g. `'state'`, `'state.user.name'`, `'state.items[0].title'`) and returns `[value, setValue]`.
  - Root-level updates (`useGlobalState('state')`) shallow-merge into the global state object and notify all subscribers.
  - Nested path updates shallow-clone containers along `parentKeys` (using `shared/assign` for objects and `.slice()` for arrays) so parent-path selectors and concurrent snapshots never observe mutated references.
  - Missing intermediate parent paths throw `Error('<parentPath> not found')` (registered as production error code `674` in `scripts/error-codes/codes.json`).
  - Optional `initialValue` is applied once after mount inside `useEffect` (guarded by a ref) to avoid side effects during render and remain safe under StrictMode and concurrent rendering.
- **`useGlobalSelector(selector)`**
  - Read-only subscription accepting either a path string or a selector function `(state) => derivedValue`.
  - Path subscribers are only notified when the updated selector matches, is a parent path, or is a sub-path (dot or bracket notation).
  - Returns `undefined` if evaluating the selector throws.

### Implementation Details

- Added `packages/react/src/ReactGlobal.js`:
  - Built on `useCallback`, `useEffect`, `useMemo`, `useRef`, and `useSyncExternalStore` from `./ReactHooks`.
  - Batches listener notifications via `queueMicrotask` (with `Promise.resolve().then` and `setTimeout` fallbacks).
  - Caches parsed selector metadata and compiled path getters in a `Map`.
  - Uses `if (__DEV__)` gating around `window.GLOBAL_STATE` debug updates so production bundles incur no debug side effects or `process.env` reads.
  - Follows repository ESLint/Flow/Prettier rules (no `for...of`, no optional chaining, `@flow` types, `shared/assign`, `shared/isArray`, registered prod error code).
- Re-exported `useGlobalState` and `useGlobalSelector` from client entry points (not `ReactServer.js`, matching `useSyncExternalStore` and `useState`):
  - `packages/react/src/ReactClient.js`
  - `packages/react/index.js`
  - `packages/react/index.development.js`
  - `packages/react/index.experimental.js`
  - `packages/react/index.experimental.development.js`
  - `packages/react/index.stable.js`
  - `packages/react/index.stable.development.js`
  - `packages/react/index.fb.js`
- Registered production error code `"674": "%s not found"` in `scripts/error-codes/codes.json`.
- Added unit tests in `packages/react/src/__tests__/ReactGlobal-test.js`.

### Notes / Open Questions for Reviewers

- **Release channel / feature flag**: Currently exported from default, experimental, stable, and fb client entry points for visibility. Happy to gate these behind a new flag in `packages/shared/ReactFeatureFlags.js` and limit exports to `index.experimental*.js` (or pair with an RFC) per maintainer preference.
- **No `Root` helper exported**: Only `useGlobalState` and `useGlobalSelector` are exposed on the public `react` surface.
- **Client-only**: Deliberately omitted from `ReactServer.js` since mutable global state subscriptions are incompatible with React Server Components.

## How did you test this change?

Added `packages/react/src/__tests__/ReactGlobal-test.js` covering:
- Root state merge updates and subscriber notifications.
- One-time slice initialization via `useGlobalState`'s second argument.
- Immutable nested dot-path and bracket array-path updates, verifying parent reference changes and zero re-renders for unrelated sibling selectors.
- Function selectors and returning `undefined` when a selector throws.
- Throwing `'<parentPath> not found'` when updating a nested path whose parent is missing.

> **Before submitting, run locally and replace this block with the actual command outputs:**
> (Node, Yarn, and `node_modules` were not installed in the authoring environment, so these checks have not been executed yet.)
>
> ```bash
> yarn test packages/react/src/__tests__/ReactGlobal-test.js
> yarn test --prod packages/react/src/__tests__/ReactGlobal-test.js
> yarn linc
> yarn flow
> yarn prettier-check
> ```
>
> Note: In `yarn test --prod`, the `toThrow('state.missing not found')` assertion may need to match minified error code `674` (or be gated to DEV).
```

---

## Pre-Submission Checklist

- [ ] Fork `https://github.com/react/react` and confirm your branch is based on `main`.
- [ ] Run `yarn` in the repository root.
- [ ] Run `yarn test packages/react/src/__tests__/ReactGlobal-test.js` and `yarn test --prod packages/react/src/__tests__/ReactGlobal-test.js`, then paste the real output into **How did you test this change?**.
- [ ] Update the missing-parent error assertion in `ReactGlobal-test.js` if `yarn test --prod` reports minified error code `674`.
- [ ] Run `yarn prettier-check`, `yarn linc`, and `yarn flow` and confirm all pass.
- [ ] Complete the Meta CLA if you have not already.
- [ ] Delete `PR_USE_GLOBAL.md` before committing (or keep it outside your PR branch so it isn't included in the diff).
