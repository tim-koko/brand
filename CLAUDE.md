# tim&koko brand guide

Hugo site for the brand guide at brand.tim-koko.ch: logo, colours, typography, photography, scribbles and templates. It is separate from the main website (`../website`). German content is in `content/de/`, English in `content/en/`, and both have the full content.

This repo is **public**. Commits, PRs, issues and this file must not contain internal information. Photos are credited "© tim&koko/Janosch Abel, for internal use only". Check the licence before reusing or adding images.

## Commands

- `npm ci`, then `npm start` (dev server) or `npm run build`. Hugo comes from npm (`hugo-extended`), so don't use a global `hugo`.
- `npm test` runs markdownlint on `content/**/*.md`. CI also runs the build.
- Ask before starting the dev server; people often run it themselves.

## Content rules

- **Always update both languages:** every change in `content/de/` gets the same change in `content/en/`.
- Layout building blocks are shortcodes in `layouts/shortcodes/`, for example `{{< img src="..." size="medium" align="right" >}}` or `{{< lead >}}…{{< /lead >}}`. Prefer them over CSS or template changes.
- Always write **tim&koko** in lowercase. Use "Tim&Koko AG" only in legal context. German text uses Swiss spelling ("ss", never "ß"). All language rules: `../processes/prozesse/tk-operative-prozesse/sprache-und-tonalitaet.md`.

## Data and AI tools

The team's rules for AI tools are in the private processes repo. When it is checked out next to this repo, they are loaded here:

@../processes/prozesse/tk-support-prozesse/ki-tools.md

Without access to it, at least: never put secrets (passwords, tokens, keys) into prompts, files or commits, and nothing internal or confidential into this public repo.

## Related repos

tim&koko repos are cloned next to each other (`../<repo>`). If one is missing locally, read it with `gh api repos/tim-koko/<repo>/contents/<path>` and suggest cloning it next to this one.

| Repo | Visibility | What's there |
| --- | --- | --- |
| `../processes` | private | Brand strategy (`prozesse/tk-operative-prozesse/markenstrategie.md`), marketing process (`marketing.md`), language and tone (`sprache-und-tonalitaet.md`), confidentiality (`kommunikations-guidelines.md`) |
| `../content-toolkit` | private | Claude skills for blog and LinkedIn posts |
| `../website` | public | tim-koko.ch, which uses the logo, colours and fonts from this guide |

If you change something here that other repos depend on, such as colours, logo files or fonts, point out where `../website` or the processes docs need the same change.

## Keeping this file current

This file is the team's shared memory for this repo. When you learn a lasting convention for this repo, suggest adding it here through a PR instead of only saving it to your local memory. Personal or temporary notes stay in local memory.
