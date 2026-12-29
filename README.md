# IP Experiment: pluralistic ignorance in groups

A lab experiment written in **oTree 5** (Python) that studies **pluralistic ignorance**: when people publicly express an opinion they don't hold because of how they think the people around them will react. It is a team project: [who did what](#who-did-what) is below. An earlier experiment on the same question, from my master's thesis, is in [Ignorancia-Pluralista](https://github.com/JoseShota/Ignorancia-Pluralista).

## Design

Each session runs four apps in order: `personal_info` → `stage_1` → `stage_2` → `payment`.

**Stage 1: opinions under social pressure.** For each of 10 binary topics (plus a practice round), participants choose the opinion they would express to their group. They also report their willingness to lie (1–10) and a punishment threshold: the minimum number of opposite-opinion group members to punish (0–10).

**Stage 2: a 10 × 9 grid of scenarios.** Every topic is paired with 9 group compositions, from 1 A / 9 B to 9 A / 1 B, shown as a diagram of a group of ten. In each scenario, participants decide:
1. whether to **pay a fixed cost to judge** someone who publicly expresses the opposite of their private opinion,
2. which opinion they would **express publicly**, and
3. predictions of **how many others paid to judge and how many expressed each opinion**, given their private opinion.

**Payment.** A final invisible app draws one paid scenario and resolves it against the real Stage 1 answers in the session: it samples a group of ten with the treatment's exact A/B split, applies costs and punishments, and pays a bonus for correct predictions. The amounts (cost, punishment, bonus) are session settings in `settings.py`.

Topic order, treatment order and the left/right placement of the answers are randomized per participant.

## Who did what

I wrote every version up to August 2025. From September 2025 the experiment was developed by a team, and Lau Shang led the rewrite into the four separate apps that run today. I wrote about 44% of the code in those apps.

| Part | Who wrote it |
|---|---|
| Versions up to August 2025: `survey_phase/`, `experiment_*_logic/`, `base_exp_phase_1/`, `actual_exp_phase_v2/` | José Miguel Bustamante |
| `actual_exp_phase_1/` | José Miguel Bustamante (69%), cmayorgat44 and Lau Shang |
| Stage 1 | Lau Shang (57%) and José Miguel Bustamante (43%, including most of the question page) |
| Stage 2 | José Miguel Bustamante (64%, including almost all of its pages), Lau Shang (28%) and cmayorgat44 (8%) |
| Payment | Lau Shang, with parts by cmayorgat44 |
| Bot tests | Lau Shang and cmayorgat44 |

The percentages are shares of lines in the `.py` and `.html` files, from `git blame -w -C -C`, which credits a copied line to the person who first wrote it.

## How to run it

```bash
cd IP_Experiment
pip install -r requirements.txt        # or: conda env create -f environment.yml
otree devserver
```

Open http://localhost:8000. Three session configs are available: the full experiment, Stage 1 only and Stage 2 only. The demo uses 15 participants.

To check the payment logic with bots:

```bash
otree test experiment --export=bot_data.csv
```

`read_csv.ipynb` loads that export with pandas and shows the last session.

## Structure

| Path | What it is |
|---|---|
| `IP_Experiment/common/params.py` | Shared constants: topics, the 9 treatments and their A/B counts |
| `IP_Experiment/personal_info/` | Demographics questionnaire |
| `IP_Experiment/stage_1/`, `stage_2/` | The two stages, with bot tests in `tests.py` |
| `IP_Experiment/payment/` | Draws the paid scenario and computes payoffs |
| `IP_Experiment/_static/experiment/` | Treatment diagrams (one per A/B split) |
| `IP_Experiment/_rooms/` | Participant labels for the lab room |
| `IP_Experiment/survey_phase/`, `experiment_*_logic/`, `*_exp_phase_*/` | Earlier iterations of the design, kept for reference |

The repository contains code and simulated bot data only, no participant data.

**Stack:** Python 3.11, oTree 5, pandas, Jinja/HTML templates, Heroku.
