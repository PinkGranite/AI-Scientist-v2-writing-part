# AI-Scientist-v2 paper-writing module: input/output contract

This note extracts the practical I/O contract for the paper-writing stage implemented in `ai_scientist/perform_writeup.py`.

## Entry point

The write-up stage is invoked through:

```bash
python ai_scientist/perform_writeup.py --folder <PROJECT_FOLDER> [options]
```

or programmatically via:

```python
perform_writeup(base_folder=..., ...)
```

## Inputs

### 1) Required runtime argument
- `base_folder` / `--folder`: path to one project run directory.

### 2) Required/expected files under `<base_folder>`
The module is robust to some missing files, but best baseline reproduction assumes this layout:

- `research_idea.md` (preferred) or `idea.md`
  - Used as the core idea description in prompts.
- `logs/0-run/baseline_summary.json`
- `logs/0-run/research_summary.json`
- `logs/0-run/ablation_summary.json`
  - These are loaded (or replaced with `{}` if missing/invalid) and merged into one JSON string for prompting.
- `figures/*.png`
  - Figure filenames are exposed to the model for `\\includegraphics{...}` usage.
- `auto_plot_aggregator.py` (optional)
  - Its source code is embedded into the write-up prompt when present.

### 3) Template assets (outside `<base_folder>`)
- `ai_scientist/blank_icml_latex/`
  - Copied into `<base_folder>/latex/` as the writable LaTeX workspace.

### 4) External tools and services
- LLM APIs via configured models:
  - Small model: citation selection rounds.
  - Big model: full write-up generation + reflection passes.
- Semantic Scholar search utility for citation retrieval.
- VLM review utility for image descriptions.
- Local binaries expected in PATH:
  - `pdflatex`, `bibtex`, `pdftotext`, `chktex`.

### 5) Control parameters
- `no_writing` (default `False`): compile only, no model editing.
- `num_cite_rounds` (default `20`): max citation augmentation rounds.
- `small_model` and `big_model` model IDs.
- `n_writeup_reflections` (default `3`): max revision loops.
- `page_limit` (default `8`): guidance signal for body length.

## Internal input packaging (what the writing model actually receives)

For the main write-up call, the model prompt contains:
- Idea text (`research_idea.md` or `idea.md`).
- Combined experiment summaries JSON string (`baseline/research/ablation`).
- `auto_plot_aggregator.py` content (or fallback text).
- Comma-separated plot filename list from `figures/*.png`.
- VLM-generated per-figure textual descriptions.
- Current full LaTeX (`latex/template.tex`) as the editable draft.

## Outputs

### 1) Files created/updated
Inside `<base_folder>`:
- `latex/` folder (freshly recreated from template each run).
- `latex/template.tex` updated multiple times by the model loop.
- `latex/references.bib` content embedded in `template.tex` via `filecontents` block updates.
- PDF artifacts:
  - `<base_folder>/<basename>.pdf` when `no_writing=True`.
  - `<base_folder>/<basename>_<k>.pdf` during iterative compilation when writing is enabled.

### 2) Primary consumable output for baseline use
- Final LaTeX manuscript: `<base_folder>/latex/template.tex`.
- Final compiled paper candidate: latest `<base_folder>/<basename>_<k>.pdf`.

### 3) Function return value
- Boolean success flag.
  - `True` if expected final PDF file exists.
  - `False` on parse failures/exceptions/missing final compiled artifact.

## Minimal baseline contract you can reuse in your framework

If you want to isolate only paper-writing as a baseline component, define your adapter with:

- **Input object**
  - `idea_text: str`
  - `summaries: {baseline_summary, research_summary, ablation_summary}`
  - `figures: list[path/to/png]`
  - `aggregator_code: str | None`
  - `latex_template_dir: path`
  - `config: {small_model, big_model, num_cite_rounds, n_reflections, page_limit}`

- **Output object**
  - `final_latex: str`
  - `final_pdf_path: str | None`
  - `intermediate_pdfs: list[str]`
  - `success: bool`
  - `logs/errors: list[str]`

This mirrors the behavior of `perform_writeup` while decoupling it from the full end-to-end research pipeline.
