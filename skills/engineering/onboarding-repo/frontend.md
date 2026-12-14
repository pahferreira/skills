# Frontend checks

Add these checks to your analysis when the context uses React (or React Native, Next.js, Remix, Expo). On another framework, apply the same two checks through its equivalents: Vue composables and `watch`, or Svelte runes and `$effect`. Report them in two extra sections after **Top reliability effort**.

## Custom hooks

Logic belongs in a **custom hook** when it has state or effects and either repeats across components or buries a component's rendering under its own bookkeeping. Look for:

- the same `useState` + `useEffect` + fetch/subscribe/handler cluster in two or more components
- components over ~150 lines whose first half is state and handlers
- domain rules (permissions, formatting, validation, pricing) written inline in JSX or handlers
- hooks that exist but are shallow, either wrapping one `useState` or returning a dozen loose values the caller must coordinate

Count hooks against components, and cite the three components where logic most needs extracting.

Done when every component directory has been scanned, and each finding names the hook it should become and its signature.

## Effect audit

List **every** `useEffect` and `useLayoutEffect` in the context (`rg -n "use(Layout)?Effect\(" <paths>`), and classify each one:

- **Sync**: keeps React in step with an external system (a subscription, a DOM API, a socket, a third-party widget) and cleans up after itself. This is the legitimate kind.
- **Event**: does work that belongs to a user interaction. It watches a state flag or a value that a handler set, then runs the submit, navigation, toast, analytics call, or request. Move it into the handler that caused it. This is the bug farm: it fires on remount, in Strict Mode, and on any other path that changes the same state, and it races the handler.
- **Derived**: computes state from props or other state, then calls `setState`. Compute it during render, wrapped in `useMemo` if expensive.
- **Reset**: resets state when a prop changes. Use a `key` on the component instead.
- **Fetch**: loads data with hand-rolled loading/error/abort handling. Move it to the repo's data layer (TanStack Query, SWR, a router loader, RSC) if it has one, or into a custom hook if not. Flag a missing abort or ignore-stale-response guard as a race bug.
- **Chain**: one effect sets state only to trigger another effect. Collapse the chain into the handler or into render.

Also flag effects with missing or suppressed dependencies (`eslint-disable` of `react-hooks/exhaustive-deps`), and effects without cleanup that subscribe, time, or listen.

Report:

```markdown
## Custom hooks
- Hooks: <n> · Components: <n> · Verdict: <logic encapsulated | partly | spread across components>
- <component `file:line`> → extract `use<Name>(<args>): <returns>` — <why>

## Effect audit
| Class | Count |
|---|---|
| Sync | n |
| Event | n |
| Derived | n |
| Reset | n |
| Fetch | n |
| Chain | n |

### Effects to remove
- `file:line` — <class> — <what it does> → <where the logic goes>
```

Done when the table's total equals the `rg` match count and every non-Sync effect is listed under **Effects to remove**.
