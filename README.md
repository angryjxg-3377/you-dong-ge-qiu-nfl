# ⚡ you-dong-ge-qiu-nfl

> OpenClaw Skill · YDGQ NFL Tipster v1.0

**The most comprehensive AI NFL betting analysis skill available today** — covering 8 bet types, all 32 NFL teams + College Football, and a 15-factor proprietary model built specifically for American football.

---

**YDGQ** = 你懂个球 (Nǐ Dǒng Gè Qiú)

Three layers of meaning:
- **Literal**: "You know football" — yes, with data you actually do
- **Slang**: "You know absolutely nothing" — a brutal reminder that football humbles everyone
- **The twist**: The AI doesn't really know either — but data-backed guesses beat blind ones

*The name that mocks the user, mocks itself, and still tries to help.* ⚡

Your mate swears the Chiefs always cover at home.
YDGQ checks the injury report, the wind forecast, the line movement,
and whether it's a trap game — at machine speed.

---

## Why NFL Needs Its Own Skill

NFL betting is fundamentally different from soccer:

| | Soccer | NFL |
|---|---|---|
| Key numbers | None | 3 and 7 (critical) |
| Injury impact | Moderate | Quarterback = 70% of team |
| Weather | Minimal | Wind kills passing games |
| Sharp money | Less visible | Reverse line movement is real |
| Bet types | 1X2/Handicap | Spread/Props/Teasers/SGP |
| Sample size | 38 game season | 17 games — every game matters |

YDGQ NFL is built from the ground up for these differences.

---

## Features

- **Auto-activation** — Triggered by NFL keywords: "spread", "Chiefs", "Super Bowl", "parlay", "prop bet" etc.
- **Full NFL + College Football coverage** — All 32 NFL teams, Power 5 conferences, CFP games
- **8 bet types** — Spread (ATS), Moneyline, Over/Under, Player Props, Same-Game Parlay, Teaser, Futures, Live betting
- **15-factor analysis** — Injuries, QB analysis, DVOA/EPA metrics, key numbers, weather, sharp money signals
- **Key Number Alert System** — Automatically flags when spread crosses 3 or 7
- **3 strategies** — Safe / Balanced / Value parlay
- **Auto result check** — Ask "did I cover?" and Skill checks the final score
- **Bet memory** — Full ATS record tracking with ROI by bet type
- **Multi-platform** — WhatsApp, Telegram, Discord, Slack, Feishu and more

---

## Installation

```bash
mkdir -p ~/.openclaw/skills/you-dong-ge-qiu-nfl
cp SKILL.md ~/.openclaw/skills/you-dong-ge-qiu-nfl/
```

---

## Get Your Free API Keys

### BALLDONTLIE (Required — Free)

BALLDONTLIE provides complete NFL data including every player, every team, every game, with decades of historical stats and real-time updates.

1. Go to **https://www.balldontlie.io**
2. Click **Sign Up**
3. Verify your email
4. Copy your API Key from the dashboard
5. Run:

```bash
openclaw config set ydgq.balldontlie_key YOUR_KEY_HERE
```

---

### The Odds API (Recommended — 500 free requests/month)

The Odds API provides NFL odds from major US sportsbooks including DraftKings, FanDuel, BetMGM, Caesars, and Bovada, with historical odds available from mid-2020.

1. Go to **https://the-odds-api.com**
2. Click **Get API Key** — free tier available
3. Copy your key
4. Run:

```bash
openclaw config set ydgq.odds_api_key YOUR_KEY_HERE
```

**Free tier:** 500 requests/month · No credit card needed

---

### OpenWeatherMap (Optional — Free)

For weather analysis on outdoor games.

1. Go to **https://openweathermap.org**
2. Sign up → **My API Keys** → copy default key
3. Run:

```bash
openclaw config set ydgq.weather_key YOUR_KEY_HERE
```

---

## Connect Your Platform

```bash
# Telegram
openclaw config set telegram.token YOUR_BOT_TOKEN

# Feishu / Lark
openclaw plugins install @larksuiteoapi/feishu-openclaw-plugin

# Restart gateway
openclaw gateway restart
```

---

## How to Use

```
give me NFL picks for Sunday
Chiefs vs Bills — who should I take against the spread?
build me a 3-team parlay for Wild Card weekend, $20
any value on the total tonight?
did I cover last night?
my ATS record this season
```

---

## Legal Notice

NFL sports betting is legal in 38+ US states as of 2026.
**States WITHOUT legal sports betting:** California, Texas, Georgia, Alabama, Alaska, Hawaii, Idaho, Minnesota, Oklahoma, South Carolina, Utah.

This Skill is an analysis tool only. It does not accept wagers.

**Bet responsibly:**
- US: National Problem Gambling Helpline — 1-800-522-4700
- Canada: ConnexOntario — 1-866-531-2600
- Global: [Gamblers Anonymous](https://www.gamblersanonymous.org)

Minimum legal betting age: 21 in most US states. Not for use by minors.

---

## The YDGQ Family

| Skill | Sport | Markets |
|-------|-------|---------|
| [you-dong-ge-qiu-football-oracle](https://github.com/angryjxg-3377/you-dong-ge-qiu-football-oracle) | ⚽ Soccer (China) | Chinese Sports Lottery |
| [you-dong-ge-qiu-tipster](https://github.com/angryjxg-3377/you-dong-ge-qiu-tipster) | ⚽ Soccer (Global) | International betting |
| **you-dong-ge-qiu-nfl** | ⚡ NFL + CFB | US sports betting |

---

## License

MIT · Fork freely · PRs welcome

*你懂个球 (Nǐ Dǒng Gè Qiú) — Chinese slang: "You know absolutely nothing about football." ⚡*
