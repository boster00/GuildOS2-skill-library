# NoteTaker

<!-- GUILDOS-SKILL name="NoteTaker" -->

<!-- GUILDOS-DESC -->
Maintain a session note across turns. Track numbered objectives, calculate progress, preserve user decisions, flag conflicts and link the latest four-point report.
<!-- /GUILDOS-DESC -->

## Files

<!-- GUILDOS-FILE: .claude/skills/NoteTaker/SKILL.md -->
```markdown
---
name: NoteTaker
description: Maintain a session note across turns. Track numbered objectives, calculate progress, preserve user decisions, flag conflicts and link the latest four-point report.
---

# NoteTaker

At the end of an action turn, read the prior note, merge objectives and user decisions, then write the report and return its local link. Keep unresolved items until resolved. Follow the report standard and action instructions in libs/skill_book/NoteTaker/index.js.

## Standalone use

Extract the marked files at their relative paths in a clean workspace. Use Node.js 22.18+ with ES modules. Run from the workspace root. Set NOTETAKER_STICKY_DIR to a private directory outside version control. Use a stable, filename-safe sessionId per thread. Save this example as turn.json and replace its values with the current turn.

    {"sessionId":"demo","threadName":"Draft review","sessionGoal":"Review the draft","task":"Review the draft","goals":["✓ Review the draft"],"status":"✅ done","decided":[],"decisions":[]}

    node libs/weapon/NoteTaker/run.mjs readSticky turn.json
    node libs/weapon/NoteTaker/run.mjs writeSticky turn.json

Use the same runner for other actions with a JSON input file. In a standalone installation, supply the user's exact instruction and thread name yourself. Automatic transcript lookup, cross-thread discovery and usage logging require the host integrations. Board lookup is optional and requires your configured server and credentials. Only link on explicit assignment. Never publish notes or credentials.
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/NoteTaker/index.js -->
```js
/**
 * NoteTaker — the 4-point report, as sticky state instead of chat stream.
 *
 * THIS MODULE IS THE SINGLE SOURCE OF THE REPORT STANDARD. Editing the standard means editing this file.
 *
 * What changed and why (operator directive, 2026-08-20): the report used to be
 * typed into chat every turn. Goals therefore survived only as long as they
 * stayed in context, and one was lost whenever a later turn's summary happened
 * to omit it. Now goals live in a file and merge additively — losing one takes a
 * deliberate `dropGoal` call with a reason, not an omission nobody notices.
 */

/**
 * The writing standard.
 */
export const REPORT_STANDARD = `
**AUDIENCE — LOCKED (operator directive 2026-08-19).** This short report is written FOR A MANAGERIAL AUDIENCE. Report PERFORMANCE and BUSINESS IMPACT, not technical detail. What moved, what it is worth, what is at risk, what needs a decision — never file paths, commit shas, function names, test counts, or framework names, which mean nothing to the reader and crowd out the things that do. Say "the campaign scanner was reporting zero results because it was calling a dead endpoint" and NOT "fixed a 404 in campaignScanner/index.js at line 88". Technical detail belongs ABOVE the report, in the body of the message, where an engineer can find it and a manager can skip it.

<Task name> — 4-point summary
Session goal: the strategic objective we are working on, <5 words if possible. If the session goal is not clear, ask about it in point 4
Progress: counted by script, never typed by you (operator ruling 2026-11-05). NoteTaker writes "N% (X of Y objectives completed)" from the Objectives block: X ticked objectives over Y total. To move it, tick an objective (completeGoal, or a ✓ prefix in writeSticky "goals") or drop one with a reason (dropGoal).
## Objectives lists the standing project objectives. Every objective not ticked is pending execution. An open objective that cannot move without the operator is named by number in Things for you to decide/do, with a recommendation: "#14: Approve the GuildOS2 push? Recommend approving." The gate reviews open objectives five at a time and counts only items written this way.
## Task contains the user's own words, QUOTED VERBATIM in a > blockquote. Do NOT paraphrase, summarize, re-theme, or "clean up" — the user reads this line to remember what they asked, and your rewording destroys exactly that. Copy their instruction character-for-character. If their message runs past ~60 words, quote the first sentence and the last imperative sentence verbatim with \`[…N words elided]\` between them; never replace their words with your own.
## Status says whether the session goal is ready to close — ✅ done / x (count) items pending. Judge this by whether the session goal is completed, not just whether the latest request is resolved.
## Decisions records what the user has DECIDED in this session: every endpoint, format, behaviour or rule they described. It replaced "What's done" on 2026-12-07, because ticked objectives already show what is finished. One bullet per decision, shaped "- <subject, what>: <decision>", with the decision in 15 words or fewer. GOOD: "- Durable skill run log: one result row per step, shown as a table". BAD (a deliverable, not a ruling): "- Run log table built". BAD (the agent's own choice the user never stated): "- Storage: I picked SQLite". You pass only this turn's new rulings in "decided"; NoteTaker merges them into the list already in the note, drops repeats and keeps every earlier line. When the user's new message changes a recorded decision, replace it with updateDecision and quote their words as the reason. When a new instruction or your own design contradicts a recorded decision and the user has not said which wins, do not pick: the recorded line stays, and the conflict goes to Things for you to decide/do for the user to resolve.
## Things for you to decide/do contains one bullet per decision/action needed from the user, or exactly "no actions needed." Facts such as a chosen tone, completed decision, or "no open items" do not belong here. This is the section the user reads MOST — more than half of all turns it is the only thing they read. Every open decision goes here, batched in this one place; never scatter asks through the prose above.

Objectives, Task, Status, Decisions, and Things for you to decide/do MUST be parallel level-two Markdown headings. Never render Task, Status, Decisions, or Things for you to decide/do as numbered list items beneath Objectives.
Read the previous 4-point summary, if any items in point 4 are not resolved or dismissed by the user, bring them up in the new report point 4 again, not one item left behind.

NOTHING BUT THE FIVE PEER SECTIONS LIVES INSIDE THE REPORT. Header lines, then Objectives, Task, Status, Decisions, and Things for you to decide/do, then stop. Analysis, caveats, diagnosis, and per-item detail tables go ABOVE the report in the body of your message, where the user can skip them. The moment a paragraph appears inside the report it stops being scannable and becomes the essay the report exists to replace. Decisions holds "<subject>: <decision>" bullets ONLY; the reasoning behind a decision goes above the report and the bullet stays short.
`.trim();

const W = "node --no-warnings libs/adventurer/run-action.mjs noteTaker";

export const skillBook = {
  id: "NoteTaker",
  title: "NoteTaker",
  description:
    "Owns the 4-point report standard and writes it to a sticky file: the full report, with the session's numbered goals, to docs/session-stickies/<session-id>.md. Goals merge additively — dropping one requires a deliberate call with a reason. Records the operator's decisions (endpoints, formats, rules) in a Decisions section, merged and deduplicated, as a record; a conflict with a recorded decision is escalated to the operator. (The shared all-sessions note and its desktop board were removed 2026-09-05.)",

  toc: {
    linkBoard: {
      description: "Link a Sticky or Quest on explicit assignment.",
      howTo: "Run NoteTaker linkBoard with type sticky or quest and target UUID or [number]. Use target unlink only on explicit removal.",
    },
    setAssociation: {
      description: "Keep one board UUID on the first line of the report.",
      howTo: "When Sticky or Quest resolves the assigned item, run NoteTaker setAssociation with {type, id}. Use sticky for GuildOS2 and quest for GuildOS3. Strip the q- prefix. Reuse readSticky.association until explicitly reassigned. Only unlink on user request with {type, unlink:true}.",
    },
    writeTurnReport:
      "The turn-closing procedure: detect the thread name, read last turn's open items, write the 4-point report (with merged goals) to this session's sticky, and hand the operator a clickable link to it. Replaces typing the report into chat.",
    reportStandard:
      "The writing rules the report obeys — managerial audience, verbatim point 1, Decisions as '<subject>: <decision>' lines, four points and nothing else.",
    decisionDiscipline:
      "The Decisions section (replaced What's done 2026-12-07): what to record, the '<subject>: <decision>' format, how writes merge and deduplicate, and how a conflict with a recorded decision is escalated to the operator and resolved (updateDecision, dropDecision).",
    goalDiscipline:
      "Why goals live in a file and how they change: writes MERGE (never shrink), completeGoal ticks without removing, dropGoal is the only removal and demands a reason.",
    whereThingsLive:
      "The one surface and what it carries: the per-session sticky (full report + numbered goals). Names the shared all-sessions note / desktop board as REMOVED 2026-09-05, so nobody rebuilds it by habit.",
    sourceOfTruth:
      "Use the linked board item for instructions and the session note for report history.",
  },

  writeTurnReport: `
Run this INSTEAD of typing the 4-point report into chat. Five steps, in order.

**1. Get the text the gate will actually grade.**
\`${W} operatorPrompt '{}'\`
This returns the operator words point 1 must quote. It is NOT always their newest
message: messages sent WHILE you are working arrive wrapped in \`<system-reminder>\`
and the gate strips them, so it stays pinned to the last BETWEEN-TURNS message.
Quote what this returns. Guessing here cost three refusals on 2026-08-20.

**2. Recover last turn's open items.**
\`${W} readSticky '{}'\`
\`openItems\` is point 4 from last time. Every one of them either appears again in
this turn's point 4 or was explicitly resolved by the operator. Not one left behind.

**3. Write it.**
\`${W} writeSticky '{"sessionGoal":"...","goals":["open objective","✓ finished objective"],"task":"<verbatim>","status":"...","decided":["<subject>: <decision>"],"decisions":["..."]}'\`
The thread name is detected for you. Goals MERGE — see goalDiscipline. \`decided\` is
the operator's rulings for the Decisions section and merges too — see
decisionDiscipline. \`decisions\` is still point 4, the operator's action queue; the
two names are close, so check which one you are filling. \`done\` is retired and
ignored. Read \`decided.conflicts\` in the result: each one was added to point 4 for
the operator, and you say so in chat. The call
self-grades with NoteTaker’s grader and returns \`grade.failed\`; fix any
failure now rather than spending a refusal on it.

**4. Put it in front of the operator — a REPO-RELATIVE MARKDOWN LINK in your message.**

    The report is in [your session note](docs/session-stickies/<session-id>.md).

Paste the \`stickyLink\` string \`writeSticky\` returns; do not build the href yourself.
It is REPO-RELATIVE on purpose. The harness only resolves a repo-relative href to the
real local file — an absolute \`C:/…\` href still renders as blue underlined text, but
clicking it opens nothing, which is the "fake session note link" the operator reported
on 2026-08-25. One line of text, no tool call, nothing uploaded.

**Do NOT use \`SendUserFile\` for the sticky.** It is a transfer mechanism, not a
viewer. Three things were learned the hard way on 2026-08-20:
- It UPLOADS a copy to \`claude.ai/api/organizations/<org>/files/<uuid>/contents\`
  and the card links THERE, not to the file on disk. Clicking it opens a
  file-select dialog. Operator: *"the link in that file is wrong… it links to
  [the org URL] instead of the local file."*
- The upload is a real side effect: every call ships the session note to org
  storage. A local note the operator types into has no business being copied
  out on a timer.
- \`display:"render"\` cannot help. Its contract covers HTML, SVG, Mermaid, images
  and PDFs; markdown is not on that list, so a \`.md\` becomes an attachment
  whatever you pass.

**Nothing an agent can call OPENS a local file for the operator.** Five mechanisms
were tested against their own screen and all five failed: \`SendUserFile\` render,
the \`Read\` tool, writing to the harness-designated plan path, \`ExitPlanMode\`
(works, but as a **Plan-typed view** at a path the harness picks), and
\`ctrl+shift+f\` (a claude-desktop APPLICATION shortcut, absent from the rebindable
action registry). The operator named the category error: *"the plan opened, not as
a generic text editor but with Plan type."* The app has TYPED VIEWERS — Plan,
Artifact, Diff — bound to kinds of artifact, never to a path. **Auto-open is
CLOSED**: *"we will settle for me clicking the file path link to open it."*

Include the clickable session note link in the final response.

**If you are a SUBAGENT** (or anything without its own Claude Code session), three
things change, and the first two bit every worker in the first smoke test:
- Step 1 returns \`hasTranscript:false\` with a \`note\` — there is nothing to quote.
  Take point 1's verbatim text from the instruction you were DISPATCHED with.
- Steps 2 and 3 cannot auto-detect who you are, so pass them explicitly:
  \`{"sessionId":"<your-id>","threadName":"<your thread name>", ...}\`. Without these
  you silently write into whatever session id the environment happens to carry.
- **Return your goals and progress to your caller.** Your sticky is your working
  record and your captain reads it; the captain reports your goals in its own note.
  (The shared all-sessions board this bullet used to govern, and its captain
  override, were removed 2026-09-05 — there is no second surface to write.)

**Non-ASCII payloads (CJK, curly quotes) — use a file, not argv.** Windows argv
mangles them. \`run-action.mjs\` takes \`--input-file <path>\`; write the JSON to the
session scratchpad and pass the path.

**5. Close the turn — the report does NOT go in chat.**
Write it to the sticky and stop. Chat carries your normal prose plus the verdict
block; the operator reads the report in the side panel. Repeating it in the
transcript is the duplication this whole design removes.

Set \`summary4\` to say whether the report was ACTUALLY WRITTEN this turn, naming
the sticky AND the WRITE TIMESTAMP — \`writeSticky\` hands it back as \`writtenAt\`.
Use the returned timestamp to check the note’s freshness.

`.trim(),

  reportStandard: REPORT_STANDARD,

  goalDiscipline: `
**The point of moving goals into a file.** While they lived in the chat stream,
a goal survived only as long as it stayed in context — one was lost whenever a
later turn's summary happened to omit it. That failure was silent and nobody
could audit it. Now the file is the record, and these three rules make dropping
one require a deliberate act:

1. **Writes MERGE, never shrink.** \`writeSticky\` unions the goals you pass with
   the ones already stored. Omitting a goal does NOT remove it. You cannot lose a
   goal by forgetting to mention it.
2. **Completing is not dropping.** \`${W} completeGoal '{"goal":"..."}'\` ticks it
   and leaves it in the list, because the operator still wants to see it was
   achieved. A finished objective renders as \`✓ ~~text~~\` — tick AND
   strike-through — in the sticky's \`## Objectives\` block (operator directive
   2026-08-20).
3. **\`dropGoal\` is the only removal, and it demands a reason.**
   \`${W} dropGoal '{"goal":"...","reason":"..."}'\` — the call is refused without
   one, and it leaves a visible \`~~dropped <date>: …~~\` audit line beneath the list.

Both verbs edit THIS session's sticky (pass \`sessionId\` to address another). Until
2026-09-05 they edited the thread's section on the shared all-sessions note; that
surface is gone and the sticky's Objectives block is the one record.

It is NoteTaker's job to not drop a session goal unintentionally. If a goal no
longer applies, say so out loud and drop it on purpose.
`.trim(),

  decisionDiscipline: `
**Why the section exists (operator directive 2026-12-07).** Objectives are ticked and
struck through when finished, so "What's done" repeated them. Decisions took its
place. It holds what the operator has ruled, so a later change can be checked
against it. The case behind it: the operator said a durable skill shows a per-step
result log as a table. Nothing recorded that, a later change lost the table, and
nobody could name the decision that had been broken.

**1. Note taking — what goes in.**
Record decisions the operator gives in chat or through the linked board item, even
when the work is not built yet. Do not record your own design choices, deliverables,
or status; an agent's choice the operator never stated is not a decision.

Format, one line each: \`<subject, what>: <decision>\`, with the decision in 15 words
or fewer.

    Durable skill run log: one result row per step, shown as a table
    Test page pause control: sets the payload key "pause"
    Quote endpoint: POST /api/cart/quote, returns the quote id

Pass this turn's new lines in \`decided\` on \`writeSticky\`. You do not resend the old
ones. The script merges:
- a new subject is added;
- the same subject with the same wording is a duplicate and is dropped;
- the same subject with different wording is a conflict (see 3);
- a line with no \`subject:\` part is refused and handed back in \`decided.rejected\`;
- a decision past 15 words is recorded and listed in \`decided.long\`, to shorten.

The subject is the key, so reuse the wording already in the note. \`readSticky\` and
\`writeSticky\` both return \`recordedDecisions\`.

**2. Conflict check and resolution.**
A conflict is a recorded decision that cannot hold together with something newer.
Who created the newer thing decides the path:
- **The operator changed their mind**, in words you can quote. Record it:
  \`${W} updateDecision '{"subject":"...","decision":"...","reason":"<their words>"}'\`.
  The old line leaves a \`~~replaced~~\` audit line. No question.
- **The operator withdrew it.** \`${W} dropDecision '{"subject":"...","reason":"<their words>"}'\`.
- **Anything else**: a new instruction that contradicts the line without mentioning
  it, two recorded lines that cannot both hold, or a design you prefer. Do not pick.
  Keep the recorded decision in force, pass the contradicting line in \`decided\`, and
  the script refuses to overwrite and adds one item to Things for you to decide/do:
  \`Decide "<subject>": keep "<recorded>" or change to "<incoming>"?\`. Say in chat
  that the conflict is waiting. Build the parts the conflict does not touch.
  When the operator answers, call \`updateDecision\` (or leave the record as it is)
  and remove the ask.

Both verbs require a reason and refuse without one. That is the same rule as
\`dropGoal\`: a decision changes only by a deliberate act that leaves a trail.
`.trim(),

  sourceOfTruth: `
Use chat and the linked Sticky or Quest for current instructions. The session note stores report history, decisions, and the board association.
`.trim(),

  whereThingsLive: `
**One surface: the per-session sticky** — \`docs/session-stickies/<session-id>.md\`,
the full 4-point report for one session:

    # <thread name> — 4-point summary
    Session goal: …
    Progress: ~60%
    _updated 2026-09-05 14:05 · session 2731…_
    ## Objectives
    1. first goal
    2. ✓ ~~second goal, achieved~~
    ~~dropped 2026-09-05: third goal — superseded by …~~
    ## Task … ## Status …
    ## Decisions
    - Durable skill run log: one result row per step, shown as a table
    ~~replaced 2026-12-07: <subject>: <old decision> — <operator's words>~~
    ## Things for you to decide/do

The thread name comes from the desktop app's own session store via
\`${W} detectThread '{}'\` — it is the title the operator sees on the thread, so
it is stable and needs no invention. The operator opens the note by clicking the
repo-relative link you paste (see writeTurnReport step 4); it is gitignored, and
lives under the thread's OWN home, so a worktree-homed thread has its own.

**What was REMOVED (2026-09-05, operator directive).** There used to be a second
surface: the shared all-sessions note \`~/.guild-board/main.md\`, one section per
thread with progress + goals, rendered by an always-on-top yellow desktop window
that opened itself at \`SessionStart\`. It is gone from this skill — nothing writes,
prunes or sorts it, the window is not launched, and the captains-only rule plus its
override existed only to guard it. Do not rebuild it by habit. Anything that needs
"every open thread and its goals" calls \`${W} pendingAcrossThreads '{}'\`, which
reads the desktop session store and each thread's sticky directly.
`.trim(),
};

export default skillBook;
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/weapon/NoteTaker/index.js -->
```js
/**
 * noteTaker weapon — the 4-point report, written to sticky files instead of the chat stream.
 *
 * The report used to be typed into chat every turn, where it scrolled away and
 * had to be re-derived from memory each time. Here it becomes state:
 *
 *   docs/session-stickies/<session-id>.md   the FULL 4-point report for one session,
 *                                           including the numbered goals in its
 *                                           `## Objectives` block
 *
 * ONE surface. Until 2026-09-05 a second file, the shared all-sessions note at
 * `~/.guild-board/main.md` (rendered by the always-on-top desktop sticky window),
 * mirrored every thread's name, progress and goals. The operator asked for it to be
 * removed from this skill; the per-session sticky is now the only record, and the
 * session client reads threads from the session store plus each thread's sticky
 * (`pendingAcrossThreads`). Rationale in engineering_decisions.md, 2026-09-05.
 *
 * Three things this buys that a chat-stream report could not:
 *   1. `readSticky` returns last turn's report, so the "carry unresolved point 4
 *      items forward" rule is a lookup instead of a memory exercise.
 *   2. `operatorPrompt` returns the exact text for grading point 1
 *      against — which is not always the operator's newest message (see below).
 *   3. `writeSticky` grades its own output and reports issues immediately.
 */

import { readFileSync, writeFileSync, renameSync, unlinkSync, mkdirSync, existsSync, statSync, openSync, writeSync, closeSync } from "node:fs";
import { join, resolve } from "node:path";
import { gradeReport, isActionableOperatorItem, GRADE_HINTS } from "./reportGrader.mjs";
import { operatorTurnText, lastOperatorMessage } from "./operatorText.mjs";
import { progressText, scoreGoals, withScriptedProgress } from "./objectiveScore.mjs";
import { awayFromNote, awayDeclaration, mergeAssumptions, renderAwayBlock } from "./awayMode.mjs";
import { fileURLToPath } from "node:url";
const REPO_ROOT = fileURLToPath(new URL("../../../", import.meta.url));
async function optionalHost(path, fallback) {
  return existsSync(new URL(path, import.meta.url)) ? import(path) : fallback;
}
const { resolveSession, listSessionRecords } = await optionalHost("../ccSessions/index.js", {resolveSession:()=>[], listSessionRecords:()=>[]});
const { turnsSinceOperator } = await optionalHost("../ccSessions/transcript.js", {turnsSinceOperator:()=>({found:false, turns:[], count:0})});
const { logWeaponCall } = await optionalHost("../weaponLog/index.js", {logWeaponCall:()=>{}});
const { localStamp } = await optionalHost("../channelLog/index.js", {localStamp(d=new Date()){
  return new Date(d.getTime()-d.getTimezoneOffset()*60000).toISOString().slice(0,16).replace("T"," ");
}});

// Serialize report writes, objective edits and association changes.
const LOCK_STALE_MS = 5_000;
let lockFallbacks = 0;
/** How many writes have gone through unlocked. Non-zero means the lock is degraded. */
export function stickyLockFallbacks() { return lockFallbacks; }

function withStickyLock(path, fn, { timeoutMs = 2_000 } = {}) {
  // Both writers must derive the SAME path from the note, or there are two locks and no
  // mutual exclusion at all — which would also look exactly like a working lock.
  const lockPath = `${path}.lock`;
  const deadline = Date.now() + timeoutMs;
  let fd = null;
  while (Date.now() < deadline) {
    try {
      // `wx` fails if the file exists, and that check-and-create is atomic in the OS. That
      // is the whole reason this is a file rather than a variable: the two writers are
      // separate PROCESSES.
      fd = openSync(lockPath, "wx");
      break;
    } catch (e) {
      if (e?.code !== "EEXIST") break; // an unusable lock must never block the write
      try {
        const st = statSync(lockPath);
        if (Date.now() - st.mtimeMs > LOCK_STALE_MS) { unlinkSync(lockPath); continue; }
      } catch { continue; /* it vanished between the two calls — go take it */ }
      sleepMs(3);
    }
  }
  if (fd === null) lockFallbacks++;
  else {
    // Stamped so a human finding a leftover lock can see who left it and when, rather than
    // guessing whether it is live.
    try { writeSync(fd, `${process.pid} ${new Date().toISOString()}`); } catch { /* the lock is the file existing, not its contents */ }
  }
  try {
    return fn(fd !== null);
  } finally {
    if (fd !== null) {
      try { closeSync(fd); } catch { /* already closed */ }
      try { unlinkSync(lockPath); } catch { /* already gone */ }
    }
  }
}

let atomicSeq = 0;
function atomicWrite(path, content, enc = "utf8") {
  const tmp = `${path}.tmp-${process.pid}-${++atomicSeq}`;
  try {
    writeFileSync(tmp, content, enc);
  } catch {
    // Cannot even stage it — fall back rather than lose the write entirely.
    writeFileSync(path, content, enc);
    return;
  }
  for (let attempt = 1; attempt <= 5; attempt++) {
    try {
      renameSync(tmp, path);
      return;
    } catch (e) {
      if (attempt === 5) {
        try { writeFileSync(path, content, enc); } finally {
          try { unlinkSync(tmp); } catch { /* already gone */ }
        }
        return;
      }
      // Busy-wait briefly: these files are tiny and the holder releases in microseconds.
      const until = Date.now() + attempt * 4;
      while (Date.now() < until) { /* spin */ }
    }
  }
}



/**
 * Where session stickies live.
 *
 * Overridable so a TEST can exercise the real `writeSticky` without writing into
 * the live session-state directory that every open thread is reading. The race
 * regression test next to `channelLog` depends on this: it has to run the actual
 * function, not a re-implementation of it, or it proves nothing about the code
 * that ships. Unset — which is every real session — it is the canonical path.
 */
const STICKY_DIR = process.env.NOTETAKER_STICKY_DIR
  ? resolve(process.env.NOTETAKER_STICKY_DIR)
  : join(REPO_ROOT, "docs", "session-stickies");

export const description =
  "Writes the 4-point report — including the session's numbered goals — to a per-session sticky file, instead of typing it into the chat stream.";

function currentSessionId() {
  // Claude Code and Codex expose the same logical identity under different
  // environment names.  Prefer the harness-specific value, then fall back to
  // Codex's thread id (currently identical to CODEX_SESSION_ID in Desktop).
  // Keeping this resolution here means every NoteTaker action gets the right
  // per-thread sticky without callers having to translate harness details.
  return process.env.CLAUDE_CODE_SESSION_ID ||
    process.env.CODEX_SESSION_ID ||
    process.env.CODEX_THREAD_ID ||
    "";
}

/**
 * The one timestamp format these surfaces use: `2026-08-20 12:39`, LOCAL time.
 *
 * Operator directive 2026-08-20 — the verdict block's timestamp reads in this
 * format, matching the `updated` stamp on every session note, so the two can be
 * compared by eye without mental timezone arithmetic.
 *
 * MOVED to `channelLog` (2026-08-20) and imported here, rather than kept in two
 * places. The session client's channels stamp every record with the same format, and
 * two copies of a timestamp rule is the drift this project exists to prevent —
 * the same argument that makes the action pool a renderer over one declaration
 * instead of a second hand-written list. The bug it fixes, and why, are recorded
 * at the definition.
 */

/** Local calendar date, `2026-08-20` — same reasoning as localStamp. */
function localDay(d = new Date()) {
  return localStamp(d).slice(0, 10);
}

/**
 * Resolve this session's thread name — the title the operator sees on the thread,
 * which doubles as the session goal's headline.
 *
 * The desktop app already stores it, so this reads rather than guesses. Falls
 * back to the bare session id rather than inventing a name, because a wrong
 * title would mislabel the note the operator is reading.
 *
 * @param {{sessionId?: string, agent?: string}} opts
 * @returns {{ok: boolean, sessionId: string, threadName: string, cwd: string, detected: boolean}}
 */
export function detectThread({ sessionId = "", agent = "main" } = {}) {
  const id = sessionId || currentSessionId();
  let rec = null;

  try {
    const out = resolveSession({ sessionId: id });
    const rows = Array.isArray(out) ? out : Object.keys(out).filter((k) => /^\d+$/.test(k)).map((k) => out[k]);
    rec = rows[0] || null;
  } catch {
    /* store unreadable — fall through to the id-only answer */
  }

  const result = {
    ok: true,
    sessionId: id,
    threadName: rec?.title || (id ? `session ${id.split("-")[0]}` : "untitled thread"),
    cwd: rec?.cwd || "",
    detected: !!rec?.title,
  };

  logWeaponCall({ weapon: "noteTaker", fn: "detectThread", agent, input: { sessionId: id }, output: { threadName: result.threadName, detected: result.detected }, status: "ok" });
  return result;
}

/**
 * Is this a CAPTAIN — a thread the operator actually has open in Claude Code?
 *
 * The desktop session store is the authority: a real thread has a record there.
 * A subagent has no session of its own, so it has no record — which is the same
 * signal `operatorPrompt` already reports as `hasTranscript:false`.
 *
 * Until 2026-09-05 this decided who could write the shared all-sessions note, and
 * carried a testing override (`captain:` / `NOTETAKER_FORCE_CAPTAIN`) so a
 * dispatched worker could exercise that path. The shared note is gone, so the
 * override went with it; only the session-store inference remains.
 *
 * @param {{sessionId?: string, agent?: string}} opts
 * @returns {{ok: boolean, captain: boolean, sessionId: string, reason: string}}
 */
export function isCaptain({ sessionId = "", agent = "main" } = {}) {
  const id = sessionId || currentSessionId();
  const inferred = isCaptainInferred({ sessionId: id, agent });
  return { ok: true, captain: inferred.captain, sessionId: id, reason: inferred.reason };
}

/**
 * Infer the role from the session store.
 */
export function isCaptainInferred({ sessionId = "", agent = "main" } = {}) {
  const id = sessionId || currentSessionId();
  if (!id) return { captain: false, reason: "no session id — not a desktop thread" };

  // Codex Desktop gives each real, user-visible thread a native thread id. It
  // does not write into Claude Code's desktop session store, so looking only in
  // that store incorrectly classifies every Codex thread as a subagent. A
  // matching native id is the Codex-side equivalent of the Claude store record.
  const codexId = process.env.CODEX_SESSION_ID || process.env.CODEX_THREAD_ID || "";
  if (codexId && id === codexId) {
    return { captain: true, reason: "Codex Desktop owns this active thread" };
  }
  try {
    const out = resolveSession({ sessionId: id });
    const rows = Array.isArray(out) ? out : Object.keys(out).filter((k) => /^\d+$/.test(k)).map((k) => out[k]);
    const rec = rows[0];
    // ARCHIVED is not active. The operator archives a thread to say "this is done,
    // stop showing it to me" — a section it keeps refreshing contradicts that.
    if (rec?.isArchived) return { captain: false, reason: "thread is archived — not an open thread" };
    if (rec && (rec.transcriptPath || rec.title)) {
      return { captain: true, reason: "desktop session store has this thread, active" };
    }
  } catch { /* store unreadable — fall through to subagent, the safe answer */ }
  return { captain: false, reason: "no desktop thread for this id — subagent" };
}

/**
 * The threads the operator currently has OPEN in Claude Code — the set that `pendingAcrossThreads` reports over.
 *
 * @returns {{ok: boolean, titles: string[], count: number, total: number}}
 */
export function activeThreads({ agent = "main" } = {}) {
  try {
    const recs = listSessionRecords();
    const live = recs.filter((r) => !r.isArchived && (r.title || r.cliSessionId));
    return {
      ok: true,
      titles: live.filter((r) => r.title).map((r) => r.title),
      ids: live.map((r) => r.cliSessionId).filter(Boolean),
      // WHERE each thread is homed. A thread's sticky lives under ITS OWN cwd, not
      // under whichever checkout happens to be running the reader — see
      // `stickyPathFrom`.
      homes: Object.fromEntries(live.filter((r) => r.cliSessionId).map((r) => [r.cliSessionId, r.cwd || ""])),
      // Same records keyed by NAME, for callers that only have a thread title.
      byTitle: Object.fromEntries(live.filter((r) => r.title).map((r) => [norm(r.title), { id: r.cliSessionId || "", home: r.cwd || "" }])),
      // Keyed by ID — the only stable handle a thread has, since renaming is common.
      // `lastActivityAt` rides along because the same lookup answers "how far behind
      // is that thread's last report?" in `pendingAcrossThreads`.
      byId: Object.fromEntries(live.filter((r) => r.cliSessionId).map((r) => [r.cliSessionId, {
        title: r.title || "",
        home: r.cwd || "",
        lastActivityAt: Number(r.lastActivityAt || 0),
      }])),
      count: live.length,
      total: recs.length,
    };
  } catch {
    return { ok: false, titles: [], ids: [], homes: {}, count: 0, total: 0 };
  }
}

/**
 * A thread's sticky, derived from the thread's OWN home directory.
 *
 * `stickyPathFor` resolves against the READER's `STICKY_DIR`, which is right for a
 * session writing its own note and wrong for anything reading someone else's. The
 * session client runs as a web app that may be served from a worktree, and
 * `docs/session-stickies/` is GITIGNORED — so a worktree has zero stickies while the
 * canonical checkout has all of them. Measured 2026-08-20: served from
 * `workstation-voicefoundation-4001`, every one of the five live threads reported
 * "no session note on disk" while all five notes sat in canonical workstation.
 *
 * The session store already records each thread's `cwd`, so this is a lookup rather
 * than an assumption — which is the whole point of item 3.
 */
export function stickyPathFrom(home, sessionId) {
  const id = String(sessionId).replace(/[^A-Za-z0-9_-]/g, "");
  if (!id) return "";
  return home ? join(home, "docs", "session-stickies", `${id}.md`) : stickyPathFor(id);
}

/**
 * The EXACT text NoteTaker grades point 1 against.
 *
 * This is deliberately not "the operator's latest message". The gate walks back
 * to the last GENUINE user record and strips <system-reminder> blocks — which is
 * how a message sent WHILE the agent is working arrives. So on a turn that
 * absorbed mid-turn redirects, the gate is still comparing against the last
 * BETWEEN-TURNS message, and quoting the newest one scores zero no matter how
 * exact it is. Ask this function instead of guessing; three refusals were spent
 * on that guess on 2026-08-20.
 *
 * @param {{sessionId?: string, agent?: string}} opts
 * @returns {{ok: boolean, prompt: string, transcriptPath: string}}
 */
export function operatorPrompt({ sessionId = "", agent = "main" } = {}) {
  const id = sessionId || currentSessionId();
  let transcriptPath = "";

  try {
    const out = resolveSession({ sessionId: id });
    const rows = Array.isArray(out) ? out : Object.keys(out).filter((k) => /^\d+$/.test(k)).map((k) => out[k]);
    transcriptPath = rows[0]?.transcriptPath || "";
  } catch {
    /* fall through — an empty prompt makes the gate fail OPEN, never closed */
  }

  // Delegate to the gate's OWN extractor rather than reimplementing it. Two
  // copies of "what counts as the operator's words" is how they drift, and a
  // drift here means this function recommends a quote the gate then rejects.
  // Includes mid-turn messages (stored as `queued_command` attachments, not
  // user-role records) since 2026-08-20.
  let clean = "";
  if (transcriptPath && existsSync(transcriptPath)) {
    clean = operatorTurnText(transcriptPath);
  }

  // Say so LOUDLY when there is no transcript to read. Three subagents in the
  // 2026-08-20 smoke test each hit this: a synthetic session id yields an empty
  // prompt, and the old silent `{ok:true, prompt:""}` gave no signal that step 1
  // did not apply to them. An agent following the procedure literally would quote
  // an empty string into point 1.
  const hasTranscript = !!transcriptPath && !!clean;
  const note = hasTranscript
    ? ""
    : "NO TRANSCRIPT for this session id — you are almost certainly a subagent, or were given a synthetic id. " +
      "There is nothing here to quote. Take point 1's verbatim text from the instruction you were dispatched with instead.";

  logWeaponCall({ weapon: "noteTaker", fn: "operatorPrompt", agent, input: { sessionId: id }, output: { words: clean.split(/\s+/).filter(Boolean).length, hasTranscript }, status: "ok" });
  return { ok: true, hasTranscript, note, prompt: clean, transcriptPath };
}

// Old notes kept the board reference immediately below an editable header.
// Ignore that header on reads and preserve handwritten content on migration.
function reportOnly(note, path) {
  const old = /^\uFEFF?## User instructions:[ \t]*\r?\n([\s\S]*?)^## End of User instructions[ \t]*(?:\r?\n|$)/m.exec(note);
  if (!old || old.index !== 0) return note;
  const text = old[1].replace(/^### put new user instructions[^\n]*\n?/i, "").trim();
  if (path && text) {
    const archive = path.replace(/\.md$/, ".instructions-archive.md");
    const prior = existsSync(archive) ? readFileSync(archive, "utf8") : "";
    if (!prior.includes(text)) atomicWrite(archive, prior + "\n\n## Retired session header\n\n" + text + "\n");
  }
  return note.slice(old[0].length).replace(/^(?:\r?\n)+/, "");
}

export const boardUUID = /^[a-f\d]{8}-(?:[a-f\d]{4}-){3}[a-f\d]{12}$/i;

// Only the first line can bind the session. Ignore quotes elsewhere in a report.
export function associationFrom(note) {
  const [first, second] = reportOnly(note).split(/\r?\n/, 2);
  if (/^(sticky|quest):/.test(second)) return null;
  const match = /^(sticky|quest): (\S+)$/.exec(first);
  return match && boardUUID.test(match[2]) ? { type: match[1], id: match[2].toLowerCase() } : null;
}

export async function linkBoard(input) {
  return (await import("./board.mjs")).linkBoard(input);
}

export function setAssociation({ sessionId = currentSessionId(), type, id, unlink = false } = {}) {
  if (!sessionId || !/^[\w-]+$/.test(sessionId) || !["sticky","quest"].includes(type))
    throw Error("Expected a session and sticky or quest");
  if (typeof unlink !== "boolean") throw Error("Expected boolean unlink");
  if (!unlink && (typeof id !== "string" || !boardUUID.test(id))) throw Error("Expected UUID");
  const path = stickyPathFor(sessionId);
  mkdirSync(STICKY_DIR, { recursive: true });
  return withStickyLock(path, held => {
    if (!held) throw Error("Session note busy");
    if (!existsSync(path)) {
      if (unlink) return { ok: true, association: null };
      initSticky({ sessionId });
    }
    const original = readFileSync(path, "utf8");
    const note = reportOnly(original, path);
    const nl = note.includes("\r\n") ? "\r\n" : "\n";
    const lines = note.split(nl);
    const start = 0;
    const previous = associationFrom(note);
    if (unlink && previous?.type !== type) return { ok: true, association: previous };
    let end = start;
    while (/^(sticky|quest):/.test(lines[end])) end++;
    lines.splice(start, end-start, ...(unlink ? [] : [type + ": " + id.toLowerCase()]));
    const next = lines.join(nl);
    if (next !== original) atomicWrite(path, next);
    return { ok: true, path, association: associationFrom(next) };
  });
}

/**
 * Where a session's note lives: `docs/session-stickies/<session-id>.md`. This is the
 * ONE definition of that path — `channelLog` deliberately does not carry a second one;
 * see the note on `CHANNELS` for what happened when a path was defined twice.
 */
export function stickyPathFor(sessionId) {
  return join(STICKY_DIR, `${String(sessionId).replace(/[^A-Za-z0-9_-]/g, "")}.md`);
}

/**
 * The ready-to-paste markdown link a captain hands the operator.
 *
 * The href is REPO-RELATIVE, and `writeSticky` returns this string so the agent never
 * has to construct it. The harness resolves a repo-relative href to the real local
 * file; an absolute `C:/…` href renders as blue underlined text that opens nothing —
 * the "fake session note link" the operator reported on 2026-08-25 after a 2026-08-24
 * change swapped the contract to absolute. The panel gate matches this exact form.
 */
export function stickyLinkFor(sessionId) {
  const id = String(sessionId).replace(/[^A-Za-z0-9_-]/g, "");
  return `[your session note](docs/session-stickies/${id}.md)`;
}

/** Render the report exactly as the NoteTaker standard prescribes. */
function renderReport({ threadName, sessionGoal, task, status, recorded = [], droppedDecisions = [], decisions, stamp, sessionId, goals = [], dropped = [], away = null }) {
  const bullets = (arr) => (arr && arr.length ? arr.map((b) => `- ${String(b).trim()}`).join("\n") : "- none");
  const quote = String(task || "").trim().split("\n").map((l) => `> ${l}`).join("\n");
  // Point 4 is the operator's action queue. Callers historically passed any summary-like
  // string through `decisions`; keep valid requests verbatim, discard facts, and collapse an
  // empty/non-actionable queue to the standard's exact sentinel.
  const operatorActions = (Array.isArray(decisions) ? decisions : [])
    .map((item) => String(item || "").trim())
    .filter(isActionableOperatorItem);
  const point4 = operatorActions.length ? bullets(operatorActions) : "no actions needed.";

  // The objectives sit in the HEADER block, above point 1, with a tick +
  // strike-through for a finished one and a ~~dropped~~ audit line for a dropped
  // one — the four points stay exactly four points, and the reader sees the standing
  // objectives before this turn's slice of them.
  const objectives = (goals.length || dropped.length)
    ? [OBJECTIVES_HEADING, ...goals.map((g, i) => goalLine(g, i)), ...dropped, ""]
    : [];

  // Objectives and the four report sections are peer `##` headings. This keeps Task, Status,
  // Decisions, and Things for you to decide/do out of the objectives list in rendered Markdown.
  return [
    `# ${threadName} — 4-point summary`,
    "",
    `Session goal: ${sessionGoal}`,
    // Counted by script from the objectives (operator ruling 2026-11-05): completed over total,
    // with both numbers printed. The caller cannot set it.
    `Progress: ${progressText(goals)}`,
    "",
    `_updated ${stamp} · session ${sessionId.split("-")[0]}_`,
    "",
    ...objectives,
    "## Task",
    quote,
    "",
    "## Status",
    status,
    "",
    DECISIONS_HEADING,
    ...decisionLines(recorded, droppedDecisions),
    "",
    "## Things for you to decide/do",
    point4,
    "",
    // Operator-away record (2026-12-17): the endpoint and the assumptions made on the way.
    ...renderAwayBlock(away),
  ].join("\n");
}

function norm(s) {
  return String(s).toLowerCase().replace(/[^a-z0-9]+/g, " ").trim();
}

/** Goals as structured rows, so a merge can never lose one by accident. */
/**
 * Older reports used numbered lines such as `1. **Task:**`; current reports use
 * peer `##` headings. A `parseGoals` pointed at a whole sticky must swallow neither as
 * goals and re-emit them as objectives, compounding on every write. Caught in
 * testing, 2026-08-20. Scope the call (see `parseObjectives`) AND refuse the
 * shape here, because the scoping is the kind of thing a later edit gets wrong.
 */
// Accept both shapes while older numbered reports remain on disk.
const REPORT_POINT_RE = /^(?:##\s*)?\*{0,2}(Task|User message|Status|Decisions|What's done|Things for you to decide\/do)/i;

function parseGoals(sectionText) {
  if (!sectionText) return [];
  return [...sectionText.matchAll(/^\s*\d+\.\s+(.*)$/gm)]
    .map((m) => m[1].trim())
    .filter((t) => t && !/^\(no goals listed/.test(t) && !REPORT_POINT_RE.test(t))
    .map((t) => {
      const done = t.startsWith("✓");
      // Strip BOTH decorations before storing. A done goal renders as
      // "✓ ~~text~~", so parsing must peel the strike-through too — otherwise the
      // markers are stored as part of the text and re-wrapped on every write,
      // growing "~~text~~" into "~~~~text~~~~" a turn at a time.
      const text = t.replace(/^✓\s*/, "").replace(/^~~([\s\S]*)~~$/, "$1").trim();
      return { text, done };
    })
    .filter((g) => g.text);
}

/**
 * Merge incoming goals into the stored ones — ADDITIVE ONLY.
 *
 * A goal already tracked is never removed by a write. That is the entire point
 * of moving goals out of the chat stream: while they lived in context, one was
 * lost whenever a later turn's summary happened to omit it. Now the file is the
 * record, and losing a goal takes a deliberate `dropGoal` call rather than an
 * omission nobody notices.
 */
function mergeGoals(existing, incoming) {
  const out = existing.map((g) => ({ ...g }));
  const seen = new Set(existing.map((g) => norm(g.text)));
  for (const raw of incoming || []) {
    // A "✓" prefix ticks the goal in the same write (2026-11-05), so a turn that finishes an
    // objective needs one call. A write that omits the prefix never removes a tick.
    const done = String(raw).trim().startsWith("✓");
    const text = String(raw).trim().replace(/^✓\s*/, "").replace(/^~~([\s\S]*)~~$/, "$1").trim();
    if (!text) continue;
    if (seen.has(norm(text))) {
      if (done) { const hit = out.find((g) => norm(g.text) === norm(text)); if (hit) hit.done = true; }
      continue;
    }
    seen.add(norm(text));
    out.push({ text, done });
  }
  return out;
}

const OBJECTIVES_HEADING = "## Objectives";
const LEGACY_OBJECTIVES_HEADER = "**Objectives:**";

/**
 * The objectives block of a SESSION STICKY — scoped so the report's own sections
 * cannot be mistaken for goals. Runs from the `## Objectives` heading to the next
 * `## ` heading (`## Task`). The pre-2026-08-21 `**Objectives:**` shape is still
 * parsed, because stickies written under it are still on disk.
 *
 * Since 2026-09-05 this is the ONLY place goals live — the shared all-sessions note
 * that used to mirror them is gone (operator directive; see engineering_decisions.md)
 * — so the parse has to be exact: a goal it misses is a goal `mergeGoals` re-adds
 * as new and `completeGoal` cannot find.
 */
function objectivesBlock(stickyBody) {
  const body = String(stickyBody || "");
  let start = body.indexOf(OBJECTIVES_HEADING);
  let headLen = OBJECTIVES_HEADING.length;
  if (start === -1) { start = body.indexOf(LEGACY_OBJECTIVES_HEADER); headLen = LEGACY_OBJECTIVES_HEADER.length; }
  if (start === -1) return null;
  const after = body.slice(start + headLen);
  const endRel = after.search(/\n## |\n\s*1\.\s+\*\*Task/);
  const end = endRel === -1 ? body.length : start + headLen + endRel + 1;
  return { start, end, text: body.slice(start, end) };
}

function parseObjectives(stickyBody) {
  return parseGoals(objectivesBlock(stickyBody)?.text || "");
}

/** Dropped goals leave a visible trail rather than vanishing. */
function droppedLines(sectionText) {
  if (!sectionText) return [];
  return sectionText.split("\n").filter((l) => l.trim().startsWith("~~dropped"));
}

/**
 * One goal line. A finished objective gets a tick AND a strike-through (operator
 * directive 2026-08-20), so "done" reads at a glance.
 */
function goalLine(g, i) {
  return `${i + 1}. ${g.done ? `✓ ~~${g.text}~~` : g.text}`;
}

/** Re-render just the objectives block of a sticky, leaving every other byte alone. */
function renderObjectivesBlock(goals, dropped) {
  return [OBJECTIVES_HEADING, ...goals.map(goalLine), ...dropped, "", ""].join("\n");
}

/**
 * Rewrite ONE sticky's objectives block under the sticky lock.
 */
function editObjectives({ sessionId = "", fn }) {
  const id = sessionId || currentSessionId();
  const path = stickyPathFor(id || "unknown");
  return withStickyLock(path, () => {
    let body = "";
    try { body = readFileSync(path, "utf8"); } catch { return { ok: false, error: `no session note at ${path} — write a report first`, path }; }
    const block = objectivesBlock(body);
    if (!block) return { ok: false, error: "the session note has no Objectives block yet — write a report with goals first", path };
    const goals = parseGoals(block.text);
    const dropped = droppedLines(block.text);
    const r = fn({ goals, dropped });
    if (!r.ok) return { ok: false, error: r.error, path, goals: goals.map((g) => g.text) };
    // The Progress line is counted from the objectives, so a tick or a drop restates it here.
    // A drop renumbers the objectives after it. The decide section names objectives by number
    // ("#14: …", read by the Stop judge), so those numbers move down with them.
    let tail = body.slice(block.end);
    if (Number.isInteger(r.removedNumber)) {
      const at = tail.indexOf("## Things for you to decide/do");
      if (at !== -1) {
        const shift = (n) => (Number(n) > r.removedNumber ? Number(n) - 1 : Number(n));
        tail = tail.slice(0, at) + tail.slice(at).replace(/#(\d+)(?:(\s*[-–]\s*#?)(\d+))?/g, (_, a, sep, b) => `#${shift(a)}${b ? `${sep}${shift(b)}` : ""}`);
      }
    }
    const next = withScriptedProgress(body.slice(0, block.start) + renderObjectivesBlock(r.goals, r.dropped) + tail, r.goals);
    atomicWrite(path, next, "utf8");
    return { ok: true, path, progress: progressText(r.goals), ...r.result };
  });
}

/**
 * Mark a goal done. It STAYS in the list with a tick — finishing a goal is not
 * the same as dropping it, and the operator still wants to see it was achieved.
 *
 * @param {{goal: string, sessionId?: string, agent?: string}} opts
 */
export function completeGoal({ goal, sessionId = "", agent = "main" } = {}) {
  const out = editObjectives({
    sessionId,
    fn: ({ goals, dropped }) => {
      const target = norm(goal);
      const hit = goals.find((g) => norm(g.text) === target || norm(g.text).includes(target));
      if (!hit) return { ok: false, error: `goal not found: "${goal}"` };
      hit.done = true;
      return { ok: true, goals, dropped, result: { completed: hit.text, remaining: goals.filter((g) => !g.done).map((g) => g.text) } };
    },
  });
  logWeaponCall({ weapon: "noteTaker", fn: "completeGoal", agent, input: { goal }, output: { ok: out.ok, done: out.completed || "" }, status: out.ok ? "ok" : "error" });
  return out;
}

/**
 * The ONLY way a goal leaves the list, and it demands a reason.
 *
 * Everything else in this module is additive precisely so that this call is the
 * single place a goal can be lost — a deliberate act with an audit line, rather
 * than a silent omission in some later payload.
 *
 * @param {{goal: string, reason: string, sessionId?: string, agent?: string}} opts
 */
export function dropGoal({ goal, reason = "", sessionId = "", agent = "main" } = {}) {
  if (!String(reason).trim()) {
    return { ok: false, error: "reason is required — dropping a goal must be deliberate and auditable" };
  }
  const out = editObjectives({
    sessionId,
    fn: ({ goals, dropped }) => {
      const target = norm(goal);
      const idx = goals.findIndex((g) => norm(g.text) === target || norm(g.text).includes(target));
      if (idx === -1) return { ok: false, error: `goal not found: "${goal}"` };
      const [gone] = goals.splice(idx, 1);
      const line = `~~dropped ${localDay()}: ${gone.text} — ${String(reason).trim()}~~`;
      return { ok: true, goals, dropped: [...dropped, line], removedNumber: idx + 1, result: { dropped: gone.text, reason: String(reason).trim(), remaining: goals.map((g) => g.text) } };
    },
  });
  logWeaponCall({ weapon: "noteTaker", fn: "dropGoal", agent, input: { goal, reason }, output: { ok: out.ok, dropped: out.dropped || "" }, status: out.ok ? "ok" : "error" });
  return out;
}

/**
 * Write the 4-point report to this session's sticky.
 *
 * The writer returns its local grade with the saved report.
 *
 * Progress is NOT an input (2026-11-05): the line is counted from the merged objectives,
 * completed over total. A `progress` value from an older caller is ignored and reported back.
 *
 * @param {{sessionGoal: string, goals?: string[], task: string,
 *          status: string, decided?: string[], decisions?: string[],
 *          threadName?: string, sessionId?: string, agent?: string,
 *          away?: {endpoint: string}|string, assumptions?: (string|{question:string,assumption:string})[]}} opts
 *   away: the endpoint, recorded only when the operator's LAST message has a sentence with both "away" and "endpoint".
 *   assumptions: questions not asked while away, each "question | what was assumed and why".
 */
export function writeSticky({
  sessionGoal, progress, goals = [], task, status, done = [], decided = [], decisions = [],
  threadName = "", sessionId = "", agent = "main", away, assumptions = [],
} = {}) {
  const id = sessionId || currentSessionId();
  const thread = threadName || detectThread({ sessionId: id, agent }).threadName;
  const stamp = localStamp();

  mkdirSync(STICKY_DIR, { recursive: true });
  const stickyPath = join(STICKY_DIR, `${id || "unknown"}.md`);

  let prior = "";
  try { prior = readFileSync(stickyPath, "utf8"); } catch { /* first write */ }
  prior = reportOnly(prior);
  const priorGoals = parseObjectives(prior);
  const mergedGoals = mergeGoals(priorGoals, goals);
  const dropped = droppedLines(objectivesBlock(prior)?.text);

  // Decisions merge the same way: the note's `## Decisions` block is the record. A new
  // subject is added, a repeat is dropped, and a line that contradicts a recorded one is
  // NOT written: it becomes an operator ask in point 4, so the operator resolves it.
  const priorDecisions = parseDecisions(prior);
  const dm = mergeDecisions(priorDecisions, decided);
  const askedAlready = (Array.isArray(decisions) ? decisions : []).map((d) => norm(d));
  const conflictAsks = dm.conflicts
    .filter((c) => !askedAlready.some((d) => d.includes(`"${norm(c.subject)}"`)))
    .map(conflictAsk);
  decisions = [...(Array.isArray(decisions) ? decisions : []), ...conflictAsks];

  // Operator-away record: the endpoint and the assumptions, carried across writes. Whether the
  // rule is ON is decided by script from the operator's last message (a sentence with both
  // "away" and "endpoint"), so `away` is recorded only when that message declares it.
  const priorAway = awayFromNote(prior);
  const am = mergeAssumptions(priorAway?.assumptions || [], Array.isArray(assumptions) ? assumptions : []);
  const awayEndpoint = String(typeof away === "string" ? away : away?.endpoint || "").trim();
  let awayRecord = priorAway ? { ...priorAway, assumptions: am.merged }
    : am.merged.length ? { endpoint: "", since: "", assumptions: am.merged } : null;
  let awayNote = "";
  if (awayEndpoint) {
    const tp = operatorPrompt({ sessionId: id, agent }).transcriptPath;
    if (tp && awayDeclaration(lastOperatorMessage(tp))) {
      awayRecord = { endpoint: awayEndpoint, since: stamp, assumptions: am.merged };
    } else {
      awayNote = "Away mode was NOT recorded: the operator's last message has no sentence containing both the words \"away\" and \"endpoint\". Without that sentence the rule is off and questions go to the operator as usual.";
    }
  }

  const report = renderReport({
    away: awayRecord,
    threadName: thread, sessionGoal, task, status, decisions,
    recorded: dm.merged, droppedDecisions: decisionAuditLines(prior),
    stamp, sessionId: id, goals: mergedGoals, dropped,
  });

  withStickyLock(stickyPath, held => {
    if (!held) throw Error("Session note busy");
    const current = existsSync(stickyPath) ? readFileSync(stickyPath, "utf8") : "";
    const association = associationFrom(reportOnly(current, stickyPath));
    const prefix = association ? association.type + ": " + association.id + "\n" : "";
    atomicWrite(stickyPath, prefix + report, "utf8");
  });

  // Grade against the real operator prompt, using the real grader.
  const { prompt } = operatorPrompt({ sessionId: id, agent });
  let grade = { pass: true, failed: [] };
  try {
    const g = gradeReport({ report, prompt });
    // The `verdict` check is dropped on purpose. The verdict block is a CHAT
    // artifact the report grader checks, and the standard says it stays OUT of the
    // report — so a sticky that omits it is correct, not malformed. Every other
    // check applies unchanged.
    const failed = (g.failed || []).filter((f) => f !== "verdict");
    const fix = failed.map((k) => (GRADE_HINTS[k] ? GRADE_HINTS[k](g.checks) : k));
    grade = { pass: failed.length === 0, failed, ...(fix.length ? { fix } : {}) };
  } catch {
    /* grader unavailable — never block a write on the checker */
  }

  // renderReport keeps only actionable point-4 items. A dropped item used to vanish without
  // a trace, so a thread could close believing its push was on the operator's list while the
  // note read "no actions needed" (six threads on 2026-10-01). Hand every dropped item back.
  const decisionsDropped = (Array.isArray(decisions) ? decisions : [])
    .map((item) => String(item || "").trim())
    .filter((item) => item && !isActionableOperatorItem(item));

  logWeaponCall({
    weapon: "noteTaker", fn: "writeSticky", agent,
    input: { thread, progress: progressText(mergedGoals), goals: goals.length },
    output: { stickyPath, pass: grade.pass, decisionsDropped: decisionsDropped.length },
    status: grade.pass && !decisionsDropped.length ? "ok" : "warn",
  });

  return {
    ok: true, threadName: thread, stickyPath, stickyLink: stickyLinkFor(id),
    goalCount: mergedGoals.length, keptFromBefore: priorGoals.length,
    progress: progressText(mergedGoals), objectives: scoreGoals(mergedGoals),
    openObjectives: mergedGoals.filter((g) => !g.done).map((g) => g.text),
    ...(progress ? { progressIgnored: "progress is counted by script from the objectives; the value passed was not used" } : {}),
    grade, report,
    recordedDecisions: dm.merged.map(decisionText),
    decided: { added: dm.added, duplicates: dm.duplicates, conflicts: dm.conflicts, rejected: dm.rejected, long: dm.long },
    ...(dm.conflicts.length ? { decisionConflictNote: "These `decided` lines contradict a recorded decision. The recorded one was kept and each conflict was added to Things for you to decide/do. If the operator's own message already changed the ruling, call updateDecision with their words as the reason and write again." } : {}),
    ...(dm.rejected.length ? { decidedRejectedNote: "These `decided` lines were not recorded: each needs the shape `<subject>: <decision>`." } : {}),
    ...(dm.long.length ? { decidedLongNote: `Aim for ${DECISION_WORD_TARGET} words or fewer after the colon; shorten with updateDecision.` } : {}),
    ...((Array.isArray(done) && done.length) ? { doneIgnored: "`done` is retired (2026-12-07): finished work shows as ticked objectives. Operator rulings go in `decided`." } : {}),
    ...(awayRecord ? { away: { endpoint: awayRecord.endpoint, assumptions: awayRecord.assumptions } } : {}),
    ...(awayNote ? { awayNote } : {}),
    ...(am.rejected.length ? { assumptionsRejected: am.rejected, assumptionsRejectedNote: "Each assumption needs the shape \"<question> | <what you assumed and why>\"." } : {}),
    decisionsDropped,
    ...(decisionsDropped.length ? { decisionsDroppedNote: "These `decisions` items were not rendered in point 4 because they read as facts, not operator requests. Reword each to open with an action verb or end with '?', then write again. A ruling the operator already made belongs in `decided` (the Decisions section), not here." } : {}),
    writtenAt: localStamp(),
  };
}

// ── Decisions (operator directive 2026-12-07) ───────────────────────────────────────
//
// The section that used to be "What's done". Objectives already show what is finished
// (tick + strike-through), so that section said the same thing twice. Decisions holds
// what the operator has RULED: endpoints, formats, behaviours. It is the regression
// baseline. The case that prompted it: the operator said a durable skill shows a per-step
// result log as a table; nothing recorded it, a later change dropped the table, and
// nobody could point at the line that had been broken.
//
// One line per decision: `- <subject>: <decision>`, decision aimed at 15 words or fewer.
// The SUBJECT is the key. Same subject + same wording is a duplicate and is merged away.
// Same subject + different wording is a CONFLICT: the recorded line stays, and the
// conflict goes to the operator in "Things for you to decide/do". Only `updateDecision`
// (with the operator's words as the reason) replaces a recorded decision, and only
// `dropDecision` removes one.
const DECISIONS_HEADING = "## Decisions";
const DECISIONS_EMPTY = "(none recorded yet)";
const DECISION_WORD_TARGET = 15;

function splitDecision(raw) {
  const t = String(raw || "").trim().replace(/^[-*•]\s*/, "");
  const i = t.indexOf(":");
  if (i <= 0) return null;
  const subject = t.slice(0, i).replace(/\*\*/g, "").trim();
  const decision = t.slice(i + 1).trim();
  if (!subject || !decision) return null;
  return { subject, decision };
}

const decisionKey = (subject) => norm(subject).replace(/[^a-z0-9 ]/g, " ").replace(/\s+/g, " ").trim();
const decisionWords = (text) => String(text || "").split(/\s+/).filter(Boolean).length;
const decisionText = (d) => `${d.subject}: ${d.decision}`;

function decisionsBlock(stickyBody) {
  const body = String(stickyBody || "");
  const from = body.length - reportOnly(body).length;
  const m = /^## Decisions[ \t]*$/m.exec(body.slice(from));
  if (!m) return null;
  const start = from + m.index;
  const after = body.slice(start + m[0].length);
  const endRel = after.search(/\n## /);
  const end = endRel === -1 ? body.length : start + m[0].length + endRel + 1;
  return { start, end, text: body.slice(start, end) };
}

function parseDecisions(stickyBody) {
  const text = decisionsBlock(stickyBody)?.text || "";
  return text.split("\n").map((l) => l.trim()).filter((l) => /^[-*•]\s/.test(l)).map(splitDecision).filter(Boolean);
}

/** Replaced and dropped decisions leave a visible trail rather than vanishing. */
function decisionAuditLines(stickyBody) {
  const text = decisionsBlock(stickyBody)?.text || "";
  return text.split("\n").filter((l) => /^~~(dropped|replaced)/.test(l.trim()));
}

function decisionLines(recorded, audit = []) {
  const lines = recorded.length ? recorded.map((d) => `- ${decisionText(d)}`) : [DECISIONS_EMPTY];
  return [...lines, ...audit];
}

/**
 * Merge incoming decision lines into the recorded ones. Additive: a write never removes
 * or rewrites a recorded decision. Returns what was added, what was a duplicate, what
 * conflicts with the record, what was malformed, and what runs past the word target.
 */
function mergeDecisions(existing, incoming) {
  const merged = existing.map((d) => ({ ...d }));
  const added = [], duplicates = [], conflicts = [], rejected = [], long = [];
  for (const raw of Array.isArray(incoming) ? incoming : []) {
    if (!String(raw || "").trim()) continue;
    const d = splitDecision(raw);
    if (!d) { rejected.push(String(raw).trim()); continue; }
    const hit = merged.find((m) => decisionKey(m.subject) === decisionKey(d.subject));
    if (hit) {
      if (norm(hit.decision) === norm(d.decision)) duplicates.push(d.subject);
      else conflicts.push({ subject: hit.subject, recorded: hit.decision, incoming: d.decision });
      continue;
    }
    merged.push(d);
    added.push(decisionText(d));
    if (decisionWords(d.decision) > DECISION_WORD_TARGET) long.push(`${d.subject} (${decisionWords(d.decision)} words)`);
  }
  return { merged, added, duplicates, conflicts, rejected, long };
}

/** The operator ask a conflict becomes. Opens with "Decide" so point 4 keeps it. */
function conflictAsk(c) {
  return `Decide "${c.subject}": keep "${c.recorded}" or change to "${c.incoming}"? Recommend keeping the recorded decision until you rule.`;
}

/** Rewrite ONE note's Decisions block under the sticky lock, leaving every other byte alone. */
function editDecisions({ sessionId = "", fn }) {
  const id = sessionId || currentSessionId();
  const path = stickyPathFor(id || "unknown");
  return withStickyLock(path, () => {
    let body = "";
    try { body = readFileSync(path, "utf8"); } catch { return { ok: false, error: `no session note at ${path} — write a report first`, path }; }
    const block = decisionsBlock(body);
    if (!block) return { ok: false, error: "the session note has no Decisions section yet — write a report first (writeSticky with `decided`)", path };
    const recorded = parseDecisions(body);
    const audit = decisionAuditLines(body);
    const r = fn({ recorded, audit });
    if (!r.ok) return { ok: false, error: r.error, path, recordedDecisions: recorded.map(decisionText) };
    const next = body.slice(0, block.start) + [DECISIONS_HEADING, ...decisionLines(r.recorded, r.audit), "", ""].join("\n") + body.slice(block.end);
    atomicWrite(path, next, "utf8");
    return { ok: true, path, ...r.result, recordedDecisions: r.recorded.map(decisionText) };
  });
}

function findDecision(recorded, subject) {
  const key = decisionKey(subject);
  if (!key) return -1;
  const exact = recorded.findIndex((d) => decisionKey(d.subject) === key);
  return exact !== -1 ? exact : recorded.findIndex((d) => decisionKey(d.subject).includes(key));
}

/**
 * Replace a recorded decision. This is how a conflict is RESOLVED, so it demands the
 * reason: the operator's own words that changed the ruling. An agent that prefers a
 * different design does not call this; it asks the operator first.
 */
export function updateDecision({ subject = "", decision = "", reason = "", sessionId = "", agent = "main" } = {}) {
  if (!String(reason).trim()) return { ok: false, error: "updateDecision requires a reason: quote the operator's words that changed this decision. Without them, ask the operator instead." };
  if (!String(decision).trim()) return { ok: false, error: "updateDecision requires the new decision text" };
  const out = editDecisions({
    sessionId,
    fn: ({ recorded, audit }) => {
      const i = findDecision(recorded, subject);
      if (i === -1) return { ok: false, error: `no recorded decision on "${subject}"` };
      const was = recorded[i].decision;
      recorded[i] = { subject: recorded[i].subject, decision: String(decision).trim() };
      const line = `~~replaced ${localDay()}: ${recorded[i].subject}: ${was} — ${String(reason).trim()}~~`;
      return { ok: true, recorded, audit: [...audit, line], result: { subject: recorded[i].subject, was, now: recorded[i].decision } };
    },
  });
  logWeaponCall({ weapon: "noteTaker", fn: "updateDecision", agent, input: { subject }, output: { ok: out.ok }, status: out.ok ? "ok" : "error" });
  return out;
}

/** Remove a recorded decision. Requires a reason and leaves a ~~dropped~~ audit line. */
export function dropDecision({ subject = "", reason = "", sessionId = "", agent = "main" } = {}) {
  if (!String(reason).trim()) return { ok: false, error: "dropDecision requires a reason: quote the operator's words that withdrew this decision." };
  const out = editDecisions({
    sessionId,
    fn: ({ recorded, audit }) => {
      const i = findDecision(recorded, subject);
      if (i === -1) return { ok: false, error: `no recorded decision on "${subject}"` };
      const [gone] = recorded.splice(i, 1);
      const line = `~~dropped ${localDay()}: ${decisionText(gone)} — ${String(reason).trim()}~~`;
      return { ok: true, recorded, audit: [...audit, line], result: { dropped: decisionText(gone) } };
    },
  });
  logWeaponCall({ weapon: "noteTaker", fn: "dropDecision", agent, input: { subject }, output: { ok: out.ok }, status: out.ok ? "ok" : "error" });
  return out;
}

/** Create the report placeholder once. */
export function initSticky({ sessionId = "", agent = "main" } = {}) {
  const id = sessionId || currentSessionId();
  if (!id) return { ok: true, created: false, path: "", reason: "no session id" };

  mkdirSync(STICKY_DIR, { recursive: true });
  const path = join(STICKY_DIR, `${id}.md`);
  if (existsSync(path)) return { ok: true, created: false, path, reason: "already exists" };

  const body = [
    "# Session note",
    "",
    "_No turn report written yet. The agent writes one here when it closes its first turn._",
    "",
  ].join("\n");
  atomicWrite(path, body, "utf8");

  logWeaponCall({ weapon: "noteTaker", fn: "initSticky", agent, input: { sessionId: id }, output: { path }, status: "ok" });
  return { ok: true, created: true, path };
}

/**
 * Read back the last report for a session — this is what makes point 4's
 * "not one item left behind" rule mechanical instead of a memory exercise.
 *
 * @param {{sessionId?: string, agent?: string}} opts
 */
/**
 * Everything the agent has SAID since the operator last spoke — the working, not the summary.
 *
 * Operator directive 2026-08-21: *"return all turns from the agent starting from the most recent
 * user message. Use the first 20 to 30 characters of the user message as a search key […] This
 * ensures that every detail following the user's last contribution is captured, including any
 * smaller turns or updates that happened before the session note was updated."*
 *
 * The note carries ONE report, written at the end of a turn. Everything the agent said along the
 * way — a correction, a finding, a question it answered itself, a caveat it raised and moved past —
 * exists only in the transcript. A reader with just the note sees the conclusion and none of the
 * reasoning, and cannot tell a smooth turn from one that went wrong twice and recovered.
 *
 * ── WHY A TEXT KEY AND NOT "THE LAST USER RECORD" ───────────────────────────────────────────────
 * Because a tool result is also `type:"user"`. In a working turn the operator speaks once and the
 * harness writes dozens of user-typed records around it, so cutting at the last user record would
 * return almost nothing — reliably, and while looking like it worked. Anchoring on the operator's
 * own words finds the real boundary, and the key is returned so the cut is auditable.
 *
 * Fails soft in every direction: a session with no transcript, an unreadable one, or a key that
 * matches nothing all answer with an empty list rather than throwing. This rides along on a read
 * that agents make constantly, and it must never be the reason one fails.
 */
function agentTurnsSince(sessionId, { key = "", limit = 40, keyChars = 24 } = {}) {
  const empty = { key: "", found: false, turns: [], count: 0, truncated: false, toolCalls: 0, transcriptPath: "" };
  try {
    const rec = resolveSession({ sessionId })[0];
    if (!rec?.transcriptPath || !rec.transcriptExists) return empty;
    const out = turnsSinceOperator({ path: rec.transcriptPath, key, limit, keyChars });
    return { ...out, transcriptPath: rec.transcriptPath };
  } catch {
    return empty;
  }
}

export function readSticky({ sessionId = "", path: explicitPath = "", agent = "main", since = "", turnLimit = 40 } = {}) {
  const id = sessionId || currentSessionId();
  // An explicit path is how the session client reads a thread homed outside this
  // checkout — see `stickyPathFrom`.
  const path = explicitPath || stickyPathFor(id || "unknown");
  let report = "";
  try { report = reportOnly(readFileSync(path, "utf8")); } catch { /* none yet */ }
  let modifiedAt = null;
  try { modifiedAt = statSync(path).mtime.toISOString(); } catch { /* none yet */ }

  // Pull point 4 out on its own — it is the part that must carry forward.
  // Either shape: the `## Things for you to decide/do` heading used since 2026-08-21, or the
  // old numbered point, because reports written before it are still on disk.
  const m = report.match(/(?:^##[ ]*Things for you to decide\/do[ ]*$|4\.\s\*\*Things for you to decide\/do:\*\*[ ]*)\n([\s\S]*)$/m);
  const openItems = m ? m[1].split("\n").filter((l) => l.trim().startsWith("- ")).map((l) => l.replace(/^\s*-\s*/, "").trim()) : [];

  // What the agent has said since the operator last spoke. The note is the summary; this is the
  // working that produced it, including the small turns that happened before the note was written.
  const agentTurns = agentTurnsSince(id, { key: since, limit: turnLimit });

  logWeaponCall({ weapon: "noteTaker", fn: "readSticky", agent, input: { sessionId: id }, output: { exists: !!report, openItems: openItems.length, agentTurns: agentTurns.count }, status: "ok" });
  return {
    ok: true, path, exists: !!report, report, association: associationFrom(report || ""), openItems, modifiedAt,
    recordedDecisions: parseDecisions(report).map(decisionText),
    turnsSinceOperator: agentTurns,
  };
}

function sleepMs(ms) {
  try { Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, Math.max(1, ms)); }
  catch { /* a runtime without SharedArrayBuffer: retry immediately rather than not at all */ }
}
/**
 * Every live thread, with everything needed to ADDRESS it.
 *
 * Since 2026-09-05 this reads the SESSION STORE plus each thread's own sticky. It
 * used to read the shared all-sessions note, which is gone; everything that note
 * carried (name, progress, goals, sticky path) is available from those two sources,
 * and two of them are now more accurate — the name is the store's CURRENT title
 * rather than the one frozen at the last write, and the sticky path is derived
 * from the thread's recorded home rather than read off a line only a report write
 * could refresh.
 *
 * Two rules are baked in here rather than left to callers:
 *
 * **`sref`, not session ids.** The desk hands the model a small ordinal the
 * operator can say out loud, and keeps the id in the harness. A model asked to
 * recall a UUID does not go blank — it emits a plausible one, and the write then
 * lands on a thread nobody named. The ordinal is assigned over ALPHABETICAL thread
 * name (numeric collation, case-insensitive) — the order the shared board used, kept
 * because the session store's own order is by last activity and shifts between
 * reads, which would make "the second one" mean a different thread mid-conversation.
 *
 * **Every OPEN thread is a row.** A thread that has not written a report yet is
 * still pending — with nothing written down, which the operator should hear as
 * exactly that. Such rows carry `reported:false` and are repeated in `unlisted`;
 * a row whose note is missing from disk has `stickyExists:false` and is named in
 * `missingSticky`. Nothing is filtered out silently — a desk that omits a thread
 * is worse than one that says it cannot read it.
 *
 * @param {{agent?: string}} opts
 */
export function pendingAcrossThreads({ agent = "main" } = {}) {
  const live = activeThreads({ agent });
  const ids = live.ok ? (live.ids || []) : [];

  const rows = ids.map((sessionId) => {
    const rec = live.byId?.[sessionId] || {};
    const name = rec.title || `session ${sessionId.split("-")[0]}`;
    // The thread's OWN home, never the reader's directory — see `stickyPathFrom`.
    const stickyPath = stickyPathFrom(rec.home, sessionId);
    let body = "";
    try { body = readFileSync(stickyPath, "utf8"); } catch { /* no note on disk */ }
    const stickyExists = !!body || (!!stickyPath && existsSync(stickyPath));
    const reported = /^# .+ — 4-point summary\s*$/m.test(body);

    // How far behind this row is. `generatedAt` is the READ time, so without this a
    // briefing assembled at 10:21 from a report written at 09:07 looks current.
    const updatedAt = (body.match(/^_updated (\d{4}-\d{2}-\d{2} \d{2}:\d{2})/m) || [, ""])[1];
    const activeMs = Number(rec.lastActivityAt || 0);
    const updatedMs = updatedAt ? new Date(updatedAt.replace(" ", "T")).getTime() : 0;
    const staleMinutes = (activeMs && updatedMs) ? Math.max(0, Math.round((activeMs - updatedMs) / 60000)) : 0;

    return {
      name,
      sessionId,
      progress: (body.match(/^Progress:\s*(.+?)\s*$/m) || [, "~0%"])[1].trim(),
      goals: parseObjectives(body).map((g) => ({ text: g.text, done: g.done })),
      updatedAt,
      // Minutes this thread worked on AFTER writing the report being read. Anything
      // above a few minutes means the goals and progress above are a past state.
      staleMinutes,
      stickyPath,
      stickyExists,
      reported,
    };
  });

  rows.sort((a, b) => a.name.localeCompare(b.name, undefined, { numeric: true, sensitivity: "base" }));
  const threads = rows.map((t, i) => ({ sref: i + 1, ...t }));
  const unlisted = threads
    .filter((t) => !t.reported)
    .map(({ sessionId, name, stickyPath, stickyExists }) => ({ sessionId, name, stickyPath, stickyExists }));

  logWeaponCall({ weapon: "noteTaker", fn: "pendingAcrossThreads", agent, input: {}, output: { threads: threads.length, unlisted: unlisted.length }, status: "ok" });
  return {
    ok: true, threads, count: threads.length,
    missingSticky: threads.filter((t) => !t.stickyExists).map((t) => t.name),
    // Open threads with no report yet — reported, never silently dropped.
    unlisted,
    // Kept for callers written against the shared-note era; a name is now always the
    // store's current title, so nothing can answer under a stale one.
    renamed: [],
    generatedAt: localStamp(),
  };
}

export const toc = {
  linkBoard: "Explicitly associate this session with a board item. Input {type: sticky or quest, target: UUID or [number] or unlink}.",
  setAssociation: "Bind the resolved GuildOS2 sticky or GuildOS3 quest to this session. {type: sticky or quest, id: UUID}. Only on explicit removal use {type, unlink:true}.",
  detectThread: "Resolve this session's THREAD NAME (the title the operator sees) from the desktop app's session store — the stable name for the sticky's title line. Input: {sessionId?}. Output: {ok, sessionId, threadName, cwd, detected}.",
  operatorPrompt: "Return the EXACT operator text NoteTaker grades point 1 against. Not always the newest message — mid-turn messages arrive as <system-reminder> and are stripped, so the gate stays pinned to the last between-turns message. Call this before quoting. Input: {sessionId?}. Output: {ok, prompt, transcriptPath}.",
  writeSticky: "Write the 4-point report to docs/session-stickies/<session-id>.md with this thread's goals in its Objectives block. Goals MERGE additively — a goal already tracked is never removed by a write, so omitting it cannot silently lose it. Self-grades with NoteTaker’s grader. Progress is counted by script, never passed in: completed objectives over total, printed as '67% (2 of 3 objectives completed)'. Prefix a goal with ✓ to tick it in the same write. `decided` holds the operator's rulings for the Decisions section, each as '<subject>: <decision>' (decision 15 words or fewer); they MERGE too: repeats are dropped, and a line that contradicts a recorded decision is kept out and raised to the operator in point 4. `decisions` is still point 4, the operator's action queue. Operator away (2026-12-17): when the operator's LAST message has one sentence containing both the words 'away' and 'endpoint', pass away:{endpoint}; pass each question you did not stop to ask in `assumptions` as '<question> | <what you assumed and why>'. Both are kept in the note's 'Assumptions made while you were away' section, and assumptions merge. Input: {sessionGoal, goals[], task, status, decided[], decisions[], threadName?, away?, assumptions[]?}. Output: {ok, threadName, stickyPath, stickyLink, goalCount, keptFromBefore, progress, objectives:{completed,total,percent}, openObjectives[], recordedDecisions[], decided:{added,duplicates,conflicts,rejected,long}, grade, report, writtenAt}. Paste `stickyLink` verbatim into your message text — its href is repo-relative, which is the only form the harness opens.",
  updateDecision: "Replace a recorded decision in the note's Decisions section. This resolves a conflict, so it REQUIRES a reason: the operator's words that changed the ruling. Leaves a ~~replaced~~ audit line. Input: {subject, decision, reason, sessionId?}. Output: {ok, subject, was, now, recordedDecisions[]}.",
  dropDecision: "Remove a recorded decision. REQUIRES a reason (the operator's words) and leaves a ~~dropped~~ audit line. Input: {subject, reason, sessionId?}. Output: {ok, dropped, recordedDecisions[]}.",
  completeGoal: "Tick a goal as achieved in this session's sticky Objectives block. It STAYS in the list with a ✓ — finishing is not dropping. Restates the Progress line from the new count. Input: {goal, sessionId?}. Output: {ok, completed, progress, remaining[]}.",
  dropGoal: "The ONLY way a goal leaves the sticky's Objectives block, and it REQUIRES a reason. Leaves a visible ~~dropped~~ audit line. Everything else is additive so this is the single place a goal can be lost. Input: {goal, reason, sessionId?}. Output: {ok, dropped, reason, remaining[]}.",
  readSticky: "Read the session report, association, recorded decisions and outstanding items.",
  pendingAcrossThreads:
    "Every OPEN Claude Code thread (from the desktop session store) with everything needed to address it, read from its own session sticky: {sref, name, progress, goals[], sessionId, stickyPath, stickyExists, reported, updatedAt, staleMinutes}. `sref` is a small ordinal the operator can say aloud — session ids stay in the harness, because a model asked to recall one emits a plausible wrong id rather than going blank. stickyPath is derived from the thread's recorded home, so a thread homed outside canonical workstation is still findable. Threads with no report yet are repeated in unlisted. Input: {}. Output: {ok, threads[], count, missingSticky[], unlisted[], generatedAt}.",
};

// writeTurnReport — alias for writeSticky (2026-09-04). Dispatched leaves reach for the NAME the
// skill book's procedure carries ("writeTurnReport") and call it as a weapon action; three sessions
// on quest 2e91c490 burned tool calls on "Unknown action" / "Unknown skill book" and gave up on
// their sticky. The name a worker reaches for should work; same contract, same result.
export function writeTurnReport(input = {}) {
  return writeSticky(input);
}
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/weapon/NoteTaker/board.mjs -->
```js
import { readFileSync } from "node:fs";
import { parseEnv } from "node:util";
import { boardUUID, setAssociation } from "./index.js";

function setting(name) {
  if (process.env[name]) return process.env[name];
  try { return parseEnv(readFileSync(new URL("../../../.env.local", import.meta.url), "utf8"))[name]; }
  catch { return ""; }
}

async function json(url, options) {
  const response = await fetch(url, { ...options, redirect: "error" });
  if (!response.ok) throw Error("Board HTTP " + response.status);
  return response.json();
}

async function sticky({ id, number }, signal) {
  const key = setting("GUILDOS2_API_KEY");
  if (!key) throw Error("Missing board access");
  const opts = { headers: { Authorization: "Bearer " + key }, signal };
  const url = new URL("/api/drawing-board", setting("GUILDOS2_URL")).href;
  if (id) return (await json(url + "/" + id, opts)).sticky;
  const hits = [];
  for (let offset = 0; ; ) {
    const page = await json(url + "?limit=100&offset=" + offset, opts);
    hits.push(...page.stickies.filter(s => s.sticky_type === "note" &&
      s.title?.trim().startsWith("[" + number + "]")));
    if (page.next_offset == null) break;
    if (!(Number(page.next_offset) > offset)) throw Error("Invalid board page");
    offset = Number(page.next_offset);
  }
  return hits.length === 1 ? hits[0] : null;
}

async function quest({ id, number }, signal) {
  const origin = new URL(setting("GUILDOS3_URL") || "http://localhost:4137").origin;
  const home = await fetch(origin, { signal, redirect: "error" });
  await home.body?.cancel();
  const cookie = home.headers.getSetCookie().find(c => c.startsWith("g3local="))?.split(";")[0];
  if (!cookie) throw Error("Missing GuildOS3 session");
  const result = await json(origin + "/api", {
    signal, method: "POST", headers: { cookie, "x-guild-request": "local", "content-type": "application/json" },
    body: JSON.stringify({ op: "readQuest", input: id ? { questId: "q-" + id } : { number } }),
  });
  return result.quest;
}

export async function readBoard(ref) {
  if (!["sticky", "quest"].includes(ref.type) ||
      !(ref.id ? boardUUID.test(ref.id) : /^\d+(?:\.\d+)?$/.test(ref.number))) throw Error("Invalid board reference");
  const signal = AbortSignal.timeout(3500);
  const row = await (ref.type === "sticky" ? sticky : quest)(ref, signal);
  if (!row || row.deleted_at || (ref.type === "sticky" && row.sticky_type && row.sticky_type !== "note")) return null;
  const id = (ref.type === "quest" ? row?.id?.replace(/^q-/, "") : row?.id)?.toLowerCase();
  if (!boardUUID.test(id) || (ref.id && ref.id !== id)) return null;
  return { ...row, id };
}


export async function linkBoard({ sessionId, type, target }, lookup = readBoard) {
  if (!["sticky", "quest"].includes(type)) throw Error("Expected sticky or quest");
  const token = String(target || "").trim().toLowerCase();
  if (token === "unlink") return setAssociation({ sessionId, type, unlink: true });
  const id = type === "quest" ? token.replace(/^q-/, "") : token;
  if (boardUUID.test(id)) return setAssociation({ sessionId, type, id });
  const number = /^\[(\d+(?:\.\d+)?)\]$/.exec(token)?.[1];
  if (!number) throw Error("Expected UUID, [number] or unlink");
  const row = await lookup({ type, number });
  if (!row) throw Error("No unique UUID for this board number");
  return setAssociation({ sessionId, type, id: row.id });
}
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/weapon/NoteTaker/awayMode.mjs -->
```js
// Operator-away rule (operator ruling 2026-12-17).
//
// While the operator is away with a stated endpoint, the agent drives to that endpoint and does
// not stop to ask clarification questions. Each question it would have asked is written to the
// session note with the recommendation it proceeded on, so the operator can review the
// assumptions on return.
//
// The trigger is decided by script (operator ruling, same day): the operator's most recent
// message must hold one sentence containing both the word "away" and the word "endpoint". An
// earlier message does not count. Once the operator writes again (a new turn or a mid-turn
// message) without such a sentence, they are back and the rule is off. No agent action ends it.
//
// The block lives after "Things for you to decide/do", so its lines never count as decide items:
//
//   ## Assumptions made while you were away
//   Endpoint: <endpoint> _(away since 2026-12-17 13:40)_
//   - Q: <question> — Assumed: <recommendation acted on>

export const AWAY_HEADING = "## Assumptions made while you were away";
const norm = (t) => String(t || "").toLowerCase().replace(/[^a-z0-9]+/g, " ").trim();

/**
 * The sentence in the operator's LAST message that declares away mode, or "". Pass that message
 * alone (reportGate lastOperatorMessage). The harness wraps a mid-turn message in its own
 * sentences; those are removed, and anything before the wrapper is an earlier message.
 */
export function awayDeclaration(lastMessage) {
  const last = String(lastMessage || "")
    .split(/The user sent a new message while you were working:/i).pop()
    .replace(/This is how Claude Code surfaces messages the user sends mid-turn[\s\S]*$/i, "");
  for (const s of last.split(/(?<=[.!?])\s+|\n+/)) {
    if (/\baway\b/i.test(s) && /\bendpoints?\b/i.test(s)) return s.trim();
  }
  return "";
}

/** Away mode applies only while the operator's latest message declares it. */
export function awayActive(lastMessage) {
  return Boolean(awayDeclaration(lastMessage));
}

/** @returns {{endpoint:string, since:string, assumptions:string[]}|null} */
export function awayFromNote(note) {
  const body = String(note || "");
  const at = body.lastIndexOf(AWAY_HEADING);
  if (at === -1) return null;
  const after = body.slice(at + AWAY_HEADING.length);
  const end = after.search(/\n## /);
  const lines = (end === -1 ? after : after.slice(0, end)).split(/\r?\n/).map((l) => l.trim()).filter(Boolean);
  const head = lines.find((l) => /^Endpoint:/i.test(l)) || "";
  const endpoint = head.replace(/^Endpoint:\s*/i, "").replace(/_\(away since[^)]*\)_/i, "").trim();
  return {
    endpoint: endpoint === "(not recorded)" ? "" : endpoint,
    since: head.match(/_\(away since\s+([^)]+)\)_/i)?.[1] || "",
    assumptions: lines.filter((l) => l.startsWith("- ")).map((l) => l.slice(2).trim()),
  };
}

/** One assumption line from "question | assumption" or {question, assumption}. */
export function assumptionLine(item) {
  const [q, ...rest] = typeof item === "string" ? item.split("|") : [item?.question, item?.assumption];
  const question = String(q || "").trim(), assumed = rest.join("|").trim();
  if (!question || !assumed) return "";
  return `Q: ${question} — Assumed: ${assumed}`;
}

/** Union by question, so a later write never loses an assumption already recorded. */
export function mergeAssumptions(existing = [], incoming = []) {
  const keyOf = (l) => norm(String(l).split("— Assumed:")[0]);
  const out = [...existing];
  const rejected = [];
  for (const item of incoming) {
    const line = assumptionLine(item);
    if (!line) { rejected.push(item); continue; }
    const i = out.findIndex((l) => keyOf(l) === keyOf(line));
    if (i === -1) out.push(line); else out[i] = line;
  }
  return { merged: out, rejected };
}

/** The block's lines, or [] when the note carries no away record. */
export function renderAwayBlock(away) {
  if (!away?.endpoint && !away?.assumptions?.length) return [];
  const stamp = away.since ? ` _(away since ${away.since})_` : "";
  return [
    AWAY_HEADING,
    `Endpoint: ${away.endpoint || "(not recorded)"}${stamp}`,
    ...(away.assumptions || []).map((l) => `- ${l}`),
    "",
  ];
}
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/weapon/NoteTaker/objectiveScore.mjs -->
```js
// Session progress, counted by script from the session note's `## Objectives` block
// (operator ruling 2026-11-05). The agent no longer assigns its own percentage: the score is
// completed objectives over total objectives, and the Progress line prints both numbers so the
// reader can check the percentage against them.
//
// An objective is a numbered line in the block. Completed = ticked and struck through
// ("1. ✓ ~~text~~"). A dropped objective ("~~dropped <date>: …~~") is an audit line, not a
// numbered one, so it leaves both counts.

const HEADING = "## Objectives";
const LEGACY_HEADING = "**Objectives:**";
const REPORT_POINT_RE = /^(?:##\s*)?\*{0,2}(Task|User message|Status|Decisions|What's done|Things for you to decide\/do)/i;

/** The objectives in a session note: [{text, done}]. Mirrors noteTaker's parseObjectives. */
export function objectivesFromNote(note) {
  const body = String(note || "");
  let start = body.indexOf(HEADING);
  let headLen = HEADING.length;
  if (start === -1) { start = body.indexOf(LEGACY_HEADING); headLen = LEGACY_HEADING.length; }
  if (start === -1) return [];
  const after = body.slice(start + headLen);
  const endRel = after.search(/\n## |\n\s*1\.\s+\*\*Task/);
  const block = endRel === -1 ? after : after.slice(0, endRel + 1);
  return [...block.matchAll(/^\s*\d+\.\s+(.*)$/gm)]
    .map((m) => m[1].trim())
    .filter((t) => t && !/^\(no goals listed/.test(t) && !REPORT_POINT_RE.test(t))
    .map((t) => ({ done: t.startsWith("✓"), text: t.replace(/^✓\s*/, "").replace(/^~~([\s\S]*)~~$/, "$1").trim() }))
    .filter((g) => g.text);
}

/**
 * @param {{done:boolean}[]} goals
 * @returns {{completed:number, total:number, percent:number}} percent is floored, so it reads
 *   100 only when every objective is completed; no objectives scores 0.
 */
export function scoreGoals(goals = []) {
  const total = goals.length;
  const completed = goals.filter((g) => g.done).length;
  return { completed, total, percent: total ? Math.floor((completed / total) * 100) : 0 };
}

/** The text after "Progress: " in the note. The percentage and the two counts come from one score. */
export function progressText(goals = []) {
  const s = scoreGoals(goals);
  if (!s.total) return "0% (no objectives listed)";
  return `${s.percent}% (${s.completed} of ${s.total} objectives completed)`;
}

/** Replace the note's Progress line with the scripted one. Returns the note unchanged when it has none. */
export function withScriptedProgress(note, goals = objectivesFromNote(note)) {
  return String(note || "").replace(/^Progress:.*$/m, `Progress: ${progressText(goals)}`);
}
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/weapon/NoteTaker/operatorText.mjs -->
```js
import { readFileSync } from "node:fs";

function lastExchange(transcriptPath, closingText = "") {
  const raw = readFileSync(transcriptPath, "utf8");
  const lines = raw.split(/\r?\n/).filter(Boolean);
  let text = closingText;
  let prompt = "";
  let promptIdx = -1;
  for (let i = lines.length - 1; i >= 0; i--) {
    let rec;
    try {
      rec = JSON.parse(lines[i]);
    } catch {
      continue;
    }
    const role = rec?.message?.role || rec?.role;
    const content = rec?.message?.content;
    const flat = Array.isArray(content)
      ? content.map((c) => (typeof c?.text === "string" ? c.text : "")).join("\n")
      : typeof content === "string"
        ? content
        : "";
    if (!flat) continue;
    if (role === "assistant" && !text) text = flat;
    else if (role === "user" && text && !prompt) {
      // Only a GENUINE human turn counts as the operator's words. Without this filter the
      // refuse->re-emit loop is unwinnable: the hook's own "Stop hook feedback" is appended as a
      // user-role record, so on the second pass `prompt` becomes the HOOK'S text and the verbatim
      // check compares the agent's quote of the operator against the gate's own complaint. Every
      // quote then fails, no matter how correct, until the refusal budget runs out. Mirrors the
      // filtering currentTurnKey() in stop-gate.mjs already does for the same reason.
      if (rec.isMeta) continue;        // injected meta (e.g. "Stop hook feedback:")
      if (rec.toolUseResult) continue; // tool_result echoed as a user message
      if (Array.isArray(content) && content.length && content.every((x) => x?.type === "tool_result")) continue;
      // A record that is ENTIRELY harness furniture is not the operator speaking, so keep
      // walking rather than stopping on it. Two of these sit between the agent and the last
      // human words on a slash-command turn: the `<local-command-stdout>` echo of the command,
      // and any `<task-notification>` from a background job that finished. Both are user-role,
      // neither is `isMeta` or a tool result, so every filter above lets them through — and the
      // walk then reported a background-job failure notice as "what the operator asked for".
      // Measured 2026-08-21: point 1 of the report quoted a task notification back at the
      // operator, and the verbatim check passed on it, which is worse than failing.
      if (!operatorWordsOnly(flat)) continue;
      prompt = flat;
      promptIdx = i;
      break;
    }
  }
  return { text, prompt, midTurn: queuedCommandsAfter(lines, promptIdx) };
}

/**
 * Messages the operator sent WHILE the agent was working, for the current turn.
 *
 * These are not user-role records. The harness stores them as
 * `type:"attachment"` with `attachment.type === "queued_command"`, so every
 * role-based walk misses them entirely.
 *
 * Consequence before this existed (2026-08-20, cost several refusals): on a turn
 * where the operator redirected mid-flight, point 1 could only pass by quoting
 * their PREVIOUS between-turns message. Quoting what they had just said scored
 * zero spans — the gate was grading against words it could not see, and the
 * correct-looking report was the one that ignored the newest instruction.
 *
 * Everything after the turn's opening user record belongs to this turn.
 */

/**
 * `attachment.prompt` is a PLAIN STRING on claude-desktop 2.1.234, not the
 * content-block array this originally assumed (verified against a live record,
 * 2026-08-20). The array-only version called `.filter` on a string, threw
 * TypeError, and — because `operatorTurnText` wraps the walk in a try/catch that
 * returns "" — took the WHOLE haystack down with it, opening message included.
 * An empty haystack then hits reportGrader's `hayWords === 0` fail-open, so
 * point 1 stopped being graded at all on exactly the turns this code was added
 * to cover. Accept both shapes; never assume one.
 */
function promptText(prompt) {
  if (typeof prompt === "string") return prompt.trim();
  if (Array.isArray(prompt)) {
    return prompt
      .filter((b) => b?.type === "text" && typeof b.text === "string")
      .map((b) => b.text)
      .join("\n")
      .trim();
  }
  return "";
}

/** Human-sent `queued_command` records at or after `startIdx`. */
function queuedCommandRecords(lines, startIdx) {
  const out = [];
  for (let i = Math.max(0, startIdx) + 1; i < lines.length; i++) {
    let rec;
    try { rec = JSON.parse(lines[i]); } catch { continue; }
    if (rec?.attachment?.type !== "queued_command") continue;
    // Only the operator's own words. A non-human origin is some other agent's
    // injection and must not be gradeable as "what the operator said".
    const kind = rec.attachment?.origin?.kind;
    if (kind && kind !== "human") continue;
    out.push(rec);
  }
  return out;
}

function queuedCommandsAfter(lines, startIdx) {
  return queuedCommandRecords(lines, startIdx)
    .map((rec) => promptText(rec.attachment.prompt))
    .filter(Boolean);
}

/**
 * The FULL text the operator contributed this turn: the opening message plus
 * anything they sent mid-flight. This is the haystack point 1 is graded against,
 * so quoting any of it is valid.
 */
export function operatorTurnText(transcriptPath, closingText = "") {
  try {
    const { prompt, midTurn } = lastExchange(transcriptPath, closingText);
    // Mid-turn records get the same stripping as the opening message: a background-task
    // <task-notification> arrives mid-turn, and left in the haystack it raised the span floor to 4
    // words so a verbatim 3-word quote ("yes, publish GTM") matched 0/0 spans (2026-09-30).
    return [operatorWordsOnly(prompt), ...midTurn.map((m) => operatorWordsOnly(m))].filter(Boolean).join("\n\n").trim();
  } catch {
    return "";
  }
}

/**
 * The operator's most recent message alone: the last mid-turn message when there is one, else
 * the turn's opening message. The operator-away rule (awayMode.mjs) reads only this.
 */
export function lastOperatorMessage(transcriptPath, closingText = "") {
  try {
    const { prompt, midTurn } = lastExchange(transcriptPath, closingText);
    return [prompt, ...midTurn].map((m) => operatorWordsOnly(m)).filter(Boolean).pop() || "";
  } catch {
    return "";
  }
}

// Hook-injected blocks and system reminders are not the operator's words — a verbatim
// comparison against them would be meaningless, so strip them before grading point 1.
// Harness CONFIG commands whose argument is a setting value, not an instruction. `/goal <what
// I want>` is the operator speaking; `/model claude-opus-5` is them turning a knob, and its
// argument is a model id. Unwrapping that argument (below) made it the graded haystack, so
// point 1 could only pass by quoting "claude-opus-5" back at the operator while the real
// standing instruction sat one record earlier, unquotable. Observed 2026-09-05 on the LifeSci
// chaperone thread: the turn after `/model`, every correct report failed `p1Fidelity`. Same
// unwinnable-loop class as the `/goal` empty-haystack bug, opposite cause — there the haystack
// was empty and failed open, here it is 3 words long and fails closed.
const CONFIG_COMMANDS = new Set([
  "model", "config", "fast", "clear", "compact", "cost", "status", "doctor",
  "permissions", "terminal-setup", "vim", "theme", "login", "logout", "resume",
  "help", "exit", "quit", "hooks", "mcp", "ide", "memory", "output-style",
]);

function isConfigCommandRecord(prompt) {
  const name = String(prompt).match(/<command-name>\s*\/?([a-z0-9-]+)\s*<\/command-name>/i)?.[1];
  return !!name && CONFIG_COMMANDS.has(name.toLowerCase());
}

function operatorWordsOnly(prompt) {
  // A config command is harness furniture: drop the whole record so the walk keeps going back
  // to the last thing the operator actually asked for.
  if (isConfigCommandRecord(prompt)) return "";
  // The harness echoes "Tool loaded." as a user-role record after a deferred-tool load.
  if (/^\s*Tool loaded\.\s*$/.test(String(prompt))) return "";
  // A Skill tool call expands the skill body into a user-role record; the operator's words
  // sit in the record before it.
  if (/^\s*Base directory for this skill:/.test(String(prompt))) return "";
  const words = String(prompt)
    .replace(/<sage-[\s\S]*?<\/sage-[a-zA-Z]+>/g, "")
    // Tags may carry attributes on BOTH ends: subagent hand-backs arrive as
    // <system-reminder id="…">…</system-reminder id="…">, and the attribute-less pattern let one
    // stand in as the operator's newest words (2026-10-30).
    .replace(/<system-reminder\b[^>]*>[\s\S]*?<\/system-reminder\b[^>]*>/g, "")
    .replace(/<task-notification\b[^>]*>[\s\S]*?<\/task-notification\b[^>]*>/g, "")
    // The desktop app's own notices (side sessions finished, CI events) are user-role records the
    // operator never typed; one was graded as "what the operator asked for" on 2026-11-06.
    .replace(/<(side-sessions-event|ci-monitor-event)\b[^>]*>[\s\S]*?<\/\1>/g, "")
    .replace(/<local-command-[\s\S]*?<\/local-command-[a-z]+>/g, "")
    // A SLASH COMMAND still carries the operator's own words, and they are all in
    // `<command-args>`. `/goal <what I want>` is the operator typing an instruction; only the
    // delivery differs from typing it into chat. Dropping the whole record — or keeping the
    // `<command-name>` and `<command-message>` scaffolding around it — both fail point 1: the
    // first leaves nothing to quote, the second makes the agent quote XML at them. So the args
    // are UNWRAPPED to their inner text and the scaffolding is removed.
    .replace(/<command-args>([\s\S]*?)<\/command-args>/g, "$1")
    .replace(/<command-name>[\s\S]*?<\/command-name>/g, "")
    .replace(/<command-message>[\s\S]*?<\/command-message>/g, "")
    .trim();
  // The skill body can also ride in a record that opens with tool results and a system reminder,
  // so the check above misses it; test again once that furniture is stripped (2026-10-30).
  return /^Base directory for this skill:/.test(words) ? "" : words;
}
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/weapon/NoteTaker/reportGrader.mjs -->
```js
// reportGrader — mechanical compliance scorer for the questReport 4-point BLUF.
//
// WHY THIS EXISTS: the 4-point report was enforced only by prose instruction, so four
// captain threads each invented their own shape (2026-08-18). Prose that is merely
// described drifts; prose that is CHECKED does not. This module is the single
// implementation of "is a report compliant", used by two callers:
//   1. the report-compliance experiment (grade a spawned agent's output), and
//   2. the Stop hook's L3 validation (grade the model's own closing message).
// Keeping one implementation means the experiment measures exactly what the gate enforces.
//
// Pure string checks — no LLM, no network, deterministic. A grader that needed a model
// to score it could not run inside a hook.

const norm = (s) => String(s).replace(/\s+/g, " ").trim().toLowerCase();

// Pull the body of numbered point N out of a report (up to point N+1, a code fence, or the
// end). Line-based on purpose: a regex with `$` under the `m` flag stops at end-of-LINE, which
// silently truncated every multi-line point to its first line.
/**
 * ── READING A REPORT SECTION, IN EITHER SHAPE ───────────────────────────────────────
 *
 * Some reports written on 2026-08-21 used `## ` headings to avoid Markdown continuing an
 * objectives list. Keep reading that shape for backward-compatible extraction, but the declared
 * report contract is four NUMBERED points. `gradeReport` therefore checks the numbered anchors
 * separately below; a legacy file remains readable without being certified as current output.
 *
 * BOTH shapes are accepted, because reports written before that change are still on disk and other
 * live sessions may write one at any moment. A grader that only knew the new shape would fail every
 * one of them and read as a broken gate rather than an old file.
 *
 * Scanned with plain string operations rather than a built regex: the names contain `/` and `'`,
 * and every previous attempt to escape them through a shell mangled the pattern silently.
 */
const POINT_NAMES = [
  ["User message", "Task"],          // 1 — renamed 2026-08-21; it holds the operator's own words
  ["Status"],                        // 2
  ["Decisions", "What's done"],      // 3 — Decisions since 2026-12-07; the old name is read, not certified
  ["Things for you to decide/do"],   // 4
];

/** The section name a line opens, or "" — `## Name`, or the legacy `1. **Name:**`. */
function headingOf(line) {
  const t = String(line).trim();
  if (t.startsWith("## ")) return t.slice(3).replace(/[:*]+$/, "").trim();
  const dot = t.indexOf(". ");
  if (dot > 0 && dot <= 2 && t.slice(dot + 2).startsWith("**")) {
    const inner = t.slice(dot + 4);
    const close = inner.indexOf("**");
    if (close > 0) return inner.slice(0, close).replace(/:+$/, "").trim();
  }
  return "";
}

function startIndexOf(lines, n) {
  const names = (POINT_NAMES[n - 1] || []).map((x) => x.toLowerCase());
  for (let k = 0; k < lines.length; k++) {
    const h = headingOf(lines[k]).toLowerCase();
    if (h && names.includes(h)) return k;
  }
  return -1;
}

function peerHeadingStartIndexOf(lines, n) {
  const names = (POINT_NAMES[n - 1] || []).map((x) => x.toLowerCase());
  for (let k = 0; k < lines.length; k++) {
    const t = String(lines[k]).trim();
    if (!t.startsWith("## ")) continue;
    const h = headingOf(t).toLowerCase();
    if (h && names.includes(h)) return k;
  }
  return -1;
}

export function section(report, n) {
  const lines = String(report).split("\n");
  const i = startIndexOf(lines, n);
  if (i === -1) return "";
  // The legacy shape put the text ON the heading line (`2. **Status:** running`), so whatever
  // follows the label is kept. The heading shape leaves it empty, which costs nothing.
  const first = lines[i].trim();
  const after = first.startsWith("## ") ? "" : first.slice(first.indexOf("**", first.indexOf("**") + 2) + 2).replace(/^:/, "").trim();
  const out = after ? [after] : [];
  for (let j = i + 1; j < lines.length; j++) {
    if (headingOf(lines[j])) break;
    if (lines[j].trim().startsWith("```")) break;
    out.push(lines[j]);
  }
  return out.join("\n").trim();
}

function bulletsOf(text) {
  return text
    .split("\n")
    .map((l) => l.trim())
    .filter((l) => /^[-*•|]/.test(l) && !/^\|?\s*-{3,}/.test(l));
}

function wordCount(bullet) {
  return bullet
    .replace(/^[-*•]\s*/, "")
    .replace(/\*\*[^*]*\*\*:?/g, "") // a leading **Label:** is structure, not prose
    .replace(/\|/g, " ") // table pipes are column separators, not words — the operator's
    // rule is "<10 words per ROW", so a table row is a legitimate form of a row.
    .replace(/[*`\[\]()]/g, "")
    .split(/\s+/)
    .filter(Boolean).length;
}


// 2026-11-03: "Rerun the script as admin" was dropped too, so any verb may take a re- prefix.
// 2026-10-01: the list lacked push/move/enable/renew/swap/pause/launch and their kin, so
// "Push GuildOS2 main" and "Move functions to pdx1" were silently dropped from point 4 and
// six threads' notes read "no actions needed" while their chats held real pushes.
const ACTION_VERBS =
  /^(?:please\s+)?(?:re-?)?(?:accept|activate|add|allow|answer|apply|approve|archive|ask|assign|authorize|block|buy|call|cancel|check|choose|clarify|click|close|commit|complete|confirm|connect|contact|continue|create|decide|define|delete|deploy|disable|downgrade|edit|email|enable|enter|fill|finish|fix|flip|forward|fund|get|give|grant|hold|import|install|invite|keep|launch|lower|make|merge|move|open|paste|pause|pay|pick|prioritize|proceed|promote|provide|publish|purchase|push|raise|rank|ratify|register|reject|release|remove|renew|reply|respond|restore|resume|retry|revert|review|revoke|roll|rotate|run|schedule|select|send|set|settle|share|sign|specify|start|stop|swap|switch|tell|test|try|turn|unblock|update|upgrade|upload|verify|write)\b/i;
const ACTION_NOUN_REQUEST =
  /^(?:(?:your|operator)\s+)?(?:approval|authorization|choice|confirmation|decision|feedback|input|review)\s+(?:(?:is|are)\s+)?(?:needed|required|requested)\b/i;
const ACTION_NEED = /^(?:awaiting|need|needs|require|requires)\s+(?:your|operator)\b/i;
// A short scope label in front of the request ("cjgeo2: push all 10 commits",
// "**Bing:** run now on both checks") is structure, not content. Without stripping it,
// every labelled request failed the verb test and vanished from point 4.
const LEADING_LABEL = /^(?:\*\*[^*]{1,40}\*\*:?|[^:\s][^:]{0,39}:)\s+/;

const matchesRequest = (text) =>
  /\?\s*$/.test(text) || ACTION_VERBS.test(text) || ACTION_NOUN_REQUEST.test(text) || ACTION_NEED.test(text);

/**
 * Point 4 is an operator queue, not a facts bucket. This intentionally recognizes
 * requests, questions and explicit "X needed" phrases; it does not attempt to turn a
 * factual sentence into an instruction on the caller's behalf.
 */
export function isActionableOperatorItem(value) {
  const text = String(value || "")
    .trim()
    .replace(/\*\*/g, "") // bold is emphasis, never content; left in, "**Label:**" lost its first "*" to the bullet strip below
    .replace(/^[-*•]\s*/, "")
    .replace(/^\[[ xX]\]\s*/, "");
  if (!text) return false;
  if (/^no actions needed\.$/i.test(text)) return false;
  if (matchesRequest(text)) return true;
  // An item that names an open objective by number and carries a recommendation is the
  // operator's queue by construction (Stop judge, 2026-11-05), whatever verb it opens with.
  if (/^#\s*\d+/.test(text) && /recommend/i.test(text)) return true;
  const unlabelled = text.replace(LEADING_LABEL, "");
  return unlabelled !== text && matchesRequest(unlabelled);
}

// Content-word overlap between the operator's instruction and point 1. A verbatim quote
// scores 100%; a faithful one-liner scores high; an AI re-theming scores low.
const STOPWORDS = new Set(
  "the a an of to and for in on with your you it is are be this that these those from as at by or if then them they we our i so do does done can will would should not no yes just also more most than into out up down when what which who how why all any each".split(
    " "
  )
);
export function promptFidelity(prompt, point1) {
  const words = norm(prompt)
    .replace(/[^a-z0-9 ]/g, " ")
    .split(/\s+/)
    .filter((w) => w.length > 3 && !STOPWORDS.has(w));
  const uniq = [...new Set(words)];
  if (!uniq.length) return { pct: 100, hit: 0, total: 0 };
  const hay = norm(point1);
  const hit = uniq.filter((w) => hay.includes(w)).length;
  return { pct: Math.round((hit / uniq.length) * 100), hit, total: uniq.length };
}

// VERBATIM check — the correct definition, and the one that replaced coverage as the gate.
// Coverage (does point 1 contain enough of the prompt's words?) PUNISHES the elision rule the
// template itself prescribes: an agent that correctly quotes the first and last sentence with
// `[…N words elided]` scores low on coverage while being exactly right. What "verbatim" actually
// asserts is PRECISION: every span the agent presents as a quote must really appear in the
// operator's message. Paraphrase fails this; correct elision passes it.
export function verbatimSpans(prompt, point1) {
  const hayNorm = norm(prompt).replace(/[^a-z0-9 ]/g, " ").replace(/\s+/g, " ");
  // Prefer blockquote lines; fall back to the whole point when the agent skipped the `>` marker.
  const quoted = point1
    .split("\n")
    .filter((l) => /^\s*>/.test(l))
    .map((l) => l.replace(/^\s*>\s?/, ""))
    .join(" ");
  const raw = quoted.trim() || point1;
  // Elision markers are legal separators, not content — split on them and check each side.
  // Elision markers vary in the wild — agents write […89 words elided], […~90 words elided],
  // [...N words elided], or a bare ellipsis. Match permissively: any bracketed span mentioning
  // "elided", plus bare ellipses. A too-strict marker regex silently fails a COMPLIANT report,
  // which is the worst failure mode a grader has (it drives the next tuning round backwards).
  // The 4-word floor exists to ignore fragments too short to judge — but it must never exceed the
  // operator's OWN message. A prompt like "dailies step 1" is 3 words, so a perfect verbatim quote
  // produced zero spans and the gate refused every re-emit until the budget ran out (2026-08-19).
  // Floor the minimum at the prompt's own length so short prompts stay winnable.
  const hayWords = hayNorm.split(" ").filter(Boolean).length;
  // EMPTY HAYSTACK => NOTHING TO VERIFY AGAINST, so the check cannot be meaningfully
  // failed and must not refuse. operatorWordsOnly() strips hook blocks, system reminders
  // and <local-command-…> wrappers; a slash-command turn such as `/goal` is stored as a
  // record consisting ENTIRELY of <local-command-stdout>…</local-command-stdout>, so the
  // haystack strips to "". With no words to match, every span scores 0 and an empty
  // blockquote scores 0 spans — both branches return ok:false, so the gate refuses every
  // re-emit until the budget runs out no matter how correct the report is (2026-08-19,
  // observed on a `/goal` turn). Same unwinnable-loop class as the isMeta bug recorded in
  // reportGate.mjs, different cause. Fail OPEN, matching reportGateCheck's own catch.
  if (hayWords === 0) return { ok: true, spans: 0, matched: 0, usedBlockquote: true };
  const minSpanWords = Math.max(1, Math.min(4, hayWords));
  const spans = raw
    .split(/\[[^\]]*elid\w*[^\]]*\]|\[\s*\.{3}\s*\]|…/i)
    .map((s) => norm(s).replace(/[^a-z0-9 ]/g, " ").replace(/\s+/g, " ").trim())
    .filter((s) => s.split(" ").filter(Boolean).length >= minSpanWords);
  if (!spans.length) return { ok: false, spans: 0, matched: 0, usedBlockquote: !!quoted.trim() };
  const matched = spans.filter((s) => hayNorm.includes(s)).length;
  return {
    ok: matched === spans.length,
    spans: spans.length,
    matched,
    usedBlockquote: !!quoted.trim(),
  };
}

/**
 * One fix instruction per failed check, built from `checks`. Shared by the Stop gate and
 * noteTaker.writeSticky so a writer learns the exact repair on its first write instead of
 * retrying against a bare key (quest 2f731304: three leaves spent 1-3 retries each on p3Concise).
 */
export const GRADE_HINTS = {
  goalHeader: () => "add the `Session goal:` header line",
  progressLine: () => "add the `Progress: ~N%` line",
  h1Task: () => "Task must be the peer heading `## Task`",
  h2Status: () => "Status must be the peer heading `## Status`",
  h3Decisions: () => "the third section must be the peer heading `## Decisions` (it replaced `## What's done` on 2026-12-07)",
  h4Pending: () => "Things to do must be the peer heading `## Things for you to decide/do`",
  p1Fidelity: (c) =>
    `point 1 must QUOTE the operator VERBATIM in a > blockquote — matched ${c.p1SpansMatched} spans (paraphrase fails this)`,
  p3Format: (c) =>
    `Decisions has ${c.p3MalformedCount} line(s) not shaped \`- <subject>: <decision>\`: ${(c.p3Malformed || []).join("; ")}`,
  p3NoProse: (c) =>
    `Decisions carries ${c.p3ProseLines} prose paragraph(s) — move analysis ABOVE the report`,
  p4Present: () => "point 4 is empty",
  p4Actionable: (c) => c.p4NonActionableCount
    ? `point 4 has ${c.p4NonActionableCount} factual/non-actionable bullet(s); keep only operator actions`
    : 'point 4 needs actionable bullets or exactly "no actions needed."',
  verdict: () => "no verdict block found",
};

/**
 * Grade one report.
 * @param {{report: string, prompt?: string, maxWordsPerBullet?: number, minFidelityPct?: number}} args
 * @returns {{pass: boolean, failed: string[], checks: object}}
 */
export function gradeReport({ report, prompt = "", maxWordsPerBullet = 15, minFidelityPct = 60 }) {
  const r = String(report || "");
  const checks = {};

  // Header lines — the two the operator added for session-goal awareness.
  checks.goalHeader = /Session goal:\s*\S/.test(r);
  checks.progressLine = /Progress[^\n]*(%|define session goal)/i.test(r);

  // Enforce peer level-two headings. `section()` still reads legacy numbered reports so old
  // notes remain recoverable, but only the parallel-heading shape is certified as current output.
  const reportLines = r.split("\n");
  checks.h1Task = peerHeadingStartIndexOf(reportLines, 1) !== -1;
  checks.h2Status = peerHeadingStartIndexOf(reportLines, 2) !== -1;
  checks.h3Decisions = reportLines.some((l) => /^## Decisions\s*$/.test(l.trim()));
  checks.h4Pending = peerHeadingStartIndexOf(reportLines, 4) !== -1;

  // Point 1 must carry the operator's own words — they read it to recall what was asked.
  // Gate on VERBATIM (every quoted span really appears in the prompt), not coverage; coverage is
  // kept as a reported diagnostic only, since the template's elision rule legitimately drops words.
  const p1 = section(r, 1);
  const fid = promptFidelity(prompt, p1);
  const vb = verbatimSpans(prompt, p1);
  checks.p1FidelityPct = fid.pct;
  checks.p1Verbatim = prompt ? vb.ok : true;
  checks.p1SpansMatched = `${vb.matched}/${vb.spans}`;
  checks.p1UsedBlockquote = vb.usedBlockquote;
  checks.p1Fidelity = prompt ? vb.ok : true;

  // Point 3 is Decisions (2026-12-07): the operator's rulings, one per line, each
  // `- <subject>: <decision>`. It may be empty, since a session can hold no ruling yet. The
  // 15-word target on the decision is the operator's "try", so it is reported, never failed.
  const p3 = section(r, 3);
  const b3 = bulletsOf(p3).filter((b) => !b.startsWith("|"));
  const decisionPart = (b) => b.replace(/^[-*•]\s*/, "").split(":").slice(1).join(":");
  const malformed = b3.filter((b) => !/^[-*•]\s*[^:]+:\s*\S/.test(b));
  const long = b3.filter((b) => wordCount(decisionPart(b)) > maxWordsPerBullet);
  checks.p3BulletCount = b3.length;
  checks.p3LongCount = long.length;
  checks.p3LongBullets = long;
  checks.p3Longest = b3.length ? Math.max(...b3.map((b) => wordCount(decisionPart(b)))) : 0;
  checks.p3Malformed = malformed;
  checks.p3MalformedCount = malformed.length;
  checks.p3Format = malformed.length === 0;

  // Essay creep also arrives as PLAIN PARAGRAPHS, not just over-long bullets. Agent H's analysis
  // happened to be bulleted so the word cap caught it; agent G wrote the same class of analysis as
  // prose paragraphs and slipped through invisibly. Any non-bullet, non-table, non-heading line
  // inside point 3 that runs long is an essay wedged into the report.
  const proseLines = p3
    .split("\n")
    .map((l) => l.trim())
    .filter((l) => l && !/^[-*•|]/.test(l) && !/^#{1,6}\s/.test(l) && !/^\*\*[^*]+\*\*:?$/.test(l))
    .filter((l) => l.split(/\s+/).filter(Boolean).length > 15);
  checks.p3ProseLines = proseLines.length;
  checks.p3NoProse = proseLines.length === 0;

  // Point 4 is the one the operator reads most often — it must be present and actionable.
  const p4 = section(r, 4);
  const b4 = bulletsOf(p4);
  checks.p4Present = p4.length > 0;
  const noActions = /^no actions needed\.$/i.test(p4.trim());
  const p4Lines = p4.split("\n").map((line) => line.trim()).filter(Boolean);
  const actionBullets = b4.filter(isActionableOperatorItem);
  checks.p4NonActionableCount = b4.length - actionBullets.length;
  checks.p4Actionable = noActions || (
    b4.length > 0 &&
    actionBullets.length === b4.length &&
    p4Lines.every((line) => /^[-*•]/.test(line))
  );
  checks.p4BulletCount = b4.length;

  // The verdict block the Stop hook keys on.
  checks.verdict = /"verdict"\s*:\s*"(Acceptable|Unacceptable)->/.test(r);

  const CORE = [
    "goalHeader",
    "progressLine",
    "h1Task",
    "h2Status",
    "h3Decisions",
    "h4Pending",
    "p1Fidelity",
    "p3Format",
    "p3NoProse",
    "p4Present",
    "p4Actionable",
    "verdict",
  ];
  const failed = CORE.filter((k) => checks[k] === false);
  return { pass: failed.length === 0, failed, checks };
}
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/weapon/NoteTaker/run.mjs -->
```js
import {readFileSync} from "node:fs";
import * as actions from "./index.js";
const [action, file] = process.argv.slice(2);
if (typeof actions[action] !== "function" || !file) throw Error("Expected action and JSON input file");
const input = JSON.parse(readFileSync(file,"utf8").replace(/^\uFEFF/,""));
if (!/^[a-zA-Z0-9_-]+$/.test(input.sessionId || "")) throw Error("Use a filename-safe sessionId");
const result = await actions[action](input);
console.log(JSON.stringify(result,null,2));
if(result?.ok === false) process.exitCode=1;
```
<!-- /GUILDOS-FILE -->
