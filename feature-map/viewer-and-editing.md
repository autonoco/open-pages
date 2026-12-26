# Viewer and editing

Part of the [feature map](../FEATURES.md). Edit this file, then run `node scripts/feature-map.mjs`.

**How it works**

- The viewer is a React app served by Vite from the installed package. `packages/core/src/app/main.tsx` starts it and `packages/core/src/app/app.tsx` holds the routes: home, themes, assets, emails, one page, one email.
- Each page runs in its own iframe. `packages/core/src/app/lib/frame.ts` builds the iframe URLs and lists every message the two windows send each other with postMessage.
- React pages and theme demos mount through `packages/core/src/app/frame/main.tsx`. HTML pages and emails are served as whole documents by the dev server.
- There is no database. Pages, emails, themes and assets are files in the user's workspace. Folders are saved in pages/.folders.json, and comments are markers inside the page source.
- Most file writes go through dev server routes registered in `packages/core/src/vite/api-plugin.ts`, with the shared path checks in `packages/core/src/vite/routes/context.ts`. Two plugins also write: `packages/core/src/vite/design-plugin.ts` (its own `/__design` route) and `packages/core/src/vite/current-plugin.ts` (the current page, from a websocket message). A built site has none of these, so its controls are hidden.
- `packages/core/src/http/request-guard.ts` checks the origin of every request that writes, and the content type only where a route asks for a JSON body, so not on asset uploads.
- Viewer choices such as sort, viewport, theme and language live in the browser's localStorage.

**Names that mislead**

- **Doc**: in component and locale names (docActions, ThemeDocCard) a doc is a page.
- **Draft**: every page that is in no folder. It is not a publishing state.
- **Theme**: a file bundle that styles pages. The light and dark switch in `packages/core/src/app/components/theme-toggle.tsx` only changes the viewer.
- **`packages/core/src/app/components/ui`**: the viewer's own buttons and dialogs. Pages use the set in `packages/core/workspace`.
- **/__page and /__pages**: the first serves an HTML page to the iframe, the second renames, duplicates and deletes pages.

**Traps**

- Deleting an asset that a page uses rewrites the page to import ImagePlaceholder from the package (`packages/core/src/editing/revert-asset.ts`), but `packages/core/src/index.ts` does not export it. The page then fails to load.
- A clicked element carries only line and column, not its file. `packages/core/src/vite/loc-tags-plugin.ts` also tags component files inside a page folder, while comments and the agent cursor always point at the page's index.tsx. Clicking an element from a component file gives a wrong location.
- Rename, duplicate, comments and asset usage only open index.tsx (`packages/core/src/editing/page-ops.ts`, `packages/core/src/vite/routes/context.ts`). They fail for HTML pages and for index.jsx, index.ts and index.js pages, but the card menu is shown for all of them.
- The used and unused labels read only each page's index.tsx (`packages/core/src/vite/routes/assets.ts`). An asset used from a component file, a stylesheet, an HTML page or an email shows as unused.
- The delete dialog counts only direct image tags, so an asset used only as a background or a prop is deleted with no warning.
- Renaming an asset does not change the imports that use it.
- `docs/authoring/assets-and-fonts.mdx` says the Assets view lists every page's files. `packages/core/src/app/routes/assets.tsx` shows only the shared assets folder.
- Labels in `packages/core/src/app/routes/page.tsx` are written in English and ignore the language switch.

## Page browser

The home screen that lists every page with a thumbnail, search and sort.

- Reach: `/` in the viewer, unless the build turns the page browser off
- Start: `packages/core/src/app/routes/home.tsx`
- Code: `packages/core/src/app/routes/home-shell.tsx` (sidebar, folder filter and layout around it), `packages/core/src/app/lib/pages.ts` (page list), `packages/core/src/app/lib/use-page-titles.ts` (titles)
- Data: localStorage open-pages:home-sort, selected folder in the `f` query value
- Proof: `packages/core/e2e/tests/home.spec.ts`

## Rename, duplicate, move and delete a page

The menu on a page card that changes the page's title, copies it, puts it in a folder or removes it.

- Reach: three-dot menu on a card on the home screen, dev server only
- Start: `packages/core/src/vite/routes/pages.ts`
- Code: `packages/core/src/editing/page-ops.ts` (file changes and title rewrite), `packages/core/src/app/routes/home.tsx` (menu and dialogs), `packages/core/src/app/lib/folders.ts` (client calls)
- Data: pages/<id>/ in the workspace, title in the page's meta export
- Proof: `packages/core/src/editing/page-ops.test.ts`, `packages/core/e2e/tests/dev-api.spec.ts`
- Status: partial, rename and duplicate fail for pages whose entry file is not index.tsx

## Folders and sidebar

The left panel where a person groups pages into named folders, picks an icon, and drags pages and folders around.

- Reach: sidebar on the home screen, or the menu on a phone
- Start: `packages/core/src/app/components/sidebar/sidebar.tsx`
- Code: `packages/core/src/app/components/sidebar/folder-item.tsx` (one row, rename and drop), `packages/core/src/app/components/sidebar/icon-picker.tsx` (emoji or color), `packages/core/src/vite/routes/folders.ts` (dev routes), `packages/core/src/files/folders.ts` (checks and saves the file)
- Data: pages/.folders.json in the workspace
- Proof: `packages/core/src/files/folders.test.ts`, `packages/core/e2e/tests/home.spec.ts`, `packages/core/e2e/tests/dev-api.spec.ts`

## Command menu

A search box that jumps to pages, emails and folders or runs a viewer action.

- Reach: Cmd or Ctrl K on the home, themes, assets and emails screens, not inside an open page
- Start: `packages/core/src/app/components/command/command-menu.tsx`
- Code: `packages/core/src/app/components/command/home-command-menu.tsx` (what it lists), `packages/core/src/app/components/command/command.tsx` (dialog)
- Proof: `packages/core/e2e/tests/command-menu.spec.ts`

## Page viewer

The screen that shows one page with desktop, tablet and phone widths, reload, and open in a new tab.

- Reach: `/p/<id>` in the viewer
- Start: `packages/core/src/app/routes/page.tsx`
- Code: `packages/core/src/app/lib/frame.ts` (iframe URL), `packages/core/src/app/lib/last-home-location.ts` (where Back goes), `packages/core/src/app/components/icon-tooltip.tsx` (button labels)
- Data: localStorage open-pages:viewport
- Proof: `packages/core/e2e/tests/viewer.spec.ts`

## Live preview of a React page

The iframe that runs the real page component and updates when the file changes, without reloading the viewer.

- Reach: inside the page viewer and live thumbnails, or frame.html with a page id
- Start: `packages/core/src/app/frame/main.tsx`
- Code: `packages/core/src/app/frame.html` (document), `packages/core/src/vite/open-pages-plugin.ts` (sends the page-changed event)
- Proof: `packages/core/e2e/tests/hmr.spec.ts`, `packages/core/e2e/tests/viewer.spec.ts`

## Plain HTML pages

A page can be an index.html file with its own CSS and scripts instead of a React component.

- Reach: pages/<id>/index.html in the workspace, opened like any other page
- Start: `packages/core/src/vite/open-pages-plugin.ts`
- Code: `packages/core/src/app/routes/page.tsx` (HTML badge and full reload on change), `packages/core/src/cli/export.ts` (static build)
- Proof: `packages/core/src/vite/open-pages-plugin.test.ts`, `packages/core/e2e/tests/hmr.spec.ts`, `packages/core/e2e/tests/build.spec.ts`
- Docs: `docs/authoring/html-pages.mdx`

## Inspect mode

Hover and click any element on a page or email to see its tag, text and source line.

- Reach: Inspect button or the `i` key in the page and email viewers, dev server or a hosted editor
- Start: `packages/core/src/app/frame/inspect.ts`
- Code: `packages/core/src/app/frame` (code that runs inside the iframe), `packages/core/src/app/frame/email-inspect.ts` (same for emails), `packages/core/src/vite/loc-tags-plugin.ts` (adds the source location to elements), `packages/core/src/app/routes/page.tsx` (selection state)
- Proof: `packages/core/e2e/tests/inspector.spec.ts`, `packages/core/e2e/tests/shadcn.spec.ts`, `packages/core/src/vite/loc-tags-plugin.test.ts`
- Docs: `docs/inspector.mdx`
- Status: partial, React pages and emails only, and wrong for elements that come from a component file

## Comments for the agent

Leave a note on a selected element, which is saved as an invisible marker in the source for an agent to apply.

- Reach: note box after selecting an element, then the apply-comments skill
- Start: `packages/core/src/vite/routes/comments.ts`
- Code: `packages/core/src/editing/comments.ts` (finds the place, writes and reads markers), `packages/core/src/app/components/selection-note.tsx` (note box), `packages/core/skills/apply-comments` (instructions for the agent)
- Data: @page-comment markers inside the page or email index.tsx
- Proof: `packages/core/src/editing/comments.test.ts`, `packages/core/e2e/tests/inspector.spec.ts`, `packages/core/e2e/tests/emails.spec.ts`
- Docs: `docs/inspector.mdx`

## Agent cursor

A small file that tells a coding agent which page is open and which element is selected, so "make this bigger" works.

- Reach: node_modules/.open-pages/current.json in the workspace, read by the current-page skill
- Start: `packages/core/src/vite/current-plugin.ts`
- Code: `packages/core/src/app/routes/page.tsx` (sends it for pages), `packages/core/src/app/routes/email.tsx` (sends it for emails), `packages/core/skills/current-page` (instructions for the agent)
- Data: node_modules/.open-pages/current.json
- Proof: `packages/core/e2e/tests/inspector.spec.ts`
- Docs: `docs/for-agents.mdx`

## Switch to a hosted editor

On a built site, the Inspect button can reload the page with `?edit=1` so a host can serve the live editor instead.

- Reach: Inspect button on a production build made with the hosted flag
- Start: `packages/core/src/app/lib/hosted-editor.ts`
- Code: `packages/core/src/app/routes/page.tsx` (calls it), `packages/core/src/app/lib/frame.ts` (passes `edit=1` to the iframe)
- Proof: `packages/core/src/app/lib/hosted-editor.test.ts`
- Status: behind a flag, set by an environment value when the site is built

## Theme gallery

Browse the workspace's themes, see a live demo, read the theme's notes and see which pages use it.

- Reach: `/themes` and `/themes/<id>` in the viewer
- Start: `packages/core/src/app/components/themes/themes-gallery.tsx`
- Code: `packages/core/src/app/components/themes/theme-detail.tsx` (detail page), `packages/core/src/app/routes/themes.tsx` (routes), `packages/core/src/app/lib/themes.ts` (theme list), `packages/core/src/vite/themes-plugin.ts` (finds the files)
- Data: themes/<id>.md, .css and .demo.tsx in the workspace
- Proof: `packages/core/e2e/tests/themes.spec.ts`
- Docs: `docs/authoring/themes.mdx`

## Asset manager

Upload, preview, rename, sort and filter the images, fonts and other files shared by all pages.

- Reach: `/assets` in the viewer, dev server only
- Start: `packages/core/src/app/components/asset-view.tsx`
- Code: `packages/core/src/app/routes/assets.tsx` (route), `packages/core/src/app/lib/assets.ts` (client calls), `packages/core/src/app/lib/asset-filter.ts` (filter and sort), `packages/core/src/vite/routes/assets.ts` (dev routes), `packages/core/src/files/assets.ts` (name and path checks)
- Data: assets/ in the workspace, localStorage open-pages:asset-view-mode, open-pages:asset-sort-v1 and open-pages:asset-grid-columns-v1
- Proof: `packages/core/e2e/tests/assets.spec.ts`, `packages/core/e2e/tests/dev-api.spec.ts`, `packages/core/src/app/lib/asset-filter.test.ts`, `packages/core/src/files/assets.test.ts`
- Docs: `docs/authoring/assets-and-fonts.mdx`
- Status: partial, the API also handles one page's own assets but no screen opens them

## Delete an asset that pages use

Shows which pages use the file, then puts a placeholder in each page before deleting it.

- Reach: Delete on an asset card
- Start: `packages/core/src/editing/revert-asset.ts`
- Code: `packages/core/src/vite/routes/edit.ts` (the revert-asset route), `packages/core/src/app/components/asset-view.tsx` (dialog)
- Data: rewrites pages/<id>/index.tsx
- Proof: `packages/core/src/editing/revert-asset.test.ts`
- Status: partial, the placeholder it writes is not exported by the package, so the page breaks

## Logo search

Find a company logo and add its SVG to the shared assets.

- Reach: Search logos button on the assets screen
- Start: `packages/core/src/vite/routes/svgl.ts`
- Code: `packages/core/src/app/components/asset-view.tsx` (LogoSearchDialog), `packages/core/src/app/lib/assets.ts` (client calls)
- Data: results come from svgl.app, the chosen file lands in assets/
- Proof: none

## Google Fonts search

Find a Google font, preview it, and download one weight into the shared assets.

- Reach: Search fonts button on the assets screen
- Start: `packages/core/src/vite/routes/gfonts.ts`
- Code: `packages/core/src/app/components/asset-view.tsx` (FontSearchDialog), `packages/core/src/app/lib/assets.ts` (client calls)
- Data: catalog kept in memory for an hour, the chosen file lands in assets/
- Proof: `packages/core/src/vite/routes/gfonts.test.ts` (host and limit checks only)

## Viewer language

Show the viewer in English, Japanese, Simplified Chinese or Traditional Chinese.

- Reach: Language group in the command menu
- Start: `packages/core/src/app/lib/locale-store.ts`
- Code: `packages/core/src/locale` (the text for each language), `packages/core/src/app/lib/use-locale.ts` (hook)
- Data: localStorage open-pages:locale
- Proof: none

## Light and dark viewer

Switch the viewer between light, dark and the system setting.

- Reach: sun and moon button in the sidebar footer, or the command menu
- Start: `packages/core/src/app/components/theme-toggle.tsx`
- Code: `packages/core/src/app/styles.css` (viewer colors), `packages/core/src/app/components/sidebar/sidebar-footer.tsx` (placement)
- Data: localStorage theme
- Proof: `packages/core/e2e/tests/home.spec.ts`, `packages/core/e2e/tests/command-menu.spec.ts`

## Viewer interface parts

The buttons, dialogs and menus the viewer itself is made of.

- Reach: every viewer screen
- Start: `packages/core/src/app/components/ui`
- Code: `packages/core/src/app/components` (screens built from them), `packages/core/components.json` (shadcn settings), `packages/core/src/app/lib/utils.ts` (class name helper)
- Proof: `packages/core/src/app/lib/utils.test.ts`
- Status: partial, badge, card, context-menu, input, label, progress, scroll-area, separator and textarea are imported by nothing

## Edit page source by click

An API that changes text, styles or images of one element in the page source by line and column.

- Reach: POST /__edit and /__edit/batch on the dev server, no screen calls them
- Start: `packages/core/src/editing/edit-ops.ts`
- Code: `packages/core/src/vite/routes/edit.ts` (routes), `packages/core/src/editing/babel-walk.ts` (parser helpers, also used by comments and inspect)
- Data: rewrites pages/<id>/index.tsx
- Proof: `packages/core/src/editing/edit-ops.test.ts`
- Status: retired, code remains. The import helpers in the start file are still used when an asset is deleted

## Per-page design values

An API that reads and writes a design object of colors, fonts and sizes in a page's source.

- Reach: /__design on the dev server, and the design types and helpers the package exports
- Start: `packages/core/src/vite/design-plugin.ts`
- Code: `packages/core/src/app/lib/design.ts` (types, defaults and CSS variable helpers)
- Data: a design constant in pages/<id>/index.tsx
- Proof: `packages/core/src/vite/design-plugin.test.ts`, `packages/core/e2e/tests/dev-api.spec.ts`
- Status: retired, code remains. No screen calls it and the preview never reads the values. Themes replaced it
