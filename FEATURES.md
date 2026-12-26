# Features

Every feature of open-pages and where its code lives. Find the feature here, then open its area file for the code and tests.

**Keep it current in the same pull request.** Add or change the feature in its `feature-map` file, then run `node scripts/feature-map.mjs`, which writes the tables below. CI runs `node scripts/feature-map.mjs --check` and fails when a path is gone, or when a new folder or a file over 300 lines is in no feature.

No tag means live. _(partial)_ means some of it works. _(behind a flag)_ means off by default. _(retired, code remains)_ means do not build on it.

<!-- index:start -->

### [Rendering, export and tooling](feature-map/rendering-export-and-tooling.md)

| Feature | What it does | Start in |
| --- | --- | --- |
| Find and load pages | Turns every folder under pages/ into a page the viewer can list and open, and updates the list when files change. | `packages/core/src/vite/open-pages-plugin.ts` |
| Workspace settings file | One optional file that sets folders, port, base path, allowed hosts and what a build shows. | `packages/core/src/config.ts` |
| Page styling with Tailwind | Gives every React page Tailwind and the workspace's shadcn colors with no setup. | `packages/core/src/vite/open-pages-plugin.ts` |
| Theme colors on a page | A page that names a theme in its meta gets that theme's colors, fonts and corners in preview and export. | `packages/core/src/vite/themes-plugin.ts` |
| Email gallery and viewer | Browse email templates, check each one as HTML or plain text at desktop or phone width, and copy the HTML. | `packages/core/src/app/routes/email.tsx` |
| Email rendering | Renders a react-email component to HTML with inlined styles and a plain text version, and lists classes that did not resolve. | `packages/core/src/vite/emails-plugin.ts` |
| Export pages and emails | Builds each page into a plain folder that can be put on any static host, and each email into an HTML and a text file. | `packages/core/src/cli/export.ts` |
| Build the workspace as a static site | Makes a read-only copy of the viewer with every page, theme and email inside it. | `packages/core/src/cli/build.ts` |
| Versioned asset folder _(partial)_ | Lets a host put each build's JavaScript and CSS in its own folder, so an old tab keeps working after a new build is published, as long as the host keeps the earlier folders. | `packages/core/src/cli/build.ts` |
| Page thumbnails | Shows each page as a picture on its card: a saved image when the build has one, otherwise a small live copy of the page. | `packages/core/src/app/lib/page-thumb.tsx` |
| Thumbnail capture screen | A bare screen a host can open in a browser to list the pages and photograph each one when it says it is ready. | `packages/core/src/app/gallery-capture.tsx` |
| Dev server | Starts the live viewer, checks that the skills are current, and prints short readable messages. | `packages/core/src/cli/dev.ts` |
| Restart the server from the viewer | Restarts the dev server without going back to the terminal, for example after an update. | `packages/core/src/vite/routes/restart.ts` |
| Preview a build | Serves the built site locally to check it before publishing. | `packages/core/src/cli/preview.ts` |
| Command line and Vite version check | Declares every `open-pages` command, and stops with a clear fix when the workspace resolves a different version of Vite. | `packages/core/src/cli/run.ts` |
| Update open-pages | Checks npm for a newer version and installs it with the workspace's own package manager. | `packages/core/src/shared/update-package.ts` |
| Skills for coding agents | Written instructions that teach an agent to make pages, emails and themes, kept current in each workspace. | `packages/core/src/cli/sync.ts` |
| Shared shadcn components | The set of ready components every workspace gets, with a command that updates them and keeps the user's edits. | `packages/core/src/cli/sync-ui.ts` |
| Create a new workspace | Makes a ready workspace with a sample page, a sample email, components, skills, installed packages and a first git commit. | `packages/cli/src/index.ts` |
| Package exports | The types and helpers a workspace can import from the package, plus asset types and viewer languages. | `packages/core/src/index.ts` |
| Demo workspace | A sample workspace that runs the local code, for trying a change by hand. | `apps/demo/open-pages.config.ts` |
| Documentation site | The public guide to writing, inspecting and exporting pages. | `docs/docs.json` |
| Marketing site | The one-page public site that explains the framework. | `apps/web/app/page.tsx` |
| Checks on pull requests | Runs format, lint, types, unit tests and browser tests, and checks this map. | `.github/workflows/ci.yml` |
| Release to npm | Every merge to main tags the next version, publishes both packages and writes the release notes. | `.github/workflows/release.yml` |

### [Viewer and editing](feature-map/viewer-and-editing.md)

| Feature | What it does | Start in |
| --- | --- | --- |
| Page browser | The home screen that lists every page with a thumbnail, search and sort. | `packages/core/src/app/routes/home.tsx` |
| Rename, duplicate, move and delete a page _(partial)_ | The menu on a page card that changes the page's title, copies it, puts it in a folder or removes it. | `packages/core/src/vite/routes/pages.ts` |
| Folders and sidebar | The left panel where a person groups pages into named folders, picks an icon, and drags pages and folders around. | `packages/core/src/app/components/sidebar/sidebar.tsx` |
| Command menu | A search box that jumps to pages, emails and folders or runs a viewer action. | `packages/core/src/app/components/command/command-menu.tsx` |
| Page viewer | The screen that shows one page with desktop, tablet and phone widths, reload, and open in a new tab. | `packages/core/src/app/routes/page.tsx` |
| Live preview of a React page | The iframe that runs the real page component and updates when the file changes, without reloading the viewer. | `packages/core/src/app/frame/main.tsx` |
| Plain HTML pages | A page can be an index.html file with its own CSS and scripts instead of a React component. | `packages/core/src/vite/open-pages-plugin.ts` |
| Inspect mode _(partial)_ | Hover and click any element on a page or email to see its tag, text and source line. | `packages/core/src/app/frame/inspect.ts` |
| Comments for the agent | Leave a note on a selected element, which is saved as an invisible marker in the source for an agent to apply. | `packages/core/src/vite/routes/comments.ts` |
| Agent cursor | A small file that tells a coding agent which page is open and which element is selected, so "make this bigger" works. | `packages/core/src/vite/current-plugin.ts` |
| Switch to a hosted editor _(behind a flag)_ | On a built site, the Inspect button can reload the page with `?edit=1` so a host can serve the live editor instead. | `packages/core/src/app/lib/hosted-editor.ts` |
| Theme gallery | Browse the workspace's themes, see a live demo, read the theme's notes and see which pages use it. | `packages/core/src/app/components/themes/themes-gallery.tsx` |
| Asset manager _(partial)_ | Upload, preview, rename, sort and filter the images, fonts and other files shared by all pages. | `packages/core/src/app/components/asset-view.tsx` |
| Delete an asset that pages use _(partial)_ | Shows which pages use the file, then puts a placeholder in each page before deleting it. | `packages/core/src/editing/revert-asset.ts` |
| Logo search | Find a company logo and add its SVG to the shared assets. | `packages/core/src/vite/routes/svgl.ts` |
| Google Fonts search | Find a Google font, preview it, and download one weight into the shared assets. | `packages/core/src/vite/routes/gfonts.ts` |
| Viewer language | Show the viewer in English, Japanese, Simplified Chinese or Traditional Chinese. | `packages/core/src/app/lib/locale-store.ts` |
| Light and dark viewer | Switch the viewer between light, dark and the system setting. | `packages/core/src/app/components/theme-toggle.tsx` |
| Viewer interface parts _(partial)_ | The buttons, dialogs and menus the viewer itself is made of. | `packages/core/src/app/components/ui` |
| Edit page source by click _(retired, code remains)_ | An API that changes text, styles or images of one element in the page source by line and column. | `packages/core/src/editing/edit-ops.ts` |
| Per-page design values _(retired, code remains)_ | An API that reads and writes a design object of colors, fonts and sizes in a page's source. | `packages/core/src/vite/design-plugin.ts` |

<!-- index:end -->
