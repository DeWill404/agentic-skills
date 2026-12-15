# agent-skills

A collection of agent skills — self-contained capability packages that Claude Code, Cursor, and
other skill-aware agents load on demand.

Each top-level directory is one skill. A skill is a `SKILL.md` describing when and how to use it,
plus whatever code, examples, and dependencies it needs to actually do the work.

## Layout

```
agent-skills/
├── recording-web-walkthroughs/   # narrated MP4 walkthroughs of web apps
│   ├── SKILL.md                  # frontmatter (name, description) + the instructions
│   ├── run.mjs                   # CLI entry point
│   ├── lib/engine.mjs            # narrate → record → compose
│   ├── example/                  # runnable example, no network needed
│   └── package.json              # dependencies scoped to this skill
├── publishing-android-to-play/   # ship an Android app to Play internal testing
│   ├── SKILL.md                  # the detect → gate → step-loop protocol
│   ├── verify.sh                 # release gates, PASS/FAIL per line
│   ├── assets/                   # Expo config plugin for release signing
│   └── references/               # per-framework build paths, Console steps
├── remote-input/                 # see and drive a Windows PC over the LAN
│   ├── SKILL.md                  # connect, screenshot, one action, screenshot loop
│   ├── server.py                 # runs on the Windows host: /screenshot and /act
│   ├── start.bat                 # starts server.py for the allowed controller IP
│   └── references/               # Windows host setup and security model
└── mock-driven-delivery/         # build a UI from a mock without drifting from it
    └── SKILL.md                  # mapping table, freeze, per-task side-by-side, final sweep
```

`SKILL.md` frontmatter is the contract with the agent: `name` must match the directory, and
`description` is what the agent matches a user request against, so it lists the trigger phrasings
explicitly rather than summarising.

Dependencies are per-skill, never hoisted to the root. Each skill installs and runs from its own
directory so it can be copied out on its own and still work.

## Skills

### `recording-web-walkthroughs`

Turns a scripted browser session into a narrated MP4 with a visible cursor, smooth scrolling, and
captions. Playwright records, the OS text-to-speech narrates, ffmpeg composes — entirely on-device,
no cloud services.

The design centres on one idea: each step is a **chunk** owning one narration clip and one video
segment, both built to the same duration. Sync holds by construction, with no global offsets to
drift. Audio is never retimed — only the picture stretches to meet the voice.

```bash
cd recording-web-walkthroughs
npm install
npx playwright install chromium          # one-time, ~100MB

node run.mjs example/demo.storyboard.mjs --out example/demo.mp4
node run.mjs /abs/my.storyboard.mjs --keep --headed   # watch it, keep intermediates
```

See [`recording-web-walkthroughs/SKILL.md`](recording-web-walkthroughs/SKILL.md) for the storyboard
format, the `ui` helpers, within-step timing, and a table of non-obvious failures.

**Requirements and constraints**

- **macOS by default.** Narration uses the built-in `say` command. Other platforms need a
  `ttsCommand` in the storyboard config (Piper and Kokoro both run offline).
- **`ffmpeg` and `ffprobe` on `PATH`**, used for every compose and verification step.
- **Node 20.11+** for ESM and `import.meta.dirname`; developed against Node 22.
- **Run from the skill directory** — `node_modules` lives there. Storyboards and outputs may live
  anywhere, passed as absolute paths.
- **Browser flows only.** It drives Chromium, so it cannot capture a native app or a human's live
  desktop, and it cannot edit existing footage.
- Native `<select>` dropdowns are drawn by the OS, outside the page, so they never appear in the
  recording.

### `publishing-android-to-play`

Walks a project from source to a live release on Google Play's internal testing track, one
verified step at a time. Handles Expo (CNG) and bare React Native.

The design principle is an inversion: **authoritative where it can verify, advisory where it
cannot.** Anything reachable from a shell — the keystore, the signing config, the bundle's own
manifest and signature — is a hard gate that blocks progress on failure. Anything inside the Play
Console is a browser the agent cannot see, so those steps state a *goal*, offer a dated hint, and
ask what the user actually sees. When the report disagrees with the hint, the skill looks up
Google's current documentation instead of improvising a click path from memory.

That is what keeps it useful after Google's next redesign. A skill asserting UI it cannot observe
becomes confidently wrong; one verifying artifacts it can read does not.

```bash
cd publishing-android-to-play
brew install bundletool                       # aapt2 cannot read an AAB
./verify.sh /path/to/app-release.aab /path/to/project/.play-release.md
```

Gates cover: artifact is an AAB not an APK, signed with a release key rather than the debug one,
`versionCode` genuinely ahead of what is live, `targetSdk` meeting Play's floor, package match, and
a permission diff against the previous release — the check that catches a dependency quietly adding
one.

**Requirements and constraints**

- **`bundletool`** (`brew install bundletool`) and a **JDK** for `jarsigner`/`keytool`.
- **Never drives a browser and never touches the Play API.** The human stays in the Console
  deliberately; the skill's job is to make sure what reaches it is correct.
- **Never stores a password.** The state file holds paths and version numbers only. Credentials
  live in `~/.gradle/gradle.properties`, outside every repo.
- **Expo and bare React Native only.** Flutter and native Gradle would each be one reference file —
  the gates and the Console half are already framework-agnostic — but shipping untested build paths
  as confident instructions is the exact failure this skill is built to avoid.
- **Internal testing track.** Not production rollouts, staged releases, or the App Store.

### `remote-input`

Lets the agent see and control a Windows PC on the same LAN the way a person would: screenshot, move, click, drag, scroll, type, hotkeys. Built for debugging a web app in Chrome on a machine the agent is not running on, but any desktop app works.

The Windows host runs `server.py`, which exposes exactly two endpoints: `GET /screenshot` (a PNG downscaled to 1568 px on the long edge) and `POST /act` (one mouse or keyboard action as JSON). Input goes through real OS events via `pyautogui`, so the browser sees ordinary trusted clicks and keys. No debugger, extension or browser automation is attached. All coordinates are in screenshot space; the server maps them to real pixels.

```bash
# on the Windows host, once: py -3 -m pip install --user pyautogui pillow
start.bat                                   # prints URL and a fresh TOKEN
# on the controller, inside the agent:
/remote-input open http://localhost:3000 in Chrome and tell me what the console shows
```

See [`remote-input/references/windows-host.md`](remote-input/references/windows-host.md) for the firewall rule, network profile and security model.

**Requirements and constraints**

- **The token is full control of the Windows account.** Keyboard input reaches every app, including a terminal. The server limits who gets access and for how long, not what they can do once connected.
- **Manual start, one client IP, short life.** No autostart; the IP is enforced by a firewall rule and inside the script; the server exits after 30 minutes or when the real mouse hits a screen corner.
- **Plain HTTP.** Use it only on a network you trust.
- **Primary monitor only, ASCII-only typing.** A locked screen gives black screenshots, and UAC prompts cannot be clicked remotely.
- The skill's scope rules (no terminal, Run dialog, Settings, installers or UAC unless named in the task) are instructions the agent follows, not limits the server enforces.

### `mock-driven-delivery`

Takes a feature from a visual mock through design doc, review, plan, review, a non-stop implementation run and final verification, without the built screen drifting from the mock. It wraps the superpowers skills (brainstorming, writing-plans, executing-plans, code review) and adds the gates they lack: what to compare, when, and who decides.

The design centres on one idea: **every visible difference from the mock is the user's decision, made before the plan.** Before planning, each visible element of the mock is mapped to the component that will draw it, with the component's code read and its picture beside the mock crop. Each row gets one verdict: use, extend with a named prop, new component, or change the design, and only the user picks the last. After review the design is frozen. A difference found later is a question with both pictures, never a "ruling", while unrelated tasks keep running.

It exists because the failure is consistent and confident. Without it, agents (tested on fresh subagents) picked the nearest component and filed the mismatch as "app style" or "a deliberate difference", claimed a component lacked a feature it had, ruled on visible differences mid-run because "tests are green", and listed differences in the final report instead of asking. With it, all three scenarios asked with pictures.

**Requirements and constraints**

- **Commands come from the project.** Gates, commits, pushes and the screenshot folder are read from the project's own instructions (CLAUDE.md); the skill names none.
- **Needs a component gallery** (a workbench, Storybook or Ladle) for the pictures; without one, live screenshots stand in.
- **Scoped per project by where it is linked.** Link it into a project's `.claude/skills/` to use it there only, or into `~/.claude/skills/` for every project.

## Adding a skill

1. Create a directory named after the skill, in kebab-case.
2. Write `SKILL.md` with `name` and `description` frontmatter. Spell out the situations that should
   trigger it — that description is the only thing the agent sees before deciding to load the skill.
3. Keep dependencies, examples, and generated media inside the directory, and add a `.gitignore`
   for anything regenerable (`node_modules/`, rendered video, intermediates).
4. Document the failures you actually hit while building it. The value of a skill is mostly in the
   non-obvious things that broke.

## Using these skills

Copy or symlink a skill directory into an agent's skills path, for example:

```bash
ln -s "$PWD/recording-web-walkthroughs" ~/.claude/skills/recording-web-walkthroughs
ln -s "$PWD/recording-web-walkthroughs" ~/.cursor/skills/recording-web-walkthroughs
```

Symlinking keeps the installed copy in step with this repo. Skills that install dependencies need
`npm install` run once inside the real directory, not the link.
