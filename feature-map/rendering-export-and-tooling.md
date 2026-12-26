# Rendering, export and tooling

Part of the [feature map](../FEATURES.md). Edit this file, then run `node scripts/feature-map.mjs`.

**How it works**

- `packages/core` is the published runtime, `packages/cli` is the published scaffolder, `apps/demo` is a workspace for trying changes, and `apps/web` is the marketing site.
- The `open-pages` command starts in `packages/core/src/cli/bin.ts` and its subcommands are declared in `packages/core/src/cli/run.ts`. Only dev, build, preview and export run Vite in the user's workspace.
- `packages/core/src/vite/config.ts` builds the one Vite config used by dev, build and preview. Its root is the viewer app inside the package, and `@` points at the user's workspace.
- Plugins in `packages/core/src/vite` turn workspace files into virtual modules (pages, emails, themes, config, previews) that the viewer imports.
- React pages run in the browser. Emails are rendered on the server with the workspace's own copy of React and react-email.
- `open-pages dev` runs two processes: a supervisor and the server it forks, so the viewer can restart the server (`packages/core/src/cli/dev.ts`).
- The viewer app ships as source and is compiled by the user's Vite. `packages/core/src/package-files.test.ts` checks that every file it imports is in the npm package.
- `packages/core/skills` and `packages/core/workspace` are the originals. The copies in `apps/demo`, `packages/core/e2e` and the scaffold template are generated from them.

**Names that mislead**

- **`packages/cli`**: the scaffolder behind `npm create`. The `open-pages` command lives in `packages/core/src/cli`.
- **build and export**: build makes the whole viewer as a static site in dist/. Export makes one plain folder per page or email in export/.
- **preview**: the CLI command serves the built site. The live preview is `open-pages dev`.
- **.documents and __documents**: the folder holds saved thumbnails of pages. The route is the screen used to take them.
- **--assets-dir and assetsDir**: the flag names the folder for built files. The config field names the workspace folder of shared images and fonts.

**Traps**

- The page list reads titles with a simple pattern in `packages/core/src/vite/open-pages-plugin.ts` that stops at the first quote or apostrophe. A page named "Bob's page" exports with the title "Bob". Descriptions and email subjects have the same limit.
- `--assets-dir` applies to the viewer only. `packages/core/src/cli/build.ts` does not pass it on for HTML pages, so their files stay in assets/.
- `packages/core/src/cli/preview.ts` has no option for the output folder or base path, so it does not serve a build made with `--out-dir`, and a build made with `--base` on the command line loads its files from the wrong path.
- Updating from the viewer syncs only the skills. `open-pages update` on the command line also syncs the shadcn files.
- An exported page with the id `emails` uses the same folder as the exported emails.
- `showPageBrowser` and `showPageUi` only change a build. The dev server always shows both.
- A theme with a .css file but no .md file is applied by export and ignored by the preview, because `packages/core/src/vite/themes-plugin.ts` lists themes by their .md files.
- `apps/web/package.json` has no typecheck script, so the typecheck job in `.github/workflows/ci.yml` skips the marketing site.
- `apps/web/wrangler.jsonc` still names a different project and domain than the one in `apps/web/app/layout.tsx`.
- `README.md` asks for an older Node version than `packages/core/package.json` allows.
- `docs/reference/cli.mdx` does not list the `--base` and `--assets-dir` flags of build.

## Find and load pages

Turns every folder under pages/ into a page the viewer can list and open, and updates the list when files change.

- Reach: runs in dev, build and export
- Start: `packages/core/src/vite/open-pages-plugin.ts`
- Code: `packages/core/src/vite/config.ts` (all plugins and aliases), `packages/core/src/app/lib/pages.ts` (viewer side), `packages/core/src/app/lib/sdk.ts` (what a page module exports)
- Data: pages/<id>/ in the workspace
- Proof: `packages/core/src/vite/open-pages-plugin.test.ts`, `packages/core/e2e/tests/hmr.spec.ts`
- Docs: `docs/authoring/pages.mdx`

## Workspace settings file

One optional file that sets folders, port, base path, allowed hosts and what a build shows.

- Reach: open-pages.config.ts in the workspace, read once at start
- Start: `packages/core/src/config.ts`
- Code: `packages/core/src/vite/open-pages-plugin.ts` (loads it), `packages/core/src/vite/config.ts` (applies it)
- Proof: `packages/core/e2e/tests/build.spec.ts` (build options only)
- Docs: `docs/reference/config.mdx`

## Page styling with Tailwind

Gives every React page Tailwind and the workspace's shadcn colors with no setup.

- Reach: class names in any React page
- Start: `packages/core/src/vite/open-pages-plugin.ts`
- Code: `packages/core/workspace/styles` (default stylesheet), `packages/core/src/app/frame/main.tsx` (loads it in the preview), `packages/core/src/cli/export.ts` (loads it in the export)
- Data: styles/globals.css in the workspace, or the path set in components.json
- Proof: `packages/core/e2e/tests/shadcn.spec.ts`, `packages/core/e2e/tests/build.spec.ts`
- Docs: `docs/authoring/styling.mdx`

## Theme colors on a page

A page that names a theme in its meta gets that theme's colors, fonts and corners in preview and export.

- Reach: `theme` in a page's meta export
- Start: `packages/core/src/vite/themes-plugin.ts`
- Code: `packages/core/src/app/frame/main.tsx` (preview), `packages/core/src/cli/export.ts` (export), `packages/core/skills/create-theme` (how an agent writes one)
- Data: themes/<id>.css in the workspace, used by the preview and listed in the viewer only when themes/<id>.md exists
- Proof: `packages/core/e2e/tests/shadcn.spec.ts`, `packages/core/e2e/tests/build.spec.ts`
- Docs: `docs/authoring/themes.mdx`

## Email gallery and viewer

Browse email templates, check each one as HTML or plain text at desktop or phone width, and copy the HTML.

- Reach: `/emails` and `/e/<id>` in the viewer
- Start: `packages/core/src/app/routes/email.tsx`
- Code: `packages/core/src/app/routes/emails.tsx` (gallery), `packages/core/src/app/lib/emails.ts` (email list)
- Data: localStorage open-pages:email-viewport
- Proof: `packages/core/e2e/tests/emails.spec.ts`
- Docs: `docs/authoring/emails.mdx`

## Email rendering

Renders a react-email component to HTML with inlined styles and a plain text version, and lists classes that did not resolve.

- Reach: `/__email/<id>/index.html`, `.txt` and `.json` on the dev server. Export and build write only the HTML and text files
- Start: `packages/core/src/vite/emails-plugin.ts`
- Code: `packages/core/src/cli/export.ts` (static files), `packages/core/skills/create-email` (how an agent writes one)
- Data: emails/<id>/index.tsx in the workspace
- Proof: `packages/core/src/vite/emails-plugin.test.ts`, `packages/core/e2e/tests/emails.spec.ts`
- Docs: `docs/authoring/emails.mdx`

## Export pages and emails

Builds each page into a plain folder that can be put on any static host, and each email into an HTML and a text file.

- Reach: `open-pages export [ids]`
- Start: `packages/core/src/cli/export.ts`
- Code: `packages/core/src/vite/open-pages-plugin.ts` (page list, title and theme), `packages/core/src/vite/emails-plugin.ts` (email rendering)
- Data: export/<id>/ and export/emails/<id>/ in the workspace
- Proof: `packages/core/e2e/tests/build.spec.ts`, `packages/core/e2e/tests/emails.spec.ts`
- Docs: `docs/export.mdx`

## Build the workspace as a static site

Makes a read-only copy of the viewer with every page, theme and email inside it.

- Reach: `open-pages build`, with `--base` and `--out-dir`
- Start: `packages/core/src/cli/build.ts`
- Code: `packages/core/src/vite/config.ts` (config), `packages/core/src/cli/export.ts` (HTML pages and emails)
- Data: dist/ in the workspace
- Proof: `packages/core/e2e/tests/build.spec.ts`
- Docs: `docs/reference/cli.mdx`

## Versioned asset folder

Lets a host put each build's JavaScript and CSS in its own folder, so an old tab keeps working after a new build is published, as long as the host keeps the earlier folders.

- Reach: `open-pages build --assets-dir <dir>`
- Start: `packages/core/src/cli/build.ts`
- Code: `packages/core/src/cli/run.ts` (flag)
- Proof: none
- Status: partial, HTML pages ignore the flag

## Page thumbnails

Shows each page as a picture on its card: a saved image when the build has one, otherwise a small live copy of the page.

- Reach: cards on the home and theme screens
- Start: `packages/core/src/app/lib/page-thumb.tsx`
- Code: `packages/core/src/vite/published-previews-plugin.ts` (adds saved images to a build)
- Data: pages/.documents/ in the workspace, read only by a build
- Proof: `packages/core/src/vite/published-previews-plugin.test.ts`, `packages/core/e2e/tests/home.spec.ts`

## Thumbnail capture screen

A bare screen a host can open in a browser to list the pages and photograph each one when it says it is ready.

- Reach: `/__documents` and `/__documents?id=<id>`, not linked from the viewer
- Start: `packages/core/src/app/gallery-capture.tsx`
- Code: `packages/core/src/app/main.tsx` (picks this screen by path)
- Proof: `packages/core/e2e/tests/gallery-capture.spec.ts`

## Dev server

Starts the live viewer, checks that the skills are current, and prints short readable messages.

- Reach: `open-pages dev`
- Start: `packages/core/src/cli/dev.ts`
- Code: `packages/core/src/cli/ui.ts` (terminal output), `packages/core/src/vite/api-plugin.ts` (dev routes), `packages/core/src/vite/routes/watchers.ts` (tells the viewer when folders or assets change)
- Proof: `packages/core/src/cli/ui.test.ts`, `packages/core/e2e/tests/dev-api.spec.ts`
- Docs: `docs/reference/cli.mdx`

## Restart the server from the viewer

Restarts the dev server without going back to the terminal, for example after an update.

- Reach: Restart server in the command menu or the sidebar footer
- Start: `packages/core/src/vite/routes/restart.ts`
- Code: `packages/core/src/cli/dev.ts` (starts the server again), `packages/core/src/app/lib/use-restart-server.ts` (waits for the new process)
- Proof: `packages/core/e2e/tests/dev-api.spec.ts` (status route only)

## Preview a build

Serves the built site locally to check it before publishing.

- Reach: `open-pages preview`
- Start: `packages/core/src/cli/preview.ts`
- Data: dist/ in the workspace
- Proof: `packages/core/e2e/tests/build.spec.ts`
- Docs: `docs/reference/cli.mdx`

## Command line and Vite version check

Declares every `open-pages` command, and stops with a clear fix when the workspace resolves a different version of Vite.

- Reach: any `open-pages` command. The version check runs before dev, build, preview and export
- Start: `packages/core/src/cli/run.ts`
- Code: `packages/core/src/cli/preflight.ts` (version check), `packages/core/src/cli/bin.ts` (entry), `packages/core/bin.js` (published command)
- Proof: `packages/core/src/cli/run.test.ts`, `packages/core/src/cli/preflight.test.ts`, `packages/core/e2e/tests/cli.spec.ts`
- Docs: `docs/reference/cli.mdx`

## Update open-pages

Checks npm for a newer version and installs it with the workspace's own package manager.

- Reach: `open-pages update`, or the update prompt in the sidebar footer
- Start: `packages/core/src/shared/update-package.ts`
- Code: `packages/core/src/cli/update.ts` (command), `packages/core/src/vite/routes/update.ts` (viewer routes), `packages/core/src/app/components/sidebar/sidebar-footer.tsx` (prompt)
- Proof: `packages/core/src/vite/routes/update.test.ts`, `packages/core/e2e/tests/dev-api.spec.ts`
- Docs: `docs/reference/cli.mdx`

## Skills for coding agents

Written instructions that teach an agent to make pages, emails and themes, kept current in each workspace.

- Reach: .agents/skills in a workspace, `open-pages sync:skills`, and a check when dev starts
- Start: `packages/core/src/cli/sync.ts`
- Code: `packages/core/skills` (the skills), `packages/core/skills/page-authoring` (page rules), `packages/core/skills/create-page` (new page steps)
- Data: .agents/skills with links in .claude/skills in the workspace
- Proof: `packages/core/e2e/tests/cli.spec.ts`
- Docs: `docs/for-agents.mdx`

## Shared shadcn components

The set of ready components every workspace gets, with a command that updates them and keeps the user's edits.

- Reach: `@/ui/*` imports in a page, and `open-pages sync:ui`
- Start: `packages/core/src/cli/sync-ui.ts`
- Code: `packages/core/workspace` (the original files), `packages/core/workspace/deps.json` (packages they need), `packages/cli/scripts/sync-workspace-ui.mjs` (copies them to the demo and test workspaces)
- Data: ui/.sync-manifest.json in the workspace, a hash per file
- Proof: `packages/core/src/cli/sync-ui.test.ts`, `packages/core/e2e/tests/shadcn.spec.ts`
- Docs: `docs/authoring/components.mdx`

## Create a new workspace

Makes a ready workspace with a sample page, a sample email, components, skills, installed packages and a first git commit.

- Reach: `npm create @autono/open-pages@latest`
- Start: `packages/cli/src/index.ts`
- Code: `packages/cli/src/init.ts` (copies the template), `packages/cli/src/package-manager.ts` (picks npm, pnpm, yarn or bun), `packages/cli/src/git.ts` (first commit), `packages/cli/template` (the files), `packages/cli/scripts/sync-template-skills.mjs` (copies skills and components in at build time)
- Proof: `packages/cli/src/init.test.ts`, `packages/cli/src/package-manager.test.ts`
- Docs: `docs/quickstart.mdx`

## Package exports

The types and helpers a workspace can import from the package, plus asset types and viewer languages.

- Reach: `@autono/open-pages` and its `vite`, `locale` and `env` entries
- Start: `packages/core/src/index.ts`
- Code: `packages/core/src/vite/index.ts` (Vite config), `packages/core/src/locale/index.ts` (languages), `packages/core/env.d.ts` (image and font types), `packages/core/tsdown.config.ts` (library build)
- Proof: `packages/core/src/package-files.test.ts`

## Demo workspace

A sample workspace that runs the local code, for trying a change by hand.

- Reach: `pnpm dev:demo`
- Start: `apps/demo/open-pages.config.ts`
- Code: `apps/demo/pages` (sample pages), `apps/demo/emails` (sample emails), `apps/demo/themes` (sample themes)
- Proof: none
- Docs: `apps/demo/README.md`

## Documentation site

The public guide to writing, inspecting and exporting pages.

- Reach: docs.openpages.sh
- Start: `docs/docs.json`
- Code: `docs/index.mdx` (first page), `docs/authoring` (writing guides), `docs/reference` (commands and settings)
- Proof: none

## Marketing site

The one-page public site that explains the framework.

- Reach: openpages.sh, or `pnpm dev:web`
- Start: `apps/web/app/page.tsx`
- Code: `apps/web/app/layout.tsx` (title and share tags), `apps/web/app/opengraph-image.tsx` (share image), `apps/web/app/global.css` (styles), `apps/web/wrangler.jsonc` (hosting settings)
- Proof: none

## Checks on pull requests

Runs format, lint, types, unit tests and browser tests, and checks this map.

- Reach: every pull request into main and every push to main
- Start: `.github/workflows/ci.yml`
- Code: `packages/core/playwright.config.ts` (browser tests), `packages/core/e2e/tests/helpers.ts` (makes a scratch workspace), `packages/core/e2e/fixture` (test workspace)
- Proof: none

## Release to npm

Every merge to main tags the next version, publishes both packages and writes the release notes.

- Reach: push to main, skipped by `[skip release]` in the merge commit, or run by hand for an existing tag
- Start: `.github/workflows/release.yml`
- Code: `tools/release/stamp-version.mjs` (writes the version into both packages during the run)
- Data: the git tag is the version, nothing is committed back
- Proof: none
- Docs: `CONTRIBUTING.md`
