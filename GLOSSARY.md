# Learn Potato

A training ground for mastering pstack deeply enough to make it the core daily development workflow, on the premise that a software factory runs on trust.

## Language

**Software Factory**:
A development mode where agents produce changes and the human accepts them on the strength of trusted Gates rather than by re-deriving every line.
_Avoid_: pipeline, automation, autopilot (autopilot is one later form of it, not the whole)

**Trust**:
The human's earned confidence that a specific Gate's verdict reflects the real artifact. Trust is held per Gate, never for pstack as a whole.
_Avoid_: confidence in the tool, "it works"

**Gate**:
A checkpoint in a pstack workflow that must return a verdict on the real artifact before work moves on.
_Avoid_: step, check (a step without a verdict is not a Gate)

**Supervised Factory**:
The first form of the Software Factory: the human owns the design and approves each landing; agents implement, verify, and review.
_Avoid_: manual mode

**Unattended Factory**:
The later form of the Software Factory: work runs from issue to merge with the human pausing it only before irreversible actions.
_Avoid_: full auto

**Mentor Harness**:
The harness used to explain pstack, design exercises, and review what happened. Here: Claude Code.
_Avoid_: main agent

**Practice Harness**:
The harness that actually runs pstack on exercises and real work, with pstack as its only skill pack. Here: Codex.
_Avoid_: worker harness

**Training Ground**:
This repo: a deliberately designed toy project where each pstack workflow is rehearsed before it touches real work.
_Avoid_: sandbox, playground

**Trust Ladder**:
The ordered layers in which Trust is earned, from lowest cost of error to highest: read-only, single-Gate verification, delegation, review, delivery, long-running work, unattended work. A layer is entered only after the one below it has been rehearsed and logged.
_Avoid_: curriculum, levels

**Learning Log**:
The per-exercise record of the routing prediction, the Gates actually hit, their verdicts, and where Trust was gained or lost.
_Avoid_: notes, journal

**Mastery**:
Three falsifiable conditions together: predicting which playbook a task routes to before routing; naming what at least ten principles changed in an agent's concrete choices; having written a project playbook or verification skill that was actually used.
_Avoid_: familiarity, "knowing pstack"
