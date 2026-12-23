# Yoonsang Hwang
Personal site: https://yoonsa.ng
Product Manager for Samsung Electronics by day — vibe coder and 3D printing enthusiast by night.
## Currently building
**LanguageDiff** — I play League on the LATAM server to learn Spanish. It never worked: how are you supposed to learn from chat you can't understand a word of? So I built the thing that was missing. A desktop overlay that reads in-game chat and translates it in real time. Still haven't learned Spanish. But at least now I know what my team is saying. Currently at 0.3.5, and it updates itself now.

**OneCable** — Every screen in my house is on the home network, but the TV feed coming into the house arrives as a single stream. So I built the distribution layer myself: a small relay in Rust, running on a Raspberry Pi on my LAN, that takes the one incoming stream and serves it to every TV and phone in the house. It's been running my living room ever since.

## Built
**opencode-bridge** — I delegate most of my life to one AI. The coding went to a second one. That made me the cable between them, copying prompts one way and pasting results back the other. A human USB cable. So I built the bridge and fired myself from that job. The two AIs talk directly now.

**orbi-sxr80-ssh** — My router is mine, but the stock firmware didn't get the memo: no SSH, no shell, no way in. So I found a door Netgear shipped themselves — not a bug, a feature — and put my own lock on it. Persistent key-only SSH on stock firmware, no reflash, fully reversible. The router still thinks everything is normal.

**deal-hunter** — The best deals on the internet are mistakes — a $2,280 laptop listed at $86 — and they're fixed within the hour. I kept reading about them the next day, in past tense. So I built a poller that watches the deal feeds every few minutes and queues anything that smells like a genuine glitch for a human to verify. It never buys anything. It just makes sure I hear about it while the price is still wrong.

**see-bar** — Every AI I use runs on API keys, and mine were scattered everywhere — a note here, a text file there — so every time I needed one, I'd forgotten where I'd saved it. I cursed. Many, many times. And I never knew what a key had left until something died mid-task. So now they all live in a bar on the left edge of my screen: encrypted on my PC, Windows Hello before one reveals itself, every balance and plan limit in one glance. Hence the name. Korean speakers, say it out loud.
