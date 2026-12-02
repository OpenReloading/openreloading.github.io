# openreloading.github.io

OpenReloading is retired. This site forwards the old addresses under `https://openreloading.github.io/` to the projects' new homes.

GitHub Pages sends no HTTP redirects, and a deleted repository's Pages path falls back to this organization site. So `404.html` (and `index.html` for the root) reads the old path in the browser and moves the visitor on. Without JavaScript the page shows the moved notice and the links.

| Old path | New address |
|---|---|
| `/Ballistics/<path>` | `https://rangefoundry.github.io/workbench/<path>` |
| `/AutoLever/<path>` | `https://rangefoundry.github.io/autolever/<path>` |
| `/Feeder/<path>` | `https://rangefoundry.github.io/feeder/<path>` |
| `/BuildGuide/<path>` | `https://landinhaus.github.io/buildguide/<path>` |
| `/OpenBallistics/#/c/<key>` | `https://rangefoundry.github.io/workbench/cartridges/<key>/` (underscores become hyphens) |
| `/OpenBallistics/#/`, `#/new` | `https://rangefoundry.github.io/workbench/cartridges/` |
| `/OpenBallistics/#/designer` | `https://rangefoundry.github.io/workbench/cartridges/designer/` |
| `/OpenBallistics/#/bullets`, `#/b/<key>` | `https://rangefoundry.github.io/workbench/bullets/` |
| `/OpenBallistics/#/targets/new` | `https://rangefoundry.github.io/workbench/targets/designer/` |
| `/OpenBallistics/#/targets`, `#/targets/score` | `https://rangefoundry.github.io/workbench/targets/` |
| other `/OpenBallistics/` routes | `https://rangefoundry.github.io/workbench/` |
| anything else, including `/` | `https://github.com/RangeFoundry` |

The first path segment matches without regard to case. The query string and the hash are kept on the four project paths.
