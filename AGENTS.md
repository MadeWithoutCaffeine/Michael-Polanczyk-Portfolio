# Portfolio source map and checks

Edit these Markdown sources in this repository. Keep links relative.

| Source | Owns |
| --- | --- |
| [README.md](README.md) | Portfolio home and featured work |
| [engineering/README.md](engineering/README.md) | Engineering project directory and status |
| [engineering/projects/<project-id>/README.md](engineering/README.md) | Detailed engineering project pages |
| [about.md](about.md) | Background, interests and plans |
| [experience.md](experience.md) | Team roles, results and service |

| Directory | Project types |
| --- | --- |
| [engineering/projects](engineering/README.md) | Build, research and programming projects; each project has its own folder |
| [photography](photography/README.md) | Photo gallery and licenses |
| [awards](awards/README.md) | Recognition and supporting documentation |
| [assets](assets/banner.svg) | Portfolio artwork |

Keep team credit, rights, redactions, technical limits and measured values accurate. Only publish verified, approved facts. Run `git diff --check` and, for calculator changes, `node engineering/projects/gear-calculator/check.cjs` from this repository. When the paired local maintenance tools are available, also run the public portfolio checker, preview builder and preview checker documented in the maintenance workspace.

From the paired maintenance checkout, run `node engineering/tests/check-portfolio.cjs ../Michael-Polanczyk-Portfolio`, `node operations/preview/build.cjs` and `node engineering/tests/check-preview.cjs ../Preview`. The website layout and visual design are approved and remain locked. Review content and the generated preview; changes to website design need separate approval. Nothing deploys automatically. Review the final diff, links and media before any separately approved upload.
