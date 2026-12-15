# Calibration Anchor（好坏输出对照）

Same raw spoken input: a 28-minute segment from *Zhang Xiaojun's Business Interview* with Manus founder Xiao Hong (raw ASR transcript full of filler and typos). Align strictly with the Good version; avoid every habit in the Bad version.

---

## ❌ Bad（常规 AI 摘要 — 严禁这样写）

> 1. **AI 应用形态的演进规律**：肖弘指出，AI 应用正经历从 Jasper（表单式）、ChatGPT（对话式）、Monica/豆包（带上下文）到 Cursor（能写代码）的演进，体现了新时代的安迪-比尔定律。
> 2. **模型厂与应用公司的分工**：针对套壳质疑，肖弘引用张忠谋关于台积电的例子，认为基于 API 的生意仍有垂直领域、脏活累活和窗口期三类机会。
> 3. **对 DeepSeek 爆火的看法**：主持人提到 DeepSeek 很佛系，肖弘表示其最大启示是做自己（Be yourself）、不应激，且展示思维链是巨大创新。
>
> **总结**：总体而言，本次访谈深刻揭示了大模型时代应用创业者的生存法则，为行业提供了极具价值的思考方向。

**Why it fails**:
- Stiff reporter formula ("肖弘指出 / 主持人提到") + `**Four-Char Label**:` wall;
- Strips out the exact vivid details that make the insight click;
- Ends with a generic moralizing wrap-up nobody reads.

---

## ✅ Good（Human Digest v2.2 质感标尺）

### 模型大厂越做越强，纯应用公司靠什么活下来

产业早期往往垂直整合，但跑顺之后大概率会走向分层——就像张忠谋当年用台积电，把芯片拆成了制造和设计两个独立行业。模型厂把精力砸在底层能力上，本身就需要一批盯着用户视角做产品的公司把价值翻译出来，两边并不一定是你死我活。

更现实的情况是，大厂也不会什么都自己卷。按肖弘的观察，去逛一圈硅谷大厂，下午四点都在遛狗，人家守住最肥的 API 底座就够赚钱了。

真正留给应用层的空间主要落在三件事上：细分到模型厂懒得下场的垂直场景；适配复杂用户习惯、集成多模型的工程脏活（普通人根本懒得为每个新模型重新注册账号、搬运历史文件）；以及窗口期内跑成生态头名后，原厂反而可能直接放手不做的机会。

### DeepSeek 爆火，最值得同行学的未必是开源

爆火背后叠加了太多不可复制的外部变量。很多团队看到它火了就立刻焦虑要不要马上开源、要不要建技术品牌，反而容易动作变形。

在肖弘看来，它最难得的地方是没应激、一直按自己的节奏干——没火的时候就在开源，做 App 也极其克制，只是把底层能力用最朴素的壳端出来。

按他的看法，产品上真正打穿普通人的点反而很朴素：把思考过程摊开给人看。连老家不懂技术的朋友用完都能立刻感到不一样，因为你能亲眼看见它是怎么想通这个问题的。

**Why it works**:
- Concrete judgment `###` subheadings instead of generic FAQ or topic labels;
- Short, airy paragraphs (~70–110 chars) and zero `**Bold Label**:` AI walls;
- Natural attribution ("按肖弘的观察 / 在肖弘看来 / 按他的看法") without announcer stiffness, hijacking `"我"`, or disguising paraphrases as direct quotes;
- Keeps vivid concrete scenes ("硅谷大厂下午四点遛狗", "老家不懂技术的朋友") and stops cleanly with zero moralizing closer.
