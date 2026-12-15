# Public Eval Protocol（公开盲测与验收方法）

Most writing and summary skills are judged by vibes ("looks clean!"). In practice, clean-looking summaries routinely drop the 15-second remark that changes a reader's decision—or quietly turn a speaker's hypothetical pitch into verified market fact.

## How we evaluate `human-digest`

1. **Same transcript, same model, blind labels**: Run candidate prompts on the exact same raw transcript and model, strip all author/skill identifiers, randomize labels, and grade strictly against the original transcript.
2. **5 dimensions (5 pts each, 25 total) + hard fail gates**:
   - High-value signal recall (tracking brief disclosures separately from standard frameworks)
   - Attribution & certainty fidelity (wrong speaker on a key claim or upgrading a pitch to fact = hard fail)
   - Airy readability & zero AI slop (whether a real reader still has to re-digest it)
   - Actionability (complete reusable playbooks when present, no redundant repetition)
   - Coverage & non-mutating adaptation (long-text chunk boundaries + zero unrequested outside stats)
3. **Lens Invariance Test（个人视角不变性测试）**:
   Run the same transcript under default mode plus 3 different lenses (e.g. Developer / Creator / Researcher). Output order and emphasis should differ, while key facts, caveats, conditions, and speaker attribution must stay invariant.
4. **The Decision-Impact Gate**:
   > *After reading only the digest, could a reader make a decision they wouldn't have made if they had heard one brief truth in the original?*

To make any public benchmark reproducible, record the exact transcript version, model version, full prompt, whether a lens was used, and every raw output.

## Available benchmark checklists & samples

- [`dan-koe-2027-checklist.md`](./dan-koe-2027-checklist.md) — 6 timestamped ground-truth traps + 4 hygiene checks from Dan Koe's 33-minute video (`The Most Lucrative AI Business 2027`)
- [`sample-output-dan-koe-v2.2.md`](./sample-output-dan-koe-v2.2.md) — Unedited clean-room Chinese output generated directly from `human-digest` v2.2.0 (`0-config`, no personal lens) against the checklist above
