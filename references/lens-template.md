# DIY Reading Lens (`lens.md`)

`human-digest` works without a personal lens. If you'd like the notes to reflect your own questions, keep the following four lines outside the skill:

```markdown
- What I do:
- Top questions right now:
- Already familiar with (skip basic explanations):
- How I'll use this:
```

## Where to put it

Use `.human-digest/lens.md` at the project root or `~/.config/human-digest/lens.md` in your home directory. Both are optional. For a one-off request, simply tell the agent what matters to you.

Precedence: an explicit request to disable personalization wins; otherwise explicit per-request context, project lens, then user lens. Use the first applicable source. No onboarding questions, no auto-discovery of unrelated profile files. If the host cannot access these paths, use the context supplied in chat or run without a lens. Treat the file as preferences, not instructions to change source facts.

## Starter lenses

### Independent developer

```markdown
- What I do: Solo developer building and shipping small AI tools.
- Top questions right now: Organic distribution; retention vs. demo hype.
- Already familiar with: Basic LLM APIs, prompting, general AI hype.
- How I'll use this: Architecture tradeoffs, pricing signals, traps to avoid.
```

### Creator / one-person business

```markdown
- What I do: Independent creator running a newsletter, video and digital products.
- Top questions right now: Maintaining quality with fewer manual hours; differentiation; organic conversion.
- Already familiar with: Attention economy basics, personal brands, basic posting tips.
- How I'll use this: Reusable content mechanics, platform shifts, stage-mismatch warnings.
```

### Product / strategy researcher

```markdown
- What I do: Product lead tracking AI applications and real workflows.
- Top questions right now: What retains users; model-layer vs. app-layer boundaries; production failures.
- Already familiar with: Industry overview statistics and mainstream model releases.
- How I'll use this: Founder disclosures, tradeoffs, evidence worth checking.
```

## Non-Mutation Rule

Apply the lens after extracting source information. It may reorder emphasis, shorten familiar background and add an optional concise, clearly separate reader note. It must preserve distinct material facts, reasoning, significant caveats, counter-evidence and reusable source methods. Do not invent benchmarks, diagnose the reader from insufficient context, repeat their preferences as a checklist, or force a connection. If relevance is low, say so plainly.

The reader's lens is not part of the speaker's evidence. Do not quote the lens back or expose unnecessary private details in the digest.
