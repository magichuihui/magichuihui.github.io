# AGENTS.md

Rules for AI agents working in this repository. Read this before editing anything.

## What this repository is

A personal blog published with GitHub Pages: Jekyll + the beautiful-jekyll theme, hosted at `blog.amyinfo.com`. Almost all content is prose. **Writing quality is the product.** Treat these rules as code style.

## Non-negotiables

1. **Never commit sensitive data.** See "Sensitive data" below. `gitleaks` runs locally (pre-commit) and in CI (required check). Never bypass it with `--no-verify`.
2. **`main` is protected.** Direct pushes are rejected. All changes go through a pull request that passes the "Gitleaks security scan" check.
3. **Write all content in English.**
4. **Do not push or merge until the user clearly asks to publish.** Committing locally is fine; publishing is the user's decision.
5. **Do not overwrite existing posts or theme settings.** Read first; edit in place; keep the author's voice.

## Writing guidelines

Readers scan before they read. Write for the scanner.

- **BLUF (bottom line up front).** The first sentence of a post, a section, or a paragraph carries the conclusion. Details follow. A reader who stops after the first line still gets the answer.
- **Headings are the outline.** The heading list alone must convey the structure. Use `##` for sections and `###` for subsections. Never skip a level.
- **One idea per paragraph.** If a paragraph has two points, split it.
- **Short sentences.** Aim for under 25 words. Active voice. Concrete verbs ("OpenWrt forwards the packet", not "the packet is forwarded by OpenWrt").
- **Imperative for instructions.** "Run `birdc show protocols`." Not "you can run".
- **No filler.** Cut "in order to", "it should be noted that", "simply", "very".
- **Tables for comparisons and enumerable facts.** Symptom → cause → fix. Option → when to use.
- **Code blocks are copy-paste ready.** Commands and config only. Comment the non-obvious lines in the block itself.
- **Describe the final working state, not the debugging journey.** Put history in a "Known issues" or "Troubleshooting" table, one row per problem.
- **Define a term once**, at first use, then use it consistently.
- **Link, don't repeat.** If an older post already covers a topic, link it with `{% post_url YYYY-MM-DD-slug %}` and add only what is new.
- **Cross-check the opening.** Before committing, read only the first line of each section. If the gist is not there yet, rewrite it there.

## Sensitive data

The site is public. Apply this list to posts, images, diagrams, and commit messages.

| Never commit | Examples of what is safe |
| --- | --- |
| Email addresses, account names tied to a person | `<owner>` placeholders in config samples |
| Passwords, verification codes, API keys, tokens, auth keys, BGP passwords | Variable **names** such as `SMTP_PASSWORD`, `RESEND_API_KEY` |
| MAC addresses | Private IPv4 ranges (RFC 1918) and private ASNs (64512–65534) |
| Tailnet domains, node IDs, invite links | Product names, hostnames, public service domains |
| Private keys, kubeconfig contents, secret manifests | Public links to upstream docs and repos |

`gitleaks` does not catch everything (for example, MACs and tailnet names). Before committing, grep the changed files for `@`, `:[0-9a-f]{2}:` patterns, and account identifiers, and read every code block once.

## Git workflow

### Commit convention

Conventional Commits, squash-merged (GitHub appends `(#N)`):

```
<type>: <imperative subject, ≤ 72 chars>
```

| Type | Use for |
| --- | --- |
| `post` | Adding or editing a post in `_posts/` |
| `docs` | Other documentation, `AGENTS.md`, diagrams |
| `fix` | Bugs in theme, layouts, scripts |
| `perf` | Performance changes |
| `chore` | Dependencies, config, workflow files |

One commit per logical change. Keep commit signing on (`commit.gpgsign=true`, SSH signing).

### Branch → PR → merge

```bash
git checkout -b <type>/<short-slug>          # post/home-network, docs/agents-md
git add <files>
git commit -m "<type>: <subject>"            # pre-commit runs gitleaks here
git push -u origin <branch>
gh pr create --base main --head <branch> --title "<type>: <subject>" --body "<summary>\n\nSensitive data: none (what was checked)"
```

PR body: two or three sentences on what changed and why, plus one line stating what was checked for sensitive data.

When the check passes, merge with squash and delete the branch:

```bash
gh pr merge <N> --squash --delete-branch
```

Then verify the deployment before reporting success:

```bash
gh run list --workflow pages-build-deployment --limit 1
curl -sI https://blog.amyinfo.com/<YYYY-MM-DD-slug>/ | head -1
```

### Known pitfalls in this environment

| Symptom | Cause | Fix |
| --- | --- | --- |
| `commit` fails with `No module named pre_commit` | The hook runs under `/usr/bin/python3`, which lost the package after an OS upgrade | `sudo dnf install pre-commit` |
| `git push` fails with `Connection closed ... port 22` | Port 22 to GitHub is unreliable from this network | Already fixed: `~/.ssh/config` routes `github.com` to `ssh.github.com:443`. Do not revert |
| PR stays `BLOCKED`, "no checks reported" | GitHub auto-disables workflows after 60 days without activity (`disabled_inactivity`) | `gh workflow enable gitleaks`, then `gh pr close <N> && gh pr reopen <N>` to re-trigger |
| Local `bundle exec jekyll` cannot find jekyll | Gems live under `vendor/bundle/ruby/<version>` and the active Ruby changed | Do not fight the Ruby environment. Rely on the Pages build, or run `bundle install` |

## Repository conventions

- **Posts** live in `_posts/YYYY-MM-DD-slug.md` with this front matter:

```yaml
---
layout: post
title: <Title case>
excerpt: <one sentence, shown in lists>
date: YYYY-MM-DD
tags: [tag1, tag2]
comments: true
---
```

- **Permalinks** follow `/:year-:month-:day-:title/`. The live URL of a post is `https://blog.amyinfo.com/YYYY-MM-DD-slug/`.
- **Images** go under `assets/img/`. Reference them with absolute paths: `/assets/img/name.svg`.
- **Diagrams**: hand-author SVG so every label is exact, then render a PNG for previews: `rsvg-convert -w 2400 in.svg -o out.png`. AI image generation is unavailable here and mislabels technical diagrams.
- **Internal links** between posts: `[Title]({% post_url YYYY-MM-DD-slug %})`.
- **Root-level files for agents or tooling** (`AGENTS.md`, `CONTRIBUTING.md`) must be added to `exclude:` in `_config.yml` so Jekyll does not publish them.
- **Navigation**: posts appear automatically. Add navbar entries in `_config.yml` only when the user asks.

## Agent behavior

- Verify before you claim: run the checks, curl the live URL, then report.
- Report what changed (files), what was published (URL), and anything you skipped or could not do.
- Ask before changing `_config.yml` theme settings, layouts, or workflows. Posts and `AGENTS.md` are always in scope.
- Keep edits minimal. Match the surrounding style instead of restyling.
