# Human Digest（人话摘要 Skill）

> **把又长又碎的播客逐字稿、个人口喷语音、微信/飞书群聊，洗成去掉报幕腔、保留画面感、直接能看能留的高密度人话。**

普通 AI 总结长录音和群聊时，通常有 4 个让人读不下去的毛病：
- 全程报幕体（“嘉宾指出…主持人提到…A 问 B 答…”）；
- 删掉所有鲜活例子，只留一堆干巴巴的抽象结论；
- 不管讲心态还是讲步骤，全塞进机械的 `1. 2. 3.` 模板；
- 结尾非要硬加一段没人看的“总体而言，本次对话深刻揭示了……”。

**Human Digest 只解决这一件事**：把编辑提纯口语脏料的 4 个反向动作写死成规则——**静默修错字砍水聊 → 替读者重建真问题 → 死保具体画面与狠比喻 → 观点用自然段、实操用圆点双体裁分流，说完即停**。

---

## 适合谁用？

- **播客 / 长访谈听众**：把 2–3 小时逐字稿洗成自己真的愿意回看、也拿得出手分享的干货笔记；
- **爱语音口喷记灵感的人**：对着录音笔碎碎念 10 分钟，保留原话松弛感和狠比喻，只删掉绕圈废话；
- **社群主理人 / 群运营**：把几百条碎聊洗成去人名、去水聊的每日精华卡片；
- **做深度访谈 / 线下对谈的人**：把聊天录音直接提纯成可复用的观点和方法论。

### 什么情况别用它？
- ❌ 需要 100% 逐字留痕的严肃法务/需求核对会议；
- ❌ 学术论文公式推导；
- ❌ 只想要 50 字极简速览。

---

## 怎么用？

### 方式 1：任意支持 Skill 的 Agent 通用（不挑工具）

兼容 Claude Code、Codex、Antigravity、Cursor、OpenClaw、Windsurf、Gemini CLI 等几乎所有主流 Agent：

- **最省事**：直接把本仓库链接发给你的 Agent，说一句「帮我安装这个 Skill」即可；
- **命令行一键安装**：

```bash
npx skills add cyberxiaowan/human-digest
```

或克隆到本地 skills 目录：

```bash
git clone https://github.com/cyberxiaowan/human-digest.git ~/.agents/skills/human-digest
```

装完后，直接把逐字稿、语音转文字或群聊记录丢给 Agent，说一句：
> 「用 human-digest 帮我提纯这段文本。」

### 方式 2：网页版 / 手机端 AI 直接用（零命令行）

打开 [`PROMPT_WEB.md`](./PROMPT_WEB.md)，把规则复制到 ChatGPT / Claude / Gemini / Kimi / 豆包 / YouMind 的新对话里，再粘贴原文即可。

---

## 效果对照

完整 A/B 对比见 [`references/examples.md`](./references/examples.md)（同一段 28 分钟播客原始转写，普通总结 vs 本 Skill 提纯）。

## 相关开源

- [`xiaowan-wechat-layout-skill`](https://github.com/cyberxiaowan/xiaowan-wechat-layout-skill) — 提纯完之后，顺手排成舒服的公众号手机阅读排版
- [`cyber-xiaowan`](https://github.com/cyberxiaowan/cyber-xiaowan) — 装进 Personal Agent 的思考与判断搭档

---

*by [@小晚不在](https://xiaowanbuzai.com)（GitHub: [@cyberxiaowan](https://github.com/cyberxiaowan) · X: [@bbkirstry](https://x.com/bbkirstry)）· MIT License*
