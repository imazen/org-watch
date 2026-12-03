# org-watch

<!-- crates.io:skip-start -->
[![CI](https://img.shields.io/github/actions/workflow/status/imazen/org-watch/watch.yml?branch=main&style=flat-square&label=CI)](https://github.com/imazen/org-watch/actions/workflows/watch.yml)
<!-- crates.io:skip-end -->

<a href="#license--support">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.imazen.io/badges/org-watch-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://www.imazen.io/badges/org-watch-light.svg">
    <img alt="Imazen Support org-watch spec plate" src="https://www.imazen.io/badges/org-watch.svg">
  </picture>
</a>

Notifies you when **anyone other than you** interacts with a repo in the `imazen` org —
issues, PRs, comments, and reviews — so third-party activity stands out from your own
flood of GitHub notifications.

GitHub can't do this natively: watching a repo still emails you about your own actions
and buries everything in bot noise. This is a small scheduled sweep that filters to the
signal you actually want.

## What it catches

Every 30 minutes (tunable — see the `cron` in `.github/workflows/watch.yml`) it sweeps the
GitHub Events feed of **every non-archived repo in the org** (public *and* private), keeps only:

- `IssuesEvent`, `IssueCommentEvent` — issue opened/closed/commented
- `PullRequestEvent`, `PullRequestReviewEvent`, `PullRequestReviewCommentEvent` — PR opened/merged/reviewed
- `CommitCommentEvent`, discussion events

...where the actor is **not** you and **not** a bot, then sends the new ones to your notifier
(Telegram / ntfy / Pushover / Discord / Slack / … via [Apprise](https://github.com/caronc/apprise),
or SMTP email as a fallback).

Why per-repo events instead of `GET /orgs/{org}/events`: the org feed is **public-only**
and silently misses all private repos. The authenticated per-repo feed covers both and
attributes the real actor of each action. Filtering by event type makes it immune to your
own push noise.

Bots are excluded by `[bot]` suffix **plus** an explicit denylist for the suffix-less
ones that actually show up here — `Copilot`, `codecov-commenter`, `dependabot`, etc.
(see `WATCH_BOT_DENYLIST` in `watch.py`).

## Setup (3 steps)

**1. Create a GitHub token** that can read every repo's events (incl. private) and
read/write one Actions variable:
- **Classic (easiest):** https://github.com/settings/tokens/new → check **`repo`** + **`read:org`**.
  (If you're on the *fine-grained* page you won't see these checkboxes — that's the wrong page.)
- **Fine-grained (alt):** https://github.com/settings/personal-access-tokens/new → owner `imazen`,
  All repositories; Repository permissions: Metadata=Read, Contents=Read, Issues=Read,
  Pull requests=Read, **Variables=Read and write**.

**2. Pick a notifier** and get its [Apprise](https://github.com/caronc/apprise/wiki) URL — no
email account needed. Telegram is a good default (free + private):
- **Telegram:** DM `@BotFather` → `/newbot` → copy the bot token; get your numeric chat id
  (DM the bot once, then open `https://api.telegram.org/bot<token>/getUpdates`); URL = `tgram://<token>/<chatid>`
- **Pushover / Discord / Slack / ntfy / 100+ others:** see the Apprise wiki for the URL format.
  Prefer a private service — alerts include private-repo names.

(SMTP email still works as a fallback — fill the commented block in `.env.example` instead.)

**3. Wire it up:**

```bash
cp .env.example .env      # fill in ORG_READ_TOKEN + APPRISE_URL
./setup.sh                # pushes them as repo secrets/variables (needs gh admin auth)
```

Then send yourself a real test email over the last 3 days:

```bash
gh workflow run watch.yml -R imazen/org-watch -f lookback_min=4320
```

The schedule takes over automatically after that.

## Configuration

Secrets (`gh secret set`): `ORG_READ_TOKEN`, plus either `APPRISE_URL` (notifier) **or** `SMTP_PASS` (email).
Variables (`gh variable set`): for the SMTP fallback only — `SMTP_HOST`/`SMTP_PORT`/`SMTP_USER`/`ALERT_TO`/`ALERT_FROM`. Optionally:

| variable / env          | default            | meaning                                      |
|-------------------------|--------------------|----------------------------------------------|
| `WATCH_ORG`             | `imazen`           | org to watch                                 |
| `WATCH_SELF_LOGINS`     | `lilith`           | comma-sep logins treated as "you"            |
| `WATCH_BOT_DENYLIST`    | *(built-in list)*  | extra bot logins to ignore                   |
| `WATCH_WINDOW_MIN`      | `60`               | steady-state lookback per run (absorbs cron jitter / missed runs) |
| `WATCH_COLD_START_MIN`  | `15`               | first-run lookback (keeps the first run quiet)|
| `WATCH_SEEN_RETAIN_H`   | `24`               | how long to remember alerted event ids (dedup)|
| `WATCH_INCLUDE_ARCHIVED`| off                | also sweep archived repos                     |

## State & dedup

A single repo Actions variable `WATCH_STATE` holds the set of recently-alerted event ids
(pruned to 24h). Each run looks back a generous window and drops anything already in that
set — so cron delays or a missed run never cause a miss, and never double-alert. No commit
noise; the PAT reads/writes the variable directly.

## Local testing

```bash
GH_TOKEN="$(gh auth token)" WATCH_DRY_RUN=1 WATCH_VERBOSE=1 WATCH_STATE_FILE=/tmp/s.json \
  WATCH_LOOKBACK_MIN=129600 python3 watch.py     # 90-day dry run, prints detail, sends nothing
```

`WATCH_VERBOSE=1` prints per-item repo/actor/URL detail. It's **off by default** so the
Actions log (world-readable if this repo is public) never exposes private-repo activity —
only counts. Leave it off in CI; the details go in the email.

## Known limitations

- **Reviews** rely on GitHub emitting `PullRequestReviewEvent` in the per-repo events feed;
  approvals with no comment may not always appear. Issue/PR opens and comments are always covered.
- **Discussions / wiki** events aren't reliably emitted by the Events API.
- GitHub's Events API lags a few minutes and the cron is best-effort; the 60-minute window
  is what makes this reliable rather than instant. For true real-time, switch to an
  org-level webhook (not built here).

## Cadence & cost

Default cadence is **every 30 minutes** (~1,440 Actions-minutes/month on a private repo —
about half the Team plan's 3,000 free minutes). To tighten to 15 min, edit the `cron` to
`*/30` → `*/15` (≈2,880 min/month). Keep this repo **private**: its Actions logs would
otherwise expose private-repo names and who interacted. (Making it public would give free
unlimited minutes but leak that into public build logs.)

## License & Support

**Imazen Support:** Tier 4 — Research / Internal · **Semver API:** Research

Sustainably maintained by [Imazen](https://www.imazen.io). Our business, for the last 15 years, has been entirely focused on providing reliable OSS libraries, tools, and imaging servers to developers. Need our dual-licensed `zen*` codecs or imaging servers in closed-source or SaaS projects? One [All Products Pack](https://www.imazen.io/pricing) commercial-permissive license covers all of them (starting at $1 for qualifying startups/OSS).

## Part of the Imazen Ecosystem

| | |
|:--|:--|
| **Codecs** ¹ | [zenjpeg] · [zenpng] · [zenwebp] · [zengif] · [zenavif] · [zenjxl] · [zenjxl-decoder] · [jxl-encoder] · [zenbitmaps] · [zentiff] · [ultrahdr] |
| Internals & compression | [rav1d-safe] · [zenavif-parse] · [zenavif-serialize] · [zenav1-svt] · [zenflate] · [zenzstd] · [zenhash] |
| Processing & color | [zenresize] · [zenquant] · [zenblend] · [zenfilters] · [zensally] · [zentone] · [zenpixels] · [zenpixels-convert] · [linear-srgb] · [garb] · [zenyuv] · [lcms] |
| Pipeline, metrics & ML | [zenpipe] · [zencodec] · [zencodecs] · [zenlayout] · [zennode] · [zenwasm] · [zensim] · [zensim-regress] · [fast-ssim2] · [butteraugli] · [zenanalyze] · [zenpredict] · [zenpicker] · [zenanalyze-api] · [imazen-26] |
| Rust foundations | [archmage] · [magetypes] · [magemath] · [enough] · [how-far] · [how-far-really] · [whereat] · [zenbench] · [winarm-cpufeatures] · [cargo-copter] · [cargo-read] · **org-watch** |
| Products & catalog | [Imageflow] ([.NET][imageflow-dotnet] · [Node][imageflow-node] · [Go][imageflow-go]) · [Imageflow Server] · [ImageResizer] (C#) · [All 80+ crates & support tiers](https://www.imazen.io/open-source) · [All Products Pack](https://www.imazen.io/pricing) |

<sub>¹ 100% safe, pure-Rust codecs</sub>

[Imazen Open Source](https://www.imazen.io/open-source) · [All Products Pack ($1+)](https://www.imazen.io/pricing) · [@imazen](https://github.com/imazen) · [@lilith](https://github.com/lilith) · [lib.rs/~lilith](https://lib.rs/~lilith)

[zenjpeg]: https://github.com/imazen/zenjpeg
[zenpng]: https://github.com/imazen/zenpng
[zenwebp]: https://github.com/imazen/zenwebp
[zengif]: https://github.com/imazen/zengif
[zenavif]: https://github.com/imazen/zenavif
[zenjxl]: https://github.com/imazen/zenjxl
[zenjxl-decoder]: https://github.com/imazen/zenjxl-decoder
[jxl-encoder]: https://github.com/imazen/jxl-encoder
[zenbitmaps]: https://github.com/imazen/zenbitmaps
[zentiff]: https://github.com/imazen/zenextras
[ultrahdr]: https://github.com/imazen/ultrahdr
[rav1d-safe]: https://github.com/imazen/rav1d-safe
[zenavif-parse]: https://github.com/imazen/zenavif
[zenavif-serialize]: https://github.com/imazen/zenavif
[zenav1-svt]: https://github.com/imazen/zenav1-svt
[zenflate]: https://github.com/imazen/zenflate
[zenzstd]: https://github.com/imazen/zenzstd
[zenhash]: https://github.com/imazen/zenhash
[zenresize]: https://github.com/imazen/zenresize
[zenquant]: https://github.com/imazen/zenquant
[zenblend]: https://github.com/imazen/zenblend
[zenfilters]: https://github.com/imazen/zenpipe
[zensally]: https://github.com/imazen/zensally
[zentone]: https://github.com/imazen/zentone
[zenpixels]: https://github.com/imazen/zenpixels
[zenpixels-convert]: https://github.com/imazen/zenpixels
[linear-srgb]: https://github.com/imazen/linear-srgb
[garb]: https://github.com/imazen/garb
[zenyuv]: https://github.com/imazen/zenjpeg
[lcms]: https://github.com/imazen/lcms
[zenpipe]: https://github.com/imazen/zenpipe
[zencodec]: https://github.com/imazen/zencodec
[zencodecs]: https://github.com/imazen/zenpipe
[zenlayout]: https://github.com/imazen/zenpipe
[zennode]: https://github.com/imazen/zennode
[zenwasm]: https://github.com/imazen/zenwasm
[zensim]: https://github.com/imazen/zensim
[zensim-regress]: https://github.com/imazen/zensim
[fast-ssim2]: https://github.com/imazen/fast-ssim2
[butteraugli]: https://github.com/imazen/butteraugli
[zenanalyze]: https://github.com/imazen/zenanalyze
[zenpredict]: https://github.com/imazen/zenanalyze
[zenpicker]: https://github.com/imazen/zenanalyze
[zenanalyze-api]: https://github.com/imazen/zenanalyze
[imazen-26]: https://github.com/imazen/imazen-26
[archmage]: https://github.com/imazen/archmage
[magetypes]: https://github.com/imazen/archmage
[magemath]: https://github.com/imazen/archmage
[enough]: https://github.com/imazen/enough
[how-far]: https://github.com/imazen/how-far
[how-far-really]: https://github.com/imazen/how-far
[whereat]: https://github.com/lilith/whereat
[zenbench]: https://github.com/imazen/zenbench
[winarm-cpufeatures]: https://github.com/imazen/winarm-cpufeatures
[cargo-copter]: https://github.com/imazen/cargo-copter
[cargo-read]: https://github.com/imazen/cargo-read
[Imageflow]: https://github.com/imazen/imageflow
[Imageflow Server]: https://github.com/imazen/imageflow-dotnet-server
[ImageResizer]: https://github.com/imazen/resizer
[imageflow-dotnet]: https://github.com/imazen/imageflow-dotnet
[imageflow-node]: https://github.com/imazen/imageflow-node
[imageflow-go]: https://github.com/imazen/imageflow-go
