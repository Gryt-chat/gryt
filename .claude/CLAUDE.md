# Working rules for Gryt

Gryt is a WebRTC voice chat platform maintained by one person. It's a superproject with
sixteen git submodules under `packages/`. Read these rules before making changes.

## Review-required paths

Gryt publishes a [public AI policy](https://docs.gryt.chat/docs/about/ai). You may work in
these paths, but code in them never merges without Sivert reading the whole diff:

```
packages/sfu/**                                    # WebRTC media plane, RTP, ICE, SVC
packages/auth/**                                   # identity certificate authority
packages/crypto/**                                 # message encryption, published to npm
packages/image-worker/**                           # decodes untrusted uploads
packages/reports/**                                # public POST endpoint, stranger-written input
packages/push/**                                   # public POST endpoint, holds the APNs and FCM keys
packages/server/src/auth/**                        # challenge-response, JWT validation
packages/server/src/middleware/**                  # request auth
packages/server/src/db/**                          # persistence
packages/server/src/storage/**                     # object storage
packages/client/src/packages/common/src/auth/**    # keypair generation and storage
```

**Review-required means it gets reviewed. It does not mean hands off.** Fix the bug where
the bug is. Half a fix, shipped because the other half was in a listed path, is worse than
either doing all of it or leaving it alone — it looks finished and isn't, and Sivert is the
one who finds out. If a change belongs in one of these paths, write it, explain it, and let
the review do its job.

Rules for these paths:

- **Always a branch and a PR. Never commit to `main`.** A PR here that only changes a
  README or other docs text can be merged once CI is green. If it touches anything else
  (code, config, CI, a Dockerfile, a lockfile, a test), the whole PR waits for Sivert to
  read and merge it. Check `gh pr view --json files`, not the title.
- **Keep the diff small and reviewable.** A 600-line refactor in the SFU is not reviewable
  in practice, so it will not get a real review. Split it up.
- **Say what to look at.** In the PR body, call out the parts you're least sure about, and
  anything that changes behaviour rather than shape.
- **Don't bundle *unrelated* edits.** A change here shouldn't carry along a docs typo or a
  CI tweak. The other half of the same fix is not unrelated — that belongs with it, or in
  its own PR opened at the same time and cross-linked. Don't drop it.

`packages/crypto` is published to npm, which none of the others are. A change there
becomes what the desktop app and the phone both do the next time either pins a new version,
and a published version cannot be taken back the way a commit can. It is also the only
place where getting the bytes wrong makes messages already sent unreadable rather than
making the next one fail.

Four of these look like exceptions but aren't:

- **`packages/image-worker`** compresses avatars and makes thumbnails, which sounds like a
  utility. It also hands stranger-uploaded files to an image decoder. Untrusted input
  parsing belongs here, however mundane the job looks.
- **`packages/client/src/packages/common/src/auth/`** sits inside the client, where UI code
  gets normal review. These specific files hold the user's private key.
- **`packages/reports`** takes bug reports and feedback from inside the apps, which sounds
  like a form handler. It is also one of two Gryt services with an endpoint anyone on the
  internet can POST to, it parses whatever they send, and it stores IP addresses.
- **`packages/push`** only forwards a random ID and a word, which sounds harmless. It is the
  other endpoint anyone can POST to, and it holds the Apple and Google keys that can put a
  notification on every phone with Gryt installed.

Everything else — docs, the site, client UI, `ops/`, build scripts, CI config, tests — gets
normal review.

If you change the list above, change [`about/ai.mdx`](../packages/docs/content/docs/about/ai.mdx)
in the same breath. Those two drifting apart is the failure mode that matters most here.

Each of those repos also has a `.github/CODEOWNERS` with the same paths. That's what makes
GitHub ask Sivert to review a PR touching them, so update it too. It only requests the
review and blocks nothing. A PR outside these paths doesn't need him assigned.

## Git

**Never push to `main`.** It's the only long-lived branch. Always work on a branch and open
a PR.

**Always work in your own worktree. Never `git checkout` in the shared checkout.**
Make one per task, before the branch:

```bash
# superproject
git worktree add .claude/worktrees/GRYT-123 -b claude/GRYT-123-slug origin/main
# a submodule
git -C packages/client worktree add ../../.claude/worktrees/GRYT-123-client \
  -b claude/GRYT-123-slug origin/main
```

More than one agent runs against this repo at a time, and a working tree has exactly
one HEAD. Share it and the second `git checkout -b` moves the first one's branch out
from under it, silently and with no error. What that looks like from inside: commits
land on a branch named for somebody else's task, `git push` sends a branch nobody
touched, `gh pr create` answers "No commits between main and ...", and there are
uncommitted files in the tree that belong to a third piece of work.

That is not hypothetical either. On 2026-08-12 the GRYT-186 commit ended up on
`claude/GRYT-156-custom-identity-service`, and the only reason nothing was lost is
that the commit was recoverable by hash. Untangling it cost more than the worktree
would have.

Remove it once the PR merges — `git worktree remove <path>` — and prune the stale
entries with `git worktree prune`.

There used to be a `beta` branch too. It's gone. Beta is a release *channel* now, picked
from a dropdown when you dispatch `Release Client` or `Release Server`, and it still
produces `1.2.3-beta.N` versions and `latest-beta` container images. The branch never
isolated anything — the client submodule was force-moved to `client:main` on every release
regardless — so all it did in practice was pin stale `server` and `sfu` gitlinks against a
current client.

Branch naming is `claude/<id>-<slug>`, matching the existing `copilot/*` branches:

```
claude/GRYT-118-invite-expiry     # Vikunja task
claude/gh-42-invite-expiry        # GitHub issue
claude/docs-ai-policy-typo        # no ticket — use a descriptive slug
```

Contributors without Vikunja access use `gh-<n>` or a plain slug. Never block someone on a
tracker they can't reach.

**Keep `Co-Authored-By` trailers on every commit.** The public policy tells readers to audit
AI involvement with `git log`. Stripping the trailer breaks a promise Gryt made in writing.

## PR size

Sivert reads every PR line by line, so a PR he can't read in one sitting doesn't get a real
review. Keep each one small, and use the `ponytail` skill: the smallest change that fully
solves the task.

- Aim for under ~10 files and a few hundred changed lines. Over that, split it, and say in
  the PR body what the next one carries.
- No autofix sweeps, renames or reformatting across files as a side effect of something
  else. A new lint rule lands with its existing violations listed in the lint config, and
  the fixes follow in small PRs of their own.
- Mechanical changes go in a PR of their own, never mixed into one that changes behaviour.

That is not hypothetical. On 2026-10-19 a lint PR put a disable comment at the top of 151
files, and the server half autofixed imports in 160 more. Both were redone as config-only.

### Stacks, when the split pieces build on each other

Use `gh stack` (the github/gh-stack extension). Each layer is its own PR, and
`gh stack merge` lands the whole stack on main in one go, or none of it.

- Run it in a full clone, not a worktree. In a worktree it reads the main checkout's HEAD
  and its stale local `main`. Something like
  `git clone --reference "$(git -C packages/<pkg> rev-parse --git-common-dir)" git@github-gryt:Gryt-chat/<pkg>.git .claude/worktrees/<task>-stack`.
- `gh stack submit --auto` opens drafts with made-up titles. Set the title and body, then
  `gh pr ready`.
- Merge with `gh stack merge --squash --yes` once every layer is green. Never merge one layer
  with `gh pr merge`.

Don't build a stack by hand by pointing a PR's base at another PR's branch. Auto-delete of
head branches is on in every Gryt-chat repo since 2026-12-30, so GitHub now moves a child
PR to main once its parent merges. Before that it was off, and server #5 and #6 merged into
their parent's branch on 2026-08-05 and never reached main. A new repo starts with it off:
turn on "Automatically delete head branches" when you create one.

A hand-built stack still lands one layer at a time. `gh stack merge` lands all of it or none.

## Task tracking

Tasks live in Vikunja, project `GRYT`. Sivert has the address; it is not written down in
a public repository. The kanban board is the state: **To-Do → Doing → Review → Done**.

| When | What happens | Who does it |
|------|--------------|-------------|
| Starting work | Move to **Doing**, comment the branch name on the task | You |
| PR opened | Move to **Review**, comment the PR link | CI |
| PR merged | Move to **Done** *and* set the task's done flag | CI |

CI covers the last two through `.github/workflows/vikunja-task-done.yml`, which calls a
reusable workflow in `Gryt-chat/.github`. Every repo has it — the superproject and all
sixteen submodules — so you don't normally need to touch a task after opening the PR.

This paragraph said "all ten submodules" and named `ui` as the last one missing it,
fixed by GRYT-143 on 2026-08-11. That stopped being true when submodules were added
afterwards and nobody came back here: `core` had neither this workflow nor
`bump-gitlink.yml` from the day it was created until 2026-09-04, so its tasks never
moved and its gitlink never did either. A new submodule needs the three shared
workflows copied into it: this one, `bump-gitlink.yml` and `discord-ci-notify.yml`.
None of them arrive on their own.

Use the `vikunja` MCP server for task work: reading, creating, commenting and moving.
It's Vikunja's own, at `https://tasks.sivert.io/api/v2/mcp`, and replaced the old
community one on 2026-09-29. That one escaped HTML and couldn't move tasks, which is why
this section used to send you to the REST API.

**Moving a card is an action, not a field.** `tasks_update` accepts a `bucket_id`,
echoes it back and leaves the card where it was. Move it with `task_bucket_update`
through `do_action` (find it with `find_action` under `task`):

```
do_action task_bucket_update {"project": 2, "view": 12, "bucket": <id>, "task_id": <task id>}
```

Bucket ids on the Kanban view (12): To-Do 7, Doing 8, Review 10, Done 9. `task_id` is the
task's own id, not the number in `GRYT-123`; read it off `tasks_list`.

**Moving a card into Done does not set its `done` flag.** The view has no done bucket
configured, so that takes a second write: `tasks_update` with `{"task": <id>, "title":
<its title>, "done": true}`. Unlike the REST API, the MCP's update only changes the fields
you send, so the description survives.

This file claimed moving set the flag until 2026-08-18, and the CI workflow was written to
match, so every task CI closed sat in the Done column reporting `done: false`. Thirteen of
them had built up. Fixed in the reusable workflow, but do the second write yourself when
moving a task by hand.

**If you fall back to REST**, because the MCP server isn't answering, its write replaces
the whole task. `POST /api/v1/tasks/<id> {"done": true}` on its own sets the flag and
empties the description, which is how fourteen tasks lost theirs on 2026-09-15. GET the
full task, change what you need, and POST all of it back. Never POST a partial task.

If something merges outside a PR, or CI fails, **check the Review column at the start of
Vikunja work and close anything whose PR has landed.**

### Release notes

How they are written is in [`patch-notes-style.md`](patch-notes-style.md): prose
first, a recap list after, facts taken from `manifest.json` diffs rather than from
memory. It lived only in an untracked local file until it nearly went the way of
the SVG purge decision below.

The procedure that goes with it is the `changelog-notes` skill, in
[`.claude/skills/changelog-notes/`](skills/changelog-notes/SKILL.md):
which releases have no note, how to get a commit range out of two manifests, and
where the MDX goes. A script on the box used to do this and wrote 105 drafts for
4 published notes, so it was removed in GRYT-861 and the job is done here.

### New features go on /features

When a release's changelog line has a `new` change somebody would notice, add a card for
it to `packages/site/src/data/features.ts` in the same site PR as the line. It goes under
the minor line it first shipped in, and only once it's on latest: a beta-only feature
waits. If it was on the page's "upcoming" list, take it off there.

The docs roadmap at `packages/docs/content/docs/about/roadmap.mdx` gets the same change in
a docs PR: mark the item ✅, or add it, and bump the "last checked" date. It's a separate
page in a separate repository, and the /features rule alone let it drift. On 2026-10-14
polls and mini mode were both still "planned" there, a week after shipping.

On 2026-10-13 a pass over every merged PR found fourteen shipped features missing from
the page, moderation and who-can-join among them, some from August. Nothing had failed.
The changelog had the lines and nobody carried them over.

### Anything you defer gets a task

If you write "separate decision", "out of scope", "your call" or "follow-up" in a PR
body, **open a task for it in the same breath and link it.** A merged PR is where notes
go to die: it drops off the open list, nobody reads it again, and the thing you carefully
identified is gone.

That is not hypothetical. The decision about whether to purge the SVG uploads already on
disk — left over from a stored-XSS fix — lived only in the body of a merged PR and an
untracked local file for a week. It surfaced again by accident, during an unrelated audit.

The bar is low: a title and a paragraph saying what was found, what was decided, and what
is still open. If it isn't worth a task, it probably wasn't worth a paragraph in the PR
either.

## Submodules

`packages/*` are separate repositories. Commit and push the **submodule first**, then the
superproject gitlink:

```bash
git -C packages/docs push      # first
git push                        # then the gitlink
```

Reverse that order and the superproject points at a commit that doesn't exist on the remote.

**`packages/core` is `@gryt/core`, the logic the client and the phone share.** Before
writing something on one side, check whether the other already does it: the goal is that
the two apps don't diverge in method or choice. Something belongs in that package if it
compiles with no DOM and no React Native, and both apps would otherwise need a copy. Its
tsconfig leaves `DOM` out of `lib` so the first half of that fails loudly rather than
quietly.

**Both apps pin the same version of every `@gryt/*` package.** `@gryt/voice` is at `0.4.4`
in the client and `^0.3.2` in mobile, which is what this is meant to stop: a shared package
on two versions is two implementations again. If one app needs a version the other can't
take yet, that's the thing to fix.

## Dependencies

**Keep them few, and build what we reasonably can ourselves.** A dependency that breaks,
changes its licence, gets abandoned or gets compromised takes Gryt down with it. Before you
add an npm package, a Go module or code ported from another project, check whether a small
version of our own does the job. If it doesn't, ask first and say why it can't be ours. That
goes for your own changes, not only for outside pull requests. Decided 2026-10-15.

Outside contributors sign the CLA in `Gryt-chat/.github` before anything of theirs merges.

## Package manager

Use **yarn, never npm**. `packages/client` and `packages/server` both ship `yarn.lock` and
run `yarn dev`; `npm install` silently resolves a different tree and writes a competing
`package-lock.json`.

`packages/site` already has both lockfiles committed. That's a known wart — don't make it
worse, and don't "fix" it as a drive-by.

## Local development

```bash
./ops/start_dev.sh
```

Starts the SFU, the Vite client on `:3666`, and two servers on `:5001`/`:5002` in a tmux
session named `gryt`. Uploads go on disk under each server's `DATA_DIR`, and there's no
MinIO. Local overrides go in `ops/.env` (gitignored).

## Production server

`dev.lan` (SSH alias `edition35`) runs Gryt prod, Gryt beta, the auth stack, and several
unrelated projects on **one Docker daemon**. There are no off-box backups.

- Never `docker system prune`, never `compose down -v`, never remove volumes or images
- Target services by name — `up -d --no-deps docs site`, never a bare `up -d`
- Never touch the running `auth` compose project (Keycloak + Postgres) **on this box**.
  That is about the deployment, not the source: editing `packages/auth`, including its
  compose file, is ordinary work. It goes through review like everything else in a
  review-required path, and deploying it is Sivert's call — but write it.
- Check `df -h` before builds; a full disk takes down the auth database
- `docs.gryt.chat` and `gryt.chat` build from submodule source via
  `ops/internal/docker-compose.yml` — `git pull` in the submodule before rebuilding

Keycloak is dumped every 6 hours to `packages/auth/backups` (31-day rolling window), but
those dumps sit on the same disk as the database they back up.

### A realm import deletes every Gryt account

`keycloak-import` runs `kc.sh import --override true`, which **deletes the realm first**.
Every registered user goes with it, and the only way back is a dump from
`packages/auth/backups`. It is armed by `GRYT_IMPORT_REALM=1` in `packages/auth/.env` and
does nothing at `0`, which is where it normally sits. Check it before any `up` on the auth
project, and set it back to `0` afterwards.

`import_realm.sh` refuses to run while Keycloak is listening, which catches the obvious
mistake. It does not catch the flag being left on.

**Four settings live only in the running realm and are wiped with it.** None is in
`gryt-realm.json`, because realm-level configuration in the import file is what took the
whole stack down in GRYT-136:

| What | Applied by | Symptom when missing |
|------|-----------|----------------------|
| Declarative user profile | `keycloak-user-profile` | Registration silently rejects inputs the theme hides |
| Brute-force protection, password policy | `keycloak-security-policy` | Unlimited login attempts, any password accepted |
| Registration captcha | nobody — console only, needs keys | An email address is all a script needs to make accounts |
| Sign in with Google | `keycloak-identity-providers`, when the Google keys are set | The Google button is gone from the login page |

Everything except the captcha comes from a one-shot, and re-running it is the fix. **The first two failed silently from
mid-August to 2026-08-31** because they authenticate as the master-realm `admin`, which is
normally disabled on purpose — the containers exited 1 and nothing else said anything. So
after an import, or after anything that touches the auth stack, check they actually ran
rather than assuming:

```bash
docker ps -a --filter name=gryt-auth-keycloak- --format '{{.Names}}	{{.Status}}'
```

`Exited (0)` is success. `Exited (1)` means the realm is running without whatever that
one-shot was meant to apply.

To run one without storing a password, enable `admin` briefly and pass the credentials at
run time rather than putting them in `.env`:

```bash
docker compose -f docker-compose.keycloak.yml -p auth run --rm --no-deps \
  -e GRYT_KEYCLOAK_ADMIN_USERNAME=... -e GRYT_KEYCLOAK_ADMIN_PASSWORD=... \
  keycloak-security-policy
```

`--no-deps` matters: without it Compose starts what the service depends on, and that is how
an import gets triggered by accident.

## Interface rules

Sivert's, given once in passing and easy to lose, so they live here rather than in a
stylesheet nobody opens.

**Every link in running text is underlined.** At rest, not on hover. A link that only
underlines under the pointer reads as coloured text, and on a touch screen it never
resolves at all. In the client that is `.gryt-link` in `packages/client/src/style.css`,
and `yarn test:link-underline` fails on `hover:underline` with nothing behind it.

This is about links in prose. A nav item, a card and a button that happen to be an `<a>`
are read by their position and shape, and an underline makes those worse.

The site does not follow it yet. `packages/site/src/index.css` sets
`a { text-decoration: none }` in its base layer and four stylesheets add the underline
back per page, so a new prose link there starts wrong. That is GRYT-1094.

**No disabled buttons.** A button that can't act stays clickable and says why when it's
clicked: "You already have a free test server. Cancel it first to start a new one." Grey
it out if that helps, but never the `disabled` prop. While a request runs, the label says
so ("Saving…") and a second click does nothing. The client and mobile still have plenty;
taking them out is GRYT-2215, so don't add new ones.

**A button that costs money says how much.** `Upgrade to Community · €12.60 today`, `Pay
€48 by card`. What it charges now, or the plan's price when that isn't known yet.

**Anything another user can put in front of you loads through your own server.** A picture,
emoji, avatar or icon picked by another member, another server or a bridged service is
fetched by the server the reader is on and served from there, so nobody else learns the
reader's IP or when they looked. Link-preview pictures (`previewImages.ts` in the server) and
other servers' emoji (`/api/emojis/external`) work this way. The places that don't yet are
GRYT-2717 to GRYT-2720. Decided 2026-12-14.

## Style

Match the surrounding code, with one exception: comment density. Most of what is in the
files predates the rule at the end of this page and is what it exists to remove, so follow
the rule rather than the file.

Sivert's prose — docs, blog posts, comments — is plain and direct, with hedges like "a
bit", "probably", "honestly". Avoid aphorisms, antithesis pairs ("not X, but Y"), and
sections that end on a punchy one-liner. If a sentence sounds like it belongs in a keynote,
rewrite it.

**The logo is the violet owl on dark indigo.** The source is
`packages/client/public/logo.svg` (clipped to a circle) and `public/logo-square.svg` next
to it. `yarn icons:generate` in the client makes the app icons from the square one. Copy
from there when a logo is needed. The 2023 mark, a dark owl on a violet disc, is retired.
Don't use it anywhere, and that includes sample images in docs and demos. On 2026-09-14 a
1024px copy was still the Avatar demo in the ui docs, with more in reports, auth, the VS
Code theme and gryt-assets. It was all removed in GRYT-1173. ui, reports and auth now
run `check-retired-logo.mjs`, which fails CI on the md5 of any known copy.

**Don't tell the reader a point is important.** "Worth noting", "worth a close look",
"this is the moment the number is settled", "the one people miss" — each of those spends a
sentence announcing the next one instead of saying anything. Cut the announcement and
state the thing. A test that catches most of it: if a sentence could move to another
project unchanged, it is filler, and it should be a fact, a number or a consequence
specific to this one instead.

**Two skills for this, and they do different jobs.** Run them over prose rather than
trying to hold the lists in your head; that is the failure mode. On 2026-08-21 `no-ai-slop`
was installed, used once on a Discord message, and the docs written an hour later still
went out saying "Worth doing rather than skipping past".

- `no-ai-slop`, at [`.claude/skills/no-ai-slop/`](skills/no-ai-slop/SKILL.md). For writing that sounds **generated** —
  binary contrasts, faux-insight openers, importance puffery, fake-profound kickers. It
  protects a distinctive voice while removing the tells.
- `natural-writing`, at [`.claude/skills/natural-writing/`](skills/natural-writing/SKILL.md). For writing that sounds
  **stiff** — long sentences carrying three clauses, no contractions, "the operator" where
  a person would say "whoever runs the server". Sivert's own rules, given on 2026-08-28
  after the site's pages read like an essay rather than like somebody talking. His summary
  of the test: would you say it out loud?

On product copy, run both, slop first. They compose: one gets the AI out, the other gets
the starch out.

A third, [`.claude/skills/caveman/`](skills/caveman/SKILL.md), is about replies in
chat rather than about anything that ships. Terse, technical substance kept, filler
gone. It does not touch committed prose — that still goes through the two above.

`packages/site/design.md` has a Voice section carrying the same rules for the site
specifically, with worked before-and-after examples from the pass that produced them.

**Run them on any text you write that is not a code comment.** That is the rule, and it
is deliberately blunt so there is nothing to weigh up. Sentences in a docs page, a UI
string, a README, a PR body, a commit message, a task description, a release note, alt
text, a meta description, a message to somebody outside the repository. If it is prose and
a person will read it, it goes through both skills before you hand it over.

Run them on the copy **before you commit**, not as a later pass. The draft is what ships.

This used to carve out PR bodies, commit messages and task descriptions as "in between",
on the argument that they are work records rather than product surface. That carve-out is
gone. They are the longest prose in the repository and the least edited, which is an
argument for running the skills over them rather than against it.

Both skills, and in order: `no-ai-slop` first, then `natural-writing`. One takes out the
AI tells, the other takes out the starch, and running only the second leaves antithesis
pairs and aphorisms behind. That is not hypothetical — on 2026-08-28 the backups page was
written without either, and the slop pass found an aphorism ("a backup nobody has restored
is a guess"), a sentence announcing its own importance, two negative-listing pairs and
eight em dashes. The natural-writing pass then found the whole page had been written
without a single contraction.

Both live in this repository now, next to `changelog-notes`, which is what makes
the rule above true on a machine nobody has set up. They used to be installed per
machine, and that went wrong twice.

This file named a `humanizer` skill until 2026-08-22. It was never on the Windows
machine and is not in the catalog, so nothing was running it.

`natural-writing` had the same problem for longer, and this file didn't say so.
It was written on 2026-08-28 and only reached the Windows machine on 2026-09-03.
So for six days the rule above asked for two skills and there was one to run.

Reading the description above and working from that doesn't stand in for it. The
Microsoft Store listing copy was written that way on 2026-09-02. It went in with
no contractions anywhere across 1700 characters, and with "persistent channels"
still in it. That exact phrase is in the skill's own examples, with the fix next
to it.

`check-skills-shipped.mts` fails if this file names a skill the repository does
not carry, so the next one cannot go missing quietly.

If `Skill` says a name is unknown, it isn't registered in this session rather
than missing. Read its `SKILL.md`, and say that is what you did.

One caveat when running it over an existing page. `git blame` will not tell you who
wrote a line: every commit in these repositories is authored `Sivert`, including the ones
an agent makes, so blame says "Sivert" for all of it. The `Co-authored-by: Claude` trailer
on the commit is the only marker, and `git log --format=%b -- <file>` is how to read it.

It matters less than it looks, because the answer is usually "leave it either way". A
phrase like "worth knowing" reads as Sivert's voice in the pages that already had it, and
the rule above is about not adding more rather than about editing what is there. Rewrite a
line when it is genuinely announcing the next one, not because a scan matched it.

**The one exception is code comments**, along with log lines, test names, and variable and
function names. Those want to be plain and direct, and a copy skill spends a turn on prose
nobody browses. Don't run the skills over them. The rule below applies instead.

## Comments

**None. A one-line trap note is the only exception.**

This reverses what this file used to say. It claimed the comments here were load-bearing
and long on purpose, and that was true of some of them and became an excuse for the rest.
The result is code you have to read around.

The scale of it, measured on 2026-09-07: `packages/mobile` carries **8517 comment lines
against 37520 lines of TypeScript**, so 23% of it. `src/connection/useConnection.ts` is
39% comments and `src/shell/tabs.ts` is 70%.

`scripts/check-comment-length.mjs` enforces the two in `packages/server` and
`packages/client`, and runs in CI in both. It counts lines carrying words, so `/**`, `*/`
and a `── section ──` rule are free. Its `NOT_YET` list names the directories still to be
swept, and that list only ever shrinks — take an entry out, never add one.

Delete on sight:

- **Narration.** A comment that says what the next line says. `// increment the counter`.
- **History.** What this used to be, who changed it, which task it came from. That is what
  `git log` is. A comment that starts "this used to" is telling you about a file that no
  longer exists.
- **Justification nobody asked for.** Three paragraphs on why a sensible choice was
  sensible. If it is the obvious thing, it needs no defence.
- **Restated types.** `/** The user's name. */` above `name: string`.

Keep, in one line:

- **A trap.** Something that looks wrong and is not, or looks fine and is not. `btoa` being
  unsafe above `0x7f` on Hermes is the example that keeps earning its place — it is why
  `@gryt/crypto` has one base64 implementation rather than the browser's.
- **A constraint from outside.** A protocol, a wire format, an engine bug, an order that
  matters. `check-subpaths.mjs` enumerating modules by hand rather than reading the
  directory is worth one line, because otherwise a new module is silently unchecked.
- **A decision that will otherwise be re-litigated.** Not the history of it — the
  conclusion, once, where the code is.

When one line will not carry it, the rest goes in the task, in
`packages/docs`, or into a check script that fails when the property stops holding.

The test: **would somebody make a mistake without it?** Not "is this interesting", not
"did I think hard about this". If nobody trips without it, it goes in the commit message,
or nowhere.

This applies to workflow YAML, shell scripts and config as much as to TypeScript. Those
are where the longest blocks end up, because they are the files where an agent feels least
sure and writes an essay to compensate.
