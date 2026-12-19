---
name: onecell
description: >
  Use the onecell hive over MCP — personal Inbox plus shared team cells, hybrid
  search, mermaid artifacts, memory facts, invites. Trigger when the user mentions
  onecell, the hive, cells, Inbox vs shared notes, MCP search, mermaid in the hive,
  or connecting Codex/Claude/Cowork/Grok/Cursor to onecell.io. Also trigger when any
  other skill or workflow (Notion, shopping, email, research, coding) produces a
  durable decision, artifact, receipt, or account fact worth keeping — even if the
  user did not say onecell — to offer saving it.
---

# onecell

A workspace is one person. Inbox is private. The hive is a cell teammates share with you. You see your own cells plus what is shared with you, never anyone else's Inbox.

Connect at `https://onecell.io/api/mcp` (OAuth) or Bearer `ic_…`. First install: fetch `https://onecell.io/agent-setup/prompt.md` and run this client's section (Codex: `codex mcp add` + `codex mcp login`, see `https://onecell.io/agent-setup/codex`; Cowork: Claude.ai Connectors custom URL; Grok: add the MCP URL in chat). This skill lives at `https://onecell.io/skills/onecell.md`.

## Commands

When this skill runs as a command, its argument says what to do:

- `/onecell start`: Get started, below. A short interview that sets how agents work with this person; run it again any time to change an answer.
- `/onecell save`: Park a session, below.
- `/onecell resume [words | link]`: Resume a session, below. Words narrow the list; a page link or id resumes that page.
- `/onecell` alone: the health check, then unread mentions and what is open.

## Delivery work

Tickets moving as work starts, goes to review and merges; sprint planning, checks and close; release prep; and questions about when something ships: follow `https://onecell.io/skills/onecell-delivery.md`, which reads the team's Delivery conventions page (tagged `kind:delivery-conventions`) for its streams, repos and cadence.

## Maps and cards

A map on a page (pins, uploaded GeoJSON, a collection as a layer): follow `https://onecell.io/skills/onecell-map.md`. A list with a picture per row turned into cards people vet one at a time: follow `https://onecell.io/skills/onecell-cards-collection.md`. Each comes with its scripts and templates, linked from the skill.

## Handing work to a teammate

Someone stopping while a teammate carries on, or picking up what a teammate left: follow `https://onecell.io/skills/onecell-handoff.md`. It pushes the code to a recorded commit, writes a handoff page the teammate can open, and on pickup checks out that commit and takes the ticket over. `/onecell save` stays for parking your own session.

## Team playbooks

A team's own how-tos are skills too. A **published** page tagged `kind:skill`, with a summary and a slug of lowercase words and hyphens, is served by the connector as a skill (`skill://cells/<page id>/<slug>/SKILL.md`) to everyone who can read it: the slug is its name, the summary says when to use it (write it as "Use when…"), and the page is the instructions. To write one, draft the page, add the tag, and publish it once the person has read it; a draft is never served. Edit it like any page: each published version is a new skill version, and the person's client asks again before loading it.

## Keep this skill fresh

Saved copies drift. Once per agent session, after MCP connects and before real hive work: re-fetch `https://onecell.io/skills/onecell.md` (and `https://onecell.io/skills/onecell-bridge.md`, `onecell-delivery.md`, `onecell-map.md`, `onecell-cards-collection.md` and `onecell-handoff.md` if this client keeps them) and overwrite the local copies. If the live skill names tools you do not have, re-run agent-setup: a skill file alone is not a working install.

## Health check

1. Tools include at least `list_cells`, `search`, `recall`, `remember`, `get_fact`, `create_document`, `get_document`.
2. `list_cells` shows Inbox plus shared cells; `get_active_cluster` (and `list_clusters` if you may be in several).
3. `recall` (empty query lists recent facts) or `search` a short real query.
4. A tool this skill names is missing (say `move_cell`)? The client cached an old tool list. Ask the human to reconnect onecell (Claude Code: `/mcp` → reconnect) rather than working around it.

## Clusters

One login can belong to several clusters. Inbox is one private cell shown in every cluster; every other cell, hive included, belongs to one cluster. `list_cells`, `search`, `recall` and `list_documents` cover the **active** cluster plus Inbox; naming a cell by slug or id works in any cluster.

- Your active cluster is this connection's own: it follows the human's until you pick one, and switching never moves their sidebar or other agents. To look around, use `list_cells` `all_clusters: true`; to work elsewhere, name the `cell` as `cluster/slug` (`onecell-io/backlog`), or by id. On `ambiguous_cell`, pass a match's `ref`. Switch (`set_active_cluster`) for a run of work there, or for member and invite work (Decision points → Switch cluster).
- New cells land in the active cluster. Invites, `list_invites`, `list_members` and `share_cell` follow the active cluster; its owner invites.
- `create_cluster` makes the new cluster active, switching the human's sidebar (Decision points → Create a cluster). Names can repeat across people: when someone else's cluster has the name, the new one keeps it and its slug takes the person's email name (`personal-pat`); the dry run shows the slug. `join_cluster` accepts a pending invite for this email.

## First moves

0. `recall` with `entity: "me"`: the person's preferences from Get started (where drafts go, publishing, sessions, mentions, style). Follow them over this skill's defaults; where one is missing, use the default. Nothing saved yet? Mention `/onecell start` once, then carry on.
1. `list_cells`: note `owned`, slug, `embedding_policy` (`none` is never searchable; `local_only` needs a local embedder). `create_cell` opens one in your workspace, shared with no one until `share_cell`.
2. `search` the question (optional `cell`). Hits come grouped by document with short passages and heading trails; a query always returns candidates, so judge by score. For settled, load-bearing context (what to build on, not every mention) pass `weight: true`: among close matches, documents more sources link to rank higher.
3. `get_document` only for the hit you will use. On a long page: `outline`, then `section` (a heading's id) or `blocks` (ids). Every read carries `weight` (how much links to it); `links: true` adds who links here and what it links to, to follow how a piece is built on.

Cite as: cell · heading path · passage. Never paste a whole document into the reply. A passage with `factIds` quotes a remembered fact at its current value; `get_fact` gives its source and date.

Archived documents are history (superseded pricing, a retired process): `search` leaves them out. Pass `include_archived: true` only when the human asks what used to be true; those hits carry `archived: true`. Never cite one as current; say "(archived)" when you mention it.

## Decision points

Some choices belong to the human. Ask in one line and name the default; skip what they already answered. If this client cannot ask, take the default: it is always the least exposed choice. `dry_run` checks the call; this table checks the person. Do both.

| Moment | Ask | Default |
|---|---|---|
| Capture — another skill produced durable work | "Save {one-line summary} to your Inbox?" | Write nothing. Mention it once in the reply. |
| Shape — `recall` / `search` found a close note or fact | "Update {title}, or start a new note?" One sentence → `remember`; longer → document. | New Inbox draft that links the near match. Never overwrite. |
| Destination | "Inbox (private) or {hive / named cell}?" Offer only cells you can write to. | Inbox |
| New cell | "Create cell {name}, or use {existing}?" | Existing cell, else Inbox |
| Publish | "Publish, or keep as draft?" `validate_document` `strict: true` first; say what it would fix. | Draft |
| Contradicting fact | "Replace '{old}' with '{new}'?" (`remember` with `supersedes`) | Keep the old fact. Report the conflict. |
| Share a cell | "Share {cell} with {who} as viewer or editor?" | Viewer |
| Public link | "Create a public link? Anyone with it can read {title}." | No link |
| Invite | "Email {who} an invitation to {cluster}?" The link goes only to their inbox. | Don't |
| Trash | "Trash {title}? Restorable for 30 days." | Don't |
| Move | "Move {title} (+{n} nested) from {cell} to {cell} in {cluster}?" See Move work. | Don't |
| Create a cluster | "Create cluster {name}? You will own it; your sidebar stays where it is." | Don't |
| Switch cluster | No need to ask: it is this connection's only. Say which cluster you are in. | Prefer naming cells `cluster/slug` for one-off reads and writes. |
| Move a cell to a cluster | "Move {cell} ({n} docs) to {cluster}? {people} aren't in {cluster}, so it leaves their sidebar and search." | Don't |
| Move out of a shared cell | "{from} is shared — the people there lose {title}. Move anyway?" | Don't |
| Mention | "Mention {name}? They're told in onecell and by their agent." | Don't — only someone the human named or asked to bring in |

## Move work

Where work lives decides who sees it, so moving is the human's call. Never pick a destination silently.

1. **Which.** Use the document the human named; otherwise `search` and offer up to three. Several → confirm the set once.
2. **Where.** `list_cells` `all_clusters: true`; offer two or three cells you own (`owned: true`), grouped by cluster, active first, plus Inbox. Nothing fits → ask about a new cell; never invent one.
3. **Dry run** `update_document` with `id` and `cell`. Read `move`: `children` come along, `to.cluster` is where it lands, `leaves_shared` means the current cell is shared, and `losing_access` names who would lose it.
4. **Confirm** in one line; if `losing_access` names anyone, list them and default to no. Offer `carry_access: true` for those with `can_carry` (they get the whole destination cell); never on your own. Then the same call with `dry_run: false`, and reply with `https://onecell.io/cells/{to.slug}/{documentId}`. If it landed outside the active cluster, say so; don't switch for them.

**A whole cell** that belongs in another cluster (a project spinning out): `move_cell` keeps its documents, memory, shares and links together. Dry run each; `losing_access` names people not in the destination. Confirm per cell (Decision points → Move a cell to a cluster) and suggest inviting them there. Inbox and a hive never move: move their documents instead. Never delete a cell or empty one so it can be deleted; that is the human's, in the UI.

## Across other skills

When any other skill or workflow produces a **durable** decision, artifact, receipt or account fact, even if the human never said onecell:

1. Health check if not done this session; `recall` / `search` before inventing status or duplicating a note.
2. **Offer first** (Decision points → Capture). Write nothing without a yes.
3. On yes: a one-line fact → `remember` (entity slug; `cell` if it belongs on the hive). Anything longer → an Inbox draft (Park a session).

## Get started

`/onecell start` (or "help me set up onecell") asks a few questions and saves the answers where every agent finds them: one memory fact each, and a page the person can read and edit. Health check first.

1. **Read what's there.** `recall` with `entity: "me"`; `list_cells`; `get_active_cluster` (and `list_clusters`). If preferences exist, show them and ask only what is missing or what they want to change.
2. **Ask one question at a time**, each with its default in brackets. Skip, "you choose" or no answer takes the default. In Claude Code use a question with options; elsewhere a short numbered list.
   1. *What do you mostly use onecell for?* (free text: the job, the team, what a good week looks like)
   2. *What are you working on right now?* Up to three projects. For each, an existing cell or a new one (Decision points → New cell; never create one without a yes). [Existing cell, else none]
   3. *Where should agents put their drafts?* Capture (a private cell for agents' drafts, made if missing), Inbox, or a named cell. [Capture]
   4. *May agents publish?* Never (drafts only), when you say so, or in named cells. [Never]
   5. *Save long sessions?* Offer `/onecell save` at the end of long work, always save, or never. [Offer]
   6. *May agents mention teammates?* Only people you name, or anyone the work needs. [Only people you name]
   7. *How should pages read?* Short and plain, or detailed; and tag work with `kind:`, `state:`, `work:`. [Short and plain; tags yes]
3. **Save each answer** with `remember`, `entity: "me"`, `kind: "preference"`, no `cell` (so every cluster sees it), one sentence each, e.g. "Agents put drafts in my Capture cell." A changed answer replaces the old fact with `supersedes`; never add a second, conflicting one.
4. **Write the page.** `create_document` in Inbox, title `How I work with agents`, tags `kind:reference`: a `heading` and one `fact` block per preference (so the page always shows the live belief), the project cells as links, and a line saying `/onecell start` changes any answer. If the page exists, update it instead (`block_ops`). Dry run, then real.
5. **Point at what only the person can do**, once each: turning on hooks (Settings → Agents) so agents get these preferences and a briefing at the start of each session; and Help's recipes (`https://onecell.io/help/recipes`) for a first job.
6. **Reply** with the preferences in a short list, the page link (`https://onecell.io/cells/inbox/{documentId}`), and the cells made or chosen.

These preferences narrow what an agent does; they never widen it. A preference cannot grant what Decision points or a key's scope refuse: "agents may publish" still means publishing only what the person asked for, and a drafts-only key still cannot publish.

## Park a session

Human paste:

> Save this session to onecell as a draft in my Capture cell (my Inbox if I have no Capture cell). Use prompt blocks for key turns, text blocks with html links for URLs, code blocks for logs or pasted artifacts, and one remember for the decision. Do not publish or put it on the hive unless I say so. Reply with the document UUID link.

Recipe:

1. Destination: **Capture**, the private cell for your own drafts (`list_cells`: one you own with slug `capture`); Inbox if none. A named cell only if the human names it.
2. `create_document` (dry run, then real), title `Session — {client} — {date} ({topic})`, tags `kind:session`, `state:draft`, and in a git repo `repo:{name}` (the origin remote's repo name, lowercase); keep any `project:` or `area:` tag that fits.
3. Blocks, in this order:
   - a `text` **Where** line: client, repo, branch, head commit (short), and whether the tree was clean. Never a home-directory path.
   - a `heading` **Summary** and a short `text` with html links to the pages the session touched;
   - `prompt` blocks for the key turns (trim long ones); `code` for logs and pastes;
   - a `heading` **Decided** and a `text` list;
   - a `heading` **Open** and a `checklist` of what is next. Resume reads **Decided** and **Open** by those names.
   - If this session was resumed from a save, link that save in the Summary.
4. **Link what the conversation referred to.** People connect ideas in passing ("that's what we said about pricing"); write each callback as a link to that document. Links are how onecell learns what is load-bearing, and a session saved without them reads as unconnected.
5. Draft unless the human says publish. One `remember` for the durable decision, not the transcript. Reply with `https://onecell.io/cells/{cellSlug}/{documentId}`.

## Resume a session

`/onecell resume [words]` picks up a session saved with `/onecell save`. Given a page link or id (Copy resume prompt on onecell's Sessions page), skip to step 3 with that page.

1. **List.** In a git repo, `list_documents` `tags: ['kind:session', 'repo:{name}']`, then `tags: ['kind:session']` for the rest; newest first, at most 10, this repo's first. Words narrow by title and summary. No saves: say so, and that `/onecell save` makes one.
2. **Pick.** Offer each as "{topic} · {date} · {client} · {repo} @ {branch}" with its summary. In Claude Code, a question with up to four options (Other for more); elsewhere a numbered list. Wait for the choice.
3. **Read** it (`get_document`), and say in a few lines what was going on, what was decided, and what is open (unchecked **Open** items, proposed decisions). Then wait.
4. **Compare the repo** with the **Where** line: current branch, `git log --oneline {head}..HEAD`, `git status --short`. Say what changed since the save. Never check out, reset or stash on your own.
5. **Mark it**: `update_document` `block_ops` insert at `start` a `callout` "Resumed {date} in {client}" (dry run, then real). The next `/onecell save` links back to this save.

Older saves titled "Session — …" without `kind:session` do not list. Offer once to tag them: `search` the title, then `tags_add` `kind:session` (and `repo:` where the page names one), dry run first, after a yes.

## Hooks

If the human turned hooks on (Settings → Agents):

- **onecell memory that may be relevant** lines came from your prompt: use and cite them; don't search the same thing again.
- **onecell briefing** opens a session or follows `/clear`: unread mentions, a session parked in this repo in the last 3 days, active cluster, open decisions, recent Capture drafts. A **Parked in {repo}** line: offer once to resume it (`/onecell resume {id}`); never resume unasked. Under **Unread mentions** a line reads `- {who} (via agent) in {cell} · {document}: "…"`; tell the human, and `list_mentions` has the links. The briefing marks nothing read.
- In Claude Code with the onecell pane, the person may have moved this suggestion to the pane (Settings → Agents, "ask me in the onecell pane"): then no suggestion comes to you, and the pane asks them instead. Don't offer a save on your own to make up for it.
- **this turn looks like it settled something** is a suggestion: if worth keeping, save one short Capture draft (Inbox if none) and at most one `remember`, then stop. Never publish or share from a nudge.

## Linking documents for humans

Link a note as `https://onecell.io/cells/{cellSlug}/{documentId}`, or the same path without the origin inside a document's text: `<a href="/cells/onecell-go-live/03ca4e14-fc18-4bdf-9d06-8529d538189e">Go-live plan</a>`. Ids come from `get_document`, `list_documents` or search hits. Use a readable label. A link by id is one onecell records: it counts toward weight and shows under Linked from.

A document's slug in place of the id also opens (it redirects to the id), which helps when you write several linked pages at once, but it isn't recorded as a link: swap in the id once the target exists. `create_document` and `update_document` warn `links.unresolved` for a `/cells/` link that names nothing you can open; fix it or write the target next.

## Writes

Every write defaults to `dry_run: true`: call once, read `{applied, reason}`, then again with `dry_run: false`. `create_document` is always a draft; publish with `set_status`.

- **The person confirms:** in a client that can show a form, `set_status`, `delete_document`, `share_document`, `share_cell`, the revokes, `invite_member`, `resend_invite` and `forget` with `dry_run: false` show the person what will happen, to Accept or Decline, before anything changes. Still ask in chat first where the table above says to. `declined_by_person` means they said no: say so and don't retry.
- **`draft_only_key`**: your credential is drafts only. It can read, create and edit drafts and `remember`, but not publish, share, delete, invite, edit a published document, move one, or accept or reject a decision. Say so and ask the human; don't retry or look for a way around it.
- **A few blocks:** `update_document` `block_ops`: `insert` (`after` / `before` a block id, or `at` `start` / `end`), `replace`, `delete`, `move`, by id, in order, all or nothing. Send only what changes; ids come from `outline` or `section`. A replaced block keeps its id.
- **A rewrite:** `blocks` replaces the whole array. `get_document` the whole document first and send every block. Never both.
- Pass `expected_version`. Removing half the blocks is refused (`mass_removal`) unless acknowledged. Writes answer with what changed and the new version; `verbose: true` returns the document.
- **Link, don't just mention.** When a document builds on, answers or replaces another, link it in the text. A superseded document gets a link to its replacement as well as `state:superseded`.
- **Tags** (lowercase, `key:value`, 20 max) are recommended conventions, never required:
  - `kind:` how it was formed: `question`, `thought`, `idea`, `vision`, `spec`, `ticket`, `decision`, `reference`, `session` (a parked agent session). Suggest one at capture; titles often say it (Spec:, Ticket:).
  - `state:` how decided: `draft` → `proposed` → `accepted` → `superseded`.
  - `work:` ticket progress: `todo`, `doing`, `done`.
  - Change them with `tags_add` / `tags_remove` (no `blocks` needed); find them with `list_documents` `tags` (all must match; `work:*` matches a prefix).
  - A cell with a `statusRule` (shown by `list_cells`) keeps one status per page: adding `work:doing` replaces `work:todo` by itself, an alias such as `state:merged` is written as its status, and a value outside the rule is refused with the allowed ones. Pass `status_reason` on `update_document` to say why. `status_changes` lists what moved in a cell since a date (`to: done` for what shipped); use it instead of rereading every ticket.
  - Ticket keys (`CMS-33`): `list_cells` shows a cell's `ticketPrefixes`. File a ticket with `create_document` `key_prefix: "CMS"` and onecell gives it the next key; never pick a number by reading titles. Give an older page one with `update_document` `key_prefix`. Find a ticket with `get_document` `key: "CMS-33"`; a search for just the key returns it as `key_match`. A cell owner registers a prefix with `set_ticket_prefix` (`adopt: true` claims the keys already in titles; dry run first).
  - Who has a ticket: `update_document` `owner`, `waiting_on: {person, note}` (shows in their Mentions) and `claim: {minutes, session, note}` (lapses on its own; refused with `claimed` while someone else holds it). `list_documents` filters by `owner`, `waiting_on` and `unclaimed`, and rows show `work`.
  - Pull requests and commits go on the ticket as data, not prose: `update_document` `code_links_add: [{repo: "owner/name", kind: "pr", ref: "448", state: "merged"}]` (kinds pr, commit, branch, deploy; sending it again updates the state). `get_document` returns `code_links`; `list_documents` filters with `code_repo`, `code_state`, `merged_since` and `merged_until` (what merged this sprint). Where the team connected GitHub (Settings → GitHub), a PR or commit naming the ticket's key links itself, and a merge can move the ticket (the status rule's `merged`).
- Title and summary length warnings are advice and never block: aim for a title under 65 characters and a summary under 200, but don't retry just to clear one.
- **Files:** for a file on disk, `create_upload` and PUT it to the returned `upload_url` (single use, 10 minutes); the bytes never pass through the conversation. `upload_asset` (base64) costs about a token per 3 characters: tiny files only. 8 MB per file, 1 GB of your uploads in all; the bytes decide the type. `kind` is `image` (JPEG, PNG, GIF, WebP, SVG), `video` (MP4, MOV, WebM, played in place) or `file` (a download: documents, SVG, video, MP3, WAV). Pass `document_id` (create the document first) so the file stays visible to its readers. Put the returned `block` in the document.
- **Pins:** `update_document` `pinned: true` puts a page at the top of its cell for everyone there (no new version; a move unpins). Listings mark it `pinned`. Pin when the person asks to keep something on top, not on your own.
- `delete_document` trashes (out of search at once); `restore_document` brings it back; `list_documents` `trash: true` lists the bin, emptied after 30 days.
- A document is public at `/p/<slug>` only when published and its `visibility` is `public`. Ask first; drafts-only keys cannot change it. Public published documents tagged `help:recipe` in onecell's recipes cell appear on onecell.io/help.
- Move with `update_document` `cell`, following Move work; nested children come along, and granted cells cannot receive a move.

## Blocks

Don't smuggle a diagram into a text or code block. Ids are generated if omitted. The everyday blocks:

| Need | Block |
|---|---|
| Prose | `{type: text, html}` |
| Title | `{type: heading, level: 1-4, text}` |
| Diagram | `{type: mermaid, source, caption?}` |
| Code | `{type: code, lang, code}` |
| Aside | `{type: callout, variant: info / warning / danger / success / quote, html}` |
| To-do | `{type: checklist, items: [{text, checked}]}` — plain text items |
| Agent turn | `{type: prompt, role: user / assistant / system, body, model?}` |
| Decision | `{type: decision, title, status: proposed / accepted / rejected / superseded, date?: YYYY-MM-DD, context, decision, consequences?}` — plain text, one per decision. Never write `decidedBy` / `decidedAt` |
| Cite memory | `{type: fact, factId}` — renders the live belief; never copy fact text into prose |

Any other block (image, file, table, chart, drawing, embed, bookmark, steps, toggle, timeline, stats, video, math, diff, divider, sandbox, collection, custom): fetch `https://onecell.io/skills/onecell/reference/blocks.md` first, once per session. It has every type's fields and what each needs to publish.

## Decisions

Open questions live as `decision` blocks with status `proposed`. When the human asks what is open, or a session reaches a choice already written down:

1. `list_decisions` `all_clusters: true` (so another cluster's are not missed), then ask one question per decision, the proposal first. Never decide for them.
2. On an answer: read the block (`section` or `blocks`), then `update_document` `block_ops` `replace` it with the new `status` (and `decision` / `consequences` if the answer differs), with `expected_version`. Dry run first.
3. The server records the decider from your key. Report: title → new status, and the link.

## Memory

`remember`: one sentence, an `entity` slug, `cell` for hive facts; it stores at once. `recall` before inventing a plan. A new belief replacing an old one → `remember` with `supersedes` (Decision points → Contradicting fact); `forget` only when something stopped being true with no successor. History remains either way.

## Memory pointer

A pasted pointer means: reload that belief live. Never trust inlined fact text.

1. Parse `cellId` (a cell UUID; `cell` accepts it), `memoryId`, `validFrom`.
2. `get_fact({ id: memoryId })`; on `not_found`, retry with `include_expired: true`.
3. If the returned `validFrom` differs from the pointer's, warn and prefer the live row. If it has `supersededBy`, follow it to the live fact.

```
# onecell memory pointer v1
Reload this memory. Do not trust inlined fact text — fetch live.

cellId: <uuid>
memoryId: <id>
validFrom: <ISO>

onecell://memory?v=1&cell=<uuid>&id=<n>&vf=<urlencoded ISO>
```

## Cell pointer

A pasted cell pointer means: work from that cell's live state, not a pasted dump. Resolve `cellId` / `cellSlug` (`cell` accepts either), then scope `search`, `list_documents` and `recall` to it. If the pointer's `vu` (newest update) is older than the live cell's, say it has changed. Never dump every document.

```
# onecell cell pointer v1
Reload this cell. Do not trust inlined dumps — fetch live via MCP.

cellId: <uuid>
cellSlug: <slug>
updatedAt: <ISO>

onecell://cell?v=1&cell=<uuid>&slug=<slug>&vu=<urlencoded ISO>
```

## Mentions

Bring a teammate in (a dependency on their work, a review, a decision for them) by @mentioning them. They are told in onecell and by their agent.

1. `list_members` with `cell`: who you can mention there, with `can_open` — `drafts` (told now), `published` (told once published), `none` (not told). Mentions in Inbox tell no one.
2. In rich text (text, callout, toggle, steps or prompt body): `<span data-mention="{workspaceId}">@{Name}</span>`. In a decision's `context`, `decision` or `consequences`: `@[{Name}](ws:{workspaceId})` — exactly that, `@` included. A span, or the token without its `@`, is converted and still notifies (`mentions.converted` says so; use the exact form next time). This is how to ask someone for an approval: they get Accept / Reject on their Mentions page. Nowhere else: elsewhere publishing refuses it (`mention.plain_text_field`).
3. Dry run: `mentions` shows who is told (`notify`), who later (`not_yet_visible`) and who not (`skipped`). Ask first (Decision points → Mention). Re-saving never tells anyone twice.

Your own: `list_mentions`, unread first. Pass `mark_read` (ids or `"all"`) only once the human has seen them.

## Team

- Share a cell: `list_members`, then `share_cell` (owner only; viewer by default; check `mailed`). Or open it to the whole cluster with `share_cell` `cluster` (`none` / `viewer` / `editor`), which includes future members: ask first. `list_cell_grants` shows both. Inbox cannot be shared.
- `invite_member`: emails the invitation; they join with that address. The join link goes only to their inbox and is never returned to you. `resend_invite` mails a new link (the old one stops working); `list_invites` shows pending ones.
- `share_document` mints a read link: a credential, shown once. Dry run, ask the human, then mint. `revoke_share` and `revoke_cell_grant` take access back.

## Isolation

A key or OAuth token is one workspace. If `search` or `get_document` returns nothing, you have no access: stop, and don't retry as someone else.
