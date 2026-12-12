# Choosing and Combining Skills

Choose the skills needed for the user's current task and stage. A skill supplies a
method, not permission for extra work. Tagging every skill does not mean running
every workflow.

## Invocation and context

- **Codex:** type `$name`. Desktop also lists enabled skills in the `/` menu. In CLI
  and IDE use `/skills` to pick one.
- **Claude Code:** use `/name`. Stack
  skills at the start of the message, for example
  `/architecture-first /ponytail /spec-review Implement the agreed feature`. In the
  terminal one message expands the first skill and up to five more; through the
  Agent SDK or `claude -p` only the first expands. A `/name` after plain text is not
  loaded directly; it only permits Claude to invoke that skill in this message.
- **Antigravity:** use `/name`. The app can select skills automatically, while these
  skills ask for explicit use. In CLI, use `/skills reload` after changing an
  installation. CLI 1.5.16 and later also discover `~/.agents/skills/`, with
  same-named skills under `~/.gemini/` taking precedence.
- The main `SKILL.md` files are in English. Some supporting materials, including
  Editor's guides, are in Russian. Use the user's requested language for
  interviews, explanations, and deliverables.
- Load supporting references only for the requested branch. Invoking every skill spends
  more context and can mix incompatible deliverables; it does not improve every task.

## What each skill is for

| Skill | Use when | Result | Changes and boundaries |
|---|---|---|---|
| `grilling` | Project requirements or consequential decisions are unclear | Adaptive interview, agreed scope and acceptance criteria | No implementation; save a specification or plan only when requested |
| `architecture-first` | Changing a substantial part of an existing system | Traced behavior, minimal design, authorized implementation and review | Only the requested stage and change; not a mandatory process for every small edit |
| `codebase-design` | Module interfaces, dependency seams, or testability need a decision | Interface proposals; an evidence-backed architecture audit | Audit/proposals do not implement themselves |
| `ponytail` | Keep coding changes minimal and avoid unnecessary code | Simpler implementation without speculative additions | Does not remove required behavior, quality, states, or checks |
| `spec-review` | Review changes or audit an existing project | Separate Standards and Spec findings plus scoped tool evidence | No unrequested fixes or project dependency changes; report missing checks explicitly |
| `diagnosing-bugs` | A hard bug or performance regression has an unknown cause | Reproduction loop, root cause, focused fix and regression evidence | Fix only when authorized. Otherwise report the diagnosis or the missing evidence |
| `retro` | An agent session produced avoidable failures | Evidence, causes, and proposed corrections | Report/proposals; no automatic rule, hook, or memory edits |
| `caveman` | Short, dry, grammatical agent replies | Concise wording for the task or session | Preserves requested depth, facts, uncertainty, and required outputs |
| `humanizer` | Edit, rewrite, summarize prose, or draft a reply from supplied facts and conversation | Natural text in the intended voice without long dashes | No setup form; preserve relevant facts and limits; not for publication structure or editorial policies |
| `editor` | Write, structure, review, or edit a publication draft, or work on editorial policy | Selects the publication workflow and delivers the requested draft, outline, review, or policy | Uses `.agents/redpolitika.md` when present; no long dashes; no automatic publication; UI microcopy and routine replies stay outside |
| `impeccable` | Build, assess, or refine a UI | Selects and combines methods from one request | Review requests produce findings and may save review artifacts; improvement requests apply and verify fixes within scope |
| `gsap` | GSAP is selected for a website animation | Scoped implementation; React and ScrollTrigger references loaded as needed | No migration of a suitable stack or dependency installation merely because the skill was invoked |
| `logo-interview` | Find a logo direction through an interview and visual comparison | Agreed brief, viewed moodboard/direction, authorized studies or exports | Preserve originals and decision levels; no automatic site changes |
| `visual-explainer` | Explain an idea or compare data with an SVG illustration, diagram, or chart | Editable SVG and requested exports in the bundled monochrome design; animation when requested | No image-generation services or bitmap wrappers; no automatic UI changes or video production |
| `model-provider-qualification` | Add or change an LLM model/provider route | Compatibility evidence, faithful canaries, qualification verdict | Scoped tests/integration; paid calls need existing authorization or an agreed cap; no automatic full paid run or deployment |

## Engineering skills with different jobs

- **Architecture First — how to make this change.** Trace the existing path,
  preserve required behavior, choose the smallest supported design, implement only
  what is authorized, then verify.
- **Codebase Design — where behavior belongs and what callers see.** Explore an
  interface or seam when that decision is unresolved. It supports Architecture
  First; it does not require a parallel redesign or new abstraction.
- **Ponytail — how much mechanism is necessary.** Choose the smallest complete
  solution for the current task. Extend this mode to the whole session only
  on request. It adds no separate design or review step.
- **Spec Review — whether the changes satisfy standards and the request.** It
  can inspect the current agent's work, someone else's diff, or an existing project.
  It does not need to have led the implementation.

They can be invoked together for the same change. Reuse the same acceptance
criteria, trace, and evidence; do not produce a separate implementation for each skill.
When Architecture First and Spec Review cover the same diff, run one
standards/spec review through Spec Review. The main agent still verifies findings.
Keep Impeccable's distinct visual review and required runtime checks.

For a tiny, understood fix, Ponytail and a focused check may be enough. Do not
invoke a full architecture workflow or independent reviewers merely to change a
few safe lines. Risk, not line count, determines the necessary scrutiny.

## Automated evidence in Spec Review

Invoke `$spec-review Audit the entire project.` for an existing-system audit,
including when there are no changes. A change review keeps the requested diff as
its boundary. The user does not need to name Crapper, Dryer, or Mutator.

Spec Review accounts for their applicable evidence and reports what ran, what did
not, and why. [Automated checks](skills/spec-review/references/automated-checks.md)
require Python 3.11+. Initial setup downloads tools into a separate user cache
and leaves project dependencies unchanged. Crapper and Dryer inspect code.
Mutator can identify mutation sites without running mutation tests. The bundled
patch supports native Windows execution and preserves upstream POSIX behavior.
Mutation tests use an independent snapshot and the project's verified test command.
A scan, missing coverage, a metric, or an exit code does not establish correctness. Tools supplement
the reviewer's work on requirements, architecture, and behavior.

## Other overlaps

- **Architecture First + Diagnosing Bugs:** for a hard bug, the diagnostic loop
  satisfies Architecture First's reproduction gate. Honor Diagnosing Bugs' stop
  condition if no loop can be built; do not build a second harness for the same bug.
- **Grilling + Logo Interview:** Logo Interview leads a logo-specific interview.
  Reuse its settled answers; do not start a second generic questionnaire. Use
  Grilling separately for unresolved product requirements outside that interview.
- **Impeccable + GSAP:** Impeccable handles visual intent and UI quality. GSAP
  handles the selected animation technology and loads its React and ScrollTrigger
  references when needed; it does not force GSAP onto another suitable stack.
- **Editor and Humanizer** can both edit a draft. Use Editor to prepare an
  article, post, or promotional page for publication, review its structure, or
  work on editorial policy. Use Humanizer to make wording sound natural while
  preserving facts and voice, summarize text, or draft replies and session notes.
  Both avoid long dashes (`—`) in editable prose.
- **Caveman + Humanizer:** Caveman shortens replies and requested prose while
  preserving meaning and the appropriate tone. Humanizer makes the wording natural
  for its reader. A warm or detailed document remains warm or detailed when requested;
  concise reporting does not flatten the document.

## GSAP website animation

Invoke `gsap` once. Its entrypoint selects `references/react.md` for React/Next.js
and `references/scrolltrigger.md` for scroll-driven behavior. A scroll animation
in React needs both; a plain GSAP tween needs neither unless their subject applies.
The references are supporting files within the same skill, not separate skills
you must invoke. Keep the whole directory when installing it.

This replaces the separate `gsap-react` and `gsap-scrolltrigger` skills. After
installing `gsap`, remove the old two directories to avoid stale choices. The
skill implements the agreed website animation; `visual-explainer` remains the
entrypoint for authored explanatory illustrations and video deliverables.

## Explanatory visuals

Use `visual-explainer` for a visual explanation of an idea, rather than a logo
direction (`logo-interview`) or interface work (`impeccable`). Its bundled design
system is the default for every subject: monochrome paper/ink, Martian Mono,
flat surfaces, and restrained motion. The metaphor and composition change with
the subject; explicit user design requirements can override the default.

The skill includes Martian Mono under OFL-1.1, separately from its MIT
instructions. Keep the font notice with redistributed font files. St Marie Thin
is an optional project-supplied Latin display face, not a bundled dependency.
All artwork is authored directly as SVG geometry and text. Imagegen and other
image-generation services are outside this workflow. PNG is a raster export of
the SVG using an available renderer; the SVG master remains editable. Static
illustrations require no extra animation package. Animation is a requested branch
and needs an available renderer for video export.

## Writing without extra setup

One invocation and the task are enough: `$humanizer $caveman Briefly describe what
we did this session.` No mode selection, style form, or writing sample is required.
Use the conversation for facts and the intended recipient for tone. A session
summary needs no invented greeting or recipient; an unfamiliar external business
recipient gets respectful wording (Russian «вы»), while an established «ты» stays.
Short summaries select relevant outcomes but retain material failures and limits.
Caveman removes unnecessary wording without turning the text into fragments or
changing its voice. No fixed percentage of token or cost savings is promised.

## Boundaries when combining

1. The user's requested action controls the work. "Review only" or "propose"
   stops at findings or proposals; implementation-oriented companion skills supply
   criteria, not permission to edit.
2. Resolve prerequisite decisions once. Reuse existing answers and approvals.
   A required answer still blocks dependent work; tags do not replace confirmation.
3. Apply only relevant branches. An unrelated logo, model, animation, or prose
   workflow stays inactive for a backend bug or folder cleanup.
4. Preserve each relevant quality gate, but reuse equivalent evidence and do not
   duplicate the same review. Different visual, behavioral, and standards checks
   are not interchangeable.
5. Report-only means no automatic product fixes. Some tools, especially Impeccable
   critique, normally save snapshots, screenshots, or other review artifacts. Honor
   an explicit no-write restriction and disclose any resulting workflow limit.
6. When instructions truly conflict or the requested stage is unclear, name the
   specific conflict and resolve only that decision. Do not silently expand scope.

There is no guarantee that loading all instructions simultaneously is conflict-free
or makes an agent reliable. Prefer a relevant combination with a clear request.

## Example requests

Examples use Codex's `$`. Use `/` in Claude Code or Antigravity.
Stack skills in Claude Code’s interactive terminal. With `claude -p` or the
Agent SDK, invoke each skill in a separate turn when it is needed.

| Task | Example |
|---|---|
| Small, understood change | `$ponytail Fix the named behavior; preserve everything outside it.` |
| Clarify a new feature | `$grilling Interview me about this feature. Do not implement it yet.` |
| Choose module boundaries | `$codebase-design Compare interfaces for this subsystem; proposals only.` |
| Substantial feature | `$architecture-first $ponytail $spec-review Implement the agreed feature and review the resulting diff.` |
| Review someone else's work | `$spec-review $codebase-design Review this branch against the attached spec. Do not edit files.` |
| Audit an existing project | `$spec-review Audit the entire project against its requirements and standards; report findings without fixes.` |
| Hard bug | `$diagnosing-bugs $ponytail Reproduce and fix this failure. Add Architecture First if the fix requires a substantial design change.` |
| UI audit | `$impeccable Review this checkout flow for visual and accessibility issues; findings only.` |
| Site-wide design improvement | `$impeccable Review and improve this site. Remove generic decoration, unify type and spacing, preserve behavior, and show what you verified.` |
| Scroll animation in React | `$gsap Implement this agreed scroll animation using the existing GSAP setup.` |
| Logo direction | `$logo-interview Help me find a logo direction through an interview and visual board.` |
| Explanatory illustration | `$visual-explainer Explain this idea with a finished illustration in the bundled monochrome design system.` |
| Animated explanation | `$visual-explainer Animate this process; preserve its meaning and use the available video workflow.` |
| Edit prose | `$humanizer Make this text natural; preserve its facts and voice.` |
| Write for publication | `$editor Turn these notes into a practical article for beginners on my site.` |
| Short session summary | `$humanizer $caveman Briefly describe what we did this session.` |
| Provider change | `$model-provider-qualification Qualify this route within the agreed request cap before the full paid run.` |
| Learn from a failed session | `$retro Review this session and propose the smallest corrections; do not change instructions.` |

A possible feature sequence is interview → interface design if needed →
implementation → review. Use only the stages needed for the task.
Use `$caveman` or `$ponytail` whenever you want concise replies or minimal code;
ask for normal replies or depth whenever you want to switch back.

## Verification limits

This pack has static consistency and packaging checks. Those checks do not prove
successful behavior on every real task. Native questions, delegation, browsing,
image generation, and runtime checks depend on the active host and permissions.
Configure any additional invocation policies or registered roles in your own agent.
