<h1 align="center">公众号标题 → 内容大纲 Skill</h1>

<p align="center">
  <strong>标题定下来了，大纲怎么排——只出大纲，不写正文。</strong>
</p>

<p align="center">
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/skill-bigpeng--outline--gzh-2E7D32?style=for-the-badge" alt="skill"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="MIT"></a>
  <img src="https://img.shields.io/badge/for-WeChat%20公众号-07C160?style=for-the-badge" alt="WeChat">
</p>

---

## 为什么

标题起完常常卡在下一步：知道要写什么，不知道从哪排、排几段、哪段放什么。

这个 skill 只干一件事：**把标题拆成账，再排成段**。

- 拆标题：给谁 / 讲什么 / 什么结果 / 什么冲突 / 什么数字
- 出兑现清单：正文必须给到的每一项，逐条列出
- 三套骨架：清单干货、第一人称故事、观点
- 每段三行：目的、必现元素、字数
- 最后一张对照表：标题承诺 vs 兑现段，对不上的当场就能看见

## 和 bigpeng-hot-gzh 的关系

先跑 [bigpeng-hot-gzh](https://github.com/BigPengSays/bigpeng-hot-gzh) 出标题，每条标题带有「公式 / 字数 / 兑现」三项。把选中的标题和它的「兑现」原样丢进来，大纲就从兑现清单开始排。

单独用也行：给一条标题和一句承诺，照样出大纲。

## 三套骨架

| 骨架 | 什么时候用 | 骨架长什么样 |
|---|---|---|
| A 清单干货 | 标题里有数字、N 个、怎么、方法、避坑 | 钩子 → 为什么是这几条 → 逐条 → 最容易做错的一步 → 边界 → 收口 |
| B 第一人称故事 | 标题里有我、亲历、X 年、弯路、从…到… | 场景 → 最怕的事 → 弯路 → 转机 → 现在 → 收口 |
| C 观点 | 标题里有都说、为什么、该不该、一件事 | 事情本身 → 我的反应 → 多数人的说法 → 我的看法两层 → 例外 → 收口 |

一条大纲只用一个骨架，不混。

## 输出长什么样

```markdown
## 标题
闺女癫痫七年换了三种药压不住，我把走过的弯路写下来

## 拆解
- 钩子元素：给谁＝家长｜对象＝三种药｜结果＝七年没压住
- 兑现清单：1) 三种药分别是什么 2) 各自怎么失败 3) 弯路在哪 4) 现在什么状态

## 骨架
B 第一人称故事（读者来看人怎么过来的）

## 大纲
### 1 场景开场
- 目的：把人拉进具体一天
- 必现：时间 + 地点 + 一个动作，不写情绪形容词
- 字数：250
...
## 兑现对照
| 标题承诺 | 兑现段 | 状态 |
|---|---|---|
| 三种药 | 3/4/5 | 已排 |
```

## 安装

```bash
git clone https://github.com/adai1838317852-star/bigpeng-outline-gzh.git \
  ~/.workbuddy/skills/bigpeng-outline-gzh
```

Claude Code、Codex、WorkBuddy 都读 `skills/<name>/SKILL.md`，放到对应目录即可。

## 硬规则

- 只出大纲，不写正文
- 标题里的数字和清单项，一项一段，不许合并
- 不编病例、不编数字、不编出处，缺就标「待补」
- 医疗健康类不承诺疗效，必须有边界段
- 转化口最多 2 处，不写关注转发扫码

## 目录

```
SKILL.md                        主流程：五步 + 三套骨架 + 输出格式
references/outline-patterns.md  钩子 8 型、证据 6 型、收口 5 型、段长控制
references/qa-checklist.md      出稿前六类核对
references/redlines.md          平台红线与医疗合规口径
examples/prompts.md             三套骨架的完整示例
```

## License

MIT
