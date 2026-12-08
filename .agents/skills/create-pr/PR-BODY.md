# PR body

The full description `create-pr` files.

```markdown
<the problem, then the solution>

<optional: implementation detail that helps reviewers>

Closes #<issue>

## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot, or the command and its output>
- **After:** <screenshot, or the command and its output>
- **Not verified:** <what you did not observe>

## Merge Danger

**Door:** <one-way or two-way>. <what undoing it takes>

**Blast Radius:** <what breaks, and who notices, if this is wrong>

**Deploy:** <steps beyond merging>
```

Each part below says when it applies. Drop the parts that don't. Skip all preambles and keep prose brief. Use the domain language from `GLOSSARY.md` when the repo has one.

Treat every example in this file as shape, not evidence. Make first-person and user-impact claims only where the user's prompt, the diff, or observed verification supports them.

## Opening

Open with a simple explanation of the problem based on the user's original prompt, then briefly explain the solution. Put implementation details after that opening when they help reviewers:

BAD

> ❌ Removed implicit workspace carry-over from every "new thread" entry point (cmd+n / cmd+shift+o, sidebar v1/v2 buttons, command palette). New threads inherit only the project from context; branch, worktree, and env mode always come from the configured defaults. Deleted buildContextualThreadOptions, startNewThreadInProjectFromContext, and the v1 sidebar's seed-context machinery.

GOOD

> ✅ My "new worktree" default was ignored when starting new threads on existing worktrees. Super unintuitive. Now your preferences always apply.

## Linked issues

Link every issue the change addresses, found in the user's prompt, the branch name, or commit messages, one per line. Write `Closes #<n>` when merging fully resolves the issue, so the forge closes it, and `Refs #<n>` when the change only contributes to it. For an issue in another repository, use the forge's cross-repository form: `owner/repo#<n>` on GitHub, `group/project#<n>` on GitLab. With no linked issue, drop the line.

## Summary

Pick the smallest view that makes the key point clear. When prose makes the point more clearly than any visual, drop the section.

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

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries a reviewer needs to understand this change.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the reviewer.

## Evidence

Show a before and after that proves the change works, using only what you observed. "Tests are green" is a claim, not evidence.

- **Screenshots** are the strongest evidence when the change is visual and the environment can capture them. Reference each one from **Before** or **After**. `create-pr` uploads them when it creates the request.
- **Execution output** comes next: the command you ran and its output, trimmed to the lines that matter, such as the test failing before and passing after. Paste the output exactly as it appeared. To explain what a test checks, add one line of pseudocode beside the output.
- **Not verified** names what you did not observe working: an untested platform, path, or claim. Drop the line when you observed everything. When you observed nothing, drop **Before** and **After** and let **Not verified** stand alone.

## Merge Danger

- **Door**: two-way when reverting the merge undoes it completely; one-way when undoing it takes more than a revert (a down migration, a data repair, a coordinated client release) or cannot be done (deleted data, a published API, sent notifications). Follow the door with what undoing it takes.
- **Blast Radius**: name the surfaces, consumers, and platforms that break if the change is wrong, such as `every new-thread entry point, desktop and web`. Weigh every kind of impact: layout shift, breakages for consumers, mobile responsiveness, data integrity. Name what is exposed rather than a size, since "low" tells a reviewer nothing.
- **Deploy**: the steps the change needs beyond merging, such as migrations, new config or environment variables, feature flags, or an order relative to other deploys. Drop the line when merging is all it takes.
