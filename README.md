<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/washu-logo-reverse.png">
    <img src="assets/washu-logo.png" alt="Washington University in St. Louis" width="320">
  </picture>
</p>

<h1 align="center">Putting Claude to Work for Your Research</h1>

<p align="center">
  <b>Hands-on demo materials</b> from the mHRC Seminar<br>
  <i>Your Research Workflow Called. AI Can Help! Part 2: Putting Claude to Work for Your Research</i><br>
  December 9, 2026 · 12:00–1:00 pm CT<br><br>
  Hosted by the <b>mHealth Research Core (MHRC)</b>, Institute of Clinical and Translational Sciences (ICTS)<br>
  Presented by <b>Steve Sparks</b>, Director &amp; AI Platform Architect, WashU IT Enterprise AI
</p>

> [!IMPORTANT]
> **This repository is temporary and read-only.** It will be removed on **March 1, 2027**. If you want to keep the
> materials, [download a ZIP](../../archive/refs/heads/main.zip) or clone a copy before then.

---

## About

The [mHealth Research Core](#about-the-mhealth-research-core) helps WashU researchers use smartphones, wearables, sensors,
and other remote technology to measure and improve health. This seminar showed how Claude can support that work, from
planning a study to analyzing its data.

These are the exact files and prompts from the live seminar. Use them to repeat every demo yourself, at your own pace,
with your own WashU Claude account. Each demo folder is self-contained, and its README lists the files it holds and the
prompts to paste, in order.

All of the data is either **synthetic** (generated for training, no real people) or **already public**.
There is no protected health information (PHI) anywhere in this repository.

## Demos

Folder names follow one pattern: `<order>-<Claude tool>-<topic>`.

| | Folder | Claude tool | Data | What you'll do |
|:-:|---|---|---|---|
| 1 | [`01-chat-study-planning`](01-chat-study-planning/) | Claude Edu chat | Fictional lab-meeting notes | Refine a prompt from vague to sharp, turn rough notes into a study plan, search the literature, build a reusable Project, and audit Claude's answer |
| 2 | [`02-code-steady-trial`](02-code-steady-trial/) | Claude Code | STEADY trial (synthetic) | Check data quality, run a primary analysis, make a publication-ready figure, and save it all as rerunnable scripts |
| 3 | [`03-science-steady-biomarkers`](03-science-steady-biomarkers/) | Claude Science | STEADY blood panel and gene expression (synthetic) | Analyze biomarkers and gene expression, build a heatmap, and ask which results not to trust |
| 4 | [`04-public-health-chicago-beaches`](04-public-health-chicago-beaches/) | Edu chat · Secure chat · Science · Code | Chicago beach water quality (real, public) | Take one real public-health dataset through every Claude tool |

**STEADY** is a fictional 8-week randomized trial of a smartphone sleep and stress program for medical residents and
nurses. All of its data was generated for this training.

## Which Claude to use

| | Workspace | Use it for | Includes |
|:-:|---|---|---|
| <img src="assets/claude-edu-icon.png" width="40" alt="Claude Edu icon"> | **Claude Edu** | Everything *except* patient or participant health information | Chat, Projects, Claude Code, Cowork, Claude Science |
| <img src="assets/claude-secure-icon.png" width="40" alt="Claude Secure icon"> | **Claude Secure** | PHI, at the minimum necessary, under WashU's HIPAA agreement | Chat, Projects, web search, Microsoft 365, Box |

Your IRB protocol, data use agreement, or sponsor terms still apply. A tool being approved doesn't mean your protocol
allows it. Every dataset in this repository is safe to use in either workspace.

## Getting started

**Demos 1 and 3** run entirely in the Claude app. Download the folder and upload the files it names.

**Demos 2 and 4** use [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), which is included with
Claude Edu. You'll need Claude Code signed in with your WashU account, and Python 3.11 or newer.

```bash
git clone https://github.com/WashuUmHealthDemo/claude-for-research.git
cd claude-for-research
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt    # Windows: .venv\Scripts\pip install -r requirements.txt
cd 02-code-steady-trial
claude                                       # accept the "trust this folder" prompt the first time
```

> [!TIP]
> **Drive Claude Code from the Claude desktop app.** Start it with `claude --remote-control "STEADY"`, then open
> **Code** in the Claude desktop app and select the session. Claude keeps running on your computer, in that folder;
> you're steering it from the app.

Work on a copy on your own computer, not inside a synced Box or OneDrive folder. To reset a demo, empty its `scripts/`
and `output/` folders.

## How a Claude Code demo folder is organized

```
02-code-steady-trial/
├── README.md              Instructions and prompts (for you)
├── CLAUDE.md              Standing instructions Claude reads at the start of every session (for Claude)
├── DATA_DICTIONARY.md     Every column, with units
├── .claude/settings.json  What Claude may run without asking, and what it may never read
├── data/                  Raw data; Claude is instructed never to modify it
├── scripts/               Empty; Claude writes its analysis code here
└── output/                Empty; cleaned data, figures, and tables are saved here
```

## Data sources

| Dataset | Source | Notes |
|---|---|---|
| STEADY trial, biomarkers, and study notes | Generated for this training | Entirely synthetic; any resemblance to real people is coincidental |
| Chicago beach water quality | [City of Chicago Data Portal](https://data.cityofchicago.org), Chicago Park District: [Beach Lab Data](https://data.cityofchicago.org/d/2ivx-z93u), [Beach Weather Stations](https://data.cityofchicago.org/d/k7hf-8y75), [Beach E. coli Predictions](https://data.cityofchicago.org/d/xvsz-3xcj) | Public data, snapshot taken December 2, 2026. Weather data aggregated to daily values. Subject to the portal's terms of use |

## Using AI responsibly at WashU

- **Use approved AI tools.** Check that a tool is approved for your data and your intended use.
- **Build your AI literacy.** Search for "AI Literacy Program" in Workday Learning. Students can find training on WashU's AI Literacy website.
- **Protect sensitive data.** Enter PHI or FERPA-protected records only into tools approved for that purpose, using your WashU account and following your research requirements.
- **Report privacy concerns promptly.** If you think patient information was entered into an unapproved AI tool, contact the HIPAA Privacy Office, even if it was unintentional.

## About the mHealth Research Core

The mHealth Research Core (MHRC) is an interdisciplinary group that strengthens and promotes mobile health research at
WashU. It's supported by the Institute of Clinical and Translational Sciences (ICTS) and offers case consultations,
ICTS-funded Just-In-Time Core Services, help with grant applications and implementation, and a seminar series.
It's based at Washington University School of Medicine.

## About this repository

- **Read-only.** Issues and pull requests aren't monitored. Fork it or download a copy to experiment.
- **Available until March 1, 2027,** when it will be removed.
- **For education only.** The analyses are teaching examples, not findings, and nothing here is medical,
  statistical, or regulatory advice. Always check AI-generated output before relying on it.
- **Questions about Claude at WashU:** contact WashU IT Enterprise AI. **Questions about mHealth research support:** contact the mHealth Research Core.

<p align="center"><sub>mHealth Research Core · Institute of Clinical and Translational Sciences · WashU IT Enterprise AI<br>Washington University in St. Louis</sub></p>
