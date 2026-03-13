# Turborepo Non-deterministic hashOfExternalDependencies (Bun lockfiles)

Minimal reproduction for [vercel/turborepo#12252](https://github.com/vercel/turborepo/issues/12252).

## Reproduction

Two apps with different `vite` versions:

- `app-a`: `vite@^7.0.0` → resolves to hoisted `vite@7.x`
- `app-b`: `vite@^6.0.0` → resolves to workspace-scoped `vite@6.x`

```bash
bun install
for i in $(seq 1 10); do
  npx turbo build --dry=json 2>/dev/null \
    | jq '[.tasks[] | {taskId, hashOfExternalDependencies}]'
done
```

`app-a#build`'s `hashOfExternalDependencies` alternates between two values across runs.

## Root Cause

Three things interact to produce the bug:

1. **Bun's workspace-scoped resolution** (`bun/mod.rs:458`)
   `find_matching_version` checks workspace-scoped packages _before_ hoisted ones. For example, `@vitejs/plugin-react` declares `vite: "^5.2.0 || ^6 || ^7"` as a peer dep — when resolving this transitively, `resolve_package("apps/app-b", "vite", "^5.2.0")` returns `vite@6.x`, while `resolve_package("apps/app-a", "vite", "^5.2.0")` returns `vite@7.x`. Resolution is workspace-dependent.

2. **Cache key missing workspace_path** (`lib.rs:236`)
   The transitive dependency resolve cache omits `workspace_path` from keys, assuming resolution is workspace-independent:

   ```rust
   let wp = is_workspace_root_deps.then_some(self.workspace_path);
   ```

   This assumption is false for Bun lockfiles.

3. **Random workspace iteration order** (`lib.rs:131`)
   `all_transitive_closures` iterates workspaces via `HashMap::into_par_iter()`, which uses per-process random seeds. Whichever workspace resolves first populates the shared cache — other workspaces then get stale cached results.

Together: random iteration order → different workspace wins the cache → wrong transitive closure → different hash each run.

## Potential fix

Adding a `has_workspace_scoped_resolution()` method to the `Lockfile` trait (returning `true` only for Bun) and including `workspace_path` in cache keys when it returns `true` fixed the issue in local testing — deterministic across 10 runs on both this minimal repro and a real 19-workspace project. Other lockfile backends (pnpm, npm, yarn) keep the existing cache-sharing behavior since they return `false`.

Open to better approaches if there's a cleaner way to handle this.
