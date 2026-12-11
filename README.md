# VCloud Casa Consulting

Business systems built to outlive the vendor that sold them.

Small consultancy, Singapore. Twenty-plus years of enterprise applications, billing, POS, CRM and
security work behind it. We run our own hardware and our own software, because you cannot honestly
advise on systems you have never had to keep alive at two in the morning.

---

## What we build

### AI Translator — speech translation with no cloud in the loop

Real-time speech translation across English, Vietnamese, Thai, Chinese and Indonesian, running on two
GPUs in our own rack. Recognition, drafting and final translation all happen locally; no audio leaves
the building.

Settled captions land about **2.5 seconds** after the speaker stops. Provisional lines scroll while
they are still talking, roughly one per second.

The hard part was never the models. It was making a single-slot inference server behave itself during
a live conversation: separate models for drafts and final captions so a draft can never queue in front
of a caption, language pinning for drafts only, and a doubt rule that says "unclear" rather than
inventing a fluent wrong sentence. It runs on a phone browser, one button, standing up.

[The full write-up, with the measurements →](https://github.com/devteamvcloud/ai-translator)

### HomeLab — the estate this work runs on

Two Proxmox hosts, two NAS units, our own DNS resolver, a self-hosted mesh VPN and a gateway with
single sign-on. Everything virtualised, everything backed up, and every restore rehearsed — a backup
nobody has restored is a hope, not a backup.

This is our development environment and our reference architecture. It is the same shape we propose to
a client who has decided to stop renting their own infrastructure.

[What running it has taught us →](https://github.com/devteamvcloud/homelab)

### TradingBot — research discipline before money

A deterministic execution engine on a testnet, plus an offline harness for evaluating strategies:
walk-forward testing, explicit cost modelling, probability of backtest overfitting, pre-registered
kill criteria.

The most useful thing it has done is kill our own best-looking strategy. On a survivorship-free panel
it landed in the 8th percentile of 120 matched random draws — worse than random, and better to learn
that in a harness than with money. We withdrew the result and wrote down why.

No language model sits in the trade path. Nothing here is investment advice and no client funds are
involved.

[How the strategy died, in numbers →](https://github.com/devteamvcloud/trading-bot)

---

Those three links open **write-ups, not source code**: what the system does, how it is put together,
what it measured, and what went wrong. The code itself stays in our rack. We describe our work; we do
not hand out the engines.

---

## Selected client work

Described by shape only. Client names are confidential by default; references on request.

**Quotation and job-costing for a landscaping contractor** — site-visit notes and voice recordings
in, a priced planting schedule out. English and Mandarin input, spoken or written, handled on the
same page. In development; details under NDA.

*(further client engagements to be added as they are cleared for description)*

---

## Open projects

Tools we give away, because we use them ourselves.

| project | what it is |
|---|---|
| **[handover-browser](https://github.com/devteamvcloud/handover-browser)** | A real browser your AI agent can drive, on a screen you can watch and take over. Two doors into one Chrome, and cut/paste that works both ways between your desktop and it. |

---

## How we work

- **Boring where it counts.** The plumbing should be too dull to think about. The cleverness goes
  where the client can feel it.
- **Operational reality.** Power, heat, failure modes and the person on call at 3am are part of the
  design, not the cleanup.
- **We tell you when something will not work.** Including when it is something we built.
- **Own your data.** Local-first by default, cloud where it genuinely earns its place.

---

## Working with us

devteam@vcloudcasa.co · [vcloudcasa.co](https://vcloudcasa.co)

We take on a small number of projects at a time. If you have a system that has quietly become
load-bearing and nobody wants to touch it, that is the conversation we are good at.
