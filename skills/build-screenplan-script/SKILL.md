---
name: build-screenplan-script
description: Hand the building, extending or repairing of one ScreenPlan script to the screenplan-script-builder subagent, so the write, score and test cycles stay out of this session's context. Use it whenever a task needs a ScreenPlan script that does not exist yet, a change to one (a new state, another device, an input), or a repair of one that failed, instead of calling write_script yourself. It covers new scripts, changes and repairs alike.
---

# Build a ScreenPlan script

The `screenplan-script-builder` subagent builds, extends or repairs one script and
returns a short report: the commit on the branch, what it verified and how, and
what it could not. You keep the report; its schema reads, template cuts, scores
and retries stay in its own context. Its rules are the screenplan server's
`read_guide` section `script-builder`; its "For the caller" part is for you.

## 1. Before you start it

- **Look for the script first.** `list_scripts` for one that already does the
  task, even for another device or setup. If there is one, the job is a change of
  it, not a new script.
- **Pick the branch.** An agent branch of the workspace (yours, or a new one with
  a name for the task). For a change or repair of a published script, the builder
  copies it onto the branch itself.
- **Capture every known state.** The builder scores its detects against your
  captures, and with no device it cannot take them itself. For each state the
  script must recognise (each start state, each dialog or screen on the way, the
  end state), give a `capture_screen` id (kept a day) or a run folder whose kept
  screenshots show it. Name each and say what marks it.
- **Decide whose device it is.**
  - `captures-only` (the default): you keep driving the device; the builder never
    touches it. Choose this when you are in the middle of a task on it.
  - `handed`: you stop using the device until the builder returns, and say what
    state it must leave it in (`handBack`). Choose this only when you can wait and
    the script needs live tests (a click-retry loop, timing, typing).
  While a builder holds a handed device, do not drive that device.

## 2. Start it

Start the `screenplan-script-builder` subagent with the brief below as its whole
prompt. Fill in every field; leave out the optional ones you have no value for.
Give values, not instructions: no secrets (name a secret by its secret name only),
and no client data beyond what the script needs.

```yaml
script: ExampleApp_ApproveCard          # {Area}_{Verb}{Object}
workspace: Workspace1
branch: approve_card_retry
goal: >-
  Clicks Allow on the agent's permission card in the chat panel and confirms the
  card is gone. Never clicks a card other than the one it read.
startStates: [card shown, card shown with a second card queued, no card]
endState: the chat panel with no permission card
hostSerial: "10"
devices: { desktop0: "pikvm:02-10.0.0.5" }
states:
  - { name: card shown, captures: [cap-111], marks: "Allow / Skip buttons under a 'Run command?' card" }
  - { name: no card, captures: [cap-112], marks: "chat input box with no card above it" }
  - { name: second card queued, runFolders: ["00031-ExampleApp_ApproveCard-2026-12-09 11-20-05"], marks: "two cards stacked" }
inputs:
  - { name: expectedTitle, means: "the card's title to approve", example: "Run command?" }
device: captures-only                   # or: handed
# handBack: { state: no card, by: "15 minutes" }   # with handed only
# runFolder: "00412-ExampleApp_ApproveCard-2026-12-10 14-02-11"   # for a repair
# callers: [ExampleApp_DoTask]
# limits: { passes: 6 }
```

If this framework has no `screenplan-script-builder` subagent, start a general
subagent instead, tell it to call `read_guide` section `script-builder` first and
follow it, and pass the same brief.

## 3. When it returns

- **`NEEDS_BRIEF` or `EXISTS`**: give it what it names, or switch to the script it
  found, and start it again.
- **`built` or `partial`**: its `verified` list is what tools showed; its
  `notVerified` and `needs` are open. Before you rely on the script, run it whole
  from a real start state yourself (`test_actions`, or `run_draft_step` for a
  toolkit member), and watch it. Check its `commit` with `diff_script` when the
  change matters. Tell the user any `fragile` score.
- **A handed device**: check `device.handedBack` and its capture before you drive
  the device again.
- **`noteFacts`**: put them in the right note (app, host or workspace) yourself,
  if they hold.
- **Merging stays yours**: name the branch, its workspace, every script on it and
  the callers of each when you ask the user, as for any merge.
- **More than one script**: start one builder per script, one at a time per
  device. Builders working from captures only can run side by side.
