# tvRemote download site

The static page published at <https://vishwanathghuge97.github.io/tvremote-download/>
from the public `vishwanathghuge97/tvremote-download` repository.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The install page (no JavaScript, no third-party content, `noindex`). |
| `favicon.svg` | The app mark used as the tab icon. |
| `robots.txt` | Keeps the page out of search results (it is link-only, not secret). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is, without Jekyll. |

## `latest.json` is not here

The update manifest is **never committed to this directory**. It is generated
and signed by `tools/publish-release` (which calls `tools/update-manifest`)
after the release APK is uploaded, and committed straight to the public
download repository. Keeping it out of this checkout means a stale or
hand-edited manifest can never be published by accident.

## Publishing the page

Copy the files above into the public download repository (the same repo that
holds `latest.json`) and push it. The APK itself is a GitHub release asset, so
the page only links to
`https://github.com/vishwanathghuge97/tvremote-download/releases/latest/download/tvremote.apk`.
