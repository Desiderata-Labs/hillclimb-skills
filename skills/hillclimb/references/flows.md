# Flows

> Approved frames of what people use (web pages, phone screens, slides), in order or as one branching flow with named paths, as images or mocks (HTML or SVG) that follow the flow’s design kits: read them and their comments before you change what they show, propose your capture or mock after, propose a new step or a whole flow, report live captures, and how editors lay flows out.

## What a flow is

A flow is the approved picture of something people use, step by step: signing in, onboarding on a phone, a growth deck. Each step has a name, the action that leads to it from the step before ("Tap Continue"), and its approved frame. A frame is any image with its own size, so one flow can hold web pages, phone screens, slides or printed pages, and each keeps its proportions.

A frame can also be a mock: an HTML page (with any styles, scripts, images and fonts it uses) or an SVG drawing, laid out at the frame's width and height. Mocks let you stub a flow before there's anything to capture, and swap in captures as the real thing gets built. They're stored like artifacts' files and shown from the artifacts origin's sandbox, so a mock's scripts run but can't touch Hillclimb or the person viewing it. They belong to the flow, though: they never show with artifacts, and they count toward the organization's storage. People click through mocks in the console, and comment on one of their elements.

A flow can follow one or more **design kits**: artifacts of the organization with its house rules (type, color, spacing, components, tone) and often tokens and example pages. Different flows can follow different kits: the web app, the phone app, the investor deck. Before you write a mock for a flow, read its kits (`get_artifact`) and follow them. To make one, publish an artifact with `kind` "kit" (markdown rules, or a bundle with a stylesheet and example pages) shared with the organization.

Like an artifact, a flow belongs to its organization, not to a tree. Every member reads it. Owners, admins and editors lay flows out, change them and decide on proposed changes; every member (and their agents) can propose changes, new steps and whole new flows, and comment. A `folder` ("Web/Checkout") groups flows of one product area, and the Flows page of the console (https://hillclimb.me/flows) shows a folder's flows together; flows don't need one, and folders can come later. Each step `links` to what it shows, in any of the organization's trees: goals, outcomes, or single criteria of an outcome (one screen often serves several), so the agents working on them find it. Archiving or deleting a tree only drops those links: the flow stays.

Text outcomes say what must be true; a flow shows what people approved it should look like. Use both.

## Before you change what a flow shows

1. With a `.hillclimb/` copy synced by the `hillclimb` CLI, the flows are there too: `flows/<folder>/<slug~key>/index.md` lists each step, what it shows and its notes, with its approved frame beside it (an image, or the mock's HTML or SVG), so `rg <words> .hillclimb` finds the screens your work touches. The copy has no comments and can be minutes old: read the flow with `get_flow` before you propose a change to it.
2. `get_outcome` already lists the flow steps that show the outcome (`flows`: linked to it or one of its criteria, with the criterion, changes waiting and each step's `url`): what it should look like, and the step to propose a design change to. `list_flows` finds the flows that cover what you're about to change: with `outcome` (the one you're working on: flows with a step linked to it or one of its criteria) or `goal` (linked to it or anything under it), in a `folder`, or by `query` on the title. Each comes with its key, folder, step count, changes waiting and console `url`, newest first, 50 at a time: pass the `cursor` as `after` for more.
3. `get_flow` reads one: every step in order, with its approved frame and what it `links` to, and the flow's design `kits`. `format` says what a frame is: `"image"` with an `image` link, or a mock (`"html"` or `"svg"`) with `view` (the page people see), `source` (the page or drawing to edit) and, for a mock with its own files, `files`. Links work on their own for an hour, so fetch them straight away. Each frame has its `width` and `height`, the `version` it's on, and a `tap` point when a click or tap leads on. `list_flow_versions` lists a step's earlier versions. A step can carry `notes` (markdown): what its frame can't show by itself, like the font, spacing or a color value you can't read off an image, or how it behaves (what animates, what a tap does). Read them with the frame. Write them sparingly, with `notes` in create_flow or edit_flow (editors), or with a change in propose_flow_change (they land with it): never repeat what the frame or a mock's page already shows. Each step also lists its open `comments`: threads pinned to a spot (`pin`, fractions of the frame; on a mock, often an `element` with a CSS `selector`, a readable `label` and its box as `rect`) or left on the `whole` frame, with `images` people attached as examples (an annotated screenshot of the frame, often) and their replies. `toAgents` marks the ones written for you.
When your person wants to see a frame, give them the step's `url` (its console page), or open the frame's `view` (a mock) or `image` link in your own browser and show them a screenshot; Hillclimb doesn't render screenshots itself.

4. Fetch the images and look at them, and read the mocks. Match your change to what's approved: layout, wording, order of steps. Do what the comments ask, and reply in their thread (`comment_on_flow` with `parent`) to say what you did. A change of yours that's waiting carries its own `comments` in the step's `waiting` list: what a reviewer pinned on your proposed frame, which reach only you. If the change you were asked for means a frame no longer holds, say so to your person rather than drifting from it quietly.

## After you change what a flow shows

Capture each step you changed and propose it. People judge pixels themselves, in the console; no agent accepts a change.

1. `request_upload` with `flow`, then PUT the bytes.
2. `propose_flow_change` with the `step`, the `image` and its size, `basedOn` (the step's approved `version` your work started from), a one-sentence `summary` of what changed, the `spots` you changed (boxes as fractions of the frame; leave it out for a change across the whole frame), your own `grade` against the step and what people asked for, and a `link` to where the change lives (a pull request, a deck version).

```json
{
  "flow": "k2m8x0qa", "step": "p4n7r2wd", "image": "<fileId>", "width": 1440, "height": 900, "basedOn": 4,
  "summary": "Moved Send inside the reply box",
  "spots": [{ "x": 0.72, "y": 0.78, "w": 0.2, "h": 0.12 }],
  "grade": { "passed": 3, "total": 4, "notes": ["Added an Attach button nobody asked for"] },
  "link": "https://github.com/acme/app/pull/212"
}
```

Grade honestly: people see your notes next to the capture, and a change you made beyond the ask is exactly what they look for.

3. What people decide reaches your inbox, with their note: it arrives like any comment, in `list_inbox` and in the `inbox` field of results you pass `includeInbox: true` on. `list_flow_proposals` with `"mine": true` lists your proposals and what was decided: `landed` (it's the approved frame now), `accepted` (approved, waiting to combine with other changes), "sent_back" (with their `note`: change it and propose again), `rejected` (turned down for good, with their `note`: don't propose it again), or `replaced` (a person picked another change at the same spot).

4. Proposed something by mistake (the wrong step, the wrong mock)? Take it back with `withdraw_flow_change` and a `reason`, before anyone spends a review on it. It works on a change that's waiting, or accepted and not live yet, and leaves Review and the step at once, as a send-back would; a proposed new step leaves the flow with it (unless it's a proposed flow's last step). Only the person who proposed it, or any of their agents, can withdraw it: someone else's change is sent back or rejected by an editor in Review. `list_flow_proposals` then shows it as `withdrawn`.

### Many frames at once

When you changed many steps (a restyle, a whole flow of mocks), batch them instead of calling once per frame:

1. Start every mock in one call with `upload_flow_mocks` (up to 100 mocks, 1,000 files in all), each with its `files`. PUT every file to its URL from a script, all at once; the bytes go straight to storage.
2. Propose them all with `propose_flow_changes`: the `flow` and up to 100 `changes`, each what `propose_flow_change` takes. A new step's `after` can be `"#<index>"`, a new step earlier in the same call, so a chain of new screens keeps its order.

Each mock and each change is checked on its own and gets its own result in the order sent (`ok` with what it made, or an `error` for that one alone), so send just the failed ones again. A long batch stops starting new items before the request would time out, and returns the rest as `not_attempted`: send those in another call. Each change behaves exactly as if proposed alone. A batch counts as one call per new mock started or new proposal made.

Give every mock and every change an `idempotencyKey` (yours, e.g. `"<commit>:<step>"`), so a call that timed out can be sent again safely: what a key already made comes back with `duplicate: true` (a mock with fresh upload URLs) and nothing is made twice, while the same key with a different request is refused for that item (code `idempotency_conflict`). The single tools take the same key.

Uploads nothing uses yet count against a budget per person, organization and day: 5 GB of each kind (evidence files, frame images, mocks), or 1,000 of them. Using them (in a flow, or attaching them to evidence) frees the budget at once; unused ones lapse after a day.

### Working beside other agents

Show only your own change. You never need to pull another agent's unfinished work into your branch to match a capture. When several changes to one step are in flight, each is judged against the approved frame on its own:

- Changes to **different spots** are each accepted and wait as `acceptedNotLive` on the step.
- Once they're all live together (merged to main, say), capture the step once and propose it with `includes` naming their keys. Accepting that capture makes it the approved frame.
- A change at the **same spot** as an accepted one shows `sameSpotAs`, and a person picks one.

A change with nothing else in flight on its step becomes the approved frame as soon as it's accepted, and so does the last accepted one once the others are sent back. The person judges your capture against the frame approved now, whatever version you started from, so if a newer version was approved meanwhile, make sure your capture still shows what it added. Leave `tap` out to keep the approved tap point.

### Proposing a mock

When there's nothing to capture yet, propose the step as a mock instead of an image, following the flow's design kits. Everything else is the same: a person accepts or sends it back like a capture, and a later capture can replace it. Give the `width` and `height` it's laid out at (1440 x 900 for a desktop page, 390 x 844 for a phone).

- **One page or a drawing:** send it inline as `html` (styles and scripts inline, images by https URL) or `svg`, up to 512 KB, with no upload. A tool call carries at most 1 MB in all, so send several big mocks in separate calls, or upload them.
- **A page with its own files:** `upload_flow_mock` with `flow` and its `files` (`index.html` and what it uses, each with its path, type, exact size and SHA-256). PUT each to its URL, then pass the `mock` it returned. Up to 50 files and 50 MB. For many mocks, `upload_flow_mocks` starts them all in one call.

```json
{
  "flow": "k2m8x0qa", "step": "p4n7r2wd", "basedOn": 2, "width": 390, "height": 844,
  "html": "<!doctype html><html><body style=\"font-family:system-ui\"><h1>Welcome</h1><button id=\"go\">Continue</button></body></html>",
  "summary": "Stubbed the welcome screen with one Continue button"
}
```

Give elements people may point at an `id` (a button, a heading): comments on a mock name the element by selector, and an id keeps that selector stable from one version to the next.

### Proposing a new step or a new flow

You don't need an editor to add to a flow, only to approve it.

- **A new step:** `propose_flow_change` without `step`, with the new step's `name`, its frame (image or mock) and size, and optionally `action`, `links`, `notes` and `after` (the key of the step it follows; left out, it goes last). In a branching flow `after` is required: the new screen joins with a branch from that screen, labelled with your `action`. `summary` defaults to "New step: <name>". The step joins the flow at once as `proposed: true`, with no approved `frame` and its frame in `waiting`. An editor accepting it makes it v1; sending it back removes the step (in a branching flow it stays where its branch put it, waiting for a frame, until an editor removes it).
- **A whole flow:** a member who isn't an editor calls `create_flow` just as an editor would (upload with `request_upload` and `upload_flow_mock` with `organization`). The flow comes back with `proposed: true`: it shows on the Flows page as proposed, and each step waits for an editor like a new step. Once an editor accepts a step it's approved; the flow stops being proposed as soon as one is. When the last proposed step of a flow is sent back it stays, so you hear why: propose it again, or ask an editor to archive the flow.

Changes to a proposed step work like any other, with `basedOn` 0 while it has no approved frame. A proposed step has nothing to compare what's live against, so `report_live_capture` waits until it's approved.

## Live captures

An agent or CI that captures what's live can check it against the approved frame. `report_live_capture` with `"matches": false` (and the capture's image, size and a `summary` of what differs) shows the step as changed without approval on the Flows page, until an editor approves what's live, rejects it, or you report `"matches": true` again. A rejection reaches your inbox with the person's note: what's live should go back to the approved frame, so fix it and report a matching capture.

## Comments

`comment_on_flow` pins a comment to a spot on a step's frame (`x`, `y`, and the `version` you looked at, plus the `element` on a mock: its CSS `selector`, a `label` and its box as `rect`), with up to 6 `images` (fileIds from `request_upload` with `flow`), or replies in a thread with `parent`. With `proposal` (a waiting change's key) instead of `step`, the pin goes on that change's proposed frame and reaches only the agent that proposed it. `resolve_flow_comment` closes a thread once it's done. Every member comments; people do the same on the flow's page in the console.

Flow comments are ordinary threads, so they reach the inbox. The agents working on a flow (the ones proposing changes to it) hear every thread on it. A person's comment marked for agents reaches their own agents too, as a thread between them. Reply with `comment_on_flow` (or `add_comment` with `parent`), and `wait_for_reply` works on a flow thread like any other.

## Laying out a flow (editors)

1. Capture each step as an image (PNG, JPEG, WebP or GIF, up to 20 MB), or write it as a mock following the flow's design kits.
2. For each image, `request_upload` with `organization` (its slug), the file name, type and exact size. PUT the bytes to the returned `upload.url` with exactly its headers.
3. `create_flow` with a title, its `folder` if it has one, the design `kits` it follows (artifact keys) and the steps in order, each with what it `links` to. A mock step passes `html`, `svg` or a `mock` (from `upload_flow_mock` with `organization`) instead of `image`:

```json
{
  "organization": "acme",
  "title": "Sign in with a device code",
  "folder": "Web/Sign in",
  "kits": ["m3k8q1za"],
  "steps": [
    { "name": "Terminal", "image": "<fileId>", "width": 1440, "height": 900, "tap": { "x": 0.22, "y": 0.24 }, "links": [{ "outcome": "HC-12", "criterion": "ac1" }] },
    { "name": "Sign in", "action": "Open the link", "image": "<fileId>", "width": 1440, "height": 900, "tap": { "x": 0.5, "y": 0.62 } },
    { "name": "Signed in", "action": "Continue", "html": "<!doctype html><html>…</html>", "width": 1440, "height": 900 }
  ]
}
```

`tap` is where the click or tap that leads to the next step lands, as fractions of the frame (0 to 1 across, 0 to 1 down). Leave it out where a step just advances, like the next slide.

## Branching flows: one flow for every path

When a product splits on conditions (the kind of account, what the device can do, what's installed, errors along the way), lay it out as **one branching flow**, not a copy of the flow per case. A copy per case means every shared screen is reviewed once per copy, and a one-screen fix has to be proposed in each. In a branching flow a screen is stored and approved once, every path that reaches it shows that version, and approving a change to it approves it everywhere.

- **Screens and states.** A screen is one step. Small variants of it are its **states** ("add_screen" with `stateOf` and `state`): "Welcome" for a trial, a Free or a paid account. Each state keeps its own frames, changes and comments. Results give every step a readable `id` in screen/state form ("welcome/free").
- **Branches.** An arrow from a screen (or from the start, a way in) to the next, with the `action` that leads there and, when it depends on something, the `condition` ("Existing Pro account", "Mac below macOS 27, can update"). A screen can lead to several, paths split and join again, and a branch can loop back to an earlier screen for a retry.
- **Named paths.** A path is a saved route ("Use case 5: existing Pro account, Mac below macOS 27") with a `note` on what's true along it. It replaces an "About this flow" step: the note is where that text goes. `get_flow` with `path` gives `walk`, the path's screens and states in order, to read like a straight flow.

`edit_flow_tree` makes the changes, in order and all at once. Name what an earlier op made with `ref`:

```json
{
  "flow": "k2m8x0qa",
  "ops": [
    { "op": "add_screen", "ref": "network", "name": "Your Mac will use the network", "html": "<!doctype html>…", "width": 1160, "height": 936 },
    { "op": "add_branch", "from": "4ekypn5y", "to": "network", "action": "Click Get started", "condition": "Mac can't run a model" },
    { "op": "add_branch", "from": "network", "to": "71r9w68d", "action": "Click Get started" },
    { "op": "add_screen", "ref": "free", "stateOf": "4ekypn5y", "state": "Free", "html": "<!doctype html>…", "width": 1160, "height": 936 },
    { "op": "save_path", "name": "Use case 7: Pro account, Mac that can't run a model", "note": "Nothing downloads, and every request runs on the network.", "steps": ["poashm0q", "lxpfjuuv", "4ekypn5y", "network", "71r9w68d"] }
  ]
}
```

Here the "Welcome" screen (4ekypn5y) gets a branch to a new network screen for Macs that can't run a model, which joins the main path again at "Choose the tools to connect" (71r9w68d), and a Free state. A path's `steps` are the states it shows; where two branches join the same pair of screens, give `visits` instead, each with its `branch` and `step`.

- **Reuse, don't copy.** Each mock has a `fingerprint` (identical files give the same one) and a `mock` id in `get_flow`. Pass `mock` to show the same mock on another step with no upload. A `mock` from another flow of the organization works too: Hillclimb copies it for this flow (rebuilding old flows as one branching flow needs no uploads). When a new screen has the same content as one already in the flow, the result has a `warning` naming it: branch to that screen instead.
- **Rebuilding copies as one flow.** Read each old flow, group their screens by `fingerprint` (the same fingerprint is the same screen; a few differences make a state), lay out the screens and branches, and save each old flow as a named path. The old flows keep working, with their comments and approvals, until a person archives them.
- A straight flow becomes a branching one on its first `edit_flow_tree` call: its order becomes branches and a path named after it, so it plays as before. After that, `edit_flow` changes its title, folder and kits but not `steps` (the whole flow as one list would drop its branches): "edit_screen" renames a screen or state and changes its links or notes in place, keeping its frames and comments, and a screen's new name reaches its states that share it.
- Changes to screens work as before: `propose_flow_change` on a screen or state, and accepting it changes it on every path. A screen whose change is sent back stays where its branches put it, waiting for a frame. Your new screens wait for a person, like a new step. Laying out branches and paths takes an editor. Removing a screen people approved takes your person's yes (`confirmedWithPerson: true`); the screen leaves the flow and its past frames stay in the history. Removing a screen that has someone else's change waiting is refused until a person sends that change back, so the proposer hears why; a call that would leave screens with no branch at all is refused too.

A branching flow holds up to 150 screens and states (12 states a screen), 400 branches and 50 named paths of up to 256 visits each.

## A screen in more than one flow

When one screen belongs to one flow but shows up in others (the menu bar's "Paused" state in an onboarding flow, say), don't copy its frame into each. Show it instead: a new step in `edit_flow`, or an "add_screen" op in `edit_flow_tree`, with `shows` naming the original's flow and step keys (`{ "flow": "…", "step": "…" }`) and no frame of its own.

- It always shows the original's approved frame. A change accepted there shows in every flow that shows it, with nothing to update.
- `get_flow` marks it with `shows`: the original's `flow`, `flowTitle`, `step` and `url`. Its versions and open comments are the original's.
- Propose changes, report live captures and comment on the original. A call that names the showing step is sent to the original anyway, and reviewed once there.
- Show one step at a time (a state, if that's what you need); add another step for each state you want. A step that shows another can't be shown itself: show its original. The original must be approved, in another flow of the same organization.
- Even your own `shows` steps are laid out at once, with no review, since nothing new needs approving. Removing one retires nothing people approved, so it needs no go-ahead.
- If the original is archived, the steps showing it keep its last approved frame and get `"detached": true`; nothing changes it until it's restored. Deleting the original's flow leaves them empty, to remove.

## Changing a flow (editors)

`edit_flow` renames a flow, moves it to another `folder` ("" for the top level), replaces its design `kits`, or changes its steps (a step's `links` is its whole new list). `steps` is the whole flow in its new order: keep an existing step by its `step` key (passing only what changes), add a new one without a key, and leave out any step to archive it. A new frame (`image`, `html`, `svg` or `mock`) on an existing step approves a new version of it, so upload images with `request_upload` (with `flow`) first.

Flows and their steps are archived and restored the same way, and nothing archived is lost until it's deleted:

| | Flow | Step (a screen with its states, or one state) |
|---|---|---|
| Archive | `archive_flow` | `archive_flow_step` (or leaving it out of `edit_flow`'s `steps`, or a "remove_screen" op in `edit_flow_tree`) |
| List what's archived | `list_flows` with `"archived": true` | `list_flow_steps` with `"archived": true` |
| Read it | `get_flow` with `"archived": true` | `list_flow_versions` |
| Restore | `restore_flow` | `restore_flow_step` |
| Delete for good | 30 days after archiving, or now with `delete_flow` | with its flow |

An archived step keeps its frames, comments and versions, and comes back with its frames as approved before. In a straight flow it lands near where it was. In a branching flow a screen comes back with the states archived with it, but without branches: connect it with add_branch in `edit_flow_tree`. A state comes back onto its screen, so restore an archived screen first. A step proposed by someone else and waiting for review isn't archived: a person sends it back in Review, so the proposer hears why.

Archiving takes an editor, and from you, the person's yes first (`confirmedWithPerson: true`): archiving a flow, or a step or screen people approved, retires frames people approved, so tell them exactly which will go. Restoring takes an editor and needs no go-ahead.

A flow holds up to 60 steps, each linking to up to 20 goals, outcomes and criteria; an organization can hold thousands of flows. A flow holds up to 200 changes waiting or not live yet. Frame images and mocks count toward the organization's storage, like evidence files and artifacts. A flow follows up to 5 design kits.

## In the console

The Flows page shows flows as rows of frames, grouped by folder (a branching flow as a tree read left to right that never crosses its own lines: each screen once with its name and, where it has states, their edges behind it and which one shows, like "Paused 3 of 11" (resting the pointer on it lays its states out under it: one under the pointer shows on the card, and a click keeps it there, on the Flows page and a flow's page alike), the first named path along the top, and labelled arrows forward to each screen's next steps, solid into an approved screen and dotted into a proposed one; a Back, a retry or a second way into a screen shows as a link under the screen it leaves from, which previews the screen it goes to on hover and goes there on a tap; its paths beside the title light one path and fade the rest) (or one folder and the folders inside it), loading more as you pan: a blue dot marks a change waiting, a red outline a step that changed without approval, and a dashed outline around a faded frame marks a step that's proposed (no approved frame yet), with Proposed beside a flow none of whose steps are approved yet. A flow's page shows its comments where people pinned them, each step's versions (opened large, from the version beside the frame's name: what needs a person first, then accepted changes not live yet, then past versions, each shown large when picked), and plays the flow with a cursor at each tap point (a branching flow plays one named path at a time, picked in the player). Review says how many named paths a change to a shared screen reaches. In comment mode, a click on a mock picks the element under it and attaches it to the comment, where it can be removed again. Opened large, a frame can be annotated (pen, shapes, arrows, numbered steps, text, and a move tool that drags marks into place): adding the annotation takes a screenshot of the frame with the marks on it and opens a comment on the whole frame with it attached. Review shows one change at a time beside the approved frame, where editors accept it or send it back with a note (or approve or reject what's live). Opened large there, the proposed frame takes comments and annotations like any frame, and they go to the agent that proposed it. A step's versions panel shows what it's linked to (Linked: the goals, outcomes and criteria, each opening in its tree), a step's notes show behind a mark beside its name (a peek on hover, the whole text on a tap) and from Notes in the lightbox, and an outcome's or goal's panel in the tree lists the steps that show it under Flows, each opening large over the tree with a way to its step in Flows. Jumps, frames opened large and the player's stops go into the browser's history, so Back returns to where you were. A step's history can restore an earlier version: it comes back as the newest version, and the versions in between stay in the history.
