# AGENTS.md — nts-site

Instructions for AI agents (Claude, ChatGPT, Codex and others) that work in this repository for Igor or Yury.

## What this repository is

This repository holds the built static website of Neman Technical Solutions (NTS), in Russian and English. GitHub Pages publishes the repository root on each push to `main` (`.github/workflows/pages.yml`). The repository is public.

## Do not edit HTML by hand

Generated files come from scripts in other repositories:

| File | Source | Command |
|---|---|---|
| `index[-en].html`, `k1…k12[-en].html`, `videnie[-en].html`, `nauchnaya-osnova[-en].html`, `404.html`, `robots.txt` | `fab/06-site-mockup/build_site.py`, texts `content-ru.md`, `content-en.md`, NTS-FAB-SCI-02 | `python build_site.py --prod` |
| `my2c-install.md`, prompt block in `my2c-anketa.html` | `NTS-FOA/my2c/build_install_bundle.py`, `NTS-FOA/my2c/build_site_page.py` | `python my2c/build_site_page.py <nts-site folder>` |
| Layout and text of `my2c-anketa.html` | This repository; Igor edits it | — |

1. Change the source text or script in its repository.
2. Run the build command.
3. Commit the build result to this repository.

Caution: if you edit a generated file by hand, the next build deletes your change.

## Start files

1. Read this file.
2. Read `fab/NEXT.md` and `fab/LOG.md` for the current task of the site line.
3. Read `fab/00-regulations/NTS-FAB-REG-01_Site-Platform.md` (site requirements) and `fab/02-concepts/NTS-FAB-MKT-02_tekstovoe-soderzhanie-sayta.md` (site text).

## Artefacts of the task card `product-dev-task-card`

| Artefact | File |
|---|---|
| Vision | `fab/02-concepts/NTS-FAB-MKT-02_tekstovoe-soderzhanie-sayta.md`, `fab/06-site-mockup/content-ru.md` (vision block) |
| Architecture | `fab/00-regulations/NTS-FAB-REG-01` |
| Plan and session result | `fab/NEXT.md` |
| Decisions | `fab/LOG.md`, `NTS-FOA/LOG.md` for the My2C page |
| Customer path protocol | [OPEN] — not made |

## How to check the result

1. Open each changed page in a browser, in Russian and in English.
2. Check the page on a 375 px wide screen.
3. Make sure that each link and button works.
4. Make sure that the text fits the screen.
5. After merge, open the published page and repeat steps 1–4.

## Branches and pull requests

- Branch from current `main`. Open a pull request. Igor merges.
- Never force-push.
- Each merge to `main` publishes the site.

## Prohibitions

- Never put passwords, tokens, form endpoints with keys or customer data in this repository. Everything here is public.
- Never delete files that you did not create; list them for Igor.

## Rules from corrections

| Rule | Reason | Date |
|---|---|---|
| — | — | — |

## Session result

At the end of each session, write the session result by section 7 of `product-dev-task-card` in `fab/NEXT.md`. The first line is «Задача закончена: да» or «Задача закончена: нет».
