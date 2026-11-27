# MatPeek documentation

Source of the user documentation of **MatPeek**, the Unreal Engine 5.6–5.8 editor
plugin that identifies the material under the cursor.

Published with GitHub Pages at <https://francoisgfx.github.io/ue-matpeek-docs/>,
using the [Just the Docs](https://just-the-docs.com/) Jekyll theme.

Questions and bug reports: [issues](https://github.com/francoisgfx/ue-matpeek-docs/issues).

## Layout

```
_config.yml                  site settings (theme, navigation, search, callouts)
index.md                     home page
docs/
  getting-started/           installation, quick start
  level-viewport/            panel, locking & shortcuts, right-click actions,
                             sampling modes, supported surfaces, decals
  mesh-editors.md            Static Mesh and Skeletal Mesh editors
  scripting/                 Python and Editor Utility Blueprint customization
  known-limitations.md
  troubleshooting.md
_includes/screenshot.html    shows a screenshot only once the file exists
assets/images/screenshots/   screenshots (see SCREENSHOTS.md)
SCREENSHOTS.md               list of screenshots to capture
```

## Publish

Repository **Settings → Pages → Build and deployment**: Source *Deploy from a
branch*, branch `main`, folder `/ (root)`.

## Preview locally

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000/ue-matpeek-docs/>.

## Copyright

Copyright (c) 2026 François Tarlier. All rights reserved.
