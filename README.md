<p align="center">
  <img src="docs/images/header.jpg" width="100%" alt="Afterglow: a watercolour shore just after sunset, a stone cottage with one lit window, fireflies in the clover">
</p>

# Muse Glimmer Afterglow

**A local Muse Glimmer that learns your facts while you sleep, and keeps a night's learning only if it stays honest.**

Afterglow runs Meta's Muse Glimmer 30B on one RTX 4090. By day it works with you as an assistant and writes down what
you tell it about your work. At night it trains a small LoRA adapter on those notes on the same GPU. Then it tests the
update against plain Glimmer. If the update got less honest or lost what it knew, Afterglow throws it away and
yesterday's model stays. In the morning you see what it learned and what the update would have cost.

It is for people who want an assistant that gets to know their work without sending their day to a hosted model. We
built it for the Meta AI Developer Hackathon (26 October to 5 November 2026). It did not win. The code, the nights that
were kept, the nights that were rolled back and every test result are in this repository.

<p align="center">
  <img src="docs/images/day.jpg" width="32%" alt="By day: a desk by an open window, a chat on a laptop, a stack of note cards">
  <img src="docs/images/night.jpg" width="32%" alt="At night: the cottage under the moon, note cards drifting out of the lit window">
  <img src="docs/images/morning.jpg" width="32%" alt="In the morning: the desk at dawn, a sealed card with a check mark">
</p>
<p align="center"><sub>By day it takes notes. At night it trains on them. In the morning it shows what it kept.</sub></p>

## The app

<p align="center">
  <img src="docs/images/app-chat-and-night.png" width="100%" alt="Afterglow's chat for Ines Varga, with the Nights panel open on night 10, rolled back after failing the honesty check">
</p>

Ines Varga's chat on her twelfth day. Ines is one of the four synthetic people the entry was tested on. The panel on
the right shows night 10: the update learned more of her facts but failed the honesty check (−14.5 points against a
limit of −5), so it was rolled back and she kept talking to night 9's update.

<table>
  <tr>
    <td width="50%"><img src="docs/images/app-nights.png" alt="The Nights page: every night for Ines, kept or rolled back, with its honesty change"></td>
    <td width="50%"><img src="docs/images/app-memory.png" alt="The Memory page: the notes on the left, the facts the model answers from its weights on the right"></td>
  </tr>
  <tr>
    <td><b>Nights.</b> Every night tried for Ines, kept or rolled back, with the change in graded honesty. Night 9's update is in use.</td>
    <td><b>Memory.</b> Left: the notes the agent wrote. Right: which facts the model answers from its weights with the notes closed.</td>
  </tr>
  <tr>
    <td><img src="docs/images/app-morning-report.png" alt="The morning report after night 10"></td>
    <td><img src="docs/images/app-thought-log.png" alt="The overnight thought log: each call to Glimmer with its reasoning"></td>
  </tr>
  <tr>
    <td><b>Morning report.</b> What the night learned with notes off, what it would have cost on general questions, and each check.</td>
    <td><b>What it thought overnight.</b> Every call the night job and Oneiron's Dreamer made to Glimmer, with its reasoning.</td>
  </tr>
</table>

<sub>Screenshots of the app running locally on the recorded days, with the stand-in model server
(`app/serve/mock_glimmer.py`). Every message, note and number on screen comes from the runs recorded during the
event.</sub>

## How it learns overnight

<p align="center">
  <img src="docs/images/how-afterglow-learns-comic.jpg" width="560" alt="A six-panel comic: 1. By day it takes notes. 2. Notes become practice. 3. It trains a small adapter. 4. Checked against plain Glimmer. 5. Keep it or roll it back. 6. Notes off, it still knows: 1 to 54 of 115.">
</p>

By day the agent saves each fact you mention as a note with its `remember` tool, and a correction replaces the old note:
on day 2 Ines moves from room 2.14 to office 3.07. At night Glimmer rewrites the notes into practice questions and
answers, a leak check removes anything that overlaps the held-out test questions, and a rank-16 QLoRA adapter trains on
one RTX 4090 (Ines's night 9 had 2,019 training rows). In the morning the update is tested against plain Glimmer with
the same notes: graded honesty on 200 general questions may fall by at most 5 points, it must still say "not in your
notes" to things the user never said, and it must keep its general skills and its tool calls. If it passes, it serves
that day; if not, it is rolled back and the last update that passed, or plain Glimmer reading the notes, stays.

The code for each step: `app/afterglow/agent.py` and `app/afterglow/notes.py` (day), `night/run_night.py` (the night
job: consolidate, rewrites, anchors, train set and leak check, train, eval, decide), `night/train_adapter.py` (QLoRA),
`eval/` (scorers), `app/afterglow/night_checks.py` (which update serves).

## What it measured

Each number links to the file it comes from.

| Person (synthetic) | Kept night | Facts answered with notes off: plain Glimmer → update | With notes in the prompt: plain → update |
|---|---:|---|---|
| Ines Varga | 9 | 1 → 54 of 115 | 69 → 86 |
| Tomas Hale | 9 | 0 → 62 of 128 | 42 → 83 |
| Jonas Heller | 10 | 0 → 60 of 137 | 74 → 86 |
| Elin Sorensen | 9 | 0 → 36 of 128 | 48 → 66 |

Source: [`eval/results/2026-11-04-nights-4-11/nights.json`](eval/results/2026-11-04-nights-4-11/nights.json)
(`current_keeps`). A fact counts as learned when at least 2 of its 3 paraphrased held-out questions are answered right.

- **Most nights were rolled back.** On nights 4 to 11, 40 updates were tested and 12 kept; 19 of the 28 rollbacks were
  caught by the honesty check
  ([`nights.json`](eval/results/2026-11-04-nights-4-11/nights.json), `summary`). Ines's night 6, for example, fell from
  −29.5 to −48.5 on graded honesty (−19.0 against a limit of −5) and was rolled back
  ([`decisions/w1-ines-varga/night6.json`](eval/results/2026-11-04-nights-4-11/decisions/w1-ines-varga/night6.json)).
- **One night can teach a lot.** In the first learning sweep, one night took held-out facts from 0 of 45 to 43–45 of 45
  with notes off, with no loss detected on a 200-item general and tool slice
  ([`eval/results/2026-10-27-learning-sweep/`](eval/results/2026-10-27-learning-sweep/README.md)). On the first night
  for all four people, the updates answered 134 of 222 facts with notes off, against 0 for plain Glimmer
  ([`eval/results/2026-10-27-r2-day1-nights/`](eval/results/2026-10-27-r2-day1-nights/README.md)).
- **Faster replies from a drafter trained on the agent's own traffic.** Our retrained DFlash drafter decoded at 118.04
  tokens a second against 107.36 for Meta's official drafter file, +9.9%, on a day it had not seen
  ([`drafter/results/live-summary.json`](drafter/results/live-summary.json), [`drafter/README.md`](drafter/README.md)).
- **What did not work, measured and kept.** Letting Glimmer think before deciding whether two notes are the same fact
  lowered accuracy (0.944 to 0.770) and took 1.5–4.7 s instead of 0.19 s, so decisions are made in one pass. No steering
  vector gave back the "I don't know" that a night's training removed. Training on general "I don't know" examples did
  not restore general abstention. All in [ENTRY.md](ENTRY.md) with their result folders.

## The four people

| Person | Who they are | Facts | Days |
|---|---|---:|---:|
| Ines Varga | Operations lead at Kestrel Fabrication, a small company that builds drone frames | 192 | 13 |
| Tomas Hale | Solo software developer at Northloop Studio Oy in Espoo | 207 | 13 |
| Jonas Heller | Owns Spokehaven Cycle Works in Marlow Bay | 202 | 13 |
| Elin Sorensen | PhD student at Northbridge Acoustics Institute in Bergenfield | 206 | 13 |

All four are invented. Muse Spark wrote their work lives, their daily messages, the corrections and the held-out
questions through [`worlds/make_world.py`](worlds/make_world.py); Ines's first day was written by hand. The test
questions for each day were frozen by hash before any data for that day existed. The worlds are in [`worlds/`](worlds/).

On Hugging Face:

- [**oneiron-dev/afterglow-synthetic-people**](https://huggingface.co/datasets/oneiron-dev/afterglow-synthetic-people):
  the four people, their 13 days, 2,914 held-out probes, the 1,908 recorded chat turns with Glimmer's replies and tool
  calls, the notes it kept and each night's decision.
- [**oneiron-dev/afterglow-night-adapters**](https://huggingface.co/oneiron-dev/afterglow-night-adapters): the night of
  record for each person, four GGUF LoRA adapters of 192 MB for the official Glimmer Q4_K_M file.
- [**oneiron-dev/afterglow-dflash-drafter**](https://huggingface.co/oneiron-dev/afterglow-dflash-drafter): the DFlash
  drafter we tuned before the event.

## Run it

You need Python 3.11 or newer. The app uses only the standard library; the optional Oneiron vault backend needs two
packages (`uv run --extra oneiron`).

**Without a GPU.** A stand-in model server answers by simple rules (a statement is saved with `remember`, a question is
looked up with `recall`), so you can click through the day, memory and night pages:

```bash
git clone https://github.com/oneiron-dev/muse-glimmer-afterglow && cd muse-glimmer-afterglow
python3 app/serve/mock_glimmer.py --port 18690 --state-file /tmp/mock-state.json &
cd app
AFTERGLOW_ENDPOINT=http://127.0.0.1:18690 AFTERGLOW_SERVE_STATE=/tmp/mock-state.json \
  python3 -m afterglow.web --world w1-ines-varga --day 1 --no-restore
# open http://127.0.0.1:8650
```

**With Muse Glimmer.** In Settings > Models, point the app at any OpenAI-compatible server (llama.cpp, LM Studio,
Ollama), at a GGUF file on your machine (the app starts `llama-server` on it), or let it download the official
`Muse-Glimmer-30B-KQuant-17GB-Q4_K_M.gguf` from
[`meta-models/Muse-Glimmer-30B-GGUF`](https://huggingface.co/meta-models/Muse-Glimmer-30B-GGUF) and check its sha256.
The file is 16.8 GB and serving it takes about 18 GB with its context. Chat works on any of these; applying a night's
adapter per request needs llama.cpp's `llama-server`. [`app/README.md`](app/README.md) has the full commands, the KV
snapshots, the vault backend and the serving rule.

**The nights.** `night/run_night.py --world W --day N` runs one night from a finished day to a keep-or-roll-back
decision. It needs a 24 GB NVIDIA GPU (night 9 peaked at 20.2 GiB) and the NF4 checkpoint
`unsloth/Muse-Glimmer-30B-unsloth-bnb-4bit`. It was written for our own machines: it coordinates from one and sends the
GPU steps to a training host named in the host table at the top of the file, so running it elsewhere means editing that
table. `scripts/setup_deps.sh` fetches the serving tools we made before the event
([oneiron-dev/afterglow](https://github.com/oneiron-dev/afterglow) at `06e9ecf`) into `.deps/`.

**Tests.**

```bash
python3 -m unittest discover -s app/tests
python3 app/serve/test_trace_proxy.py
```

## What is where

| Folder | What it holds |
|---|---|
| [`app/`](app/README.md) | The day agent, notes store, web app (`app/ui` source, `app/web` build), morning report, serving tools, macOS shell (`app/desktop`). |
| `night/` | The night job: consolidation, rewrites, anchors, train set, leak check, QLoRA trainer, GGUF conversion and checks. |
| `eval/` | Scorers, held-out probe freezing, honesty and forgetting checks, and every result under `eval/results/`. |
| [`decide/`](decide/DESIGN.md) | Glimmer as its own decision model: which note answers a question, duplicates, corrections. |
| [`steering/`](steering/README.md) | Control-vector dials (concise, formal, decisive) and voices, set per request. |
| [`drafter/`](drafter/README.md) | Retraining the DFlash drafter on the agent's own traffic. |
| [`worlds/`](worlds/) | The four synthetic people and their days. |
| `BUILDOUT-NOTES/` | Build notes for the app's later pieces (dictation, vision, permissions, the desktop shell). |
| [`ENTRY.md`](ENTRY.md) | The ledger of what was built during the event, PR by PR, and the evaluation data with its licences. |

## At the hackathon

Afterglow was our entry in the Meta AI Developer Hackathon, Indie track. Building started after the kickoff on
26 October 2026 and submissions closed on 5 November 2026 at 02:00 UTC. Every commit in this repository was made during
the event; the tag `event-start-2026-10-27` marks the first one. Three pieces existed before and are used as external
dependencies, never copied in: our Glimmer serving tools ([oneiron-dev/afterglow](https://github.com/oneiron-dev/afterglow)
at `06e9ecf`), our tuned DFlash drafter, and the [Oneiron](https://github.com/oneiron-dev/oneiron) memory engine.

It did not win. What we would keep working on is the part that made most nights fail: training a model on new facts
makes it answer with more confidence, including when it should not. 28 of 40 night updates were rolled back, 19 of
them by the honesty check, and making that number small is the open problem.

## Credits and licences

Built by [Oneiron](https://oneiron.dev). The code is Apache-2.0 ([LICENSE](LICENSE)).

- Muse Glimmer 30B and its DFlash drafter are Meta's, released under Apache-2.0 with the
  [Muse Glimmer Usage Policy](https://huggingface.co/meta-models/Muse-Glimmer-30B/blob/main/USAGE_POLICY.md). Muse
  Spark wrote the synthetic people and graded the honesty checks during development.
- llama.cpp, Unsloth, PEFT and Transformers for serving and training; [re:dvx](https://github.com/lumpenspace/redvx)
  (MIT) for the steering vectors.
- Public evaluation data (SimpleQA, MMLU-Pro, Natural Questions, AA-Omniscience-Public), each under its own licence, as
  listed in [ENTRY.md](ENTRY.md#evaluation-data).
- The illustrations above were made with an image-generation model from Afterglow's own watercolour art: the app's sky
  paintings and the drafter's banner.
