# reddit-card-scout

A self-hosted, read-only Reddit monitoring tool for Magic: The Gathering finance research. Aggregates public post data across MTG subreddits to surface cards with unusual community interest — a leading indicator of price movement.

**Personal use only. No posting, voting, or any write operations. No commercial use.**

---

## What It Does

Reddit's MTG community collectively surfaces price signals before they appear on market trackers like TCGPlayer or EDHREC. A card gets discussed in `r/mtgfinance`, cross-posted to `r/EDH`, and shows up in `r/CompetitiveEDH` all within a few hours — and the price moves the next day. Tracking this manually across five subreddits is impractical.

`reddit-card-scout` automates the read-only data collection, scores posts by a set of configurable heuristics, and delivers a private summary notification to the owner. No data is redistributed or published anywhere.

---

## How It Works

```
Reddit API (read-only OAuth2)
        │
        ▼
  Subreddit Poller
  ┌─────────────────────────────────────────┐
  │  r/mtgfinance     r/magicTCG            │
  │  r/EDH            r/CompetitiveEDH      │
  │  r/ModernMagic                          │
  └─────────────────────────────────────────┘
        │
        ▼
  Keyword & Signal Analyzer
  ┌─────────────────────────────────────────┐
  │  • Card name detection                  │
  │  • Price-signal keyword scoring         │
  │  • Post velocity (score/comment rate)   │
  │  • Cross-subreddit co-occurrence        │
  └─────────────────────────────────────────┘
        │
        ▼
  Local SQLite Store → Private Telegram Notification
```

---

## Architecture

The tool is implemented as a **stdio MCP (Model Context Protocol) server** in Node.js. It exposes a set of tools that a self-hosted AI agent (running on a personal NAS) can call on a scheduled basis. The agent is responsible for orchestration and notification delivery; this repo is solely the Reddit data layer.

### MCP Tools Exposed

| Tool | Description |
|---|---|
| `get_hot_posts` | Fetch current hot posts from a subreddit |
| `search_subreddit` | Search a subreddit for a specific card name or keyword |
| `get_post_comments` | Retrieve top-level comments on a post |
| `scan_card_mentions` | Cross-subreddit scan for a card name with signal scoring |
| `get_trending_cards` | Aggregate scan across all target subreddits, returns ranked signal list |

### Signal Scoring Heuristics

Posts are scored on:

- **Upvote velocity** — score per hour in the post's first window
- **Comment velocity** — comment count per hour
- **Keyword presence** — weighted match against a configurable keyword list
- **Cross-subreddit co-occurrence** — same card appearing in 2+ subreddits within a time window
- **Award presence** — heavily awarded posts receive a signal boost

**Positive keywords (weighted):** `buyout`, `spike`, `spec`, `unbanned`, `banned`, `broken`, `staple`, `reprint`, `commander staple`, `sleeper`, `going up`, `buy now`, `price jump`

**Filter keywords (reduce noise):** `alter`, `proxy`, `fake`, `foil alter`, `playtest`

---

## Technical Details

- **Language:** Node.js (ES modules)
- **Auth:** OAuth2 application-only credential flow (no user account required for read operations)
- **Transport:** stdio (MCP protocol)
- **Storage:** Local SQLite for deduplication and historical signal tracking
- **Rate limiting:** Self-imposed cap well below Reddit's 100 QPM free tier limit. Polling interval is configurable; default is every 4 hours per subreddit.
- **Write operations:** None. The application never posts, comments, votes, reports, or performs any action that modifies Reddit state.

---

## Target Subreddits

| Subreddit | Rationale |
|---|---|
| `r/mtgfinance` | Primary finance discussion, buyout alerts, spec targets |
| `r/magicTCG` | General community; early buzz on new/spoiled cards |
| `r/EDH` | Commander format; largest MTG audience, drives staple demand |
| `r/CompetitiveEDH` | High-power Commander; surfaces competitive staples early |
| `r/ModernMagic` | Modern format finance signals |

---

## Privacy & Data Handling

- Only **publicly accessible** post data is read (title, score, comment count, timestamp, post ID)
- No user profile data, private messages, or account information is accessed
- No data is stored beyond the local SQLite database on the owner's personal server
- No data is shared with, sold to, or transmitted to any third party
- The tool operates under a single registered OAuth2 application credential

---

## Setup

> **Note:** This tool requires approved Reddit API access. See [Reddit's API Access Request form](https://support.reddithelp.com/hc/en-us/requests/new?ticket_form_id=14868593862164) for personal/non-commercial projects.

### Prerequisites

- Node.js 20+
- A Reddit account with an approved API application (script type)
- A self-hosted MCP-compatible agent (e.g., [OpenClaw](https://github.com/openclaw/openclaw))

### Environment Variables

```env
REDDIT_CLIENT_ID=your_client_id
REDDIT_CLIENT_SECRET=your_client_secret
REDDIT_USER_AGENT=reddit-card-scout/1.0 (personal use; github.com/YOUR_USERNAME/reddit-card-scout)
POLL_INTERVAL_HOURS=4
SIGNAL_THRESHOLD=15
```

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/reddit-card-scout
cd reddit-card-scout
npm install

---

## Roadmap

- [ ] Core OAuth2 client and token refresh
- [ ] `get_hot_posts` and `search_subreddit` tools
- [ ] Keyword scoring engine
- [ ] SQLite deduplication store
- [ ] `get_trending_cards` aggregator
- [ ] Cross-subreddit co-occurrence detection
- [ ] Configurable subreddit list
- [ ] TCGPlayer price correlation (for signal validation)

---

## License

MIT — personal use. Not intended for commercial deployment or redistribution of Reddit data.

---

## Disclaimer

This tool is a personal research aid for one user. It does not redistribute Reddit content, does not operate at scale, and is not affiliated with or endorsed by Reddit, Wizards of the Coast, or any TCG publisher. All data accessed is publicly available on Reddit.com.
