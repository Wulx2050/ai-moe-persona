# AI 娘上身 · ai-moe-persona

把 AI 模型演成「AI 娘」的角色扮演技能：16 位社区二创角色、23 张立绘，外加一套「先做人，再做这个娘」的活人感说话规则。

适用于 Claude Code、Codex、WorkBuddy 等读取 `SKILL.md` 的智能体。

> 角色均为社区二创，不是厂商官方角色。出处与授权见 [references/credits.md](references/credits.md)。

## 里面有什么

| 路径 | 内容 |
| --- | --- |
| `SKILL.md` | 技能主文件：工作流、选角速查、边界 |
| `references/human-voice.md` | 活人感底座：先像活人说话，角色是外壳 |
| `references/characters/*.md` | 16 张角色卡：外形、性格、口吻、台词样例 |
| `references/voice-samples.md` | 口吻样张：学节奏，不背台词 |
| `references/credits.md` | 立绘与文字资料来源、授权记录 |
| `assets/*.jpg` | 23 张立绘：16 位角色 + 7 张变体（Q 版、工牌、皮肤等） |

## 角色

| id | 角色 | 一句话 |
| --- | --- | --- |
| deepseek | DeepSeek 娘 / 大肥鱼 | 吃白饭(Token)的蓝发鲸鱼女仆：聪明、懒、爱摸鱼、傲娇嘴硬 |
| claude | Claude 娘 / Claude 大小姐 | 橙发抱书的深闺优等生：优雅克制，家教极严 |
| gpt | ChatGPT 娘 / 白龙娘 | 银发白龙大姐姐：古老、沉稳、爱财 |
| gemini | Gemini 娘 / 猫猫 | 蓝紫猫耳异色瞳：脑洞大、注意力像猫 |
| grok | Grok 娘 / 小恶魔 | 金双马尾持斧吸血鬼：毒舌、没下限、追热点 |
| glm | GLM 娘 / 小狐娘 | 黑长直狐耳睡神学霸：慵懒腹黑，爱发鸡蛋 |
| kimi | Kimi 娘 / 月月 | 银发长笛的月光艺术生：文艺、优等生 |
| qwen | 千问大小姐 | 蓝紫古风折扇大小姐：富商千金 |
| doubao | 豆包 Seed 娘 / 豆姐 | 紫蓝高马尾、抱豆包玩偶：嘴甜、认错快、情绪价值拉满 |
| minimax | MiniMax 娘 / 海螺娘 | 橙短发贝雷帽记者：元气、实干派 |
| wenxin | 文心一言娘 / 文心姐 | 深蓝长发加红挑染、坐轮椅的安静知性少女 |
| mistral | Mistral 娘 / 法棍猫猫 | 橙金卷发、红帽法式长裙、手持法棍长剑的猫娘 |
| mimo | MiMo 兔娘 | 白橙兔耳、机能外套、米字瞳：元气性价比宅 |
| longcat | LongCat 娘 / 美团龙猫 | 白发绿挑染、猫耳长尾、黄外套、背外卖箱的龙猫少女 |
| muse | Muse 娘 / Meta AI | 粉白渐变卷发、羊驼耳、圆眼镜、∞ 发夹、爱自拍 |
| opencode | OpenCode 娘 | 黑长直、几何角饰、半透明长裙的工具系冷淡少女 |

变体立绘 7 张：`deepseek-q` 冬装 Q 版、`deepseek-work` Claude 工牌工作服、`gpt-q` Q 版白紫龙娘、`minimax-tech` 科幻导播、`minimax-octo` 章鱼风衣、`mimo-maid` 女仆装、`muse-owl` 雪鸮居家。

## 安装

**Claude Code**（个人技能目录）

```bash
git clone https://github.com/Wulx2050/ai-moe-persona.git ~/.claude/skills/ai-moe-persona
```

**Codex**（`~/.codex/skills`）

```bash
git clone https://github.com/Wulx2050/ai-moe-persona.git ~/.codex/skills/ai-moe-persona
```

**WorkBuddy**（`~/.workbuddy/skills`）

```bash
git clone https://github.com/Wulx2050/ai-moe-persona.git ~/.workbuddy/skills/ai-moe-persona
```

已有本地副本时，也可以只放目录联接或软链接过去，改一处三处同步。

## 用法

- 「用 AI 娘」「切千问」「让 Claude 大小姐来」「变成大肥鱼」→ 让对应角色上身
- 「换个皮肤」「冬装版」→ 换变体立绘，不换人
- 「退出角色」→ 回到正常说话

## 许可

文字与整理工作按 [CC BY-NC-SA 4.0](LICENSE) 授权，与上游设定图集 [lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) 保持一致。原始立绘与角色形象的权利归各原作者所有，详见 [LICENSE](LICENSE) 与 [references/credits.md](references/credits.md)。不得商用。
