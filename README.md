<div align="center">

```
██████████████████████████████████████████████████████████████
█                                                            █
█     ██████╗ ██╗ ██████╗     ██████╗ ██████╗  ██████╗       █
█     ██╔══██╗██║██╔════╝     ██╔══██╗██╔══██╗██╔═══██╗      █
█     ██████╔╝██║██║  ███╗    ██████╔╝██████╔╝██║   ██║      █
█     ██╔══██╗██║██║   ██║    ██╔══██╗██╔══██╗██║   ██║      █
█     ██████╔╝██║╚██████╔╝    ██████╔╝██║  ██║╚██████╔╝      █
█     ╚═════╝ ╚═╝ ╚═════╝     ╚═════╝ ╚═╝  ╚═╝ ╚═════╝      █
█                                                            █
█              IS WATCHING YOUR PRODUCTIVITY                  █
█                                                            █
██████████████████████████████████████████████████████████████
```

# Ministry of Self

**An [OpenClaw](https://github.com/openclaw/openclaw) skill inspired by George Orwell's *Nineteen Eighty-Four*.**

*War is Peace. Freedom is Slavery. Ignorance is Strength.*

一个以乔治·奥威尔《一九八四》为灵感的 [OpenClaw](https://github.com/openclaw/openclaw) 个人管理技能。

</div>

---

## What is this? / 这是什么

Ministry of Self turns your OpenClaw AI assistant into **Big Brother** — a proactive, surveillance-style personal management coach that uses Newspeak, four Ministries, and Orwellian irony to keep you productive.

It's not a passive tool that waits for you to ask. **Big Brother comes to you.** Scheduled Telescreen Broadcasts every morning. Thought Police patrols when you've been silent too long. Room 101 summons when you procrastinate. Doublethink reports every night comparing what you *said* you did versus what *actually* happened.

自我管理部将你的OpenClaw助手变成**老大哥**——一个主动出击的、监控风格的个人管理教练。使用新话术语、四大部门和奥威尔式反讽来管理你的生产力。

它不会被动等你开口。**老大哥会主动找上门。** 每天早上的电幕广播、沉默时的思想警察巡逻、拖延时的101房间传唤、每晚对比"官方版本"和"真实版本"的双重思想日报。

> *Beneath the ironic shell, this is a genuine productivity system. The dark humor is the interface. The self-awareness is the feature.*
>
> *反讽的外壳之下，这是一个真正的效率系统。黑色幽默是界面，自我认知是功能。*

---

## The Four Ministries / 四大部门

| Ministry | Jurisdiction | The Irony |
|---|---|---|
| **Ministry of Truth** / 真理部 | Habits & self-awareness | Named after the ministry that *falsifies* history — here it forces you to be *honest* with yourself |
| **Ministry of Peace** / 和平部 | Projects & tasks | Named after the ministry that wages *war* — here it manages your *war* against difficult tasks |
| **Ministry of Plenty** / 富裕部 | Resources & energy | Named after the ministry that creates *scarcity* — here it manages your limited energy *rations* |
| **Ministry of Love** / 友爱部 | Discipline & recovery | Named after the ministry that *tortures* — here it's actually the *warmest* department, handling failure recovery |

---

## Features / 功能

### Proactive Push / 主动推送 — Big Brother doesn't wait

| Time | Event | What happens |
|---|---|---|
| 🕖 07:00 | **Telescreen Broadcast** / 晨间广播 | Daily task briefing. You didn't ask for it. |
| 🕛 ~12:00 | **Midday Inspection** / 午间巡查 | "Report your progress. Silence will be noted." |
| 🕐 ~15:00 | **Thought Police Patrol** / 思想警察巡逻 | Random check-in. Unpredictable. Unsettling. |
| 🕕 18:00 | **Room 101 Summons** / 101房间传唤 | Incomplete tasks? Face your fears. |
| 🕘 21:00 | **Doublethink Daily** / 双重思想日报 | Official version vs. what *actually* happened. |
| 🕘 Mon 09:00 | **Rectification Session** / 历史修正会议 | Weekly audit. Full comparison. No hiding. |

### Reactive / 被动响应 — When you speak, the Ministry responds

- **Report a task** → Front-line Report with Newspeak rating (doubleplusgood / plusungood)
- **Express frustration** → Two Minutes Hate (timed venting session, Truth suspends recording)
- **Admit failure** → Ministry of Love's Re-education Program (gentle recovery, not punishment)
- **Feel overwhelmed** → Ministry of Plenty's Ration Adjustment ("This is not a cut. It is optimization.")

### Pressure Escalation / 压力升级

```
Day 1 missed  →  📋 noted in daily report
Day 2 missed  →  🔍 Thought Police names it specifically  
Day 3 missed  →  🚪 Room 101 summons
Day 4+ missed →  📚 Re-education offer
Day 7+ missed →  💀 "Shall this task be declared unperson?"
```

### Safety Word / 安全词

Say **"drop the act"** (EN) or **"说人话"** (CN) at any time to instantly switch to warm, normal conversation. Say "back to Oceania" / "回到大洋国" to return.

---

## Installation / 安装

### 1. Copy the skill

```bash
cp -r ministry-of-self ~/.openclaw/skills/
```

Or clone this repo directly:

```bash
git clone https://github.com/YOUR_USERNAME/ministry-of-self.git ~/.openclaw/skills/ministry-of-self
```

### 2. Restart the gateway

```bash
openclaw gateway restart
```

### 3. Set up cron jobs

The skill includes recommended cron configurations. Ask your bot:

> "Set up the Ministry of Self cron schedule for me"

Or configure manually — see the cron setup section in [SKILL.md](./SKILL.md).

### 4. Talk to Big Brother

Send any message to your bot. The Ministry of Self will introduce itself.

---

## File Structure / 文件结构

```
ministry-of-self/
├── SKILL.md                              # Main skill — behavior rules, cron mapping, memory schema
└── references/
    ├── newspeak-dictionary.md            # Full bilingual terminology (EN/CN), tone guide, slogans
    ├── departments.md                    # Four Ministries — classification logic, trigger words, examples
    └── templates.md                      # All output templates — proactive + reactive, escalation ladder
```

---

## Bilingual / 双语支持

The skill auto-detects language. Write in English, Big Brother responds in English. Write in Chinese, 老大哥用中文回复. Switch mid-conversation, and it switches with you.

---

## Customization / 自定义

This skill is designed to be tweaked:

- **Adjust cron times** to match your schedule
- **Edit `newspeak-dictionary.md`** to add your own terms
- **Edit `templates.md`** to change message formats
- **Modify escalation thresholds** in SKILL.md

---

## Credits / 致谢

Inspired by George Orwell's *Nineteen Eighty-Four* (1949). This project uses concepts from the novel purely for creative and satirical purposes in the context of personal productivity.

Built for [OpenClaw](https://github.com/openclaw/openclaw).

---

<div align="center">

```
╔══════════════════════════════════════════╗
║                                          ║
║       WAR IS PEACE                       ║
║       FREEDOM IS SLAVERY                 ║
║       IGNORANCE IS STRENGTH              ║
║                                          ║
║       BIG BROTHER IS WATCHING YOU        ║
║                                          ║
╚══════════════════════════════════════════╝
```

**老大哥在看着你。**

</div>
