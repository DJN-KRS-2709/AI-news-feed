# AI News Feed

A weekly, taste-aware AI news digest for one specific reader (Dejan).

Each Monday morning at **08:00 Europe/Belgrade**, a GitHub Action fetches the
week's items from Reddit, Hacker News, Substack, lab/tooling blogs, and arXiv;
ranks them against a personal taste profile + accumulated 👍/👎 history using
Claude; picks **at most six**, and emails them via Hostinger SMTP.

Each item has **Up / Down** buttons that open your mail client with a
prefilled subject. Just hit send. A second action polls the inbox via IMAP
every 6 hours, parses the votes, and folds them into next week's ranking.

The taste profile lives in [`data/taste-profile.md`](data/taste-profile.md) — fully
human-editable. The feedback log lives in
[`data/taste-feedback.jsonl`](data/taste-feedback.jsonl) and grows over time.

---

## How it works

```
┌──────────────┐    ┌─────────────┐    ┌─────────────┐    ┌──────────┐
│  Reddit      │    │             │    │  Claude     │    │          │
│  HN          │───►│  fetch.py   │───►│  score.py   │───►│  send    │
│  RSS / blogs │    │  + dedupe   │    │  ranks +    │    │  email   │
│  arXiv       │    │             │    │  summarises │    │  (SMTP)  │
└──────────────┘    └─────────────┘    └─────────────┘    └────┬─────┘
                                              ▲                │
                                              │                ▼
                                       ┌─────────────┐   ┌──────────┐
                                       │ taste-      │   │ inbox:   │
                                       │ profile.md  │   │ 👍/👎    │
                                       │ + feedback  │◄──│ replies  │
                                       │ jsonl       │   │ (IMAP)   │
                                       └─────────────┘   └──────────┘
```

---

## Setup (one-time, ~10 minutes)

### 1. Get an OpenAI API key

Go to https://platform.openai.com/api-keys → **Create new secret key** →
copy the `sk-...` value. You only need a few cents of credit per month.

(Prefer Claude? Set `LLM_PROVIDER=anthropic` as a GitHub Variable and add
`ANTHROPIC_API_KEY` as a Secret instead — see Tuning section.)

### 2. Get a Gmail App Password

Gmail won't accept your normal Google password over SMTP/IMAP — you need a
16-character App Password.

1. Make sure 2-Step Verification is on: https://myaccount.google.com/security
2. Go to https://myaccount.google.com/apppasswords
3. Name it `AI News Feed`, click **Create**, copy the 16-character password
   (it looks like `abcd efgh ijkl mnop` — Google shows spaces, you can
   include or strip them when pasting).
4. Make sure IMAP is enabled in Gmail:
   https://mail.google.com/mail/u/0/#settings/fwdandpop → **IMAP access:
   Enable IMAP** → Save.

### 3. Add GitHub secrets

Repo → **Settings → Secrets and variables → Actions → New repository secret**:

| Name              | Value                                              |
| ----------------- | -------------------------------------------------- |
| `OPENAI_API_KEY`  | The `sk-...` key from step 1                       |
| `MAIL_USER`       | Your Gmail address (e.g. `dejan.krstic2709@gmail.com`) |
| `MAIL_PASS`       | The 16-char App Password from step 2               |

### 4. Add GitHub variables (non-sensitive)

Same screen, **Variables** tab — most have sensible defaults but
`DIGEST_TO` and `FEEDBACK_TO` should be set:

| Name                 | Suggested value                  | Default                |
| -------------------- | -------------------------------- | ---------------------- |
| `DIGEST_TO`          | `dejan.krstic2709@gmail.com`     | (uses MAIL_USER)       |
| `FEEDBACK_TO`        | `dejan.krstic2709@gmail.com`     | (uses MAIL_USER)       |
| `DIGEST_FROM_NAME`   | `AI News Feed`                   | `AI News Feed`         |
| `MAX_ITEMS`          | `6`                              | `6`                    |
| `LLM_PROVIDER`       | `openai` or `anthropic`          | `openai`               |
| `OPENAI_MODEL`       | `gpt-4o-mini` or `gpt-4o`        | `gpt-4o-mini`          |
| `MAIL_SMTP_HOST`     | `smtp.gmail.com`                 | `smtp.gmail.com`       |
| `MAIL_IMAP_HOST`     | `imap.gmail.com`                 | `imap.gmail.com`       |

### 5. Trigger a dry run from the Actions tab

GitHub → **Actions → Weekly AI digest → Run workflow** with `dry_run = true`.
This builds the digest without sending. Look at the uploaded `digest-dry-run`
artifact to inspect the HTML before going live.

### 6. Schedule kicks in automatically

After a successful dry run, the weekly cron fires every Monday at **06:00 UTC**
(08:00 Belgrade) and the feedback sync runs every 6 hours.

---

## Running locally

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env       # then fill in real values
set -a; source .env; set +a

# Just see what the fetchers find — no LLM, no email:
python -m src.main fetch-only

# Build the digest, write HTML to ./out, don't send:
python -m src.main digest --dry-run

# Send for real (only do this when you're sure):
python -m src.main digest

# Pull any 👍/👎 replies from the mailbox:
python -m src.main feedback-sync
```

---

## How feedback works

Each item in the email has two buttons:

- **Up · more like this** → opens mail with subject `[ainews-feedback] up | <id> | <title>`
- **Down · less like this** → same with `down`

Tap → send → done. The `feedback-sync` workflow polls every 6 hours, parses
those subjects, appends to `data/taste-feedback.jsonl`, marks the messages
read, and moves them to a `AI-Feedback-Processed` folder in your mailbox.

The next ranking prompt includes a summary of recent upvotes and downvotes,
so the editorial taste evolves continuously. You can also leave a free-text
note in the body; it gets folded into the feedback log.

---

## Tuning the editorial voice

Two files do the heavy lifting:

- **[`data/taste-profile.md`](data/taste-profile.md)** — your bio, beliefs, what you
  want, what you don't. Edit freely. This is the most powerful lever.
- **[`config.yaml`](config.yaml)** — sources, subreddits, RSS feeds, keyword filters,
  thresholds. Add or remove feeds whenever you find new signal.

After editing, push to `main`. Next Monday's digest uses the new config.

---

## Files at a glance

```
AI-news-feed/
├── .github/workflows/
│   ├── weekly-digest.yml        # 06:00 UTC Mondays; manual run + dry-run option
│   └── feedback-sync.yml        # every 6h; pulls 👍/👎 replies via IMAP
├── data/
│   ├── taste-profile.md         # YOUR taste — edit freely
│   ├── taste-feedback.jsonl     # accumulating votes (auto-managed)
│   └── seen-items.json          # dedupe state (auto-managed)
├── src/
│   ├── fetch.py                 # Reddit, HN, RSS, arXiv fetchers
│   ├── score.py                 # Claude-based ranker + summariser
│   ├── render.py                # HTML email + plaintext fallback
│   ├── send.py                  # SMTP send via Hostinger
│   ├── feedback.py              # IMAP feedback ingest
│   ├── state.py                 # seen-items + feedback persistence
│   ├── models.py                # Item + RankedItem dataclasses
│   └── main.py                  # CLI: digest / feedback-sync / fetch-only
├── config.yaml
├── requirements.txt
└── .env.example
```

---

## Cost estimate

- **OpenAI gpt-4o-mini** ranking ≈ 150 candidates + prompt + JSON output
  → roughly 15 to 25k tokens per week → **~$0.003 to $0.008/week** (~$0.40/year)
- **OpenAI gpt-4o** if you want richer "why this matters" lines
  → **~$0.05 to $0.12/week** (~$6/year)
- **Anthropic claude-sonnet** ≈ **~$0.12 to $0.35/week** (~$18/year); best taste matching
- **Gmail SMTP/IMAP**: free
- **GitHub Actions**: well within the free tier (~3 minutes/week)

Total: pocket change at the gpt-4o-mini default.

---

## Roadmap (when v1 has earned it)

- LinkedIn newsletter ingestion (forward-to-folder + IMAP parser)
- Twitter/X via curated lists + RSSHub fallback
- Self-reflection on taste drift after each weekly digest
- A tiny dashboard at `dejan-krstic.com/news` showing the running history
- Auto-tuning of `taste-profile.md` from accumulated feedback (LLM-summarised PRs)
