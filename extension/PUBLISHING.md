# Publishing guide — TmuxAgents

## 0. Verify package metadata

Originally forked from `Danesed/claude-tmux-sidebar`, published as
`joor0x.tmux-agents` from the `joor0x/tmux-agents` repository.

## Releasing (automated)

Pushing a `v*` tag runs `.github/workflows/release.yml`, which checks, packages,
attaches the `.vsix` to a GitHub Release and publishes it to the Visual Studio
Marketplace (VS Code) and Open VSX (VSCodium / Cursor).

```bash
# from extension/: bump package.json only (npm does not commit or tag from a subfolder)
npm version minor --no-git-tag-version     # skip if package.json already has the version
git commit -am "chore: release X.Y.Z"
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin main vX.Y.Z
```

The two publish steps are independent: if the Marketplace step fails, so does the
run, but Open VSX is still attempted.

One-time setup:

1. Create the `joor0x` publisher (section 2) and its Trusted Publishing policy
   (section 3). The Marketplace step uses OIDC, so it needs no token.
2. Create the `joor0x` Open VSX namespace (section 4) and store its token:

   ```bash
   gh secret set OVSX_PAT -R joor0x/tmux-agents
   ```

The sections below describe the manual equivalent.

## 1. Publish the source on GitHub

```bash
cd tmux-agents
git add -A && git commit -m "TmuxAgents v1.0.0"
git branch -M main
git remote add origin https://github.com/joor0x/tmux-agents.git
git push -u origin main
```

(Optional) tag releases and attach the `.vsix` to a GitHub Release.

## 2. Create a Marketplace publisher (one time)

1. Sign in at https://marketplace.visualstudio.com/manage with a Microsoft
   account.
2. **Create publisher** — the **ID** you choose goes into `package.json`
   (`"publisher"`).

## 3. Allow the release workflow to publish (one time)

At https://marketplace.visualstudio.com/manage open the publisher, then
**Trusted Publishing → Create**:

| Field | Value |
|---|---|
| Policy name | `Release workflow` |
| Repository owner | `joor0x` |
| Repository | `tmux-agents` |
| Workflow | `release.yml` |
| Environment | leave empty |

The values must match the workflow exactly: renaming `release.yml`, the
repository, or adding a GitHub environment means updating the policy.
`vsce publish --oidc` needs `@vscode/vsce` 4 and Node.js 22 or later, and only
works inside GitHub Actions.

Manual fallback: upload the `.vsix` at
https://marketplace.visualstudio.com/manage. Avoid Personal Access Tokens; Azure
DevOps retires the global ones on January 27, 2027.

## 4. (Optional) Open VSX — for Cursor / VSCodium users

One time:

1. Sign in at https://open-vsx.org with GitHub.
2. In the profile settings, link an Eclipse account (with the same GitHub
   username filled in) and sign the **Publisher Agreement**. Publishing is
   rejected without it.
3. Create a token under **Settings → Access Tokens**.
4. Create the namespace; it must match `"publisher"` in `package.json`.

```bash
read -rs OVSX_PAT && export OVSX_PAT       # keeps the token out of shell history
npx ovsx create-namespace joor0x
npx ovsx publish tmux-agents-<version>.vsix
```

Creating a namespace does not make it verified. To get the verified badge, claim
ownership with an issue at https://github.com/EclipseFdn/open-vsx.org/issues.

## 5. Checklist before publishing

- [ ] `publisher`, `repository`, `homepage`, `bugs` updated
- [ ] real `icon.png` (≥ 128×128) in place
- [ ] `README.md` looks right (it's the Marketplace page)
- [ ] `npm run check` passes
- [ ] `TESTING.md` smoke test passes for both tabs and scrolling
- [ ] `CHANGELOG.md` updated
- [ ] `npm run package` (from `extension/`) builds with no errors
- [ ] installed the built `.vsix` and smoke-tested on a real remote machine
- [ ] LICENSE present (MIT)
