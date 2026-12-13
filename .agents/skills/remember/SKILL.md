---
name: remember
description: "Adds, updates or removes memory files in this Home Repo. Use when the user says to remember or forget something, or when a session produces a durable learning: a correction, a preference, a decision or a cross-repo gotcha."
---

# Remember

Memory lives in this Home Repo as Markdown files:

- `memory/` is tracked by git: true for anyone using this Home Repo, and fine to publish at the repo's visibility.
- `memory/local/` is gitignored: about the person or the machine, or not for publishing.

Each folder has a `MEMORY.md` index, read at the start of every session. The memory files themselves are read only when their index line is relevant.

## What to store

Store what a future session could not work out for itself:

- a correction the user made, so the mistake is not repeated
- a preference for how the user wants work done
- a decision and its reason, where it affects more than one repo
- a gotcha that cost time: an environment quirk, a misleading name, a trap between repos

Leave out:

- anything the code, git history or docs already say
- progress on the current task
- facts about one repo; those belong in that repo's own `AGENTS.md` or docs
- secrets of any kind: tokens, passwords, keys, connection strings

## Where it goes

Use `memory/` only when the memory is true for everyone using this Home Repo and safe to publish at the remote's visibility. Everything else goes to `memory/local/`. When unsure, use `memory/local/` and say so; moving a memory to shared later is easy, unpublishing is not.

## How to write it

1. Search both `MEMORY.md` indexes for an existing memory on the topic. Update that file rather than adding a second one.
2. Write one file per topic, named in kebab-case, in this shape:

   ```md
   # <Short title>

   <The fact, rule or decision, in a sentence or two.>

   **Why:** <the reason, or what went wrong without it>

   **How to apply:** <when this matters and what to do>

   Recorded: <YYYY-MM-DD>
   ```

   Write dates as absolute dates, never "yesterday" or "last week".
3. Add or update the file's line in the `MEMORY.md` of the same folder, creating `memory/local/` and its index if they do not exist yet:

   ```md
   - [<Short title>](<file>.md): <one line saying when to read it>
   ```

4. Run `.agents/skills/remember/scripts/check-index` (it checks `memory/` and `memory/local/`) and fix every error it reports.
5. Tell the user what was stored and in which folder. Tracked memory is committed with the work it relates to, or on its own; pushing is the user's call.

## Changing and forgetting

- A memory that turns out wrong or superseded is fixed or deleted on the spot, along with its index line. Do not leave a stale memory beside its correction.
- "Forget X" deletes the file and its index line. If the memory was tracked, say that it remains in git history. Run `scripts/check-index` afterwards.
- Keep each index short enough to read in full every session. When one grows past about 50 lines (`check-index` warns), merge related memories and delete stale ones.
