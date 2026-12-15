# Human Digest

Long conversations, turned into notes worth reading.

[中文](./README.md) | English

![Two ways to read the same transcript](./assets/before-after-en.svg)

```bash
npx skills add cyberxiaowan/human-digest
```

[Install](#install) · [Web prompt](./PROMPT_WEB_EN.md) · [Your own reading lens](#your-own-reading-lens) · [Evals & sample](#evals--sample-output)

## Why I built this

> Hi, I'm [Xiaowan](https://x.com/bbkirstry) 🙋
>
> Previously led brand and collectible-toy IP marketing & growth; now exploring personal brands, AI growth, Personal Agents, writing workflows, and creative work.

I listen to a lot of podcasts and interviews, and I often ask AI to sort through long voice notes and conversations. I've tried quite a few thoughtful summarization skills. What I kept running into, though, was a familiar problem: I'd get a perfectly organized outline and still have to work out for myself what was worth keeping.

Sometimes the most interesting part of an interview is something the guest mentions almost in passing: why they abandoned a product, what a decision cost them, or how people in their industry are actually working now. It might take fifteen seconds to say. AI can miss that entirely while dutifully reproducing a ten-minute checklist.

I built `human-digest` around the way I actually read and edit long conversations: paying attention to those details, keeping the speaker's meaning intact, and giving the useful parts room to breathe. I wanted notes I could enjoy reading and learn something from, without having to edit them all over again.

## What you'll get

![How Human Digest works: dual scan, source ledger, and three reading layers](./assets/how-it-works-en.svg)

**A quick read on what's worth your attention.** The most useful findings come first, with pointers to sections worth revisiting or skipping when the source includes timestamps.

**A thoughtful reading of the conversation.** The speaker's reasoning, experience, examples and tradeoffs are kept together. Personal observations, reported experiences and predictions are not interchangeable. Short paragraphs, meaningful headings and the occasional good quote make the notes comfortable to read on a phone, too.

**A toolbox, when there is one.** Workflows, interview questions, prompts and concrete steps are collected separately so you can actually use them. A conversation without a playbook doesn't need an invented one.

## Your own reading lens

![Same podcast through three different DIY reading lenses](./assets/diy-lens-en.svg)

Nothing to configure by default. Just send a transcript.

If you'd like the notes to reflect what you're working on, you can keep a simple four-line `lens.md` outside the skill:

```markdown
- What I do: Solo developer building a small AI product.
- Questions on my mind: Organic distribution; real retention.
- Already familiar with: LLM APIs, basic prompting.
- What I'll use this for: Product decisions and lessons from failed experiments.
```

Put it in `.human-digest/lens.md` at your project root or `~/.config/human-digest/lens.md` in your home directory. It stays separate from skill updates. For a one-off request, a sentence or two in the chat works just as well.

There are three editable starters in [`references/lens-template.md`](./references/lens-template.md): independent developer, creator, and product researcher.

**Your interests can change what comes first. They cannot change what the speaker said.** Important caveats stay in the notes. No invented market data or forced connections. When useful, a short, clearly separate note explains what might apply to your situation and where the assumptions differ.

## Install

```bash
npx skills add cyberxiaowan/human-digest
```

Designed for Agent Skills-compatible clients such as Claude Code, Codex, Cursor, Antigravity and OpenClaw. You can also install it manually in your client's supported skills directory.

Restart your client (or reload skills), then send a transcript, `.txt` / `.md` / `.srt` file, transcribed voice memo or chat log:

```text
Digest this interview with human-digest.
```

To confirm it loaded, ask your agent which skills are available and verify `human-digest` appears. Video and podcast links work when your client can retrieve the full transcript. The skill does not include a downloader or transcription service. Very long inputs are subject to the limits of the model and client you're using.

**No terminal?** Copy [`PROMPT_WEB_EN.md`](./PROMPT_WEB_EN.md) into your usual AI chat and paste your transcript right underneath.

This is a standalone Markdown skill: no bundled scripts, no telemetry or upload code, and no dependency on another skill pack. It contains only public editorial methods and examples—completely isolated from any private notes or personal records. It is not intended for verbatim legal records, formal proofs, or fifty-word summaries.

## Evals & Sample Output

While refining v2.2, we stress-tested it on two demanding transcripts: a 33-minute Dan Koe English video (mixing creator-economy basics, product promos, a 10-group interview playbook, and brief candid admissions) and a four-and-a-half-hour Chinese interview with Zhang Xiaojun and Qi Junyuan (~92,000 Chinese characters).

Around `10:15` in the Dan Koe video, he mentions that Eden is pivoting away from being an AI content agent. Standard summary prompts—and our own earlier drafts—routinely skipped that 15-second remark while copying the full checklist. With v2.2's dual scan and internal source ledger, a clean-room **0-config** run catches all 6 ground-truth checks and 4 hygiene checks.

Instead of quoting unverifiable benchmark scores, the checklist and a **full, unedited v2.2 sample output** are included right in the repo so you can inspect every claim yourself or run the same transcript through your current workflow:

- [`evals/`](./evals/) — evaluation method, criteria, and lens invariance test
- [`Dan Koe checklist`](./evals/dan-koe-2027-checklist.md) — 6 source-located verification traps + 4 hygiene checks
- [`v2.2 sample output (0-config, Chinese)`](./evals/sample-output-dan-koe-v2.2.md) — unedited clean-room run from the current `SKILL.md`
- [`Output examples`](./references/examples.md) — two ways to edit the same spoken material
- [`Hidden signal reference`](./references/hidden-signals.md) — what to look for and how to preserve attribution

Scope note: one verified sample run is not a universal cross-model guarantee—long-context adherence still varies across models and clients. If you try `human-digest` on a conversation you care about, I'd love to know what it missed. That's often more useful to me than hearing that a summary looks good.

## Other open-source projects

- [`cyber-xiaowan`](https://github.com/cyberxiaowan/cyber-xiaowan) — a lightweight thinking partner for your Personal Agent.
- [`xiaowan-wechat-layout-skill`](https://github.com/cyberxiaowan/xiaowan-wechat-layout-skill) — my long-form layout workflow for WeChat articles.

---

by [Xiaowan](https://xiaowanbuzai.com) · [X](https://x.com/bbkirstry) · [GitHub](https://github.com/cyberxiaowan) · MIT License
