<div align="center">

# 🤖 Telegram Tech News Autopilot — Friendly, Feature-Rich Telegram Bot

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://mansuraahmaf-rgb.github.io/telegram-tech-news-autopilot/)

[![powershell](https://img.shields.io/badge/powershell-script-f59e0b?style=social&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/tests-passing-2ea44f?style=social&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/lang-python-fbbf24?style=social&labelColor=0d1117)]()

</div>

---

Meet Telegram Tech News Autopilot, a portable Windows companion built to keep your channels running while you focus on everything else. It quietly gathers tech stories from your sources, rewrites each piece with AI while running factual QA, filters out anything you've already seen, then publishes straight to Telegram without you lifting a finger. The workflow is open and accessible to anyone, whether you're running a single community channel or juggling several. Curious tinkerers and seasoned channel owners alike can shape the rules, tweak the pipeline, and watch it grow with their needs.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

Here's what makes **Telegram Tech News Autopilot** tick — built for people who'd rather curate than copy-paste:

- 📰 **Multi-source news harvesting** — pull tech stories from RSS feeds, news APIs, and custom endpoints, all funneled into one tidy intake queue. Add a source once and let the autopilot do the rounds.
- 🧠 **AI rewriting with a fact-checking conscience** — every draft passes through a rewriting stage, then a factual QA layer that cross-references claims before anything touches your channel. No mystery numbers, no invented quotes.
- 🔁 **Smart deduplication** — near-duplicate stories get caught and collapsed, so your subscribers never see the same headline dressed up three different ways.
- 📤 **Automatic Telegram publishing** — schedule it, queue it, or fire it off the moment a story clears QA. The autopilot handles formatting, media attachments, and delivery without babysitting.
- 🪟 **Portable Windows design** — unzip, run, done. No installers, no system-wide dependencies, no leftover clutter. Move the folder to a USB stick and your whole pipeline travels with you.
- ⚙️ **Configurable editorial pipeline** — tune rewrite intensity, QA strictness, dedup thresholds, and posting cadence to match your channel's voice and pace.
- 🗂️ **Clean data separation** — user data, logs, cache, and service state live in their own folder, so upgrades never trample your settings or history.
- 🚀 **Self-updating runtime** — the autopilot checks for newer builds and keeps the pipeline current without you hunting down releases.
- 🧩 **Community-shaped and open to contributions** — feature requests, source suggestions, and pipeline tweaks from users regularly make it into releases. If something's missing, the door's open.
- 🛡️ **Factual QA as a first-class citizen** — not an afterthought. Claims get flagged, sources get checked, and you get a chance to review before publishing when you want the final say.

## Commands

Welcome to the command deck — everything the autopilot can do is a message away. Each command starts with a slash, accepts a few friendly options, and answers in plain language, so you can run the whole newsroom from one chat window.

**🚀 Autopilot lifecycle**
- `/start` — bring the autopilot online and print a quick status card.
- `/pause` — gracefully pause collection and publishing; in-flight jobs finish cleanly.
- `/resume` — wake the autopilot back up and refill the queue.
- `/status` — see the current mode, queue depth, next scheduled publish, and last run summary.
- `/restart` — reload the runtime without touching your saved data.

**📥 Source collection**
- `/sources add <feed>` — register a news source by name or feed address.
- `/sources remove <feed>` — stop watching a source without deleting its history.
- `/sources list` — show every watched source with its health and last fetch time.
- `/sources test <feed>` — dry-run a fetch so you know it works before going live.
- `/fetch once` — pull a single round of items immediately, outside the schedule.

**✍️ Rewriting & editorial QA**
- `/rewrite <id>` — re-run the AI rewrite on a queued item with factual QA enabled.
- `/qa <id>` — inspect the factual verification report for a specific item.
- `/tone set <style>` — choose the voice for rewrites (neutral, punchy, analytical, and more).
- `/dedupe scan` — sweep the queue for near-duplicates and cluster them for review.
- `/dedupe threshold <value>` — tune how strict duplicate detection should be.
- `/preview <id>` — read the final draft exactly as subscribers will see it.

**📤 Telegram publishing**
- `/publish <id>` — send a reviewed item to your channel right now.
- `/schedule <id> <time>` — queue an item for a specific moment.
- `/queue` — list everything waiting to go out, with positions and timestamps.
- `/queue clear` — empty the pending queue after a confirmation prompt.
- `/channels` — show connected channels and which one is the active target.

**⚙️ Configuration & diagnostics**
- `/config show` — display the current settings in a tidy summary.
- `/config set <key> <value>` — adjust a single option on the fly.
- `/logs tail` — stream the most recent runtime entries.
- `/health` — run a quick self-check across sources, queue, and publishing.
- `/export` — package your configuration and history for a backup.

**🌱 Community & feedback**
- `/feedback <message>` — send a note straight to the maintainers.
- `/changelog` — read what changed in the latest build.
- `/help` — list every command with a one-line reminder.
- `/about` — learn what the autopilot is and how it is maintained.

Commands are case-insensitive, and most accept an item ID you can grab from `/queue`. If something feels missing, `/feedback` is the fastest way to shape what comes next — this project grows with the people using it.

## Configuration

Getting your autopilot dialed in is where the magic happens — and we've kept it approachable so you can go from zero to published in minutes. Everything lives in a single, human-readable config file inside your `Data` folder, and every option ships with a sensible default so the bot runs beautifully even if you never touch a thing.

**Channels & destinations.** Point the autopilot at one or many Telegram channels, set your posting cadence, and decide whether you want cross-posting to other networks. Each channel can carry its own voice, schedule, and topic mix, so a single instance can happily run a whole family of feeds.

**Sources & discovery.** Add RSS feeds, newsrooms, and curated watchlists. The collector respects per-source priorities, time windows, and fetch intervals, and quietly retires sources that go stale. Community-contributed source packs are welcome — if you've found a gem, share it.

**AI rewriting & factual QA.** Choose your preferred provider, pick a tone profile (concise, explanatory, punchy), and tune the rewrite strength. The factual QA layer cross-checks claims against the source material before anything goes out, and the deduplication engine keeps near-identical stories from flooding your channel. Every stage is individually toggleable, so you can run light-touch or full editorial polish.

**Editorial guards.** Language and grammar blockers, paragraph and corruption checks, and the anti-slop filter all run in the final pipeline. Thresholds are adjustable — start with the defaults, then tighten as you learn what your audience loves.

**Scheduling & throughput.** Set quiet hours, daily caps, and burst limits. The queue is persistent, so restarts never lose a draft. You can also preview the queue at any time to see exactly what's coming next.

**Credentials & safety.** API keys and tokens are stored encrypted and never leave your machine. The config wizard walks you through the essentials on first run, and you can re-open it whenever you like — no terminal gymnastics required.

**Profiles & presets.** Save named configurations for different channels or moods, swap between them with a single setting, and export a profile to share with the community. We love seeing what setups people build — drop yours in the discussions and help someone else level up.

**Advanced tuning.** Power users get fine-grained control over retry behavior, provider fallbacks, cache lifetimes, and logging verbosity. None of it is required, but it's all there when you want it.

The guiding principle is simple: the autopilot should feel like a friendly co-editor, not a black box. Tweak one knob at a time, watch the preview, and iterate — the whole community is here to help you find your perfect setup. 💙

## FAQ

**Is Telegram Tech News Autopilot really zero-cost to use?**
Absolutely — the entire autopilot is openly accessible to everyone, with no paywalls, no license keys, and no hidden tiers. Everything you see in the Features list is yours to run from day one. The project thrives because the community shapes it, not because of a price tag.

**Which platforms can I run it on?**
It's a portable Windows autopilot — unpack it, launch it, and it goes. No system-wide installs, no dependency wrangling. Keep the folder on a USB stick if you like; your configuration and data travel with it.

**How does the AI rewriting actually work?**
Collected stories pass through a rewriting stage backed by factual QA checks. That means the autopilot cross-references claims before publishing, so your channel gets polished summaries rather than raw scraped text. You can tune tone, length, and style through the Configuration options.

**What stops duplicate stories from flooding my channel?**
Deduplication runs before anything reaches the publishing queue. If the same headline arrives from three sources, you'll see it once. The queue also respects your posting rhythm, so bursts of breaking news get spaced out instead of dumped all at once.

**Do I need to babysit it?**
That's the whole point of the autopilot — it collects, rewrites, checks, deduplicates, and publishes on its own schedule. You can step in anytime via Commands to pause, review, or force a post, but daily operation doesn't require you.

**Can I customize sources and publishing behavior?**
Yes. The Configuration section covers feed sources, posting intervals, rewriting preferences, and channel targets. Most users start with the defaults, then tweak as their channel's voice develops.

**Is this an alternative to premium news-curation services?**
Think of it as a community-built equivalent that stays fully accessible. Instead of paying for a subscription, you get an open pipeline you can inspect, adjust, and extend — and the project grows through contributions from people running real channels.

**Something broke — where do I get help?**
Head to the Support section. The community is friendly and active; describe what happened, mention your version, and someone will usually chime in quickly. Feature ideas are just as welcome as bug reports — many of the current capabilities started as community suggestions.

**How can I contribute?**
Use it, share feedback, suggest improvements, or help others in Support. Every channel that runs smoothly on the autopilot is proof the community-driven model works — and your input keeps it evolving.

## Support

Got a question, hit a snag, or just want to swap ideas for your news pipeline? You're in good company — this project grows because people like you poke at it, break it, and tell us what's missing. Here's how to get the most out of the community side of things.

**🐞 Found a bug?** Open an issue right here on the project tracker with a short description, the steps that led to it, and whatever logs you can grab from the autopilot's own log folder. The more context you share, the faster it gets squashed.

**💡 Got a feature idea?** We love those. Whether it's a smarter deduplication rule, a new rewriting preset, or a fresh way to route posts to Telegram, start a discussion and let's shape it together. Good ideas rarely arrive fully formed — half of what ships started as a rough suggestion in a thread.

**🛠️ Want to contribute?** Pull requests are genuinely welcome. Fork the project, keep changes focused, and describe what problem you're solving. Docs tweaks, config examples, and translation improvements count just as much as code.

**🧪 Running into an odd QA result?** The factual-check and editorial pipeline is the heart of the autopilot, so reports about weird rewrites, missed deduplication, or corrupted paragraphs are especially valuable. Share the source and the output — that pair tells the whole story.

**🤝 Be kind, stay curious.** This is a community-driven project maintained with care in spare hours. Search existing threads before opening a new one, keep discussions on-topic, and remember there's a real person on the other side of every message.

**📣 Spreading the word?** If the autopilot saves you time, tell a friend, star the project, or share your setup story. Every bit of visibility helps more people discover the tool and helps the community grow.

**📦 Version check:** Before reporting anything, confirm you're on the latest release — many quirks are already fixed upstream. Include your version number in each report so we can match it to the right code path.

Thanks for being part of this. Every issue, idea, and pull request makes the autopilot a little sharper for everyone.

## License

This project is released under the MIT License — a permissive, community-friendly license that keeps things simple and open for everyone.

In plain terms, that means you're welcome to use, copy, modify, merge, publish, distribute, sublicense, and share copies of Telegram Tech News Autopilot, whether for personal projects, your own community channels, or larger collaborative efforts. The only conditions are the usual ones: keep the original copyright notice and this permission notice included in all copies or substantial portions of the software.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability — whether in an action of contract, tort, or otherwise — arising from, out of, or in connection with the software or the use or other dealings in the software.

We genuinely believe in building this in the open and alongside the community. If you improve the autopilot, fix a rough edge, or add a feature you find useful, consider sharing it back — contributions, ideas, and feedback are always appreciated. The goal is to keep Telegram Tech News Autopilot evolving as a reliable, transparent, and approachable tool for anyone who wants to automate their tech news workflow.

Happy automating — and thanks for being part of the journey.