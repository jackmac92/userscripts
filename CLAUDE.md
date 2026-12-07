# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **publish target**, not a source repo. It holds webpack-built userscripts (Tampermonkey/Greasemonkey) pushed here by an upstream build ("gitlab autobot", commit message `api update`). There is no `package.json`, build, lint, or test setup here; `node_modules/` is untracked leftover.

- Do not hand-edit `*.user.js` bodies: they are webpack bundles and the next automated push overwrites them. Real source lives in a separate repo (not present here).
- Each script is a pair:
  - `<name>.user.js`: full bundle, starts with the `==UserScript==` header.
  - `<name>.meta.js`: header only, used by userscript managers for update checks. Its header must match the one at the top of `<name>.user.js`.
- `@version` format: `0.1.0.YYYY.M.D.H.MM` (build timestamp).
- Some headers point `@updateURL` at openuserjs.org (`jackm92` account); the repo is published there.

## Scripts

| Script | `@match` |
|---|---|
| `jacks-dev-helpers` | all sites; general dev utils |
| `run-in-all-tabs` | all sites; WIP |
| `cbi-gitlab-helpers` | `gitlab.cbinsights.com` |
| `nix-add-pkg-to-dotfiles` | `search.nixos.org` |

## Repo config

`.env` holds secret-scan toggles (`PRE_PUSH_CHECK_SECRETS`, `PRE_COMMIT_CHECK_SECRETS`, `SCAN_FOR_SECRETS`) read by the user's git hooks because this repo is public.
