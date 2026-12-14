---
name: change-report
argument-hint: "[commit, branch, or PR]"
description: Write a visual before/after report of a change as one HTML file, showing what changed, the benefit, and the evidence. Use when the user asks for a report, walkthrough, or proof of a change, or invokes /change-report or $change-report.
---

# Change report

Write one self-contained HTML report for a reader who was not there. It shows
what changed, why it is better, and evidence they can rerun. Build the report
from the real diff and real check output, never from memory of the work.

## 1. Pick the before and after

| Change to report | Before | After |
| --- | --- | --- |
| Uncommitted work | `HEAD` | working folder |
| One commit | its parent | that commit |
| A branch or PR | merge-base with the default branch | branch tip |

Use the user's choice when they name one, such as a deployed site as the before
and a local branch as the after. Read `git diff --stat` and the full
diff between the two before writing anything.

## 2. Collect evidence on both versions

Get the before version without a worktree or a checkout:

```sh
before=$(mktemp -d)
git archive <base-sha> | tar -x -C "$before"
```

When the after version is a commit rather than the working folder, export it the
same way. Run the same check in both folders and save each output to a file.
Choose checks that fit the change. Match their number to its size and risk: a
small change needs one or two checks, not every row below.

| Change | Evidence |
| --- | --- |
| Behavior | The same command or request on both versions, with its output |
| UI | Screenshots of the same screen, with the same account, data, and window size |
| Speed or size | Several runs on each version: run count, mean, spread, and difference |
| Structure or flow | A diagram of each version at the same level of detail |
| Instructions or docs | The same lines of the file from each version |

- Every check is a command the reader can rerun. Record the command and its output.
  Put any setup or helper script in the report's "How to rerun" block.
- Run checks in a plain shell, such as `env -i PATH="$PATH" /bin/sh`, so the
  user's aliases do not change the output.
- One timing run proves nothing. Without several runs, report no speed claim.
- A before/after difference shows that something changed, not that it is right.
  Pair it with a check that shows the new behavior is correct. For a change to
  instructions or prompts, that means running an agent with them. If you did
  not, say so under Not checked yet.
- Report the change's efficiency: faster, smaller, or simpler. Include measures
  that got worse. Report the agent's own time or token use only when a real
  record of it exists.
- If a check cannot run on the before version, such as missing dependencies, do
  not describe the before from memory. List it under Not checked yet.

## 3. Write the report

Copy [assets/template.html](assets/template.html) and fill it in. Lead with what
the reader can see. Keep its parts in order:

1. **Header.** Write the benefit as the headline, a plain statement such as
   "Doors and windows now look built, not drawn". Under it, say how you captured
   each side and what you held the same. Then show the one pair that shows the
   change best, and two to four numbers that a check counted or measured.
2. **Decision block.** Include it only when the change leaves the reader a
   decision, such as a side effect on existing data. State what happens, who it
   affects, and the choices.
3. **One section per screen, behavior, or part** the reader would recognize, each
   with its before/after pairs and short bullets on what changed. Mark problems
   and side effects as warnings. When a pair does not compare the same thing,
   say so.
4. **Validation.** List each check with its command, its result on both versions,
   and what it shows and does not show. Keep recorded output folded.
5. **Not checked yet.** List what failed, what you did not check, and why. Always
   include this section. Write "Nothing" only when that is true.

Rules:

- Every claim cites its evidence: a link to a check in the same page, or
  `path:line @ sha` (`path:12-15 @ sha` for a range). For a file on one side
  only, write "new file" or "deleted" on the other side.
- Mark a check result by what happened: `ok`, `fail`, or `same` when both
  versions give the same result.
- Embed recorded output in the page. The report lives outside the repository, so
  relative links break.
- HTML-escape all embedded text. Unescaped `<name>` disappears from the page and
  the comparison becomes wrong.
- No external files: no scripts, no `http` links for styles or images. Embed
  images as `data:` URIs. Draw diagrams with the template's boxes. Shrink large screenshots before embedding them.
- Delete template blocks and comments that do not fit the change. Leave no
  `{{` in the page.
- Use plain language. Write the headline and bullets for someone who does not
  read code.

## 4. Check and show

Save the report as `${TMPDIR:-/tmp}/change-report-<short-sha>.html`, not inside
the repository. Before showing it:

```sh
grep -nE '\{\{|(src|href)="https?:|<script' <report>   # must print nothing
```

Open the report and look at it, or take screenshots and read them. A tall page
needs several. Fix anything cut off, empty, or wrong. Then show it to the user:

- When a Claude artifact publishing tool is available, publish the report as a
  private artifact and reply with its link.
- Otherwise, open the local file for the user and reply with its full path.

In both cases, reply with the headline, any decision, and the Not checked list.
