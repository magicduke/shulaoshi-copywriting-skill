# Shu Laoshi Copywriting Method Skill

[中文](README.md)

## About this project

This is an independent learning project. It organizes 130 publicly posted videos about copywriting and advertising by the video creator 「叫我舒老师」 ("Shu Laoshi", a male creator) on Bilibili (42 videos) and Douyin (88 videos), transcribed by automatic speech recognition, into a reusable **method for copywriting and advertising strategy**. The method is packaged as a generic Agent Skill that AI assistants can use when writing ad copy, reviewing copy, or thinking through ad strategy.

The guiding principle is to **learn his way of thinking, not his sentences**. The knowledge base records the approaches he uses repeatedly, together with the conditions under which they apply or fail. His own words appear only as short, numbered quotations that show where a method comes from.

This project is **not affiliated** with 「叫我舒老师」 and has not been authorized or endorsed by him.

## What this skill is, and isn't

**It is:**

- A working method distilled from his videos: two workflows (writing copy; reviewing copy or ad ideas), 7 core moves, 6 mental models, heuristics, a checklist of anti-patterns for reviewing copy, tone rules, and notes on the limits of the evidence.
- A generic skill for any category: snacks, travel, tech products, apps, platform businesses, and more.

**It isn't:**

- It is not Shu Laoshi himself, and it does not imitate the way he speaks.
- It is not a portfolio of his ads, and it does not provide templates for reusing his work.
- It does not contain video transcripts.

## Installation

The skill uses the common Agent Skills layout: `skills/<skill name>/SKILL.md`, with reference material in a `references/` folder next to it.

Copy the whole skill folder into the skills directory of the assistant you use, for example:

```bash
git clone <repository URL>
# Put it in the skills directory your assistant expects, for example:
cp -r <repository folder>/skills/shulaoshi-copywriting ~/.claude/skills/
```

The location of the skills directory differs between assistants; check your assistant's documentation. Keep the `references/` subfolder, because the links in `SKILL.md` point to it.

## Usage

Once installed, just tell the assistant what you need, for example:

- "Write a title and opening for a Xiaohongshu post about a freeze-dried coffee."
- "What's wrong with this copy, and how would you fix it: …"
- "We're launching online delivery for a local supermarket. Give me some ad angles."

Default behavior:

- **Writing copy**: if key information is missing (product, target audience, channel and length, budget level, what the brand most fears being seen as), the assistant asks once. It then gives 2–3 angles, each with its reasoning, the copy, why it might work, and its risks, followed by one polished draft.
- **Reviewing copy**: it first says whether the copy is usable, then points out which specific lines are clichés and why they don't stick, and finally gives fixes and a revised version.

The skill answers in the user's language; its reference material is in Chinese.

## Directory structure

```
.
├── README.md                      Chinese README
├── README.en.md                   English README
├── LICENSE                        License for this project's original write-up
├── skills/
│   └── shulaoshi-copywriting/
│       ├── SKILL.md               Skill entry point: when to trigger, workflows, output format, rules
│       └── references/
│           ├── README.md          Knowledge base overview
│           ├── heuristics.md      Additional heuristics and cross-category examples
│           ├── casebook.md        100 case cards
│           ├── voice.md           Structure and language features of his delivery
│           ├── glossary.md        Glossary
│           ├── tensions.md        Contradictions between his own statements
│           ├── DIGEST.md          Short essay on the method
│           └── sources.csv        Video ID lookup (same as sources/videos.csv)
└── sources/
    ├── videos.csv                 Index of 130 videos: ID, title, platform, original URL, date, duration, sponsored or not, duplicate status
    └── 去重说明.md                 Method and result tables for detecting Douyin/Bilibili duplicates (Chinese)
```

## Method overview

**The 7 core moves**

| Move (Chinese name) | In one line |
|---|---|
| 绕路 (take a detour) | When the selling point is worn out, first ask why people actually buy, and redefine the product from that motive |
| 时刻和遗憾 (moments and regrets) | Find a concrete moment or regret everyone has lived through but nobody has voiced, and have the product show up there |
| 价值转移与关联 (value transfer) | Translate "what I have" into "what you get" |
| 换价值参照物 (change the value reference) | When the product is called expensive, stop comparing unit prices with competitors and pick a better reference point |
| 标品变非标品 (make a commodity non-standard) | Against cheap competitors, use a name, an identity, and the proud cost behind the product to resist price comparison |
| 主动交底 (admit the flaw first) | Admit the weakness first, then show the strength inside it, to earn trust |
| 制造反差 (create contrast) | Use mildly negative words, say it backwards, or use something incongruous to stand out from competitors' shared vocabulary |

**The 6 mental models**: consumers only care about their own lives; stone and pit (a promise should match the size of the need); everyday goods vs. dream goods; budget decides the approach; copy is the brand's personality; a premium price rests on real cost, not invented stories.

For more, see [skills/shulaoshi-copywriting/references/README.md](skills/shulaoshi-copywriting/references/README.md) and [DIGEST.md](skills/shulaoshi-copywriting/references/DIGEST.md) (both in Chinese).

## Sources and credits

- The method comes from videos publicly posted by 「叫我舒老师」. Thanks to him for sharing them.
- Bilibili channel: <https://space.bilibili.com/15789435>
- Original links for every video are in [sources/videos.csv](sources/videos.csv): 130 entries (42 Bilibili, 88 Douyin). 14 of the Douyin videos are duplicates or suspected duplicates of Bilibili videos; see [sources/去重说明.md](sources/去重说明.md).
- Video IDs: B01–B42 are Bilibili videos and D01–D88 are Douyin videos; the numbers match the file order used during collection. Every ID cited in the knowledge base can be found in the index.
- 【商单】 marks evidence that comes from a paid sponsored video.

## Copyright and disclaimer

- Copyright in the video content, video titles, and the copywriting works within them belongs to 「叫我舒老师」 and the respective rights holders.
- **This repository does not distribute transcripts.** The knowledge base keeps only short quotations used to explain the method, each with its source ID. To see the original content, watch the original videos via the links in the index.
- Quotations come from automatic speech recognition and may contain homophone errors.
- This is an independent learning project. It is not affiliated with 「叫我舒老师」, does not represent his views, and grants no commercial rights. If a rights holder considers the way this project quotes the material inappropriate, please let us know and we will adjust it promptly.
- Before publishing copy produced with this skill, check the product facts yourself and comply with advertising law and other applicable regulations.

## License

The original method write-up in this project (the knowledge base, the skill instructions, and the organization of the index) is licensed under [CC BY 4.0](LICENSE). Quoted words, video titles, and video content remain the property of their original author and are not covered by this license.
