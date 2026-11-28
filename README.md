# IP Experiment: preference falsification in groups

A lab experiment written in **oTree 5** (Python) that studies **pluralistic ignorance**: when people publicly express an opinion they don't hold because of how they think the people around them will react. It was built together with a collaborator (see the commit history). An earlier experiment on the same question, from my master's thesis, is in [Ignorancia-Pluralista](https://github.com/JoseShota/Ignorancia-Pluralista).

## Design

Each session runs three apps in order: `personal_info` → `stage_1` → `stage_2` → `payment`.

**Stage 1: opinions under social pressure.** For each of 10 binary topics (plus a practice round), participants choose the opinion they would express to their group. They also report their willingness to lie (1–10) and a punishment threshold: the minimum number of opposite-opinion group members to punish (0–10).

**Stage 2: a 10 × 9 grid of scenarios.** Every topic is paired with 9 group compositions, from 1 A / 9 B to 9 A / 1 B, shown as a diagram of a group of ten. In each scenario, participants decide:
1. whether to **pay a fixed cost to judge** someone who publicly expresses the opposite of their private opinion,
2. which opinion they would **express publicly**, and
3. predictions of **how many others paid to judge and how many expressed each opinion**, given their private opinion.

**Payment.** A final invisible app draws one paid scenario and resolves it against the real Stage 1 answers in the session: it samples a group of ten with the treatment's exact A/B split, applies costs and punishments, and pays a bonus for correct predictions. The amounts (cost, punishment, bonus) are session settings in `settings.py`.

Topic order, treatment order and the left/right placement of the answers are randomized per participant.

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
