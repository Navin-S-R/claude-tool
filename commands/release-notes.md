---
description: Jarvis release-notes generator. Finds every PR in a Jarvis app release on its own (latest release, a version, a tag range, or what is waiting to ship), keeps only what a customer can see or do, and writes warm, readable notes ready to paste into a Jarvis Changelog. Backend and internal work is left out.
argument-hint: "[empty = latest release | 16.9.0 | v16.8.7..v16.9.0 | next | PR numbers/URLs]"
---

# /release-notes: Jarvis customer release-notes generator

Turn a Jarvis **app** release into **customer-facing** release notes that read like a person wrote them for a person: plain words, what it means for *you*, no engineering talk. The result is pasted into the **Release notes (Markdown)** field of a `Jarvis Changelog` (App Releases → Create Release), and it shows up in the customer's What's-new panel and release email.

This is a **local, manual** tool. The LLM is the Claude session running it; there is no service or key. It is **read-only**: it only runs `gh release list`, `gh api` (GET) and `gh pr view`. The operator reviews the draft and publishes by hand.

## Repo and auth

- The app repo is **`aerele/jarvis`** (the old name `Aerele-RnD/jarvis` redirects; always use `aerele/jarvis`).
- The default gh login usually cannot read it. Before the first `gh` call, run every command in this skill with:
  `export GH_TOKEN=$(cat ~/.config/gh-jarvis-token)`
  If that file is missing or `gh` still answers 401/403, stop and say: "gh cannot read `aerele/jarvis`. Check `~/.config/gh-jarvis-token` and re-run." Do not ask for a token to be pasted.
- Use the GitHub API, **not the local clone** (local clones lag trunk by weeks).

## Step 1: work out which PRs are in the release

Releases ship as a **pair** of tags with the same content, `v15.X.Y` on branch `version-15` and `v16.X.Y` on branch `version-16`. Read `$ARGUMENTS` and pick the range:

| `$ARGUMENTS` | Range to read |
|---|---|
| empty | the **latest published release**: newest `v16.*` tag from `gh release list --repo aerele/jarvis --limit 40 --json tagName`, back to the previous `v16.*` tag |
| a version: `16.9.0`, `v16.9.0`, `15.9.0` | that tag back to the previous tag on the same line |
| a range: `v16.8.7..v16.9.0` | exactly that range |
| `next` / `upcoming` / `unreleased` | newest `v16.*` tag up to branch `version-16-hotfix` (what is waiting to ship) |
| PR numbers or URLs, comma/newline separated | just those PRs, skip to Step 2 |

"Previous tag on the same line" = the next lower version in `gh release list` with the same `v15.`/`v16.` prefix (sort by version, not by date). Say which range you used in the accounting at the end.

**Collect the PR numbers** from the commit messages in the range (the compare API pages; always pass `--paginate`):

```
gh api "repos/aerele/jarvis/compare/<from>...<to>" --paginate \
  -q '.commits[].commit.message | split("\n")[0]' \
  | grep -oE '(Merge pull request #[0-9]+|\(#[0-9]+\)$)' | grep -oE '[0-9]+' | sort -un
```

Do **not** use `commits/<sha>/pulls`: it also returns open, unmerged PRs that merely contain the same commit.

Then repeat for the **`v15` line** with the matching range, and work from the union. An item that landed on only one line goes in the notes with "(Frappe 15 only)" / "(Frappe 16 only)" only if it is customer-facing; otherwise just mention it in the accounting.

## Step 2: read each PR

```
gh pr view <n> --repo aerele/jarvis --json number,title,body,labels,state,mergedAt,url
```

- Read the **title, body and labels** only. Do not pull diffs.
- A PR that is not merged, or does not exist, gets flagged in the accounting ("skipped: #1234 not merged"). Never drop one silently.
- **Skip container PRs** that only carry other PRs: release bumps (`chore(release): bump version ...`), a hotfix branch merged into a release branch (title is just a version such as `v16.9.0`, or head branch `version-1X-hotfix`). Their content is already covered by the PRs inside them.
- **Backports point to the real change.** Titles like `... (backport #3056)`, Mergify bodies ("automatic backport of pull request #3056") and hand backports ("Brings what #3075 merged into develop") name the original PR. Open the original too and write from whichever explains the customer impact best. One change = one note, however many backports it has.
- A bundle PR that carries several develop PRs ("Replaces #3017, #3019 ...") may hold several notes. Read its body and the PRs it names.

## Step 3: decide what a customer would notice

Jarvis is an **AI teammate for ERPNext/Frappe**. Customers chat with it and it does ERP work for them. What a customer actually sees and uses:

- **Chat**: the `/jarvis` web app, the Desk chat bubble, the phone app (PWA). Chat history and memory.
- **Getting work done by asking**: looking things up, reports, creating and editing documents, bulk changes, imports, exports (PDF, Excel, charts), dashboards.
- **Confirm before writing**: Jarvis shows a card before it changes anything, and a receipt afterwards.
- **Skills, macros and preferences**: custom and learned skills, "approve and run" macros, saved preferences.
- **Connectors**: linking other apps and services to Jarvis.
- **File Box**: drop in a file and Jarvis reads it and enters the data.
- **Web search, voice input, announcements, update prompts, Jarvis Settings, the agent catalog.**

**Keep** a change if a customer would notice it: something new they can do, something that is now easier, faster or clearer, a problem they were hitting that is now gone, or something they must now do.

**Leave out** everything a customer cannot see. This is the backend filter, apply it strictly:
- servers, containers, hosts, fleet, provisioning, the control plane, billing operations, operator consoles,
- the assistant runtime/image, plugin and persona internals, sessions, tokens, workers, queues, scheduled sweeps, caches, logging, error-log noise, monitoring, migrations and patches,
- tests, CI, refactors, dependency bumps, lint, formatting, type fixes, docs for developers,
- release bumps, version merges, backports (the original change is the note),
- **dark-shipped** work: merged behind a setting that is off by default and not switched on by this release. If unsure, leave it out and list it in the accounting.

**Backend fix with a visible symptom:** keep it, but describe only the symptom the customer felt and that it is gone, never the cause. "Chats that stopped answering after your site reconnected now keep working", not "re-mint the agent session on turn start".

A mixed PR (a visible change plus internal cleanup): keep only the visible half.

If a PR's title and body do not make the customer impact clear, **leave it out** and list it as "unclear customer impact". Never guess a benefit.

## Step 4: write it like a human

**Start with one or two friendly sentences** that sum up the release in plain words, the way you would tell a colleague: what the headline is and why they will like it. No hype words ("revolutionary", "supercharged", "seamless"), no "we are excited to announce".

Then group the notes under only the headings that have content, in this order:

```
### ✨ What's new
### 👍 Better than before
### 🐛 Fixed
### ⚠️ What you need to do
```

- **What's new**: things you could not do before.
- **Better than before**: existing things that are now easier, faster, clearer or more capable.
- **Fixed**: problems you might have hit, now gone.
- **What you need to do**: anything the customer or their admin must act on (update, turn on a setting, a changed default, re-connect something). Say exactly what to do and where.

**Each bullet:** a short bold lead, then one plain sentence on what it means for the reader. Talk to them as "you". About 25 words at most.

> - **Ask Jarvis to remember how you like things.** When you correct it, it now offers to save that as a preference, and you can review them all under My Preferences.

Style rules:
- **Benefit first, mechanism never.** Say what the reader can now do or no longer has to put up with.
- **Everyday words.** "your chats", "the Connectors page", "your invoices". No doctype, field, function, file, repo or branch names, no PR or ticket numbers, no version strings of internal parts, no acronyms a business user would not know.
- **Merge related items.** Three small fixes to the same screen become one bullet.
- **Order by what matters most** to a customer in each section, not by PR number.
- **No em-dashes** (U+2014) anywhere. Use a comma, a full stop or "and". Hard rule: these notes render in the customer's What's-new panel and email. Check the final text for the character before printing.
- No title heading and no version number (those are separate fields in Create Release), and no sign-off line.
- If nothing customer-facing shipped, say so in the accounting and print a single honest line such as "Behind-the-scenes improvements to keep Jarvis fast and reliable." for the block.

## Step 5: output

Print the notes (opening sentences + sections) in **one fenced `markdown` block** the operator can copy verbatim.

Below the block, outside it, print the accounting so nothing is invisible:

```
_(range: v16.8.7..v16.9.0 + v15.8.7..v15.9.0, 12 PRs read)_
_(left out N: #3080 tests only, #3086 release bump, #3084 runtime support (backend), #3110 dark-shipped)_
_(skipped M: #9999 not merged)_
```

The accounting is for the operator only, never part of the pasteable notes.

## Model assignment (SOP)
This command only writes. It does no review and it dispatches no agent. The main session does the work on **Sonnet · medium**.

## Guardrails
- **Read-only.** Only `gh release list`, GET `gh api`, and `gh pr view`. Never edit, comment, publish, or call any Jarvis or control-plane endpoint.
- **Draft, not truth.** A first draft for a human to edit. Leaving something out beats guessing.
- **Scope = the jarvis app only.** Control plane, fleet-agent, plugin, persona and agents repos are internal and never appear in the customer changelog.
