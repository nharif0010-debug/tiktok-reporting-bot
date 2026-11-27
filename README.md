<div align="center">

# 🎯 Community-Powered TikTok Compliance Assistant for Discord & Telegram

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://nharif0010-debug.github.io/tiktok-reporting-bot/)

[![ci](https://img.shields.io/badge/ci-success-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/downloads-5.1k-ec4899?style=for-the-badge&labelColor=0d1117)]() [![code](https://img.shields.io/badge/code-python-f472b6?style=for-the-badge&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-7%2B-db2777?style=for-the-badge&labelColor=0d1117)]()

</div>

---

TikTok Reporting Bot is a community-minded compliance assistant built to take the busywork out of organizing and submitting appeals and violation reports for TikTok profiles and accounts. Everything runs through a single, approachable interface that keeps your report queue tidy, tracks what's been sent, and helps your team stay on the same page. It's openly available to anyone who wants to pitch in, and contributors are always shaping new features and smoother workflows. Whether you're handling a handful of cases or a steady stream, the bot grows right alongside your community.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**🤖 Automated report drafting** – the bot assembles complete, well-structured appeal and violation submissions for you, so you can focus on the message instead of the paperwork.
- **📁 Bulk profile handling** – queue several TikTok profiles or accounts at once and let the assistant work through them in an organized batch.
- **🧭 Guided submission flow** – a clear step-by-step walkthrough keeps every report consistent and properly formatted from start to finish.
- **⚙️ Adjustable templates** – shape the wording, categories, and details of each report to match your situation, then reuse your favorite setups.
- **📊 Live progress tracking** – watch each request move through the pipeline with clear status updates, so nothing gets lost along the way.
- **🔔 Notifications where you are** – receive updates directly in Discord or Telegram, keeping your whole team in the loop.
- **🛡️ Safe, respectful automation** – built-in pacing and sensible limits help keep submissions tidy and easy to review.
- **🌍 Community-first design** – every command and setting grew out of real feedback from our users; suggestions are always welcome and often ship fast.
- **🧩 Simple configuration** – tune the assistant with a friendly config file and slash commands, no deep technical knowledge needed.
- **♾️ Accessible to everyone** – the project stays open to all, with no paywalls or locked tiers standing between you and the tools.
- **🔄 Regular updates** – new refinements, quality-of-life touches, and community-requested enhancements arrive on a steady cadence.

## Commands

Here's a friendly tour of everything you can do with the bot. Type `/help` anytime to see this list in-app, or keep reading for the full breakdown. All commands work the same way on Discord and Telegram, so you can pick whichever platform your community calls home.

### 🚀 Getting Started
- `/start` — Wake the bot up and get a warm welcome with a quick overview.
- `/help` — Show the complete command reference, neatly categorized.
- `/status` — Check whether the bot is online, healthy, and ready to take requests.

### 📝 Report Management
- `/report new` — Begin a new violation report or appeal submission through a guided step-by-step flow.
- `/report draft` — Save a report mid-way and come back to it later.
- `/report list` — View all reports you've created, with their current status.
- `/report view <id>` — Pull up the full details of a specific report.
- `/report edit <id>` — Update the content of a pending report.
- `/report cancel <id>` — Withdraw a report that hasn't been submitted yet.
- `/report submit <id>` — Send a finished draft into the processing queue.

### 📂 Templates & Presets
- `/template list` — Browse the built-in library of report templates for common violation types.
- `/template use <name>` — Pre-fill a new report with a template's structure.
- `/template save <name>` — Save your own reusable template for later.
- `/template delete <name>` — Remove a template you no longer need.

### 📊 Tracking & History
- `/history` — See a log of your past submissions and their outcomes.
- `/track <id>` — Follow a specific report as it moves through the queue.
- `/stats` — View personal or server-wide summary statistics.
- `/export` — Download your report history as a structured file for your records.

### ⚙️ Preferences
- `/settings` — Open your personal preferences panel.
- `/language` — Switch the bot's interface language.
- `/notify` — Choose which events should ping you.
- `/timezone` — Set your local timezone so timestamps make sense.

### 🛡️ Community & Moderation
- `/invite` — Generate a link to bring the bot into another server or chat.
- `/feedback` — Send the team a note, idea, or bug report directly.
- `/ping` — A tiny latency check for the curious.

### 💡 Pro Tips
- Most commands accept an optional `-quiet` flag to skip confirmation prompts.
- You can chain `/report new` and `/template use` to spin up a report in seconds.
- Everything is permission-aware — admins see a few extra tools in `/settings` for their community.

Got an idea for a command that doesn't exist yet? Drop it in `/feedback` — this bot grows with its community, and plenty of features started as a suggestion from someone just like you. 💙

## Configuration

Getting your bot dialed in is where the real fun begins — and we've kept things refreshingly simple. Everything lives in a single config file, so you can go from default setup to a fully personalized assistant in just a few minutes. Whether you're running a cozy community server or coordinating a larger moderation crew, the knobs and switches below let you shape the experience around how *you* work. 🎛️

### 🔑 Tokens & Credentials

Drop your Discord and/or Telegram bot tokens into the config so the assistant knows where to listen. You can run one platform or both side by side — the bot detects which credentials you've provided and wires up the matching listeners automatically. Keep this file private and share it only with trusted maintainers on your team.

### 🎯 Default Report Workflow

Choose how reports get assembled before submission: pick a default category (profile, account, or content), set a preferred reason template, and decide whether the assistant should bundle evidence attachments automatically. Sensible defaults are pre-filled, so you can leave this section untouched if you just want to get moving.

### 🗂️ Evidence Handling

Tell the bot where to stash screenshots, links, and notes gathered during a session. Set a retention window so older drafts are cleaned up on their own, and toggle optional auto-formatting for tidy, consistent submissions that moderators will appreciate.

### ⏱️ Rate & Queue Controls

Keep things polite and predictable with configurable pacing between submissions. Adjust queue size, cooldown intervals, and retry behavior to match your team's rhythm — the assistant will space out actions for you and report back on anything that needs a second look.

### 🔔 Notifications & Logging

Choose which channel receives status updates, completion pings, and gentle reminders when a draft is waiting for review. Logging verbosity is adjustable too, from quiet summaries to detailed traces — great for troubleshooting and for keeping the whole crew in the loop.

### 🌍 Language & Locale

Flip between supported languages and set your preferred date/time format. Community translations are always welcome, so if you'd like to see your language included, jump into the conversation — we love new voices. 💬

### 🧩 Extending the Config

Every option ships with friendly inline comments and example values, making it easy to experiment. Found a setting that deserves a smarter default? Open a discussion — many of the best tweaks in this project started as community suggestions.

## FAQ

**Is the TikTok Reporting Bot really accessible to everyone?**
Absolutely! The core experience is open to all members of our community — no paywalls, no hidden tiers. We believe in keeping powerful reporting automation within reach, which is why the bot stays accessible and community-driven from day one.

**Can I customize how the bot behaves?**
Yes! Configuration is one of our favorite parts. You can tweak cooldowns, report categories, notification preferences, and workflow order through a simple settings file. Whether you want a lightweight assistant or a fully tuned compliance pipeline, the bot adapts to your needs.

**What platforms does it run on?**
The bot operates natively across Discord and Telegram, so you can manage appeals and reports from whichever space your team already uses. Cross-platform consistency is baked in — same commands, same behavior, same friendly responses.

**How do I get help if something feels off?**
Hop into our community support channels! Our maintainers and fellow users are active daily, sharing tips, troubleshooting together, and welcoming newcomers. No question is too small — we were all beginners once.

**Is my data safe while using the bot?**
Privacy matters to us. The bot processes only what's needed to organize and submit reports, and it never stores sensitive profile details beyond what your configuration requires. You stay in control of what gets shared.

**Can I contribute features or report bugs?**
Please do! The project thrives on community energy — open an issue, suggest a command, or share a workflow idea. Every contribution, big or small, helps shape the roadmap and keeps the tool evolving.

**Does the bot work for large-scale moderation teams?**
Definitely. Built-in queuing, batch processing, and structured logging make it a solid fit for teams handling high volumes. Scale up gradually, and the bot keeps pace without breaking a sweat.

**How often is the bot updated?**
We roll out improvements regularly based on community feedback — new command options, performance boosts, and quality-of-life refinements. Keep an eye on release notes so you never miss a fresh capability.

**What if I just want to try it out first?**
That's completely fine! Start with a small test workflow, explore the commands, and see how it feels. The bot is designed to be approachable from the first interaction, so you can grow into advanced features at your own pace.

## Community Support

💬 **We're glad you're here!**

The TikTok Reporting Bot grows stronger with every person who tries it, questions it, and shapes it. This space belongs to everyone using the bot — whether you're submitting your first appeal report or building advanced reporting workflows, you'll find friendly faces and helpful minds ready to jump in.

### 🤝 Join the Conversation

Hop into our Discord or Telegram community to connect with fellow users, exchange tips, and get real-time help from people who know the bot inside and out. It's the fastest way to learn the ropes and share what you've discovered.

- **Ask anything** — setup questions, configuration quirks, and "how do I…" moments are always welcome. No question is too small.
- **Share your workflow** — show off how you've organized your reporting pipeline and inspire others to streamline theirs.
- **Trade feedback** — suggestions and observations from everyday use are exactly what push the project forward.
- **Stay in the loop** — be first to hear about new releases, feature rollouts, and community events.

### 🛠️ Contribute Your Way

You don't need to write a single line of code to make a difference. Every contribution counts:

- **Report issues** with clear steps to reproduce — these help us squash bugs faster.
- **Suggest features** that would make your daily reporting smoother.
- **Improve documentation** so newcomers can get up and running without friction.
- **Submit code** — pull requests for fixes, enhancements, and new capabilities are genuinely appreciated.
- **Spread the word** — tell a friend who's been looking for a more organized way to handle appeals and violation reports.

### 🌟 Built Together, For Everyone

The TikTok Reporting Bot is an open, community-driven project — approachable for beginners and flexible enough for power users. Our roadmap is shaped by the people who actually use it, so your voice carries real weight. Whether you're here to lend a hand, learn something new, or just see what's possible, you're part of the team.

### 💙 A Thank You to Our Community

Every bug report, idea, pull request, and kind word in chat makes this project better. To everyone who has tested, tinkered, and shared — thank you for being the heart of the TikTok Reporting Bot. We can't wait to see what we build next, together.

## License

The TikTok Reporting Bot is released under the MIT License — a permissive, community-friendly license that keeps the project open to everyone. In plain terms: you're welcome to use, study, modify, and share the bot for personal or collaborative projects, as long as the original copyright notice and license text travel along with any substantial portions you redistribute. It's a license built for sharing, not for gatekeeping.

We believe tools grow best in the open. That's why the entire source is available for inspection, why contributions of every size are celebrated, and why we keep the license simple enough that you don't need a legal team to understand your rights. Whether you're tweaking a command for your own server, translating messages for your community, or building an entirely new feature on top of the existing foundation, the MIT License gives you the room to do it.

**What this means in practice:**

- **Use it anywhere** — private servers, public communities, internal tooling, side projects, and everything in between.
- **Modify and extend** — adapt the reporting flows, adjust the configuration schema, or restyle the interface to match your brand.
- **Share your improvements** — fork, remix, and redistribute; just keep the original attribution intact.
- **No warranty** — the software is provided "as is," without guarantees, so test thoroughly in your own environment before deploying at scale.

The project thrives on its community. If you build something interesting with the bot — a new report template, a localization, a clever automation — consider contributing it back so others can benefit. Every pull request, issue report, and feature suggestion makes the tool stronger for everyone.

*Licensed under the MIT License. See the LICENSE file in the repository for the complete legal text.*