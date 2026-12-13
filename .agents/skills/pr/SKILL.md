---
name: pr
description: "Writes pull request or merge request (PR/MR) bodies with a visual summary, before/after evidence, a test plan and merge danger. Use when opening or describing a PR/MR."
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

Link the spec, and close each ticket the change resolves the way the repo's tracker doc (`docs/agents/issue-tracker.md`) says: the forge's closing syntax (`Closes #12`), or the tracker's key (`Fixes ABC-123`) when an integration closes it on merge. Where nothing closes it automatically, reference the key and tell the user the ticket needs a manual transition. Write the Summary and Evidence against that spec: show the behaviour it asked for.

### Summary

Pick the smallest view that makes the key point clear: pseudocode, call tree, component tree, file tree, Mermaid diagram, `diff` sketch, or the whole block. Open [references/summary-visuals.md](references/summary-visuals.md) for an example of each and when to use it.

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries a reviewer needs to understand the change. Use one or several, rarely all; don't overwhelm the reader.

### Evidence

Every PR/MR includes proof that the change works. Never open one without it. Show a before and after.

**UI changes always include screenshots or a video of the happy path:** the main flow the change is for, walked end to end in a running app, with each step visible. A video fits a flow with several steps; screenshots fit a single screen or state. Capture them yourself (a browser tool, a preview deployment, or the local dev server) and attach them to the body. On GitLab, run `scripts/gitlab-upload <project-id-or-path> <file>...` and paste the `markdown` it prints. Show the before state too when the change alters something already visible.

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
