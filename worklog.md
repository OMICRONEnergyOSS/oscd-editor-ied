# IED theming rollout worklog

## Goal

Allow distributions to override individual MD3 roles while retaining
`--oscd-theme-*` palette mapping and Solarized fallbacks. Roll out the shared
contract through oscd-ui, oscd-shell and this IED plugin without abruptly
changing shell-to-plugin inheritance.

## Scope and decisions

- For each mapped MD3 role, resolve `--override--md-sys-*` first, then the
  existing `--oscd-theme-*` slot, then its current Solarized fallback. Roles
  without palette slots, including scrim and shadow, retain their fallback
  after the explicit override.
- Update oscd-shell to the shared mapper contract, but keep its current
  host-level mapping and inheritance into plugins during this first rollout.
- Update the IED to consume the shared mapper contract at its existing plugin
  root. Keep SCL-dialog component-specific tokens separate unless tests show
  they need to change.
- After the core changes are released and rolled out, statically audit all
  OMICRONEnergyOSS-maintained plugins, including maintained forks, for likely
  reliance on shell-provided MD3 roles. Remediate outliers before proposing
  any later shell isolation.
- Shell isolation is a separate future decision, not part of this rollout.

## Proposed sequence

1. Confirm the oscd-ui, oscd-shell and IED workspaces/branches and inspect
   their current changes before editing. Preserve all existing user changes.
2. Update oscd-ui's mappings, focused tests and theming documentation.
3. Update oscd-shell to the new mapper contract while retaining current
   inheritance; test shell appearance and override pass-through.
4. Update the IED dependency and use the shared mapper; test palette,
   explicit role overrides, fallbacks and representative dialogs/panes.
5. Verify the integration across the actual shell and IED shadow boundaries;
   record release and migration guidance.
6. After the core changes are released and rolled out, statically audit
   maintained plugins and fix likely outliers. Bring any later
   shell-isolation proposal back for separate review.

## Acceptance criteria

- Explicit `--override--md-sys-*` inputs take precedence over palette values.
- Missing overrides retain palette behavior and Solarized fallbacks, including
  partial palettes and roles without palette slots.
- The shell continues styling itself and passing its mapped values to plugin
  descendants in this phase.
- The IED resolves overrides through the shared mapper without duplicating
  mappings or changing unrelated SCL-dialog token behavior.
- Focused tests and browser integration checks pass in all three projects.

## Step status

| Phase | Status | Notes |
|---|---|---|
| Core mapper, shell guidance and IED adoption | done | Source, docs and focused behavior checks are complete |
| IED investigation cleanup | done | Removed temporary demo and simplified the mapper test |
| Maintained-plugin audit and remediation | deferred | Begin after the core packages are released and rolled out |

## Step 2 Completion Summary

### Files changed

- Removed `demo/theme-investigation.html` and `demo/theme-investigation.js`,
  and removed the temporary pink override from `demo/index.html`.
- `src/oscd-editor-ied.spec.ts` — replaced the nested-pane theme test with a
  focused plugin mapper check. Alternating pane backgrounds are no longer
  directly tested by this spec.
- Kept the staged `demo/academy-theme.css` and existing dependency updates as
  requested. The user approved this cleanup and the shorter test.

### Verification

- `npm run build && npm test` — passed; 130 tests.
- `npm run lint` — passed.

## Step 1 Completion Summary

### Files changed

- `oscd-ui/oscd-md3-mappings.ts` — each of the 28 roles now prefers its
  `--override--md-sys-*` input before palette and Solarized fallbacks.
- `oscd-ui/oscd-md3-mappings.spec.ts` — checks complete role coverage,
  override precedence, slotless roles and propagation through nested mapped
  shadow hosts.
- `oscd-ui/THEMING.md` — documents override naming, precedence and inheritance.
- `oscd-shell/THEMING.md` — documents the distro-level override contract and
  its propagation through the shell.
- `oscd-editor-ied/src/oscd-editor-ied.ts` — applies the imported shared
  mapper before plugin styles.
- `oscd-editor-ied/src/oscd-editor-ied.spec.ts` — verifies palette mapping
  through nested panes without setting test theme values on `document.body`.

### Issues found during integration (fixed)

1. **IED mapper was imported but not applied.** The plugin's `static styles`
   array contained only local CSS, leaving MD3 roles empty; the shared mapper
   is now its first style.

### Verification

- `cd /home/steren00/code/OmicronEnergyOSS/oscd-ui && npm test` — 305 passed.
- `cd /home/steren00/code/OmicronEnergyOSS/oscd-ui && npm run lint` — passed.
- `cd /home/steren00/code/stee-re/oscd-shell && npm run build && npm test` —
  191 passed with lockfile dependencies.
- `cd /home/steren00/code/stee-re/oscd-shell && npm run lint` — passed.
- `cd /home/steren00/code/OmicronEnergyOSS/oscd-editor-ied && npm run build && npm test` —
  130 passed with lockfile dependencies.
- `cd /home/steren00/code/OmicronEnergyOSS/oscd-editor-ied && npm run lint` —
  passed.
- Shell and IED integration suites also passed against the local built mapper.
  Their temporary dependency installs were restored with `npm ci --ignore-scripts`;
  installed versions again match their lockfiles.

## Risks and boundaries

- Plain inherited `--md-sys-*` values are not a reliable override when a host
  mapper declares the same role; distributions must use the named override
  input.
- Continuing shell inheritance preserves current compatibility but leaves
  plugins temporarily coupled to shell defaults. Audit and remediate likely
  dependencies before considering isolation.
- No package release or version bump was made. Shell and IED lockfiles still
  resolve older published oscd-ui versions; refresh them after the new
  oscd-ui patch is released before relying on override behavior in downstream
  installs.
- Do not start a server or alter unrelated package, lockfile, demo or theme
  changes in the current checkout.

## Current status

- Implementation approved by the user on 2026-12-21 with “ok, please
  proceed,” covering the revised core-first scope above. Shell-to-plugin
  inheritance stays in place; shell isolation remains deferred.
- Core implementation and validation are complete locally. No commits,
  pushes, package releases or broad plugin migrations were performed.
- oscd-ui and oscd-shell are on `feat/oscdMd2Mapping-update` after the user's
  rebase and branch setup; both worktrees were clean when checked. IED remains
  on `main` with existing user changes that must be preserved.
- The maintained-plugin audit starts after release and rollout of the core
  changes; shell isolation requires a separate later decision.
- The detailed investigation and prior evidence are preserved in
  `worklog.old.md`.
