---
name: pr
description: "Use when writing a pull request or merge request (PR/MR) body."
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

Use this template for writing the PR body:

```markdown
<closing reference for each ticket this resolves, e.g. Closes #12>

## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/video/output/failing test run>
  **After:** <screenshot/video/output/passing test run>
- **UI happy path:** <screenshots or a video of the main flow, for any UI change>

## Test plan

- [x] <what you ran, how, and the result>
- [ ] <what a reviewer or QA should check, how, and the expected result>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Sections

Skip all preambles and keep prose brief. Use the user's domain language from `GLOSSARY.md`.

### Closing references

Link the spec, and close each ticket the change resolves in the forge's closing syntax (`Closes #12`; a tracker outside the forge uses its own key, e.g. `Fixes ABC-123`). Write the Summary and Evidence against that spec: show the behaviour it asked for.

### Summary

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries a reviewer needs to understand the change.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Evidence

Every PR/MR includes proof that the change works. Never open one without it. Show a before and after.

**UI changes always include screenshots or a video of the happy path:** the main flow the change is for, walked end to end in a running app, with each step visible. A video fits a flow with several steps; screenshots fit a single screen or state. Capture them yourself (a browser tool, a preview deployment, or the local dev server) and attach them to the body. On GitLab, upload each file with `glab api projects/<id>/uploads -F file=@<path>` and paste the returned `markdown`. Show the before state too when the change alters something already visible.

Execution-based evidence is the floor for every change, UI or not: name the exact test that fails before the change and passes after, with its output, or the command and output that show the new behaviour.

If you can't capture the proof (no environment, missing credentials, a flow you can't reach), don't leave it out silently: say in Evidence what is missing, why, and how a reviewer can check it, and tell the user before opening the MR.

### Test plan

Every PR/MR has a test plan: the checks that show the change works and breaks nothing nearby, written so a reviewer or QA can repeat them without asking. Evidence shows the result; the test plan shows how to get it.

- One checkbox per check, each with the steps (command, page, or flow) and the expected result.
- Cover the happy path, the edge and error cases the change introduces, and the nearby features Merge Danger's blast radius names.
- Tick what you ran yourself; leave unticked what is for the reviewer or QA, and say why you couldn't run it.
- Name the environment for anything not run locally (preview, integration, a feature flag state).
- Keep it to the checks that matter. A change with no runtime behaviour, such as docs only, says so in one line.

### Merge Danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.

---
Adapted from `pr` in [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).
