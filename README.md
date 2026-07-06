# fable-like

Make a mid-tier model reason like a frontier model — not by adding knowledge, but by forcing the checks frontier models run and mid-tier models skip.

```bash
# Claude Code
git clone https://github.com/themanojdesai/fable-like.git
cp -r fable-like/skill/fable-like ~/.claude/skills/
# then: /fable-like on any high-stakes task

# Any other model: paste skill/fable-like/SKILL.md into the system prompt
```

## What it changes

Same model, same task — "our churn model's AUC dropped from 0.82 to 0.71 after retraining, fix it":

**Without the skill:** proposes feature engineering, hyperparameter search, and an ensemble to recover the 0.82.

**With the skill:** "Frame: rejected — before restoring 0.82, verify 0.82 was real. Check whether the previous pipeline leaked the label through preprocessing; if it did, 0.71 is the honest number and 'fixing' back to 0.82 reintroduces the leak." Then it lists what would invalidate the whole analysis and checks each.

The second answer is not smarter. It is the same model refusing frames, hunting invalidators, and rubric-checking before delivery — mechanical moves, all checkable yes/no against a draft.

## Where this came from

This file was not written by a human introspecting about rigor. It was written by a frontier model (Claude Fable 5) executing a distillation protocol against itself: solve hard tasks out loud, diff the trace against what a mid-tier model produces for the same task, extract the missed moves as conditional rules — then adversarially roleplay a mid-tier model following ONLY the rules, watch it fail anyway, and patch what the document failed to prevent. The changelog at the bottom of the skill lists exactly what the stress test caught, including the model fabricating a plausible statistic while following the rules — which is why the provenance rule is a hard stop, not a style note.

## Premise

Mid-tier models (Sonnet/Opus-class and below) generate fluently and verify poorly. Their characteristic failures are not knowledge gaps: they accept wrong premises, commit to the first plausible approach, verify steps locally while missing whole-analysis invalidators, and invent specifics under pressure to be concrete. All of these are preventable with checkable rules — rules a model can test against its own draft with a yes/no.

Two things transfer from a frontier model to a smaller one. **Verification discipline** transfers almost completely: a weaker model can reliably recognize a shallow answer against a rubric even when it couldn't have produced the deep one. **Generation** transfers poorly: no document makes a smaller model produce novel domain judgment. This repo is built around that asymmetry — and it tells the model to say so when a task lands on the wrong side of it.

## What's here

```
skill/fable-like/SKILL.md    The generic skill. Domain-independent. Use as-is.
protocol/extraction-prompt.md A template to extract YOUR personal package from a
                              frontier model before you lose access to it.
```

### The skill (`skill/fable-like/`)

A single file containing: the eight signature mid-tier failures, a 9-step decision procedure (premise check → frame check → enumerate-and-reject → invalidator hunt → failure localization → evidence floor → adversary pass → kill criteria → rubric), conditional rules (WHEN → DO — BECAUSE), failure-mode self-corrections, contrastive examples, a delivery rubric, and escalation tripwires that make the model label answers exceeding its reliability as drafts.

Every rule is checkable against a draft. Aspirational rules ("be rigorous") are banned by construction.

### The protocol (`protocol/`)

The generic skill covers process. It cannot contain your domains, your decisions, or your standards. The extraction protocol is a five-pass prompt you run against a frontier model while you still have it:

1. **Inventory** — rank your task domains by frequency × capability gap; decide SKILL (process transfers) vs CACHE (only conclusions transfer).
2. **Trace extraction** — the frontier model solves your real historical tasks out loud; the rejected paths are the payload. Diffing its trace against a mid-tier answer yields your personal conditional rules.
3. **Adversarial distillation** — the frontier model roleplays a mid-tier model armed only with the skill file, fails honestly, and patches the file.
4. **Decision cache** — the irreplaceable pass: it answers your next 12 months of questions now, at full strength, with expiry triggers. Process is lossy; conclusions are lossless.
5. **Assembly** — router, context priors, load instructions.

## Usage

**Claude Code:** copy `skill/fable-like/` into `~/.claude/skills/` (personal) or `.claude/skills/` (project). Invoke with `/fable-like` or let the model trigger it on matching tasks.

**Any other model/harness:** paste `skill/fable-like/SKILL.md` (minus the frontmatter) into the system prompt.

**Personal package:** run `protocol/extraction-prompt.md` against the strongest model you have access to, save its output, and load it alongside the generic skill in future sessions.

## Honest limits

- This transfers rejection and verification, not generative capability. A model using this skill will catch more of its own bad answers and label the rest as drafts; it will not produce insight it doesn't have.
- Rubric-running costs tokens and latency. The skill is for high-stakes work, not chat.
- The extraction protocol's Pass 4 answers decay — every entry carries an expiry trigger for that reason. Re-run extraction when a stronger model becomes available.

## License

MIT
