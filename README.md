# Evaluating and Improving Medical Agent Skill Selection Under Clinical Ambiguity

A work-in-progress benchmark for studying how LLM-based medical agents select skills and respond when clinical information is insufficient.

## Research questions

**RQ1 — Skill selection.** How does inter-skill similarity relate to autonomous activation and selection of medical skills?

**RQ2 — Clinical ambiguity.** Can an agent recognize when essential information is missing and a task cannot be completed?

## Benchmark snapshot

The current draft contains 220 tasks across 11 categories, based on 55 selected notes from 55 patients. It includes 110 RQ1 EXECUTE tasks and 110 RQ2 ASK tasks, covering 39 of 42 skills.

**Status:** All annotations are provisional. All 220 tasks require additional review and human validation before inclusion in a final benchmark.

## Repository contents

[Clinical skill catalog](clinical_note_skills.csv): skill names, categories, and descriptions.

[Benchmark construction prompt](Clinical_Benchmark_Prompt.txt): the proposed selection and task-generation procedure.

[Dataset summary](dataset_summary.md): draft counts and category breakdowns. [JSON version](dataset_summary.json).

## Data access

The project uses de-identified MIMIC clinical notes. The notes are not distributed here. The benchmark and annotation files are also withheld because they embed note text. Obtain MIMIC data through [PhysioNet](https://physionet.org/content/mimic-iv-note/) under its applicable access and use terms.

## Intended use and limitations

This is a preliminary research resource, not clinical decision support. The draft tasks and annotations require expert review; the repository does not establish clinical validity or report model performance.

No license is included in this repository.
