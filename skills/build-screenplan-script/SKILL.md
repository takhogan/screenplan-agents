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
- **Pick the effort.**
  - `low` (the default): the script is a means to your task, and most are never
    used again. The builder strings the steps together in a straight line, checks
    each detect once against its capture, and does not test it: you run it to do
    the task, and if it breaks you resume the builder with the failing
    `runFolder` for a quick fix (2 passes by default).
  - `high`: the user asked for the script itself ("make a script that…", "build
    a tool for…"), or it will be merged into a published script or a toolkit that
    other scripts or agents call. The builder then does the full job: every
    state, scoring against all of them, retry loops, test runs.
  Where the framework's subagent call takes a reasoning effort (Claude Code's
  Agent tool does), pass the same level.
- **Decide whose device it is.**
  - `captures-only` (the default): you keep driving the device; the builder never
    touches it. Choose this when you are in the middle of a task on it.
  - `handed`: you stop using the device until the builder returns, and say what
    state it must leave it in (`handBack`). Choose this only when you can wait and
    the script needs live tests (a click-retry loop, timing, typing). Take the
    device's lease first: `hold_device` with holder `screenplan-script-builder`
    and a purpose naming the script, and put its `token` in the brief as `lease`.
    `DEVICE_HELD` means another session holds it: tell the user who, and start
    the builder with `captures-only` or wait.
  While a builder holds a handed device, do not drive that device. Your own tool
  results then end with a lease notice saying the builder holds it, and who else
  has asked for it.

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
effort: low                             # or: high
device: captures-only                   # or: handed
# lease: "<token from hold_device>"                # with handed only
# caller: main session                             # with handed: who the lease goes back to
# handBack: { state: no card, by: "15 minutes" }   # with handed only
# runFolder: "00412-ExampleApp_ApproveCard-2026-12-10 14-02-11"   # for a repair
# callers: [ExampleApp_DoTask]
# limits: { passes: 2 }                # default 2 at low, 6 at high
```

If this framework has no `screenplan-script-builder` subagent, start a general
subagent instead, tell it to call `read_guide` section `script-builder` first and
follow it, and pass the same brief.

## 3. When it returns

- **`NEEDS_BRIEF` or `EXISTS`**: give it what it names, or switch to the script it
  found, and start it again.
- **`NEEDS_DEVICE`**: it asks for the device instead of taking it; `wants` says
  which, for what, from which state and for how long. To grant it, take the lease
  as above, bring the device to `wants.startState`, and resume the same builder
  (in Claude Code, `SendMessage` to it, which keeps its context) with
  `device: handed`, the `lease`, `caller` and `handBack`. Otherwise tell it no,
  and it finishes as `partial`.
- **`low` effort**: run the script yourself to do the task. When it fails,
  resume the same builder (`SendMessage`) with the run's `runFolder` and
  `hostSerial`, and it fixes the step that broke.
- **`built` or `partial`**: its `verified` list is what tools showed; its
  `notVerified` and `needs` are open. Before you rely on the script, run it whole
  from a real start state yourself (`test_actions`, or `run_draft_step` for a
  toolkit member), and watch it. Check its `commit` with `diff_script` when the
  change matters. Tell the user any `fragile` score.
- **A handed device**: check `device.handedBack` and its capture before you drive
  the device again. The lease is back with you (`device.lease.holder` is your
  `caller`): pass its token to your own runs, and `release_device` it as soon as
  you are done with the device.
- **`noteFacts`**: put them in the right note (app, host or workspace) yourself,
  if they hold.
- **Merging stays yours**: name the branch, its workspace, every script on it and
  the callers of each when you ask the user, as for any merge. A script built at
  `low` stays on its branch unless the user, told it was built at low effort and
  run only for this task, still wants it merged.
- **More than one script**: start one builder per script, one at a time per
  device. Builders working from captures only can run side by side.
