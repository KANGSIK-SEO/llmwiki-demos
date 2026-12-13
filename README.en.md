# Final Infographic Slide Practice Demo

[8 final slides aligned with the demo](../slides/README.md)

[Natural-language question integration demo: LLMWiki × PyreWire](llmwiki-wirelog/README.md) — a web question screen and a terminal conversation.

Built around the 8 PPTs (144 slides total) and speaker notes in `output/인포그래픽_개정본` (Infographic Revised Edition). Continuing the existing CLI pattern from Lessons 1–2, it provides the original text, runners, prompts, actual results, and review materials for Lessons 3–8.

## Setup

Uses CPython 3.11–3.14 and a logged-in LLM CLI. The engine dependency is pinned to `pyrewire==1.1.2`. From the project root:

```sh
python3 -m pip install -r demos/requirements.txt
python3 demos/setup_pyrewire.py
```

To use an educational virtual environment, first run `python3 -m venv .venv` and `source .venv/bin/activate`. Lessons 4–8 call the PyreWire Python API directly. The current environment's 0.1.0 editable install was removed and replaced with the 1.1.2 distribution from PyPI. Installation basis: [PyreWire 1.1.2](https://pypi.org/project/pyrewire/1.1.2/).

## Running Each Lesson

The commands below are relative to the project root. They make actual LLM calls and run Wirelog calculations, saving results into each lesson's folder.

```sh
python3 demos/part03/run_lesson3.py --cli agy --task all --overwrite
python3 demos/part03/export_review.py --example --overwrite
python3 demos/part04/run_lesson4.py --assertions demos/part03/example_output/approved.jsonl
python3 demos/part05/run_lesson5.py
python3 demos/part06/run_lesson6.py --cli agy --task all --overwrite
python3 demos/part07/run_lesson7.py --cli agy --task all --overwrite
python3 demos/part08/run_lesson8.py --cli agy --task all --overwrite
```

| Lesson | Guide | Key results |
| --- | --- | --- |
| 1 | [part01](part01/README.md) | Service/incident wiki, source exploration |
| 2 | [part02](part02/README.md) | Type, relation, and question dictionary |
| 3 | [part03](part03/README.md) | Extraction with evidence, aliases/APIs/teams, separating approved/pending |
| 4 | [part04](part04/README.md) | Actual Datalog queries, additional queries, error cases |
| 5 | [part05](part05/README.md) | S1/S2/S3 comparison, adding/withdrawing EasySession |
| 6 | [part06](part06/README.md) | S1 context evidence bundle, comparing answers A/B/C |
| 7 | [part07](part07/README.md) | Actual tool logs for the fixed plan, F04, S1b comparison |
| 8 | [part08](part08/README.md) | Final answer, claim table, analysis wiki, change diff |

Each of the Lessons 3–8 folders has a `SLIDE_MAP.md` that links all 18 slides to the run materials. `shared/slide_manifest.json` records the path, SHA-256, and full text of the 8 baseline original slides. `shared/common` holds the source text and restart checkpoints for the same final course material.

## Inputs Between Lessons

- Lesson 3 reads a copy of Lesson 2's type/relation dictionary. The standard service IDs use the unprefixed form from the Lesson 3 slides.
- Lesson 4 links the Lesson 3 approval file via `--assertions`. If omitted, it uses the specified educational approval example S1.
- Lesson 5's S2/S3 are design-analysis assumptions for CHG-12. Lesson 6 returns to S1.
- Lesson 7's S1b is a branch that supplements F04, confirmed in RUN-02. The default run uses the approval example from the final course material and does not auto-approve new LLM candidates.
- Lesson 8 links the actual Lesson 6 evidence bundle and the Lesson 7 S1b input, and re-queries the results.

It distinguishes the instructor demo's example judgments from the student's actual review. Students record their own reviewer name and date after an actual review. LLM drafts of answers/wikis remain pending human review.

## CLI Choice and Execution Records

The `--cli agy` in Lessons 3, 6, 7, and 8 can be changed to `claude`, `cursor-agent`, `copilot`, or `codex`. Codex connects internally via `exec`. The common runner's `-p` means a prompt file. Additional model options take the form `--cli-arg=--model --cli-arg=<model name>`.

LLM inputs, stdout, stderr, and backups of existing files are kept in each `runs/`. Generated results are not replaced with mock responses or copied correct answers. Lesson 7's read-tool plan is a manually fixed plan as per the slides, distinct from automatic LLM tool selection.

```sh
python3 demos/verify_demos.py
```

Verification checks actual engine results, source citations, snapshots, call logs, relative links, and preservation of the final source text. It does not auto-approve actual human review or semantic judgment.
