# Tracing Evidence in Sepsis Research

This project at Université Paris-Saclay links claims extracted from research papers to their sources. The [structured sample](sepsis_dataset.json) contains **79 records across 19 source IDs**. Explore the same literature through [evidence chains](sepsis_logic_network.html) or a [clustered graph](sepsis_clustered_graph.html) by downloading the HTML files and opening them locally. Model-generated links require verification against the papers.

[Inspect the structured sample](sepsis_dataset.json) · [Project index](https://github.com/lllllllllLLLLLR/lllllllllLLLLLR#projects-by-research-area) · Feb – Mar 2026 source files · GitHub, Oct 2026

![Evidence trail → Source ID → Extracted claim → Graph relation → Source review](docs/figures/method.svg)

## What to check

Several records can trace back to the same underlying research. Inspect the original wording, especially negation and conditions, before treating a relation as supported. The offline sample has unknown labels.

Start with the JSON sample. The offline checks do not require model credentials.

## Offline audit and optional model runs

Start Jupyter in the repository root. [3.15](3.15.ipynb) checks record structure and source coverage. [OpenRouter](OpenRouter.ipynb) previews the archive. Default execution makes no provider calls and installs no packages. The files are research prototypes for literature analysis. Do not submit confidential records or rely on generated material for clinical decisions.

For optional inference install the project requirements. The workbook pipeline expects environment variables `RUN_OPENROUTER=1`, `OPENROUTER_API_KEY`, `PAPER_INPUT_XLSX` and a new `PAPER_OUTPUT_XLSX`. Its first two rows must have Content, Paper_Code, LLM_Model and Category. Enabling this sends text to the provider and can incur charges. The legacy Google workflow is separate and needs `RUN_LITERATURE_API=1`, `GOOGLE_API_KEY` and `GOOGLE_MODEL`. Only the offline paths have been validated.

## What’s inside

- **LLM-based paper analysis pipeline** — prompts Gemma / OpenRouter-backed LLMs to extract structured claims (population, severity, type) and evidence chains from sepsis papers.
- **Data cleaning & structured extraction** — notebook-driven pipeline (`2.2_Data` → `2.10_Data_Processing`) that turns raw PDF text into cleaned, section-split records.
- **Knowledge graph artifacts** — `sepsis_knowledge_graph.ttl` (Turtle) plus interactive HTML visualizations (`sepsis_logic_network.html`, `sepsis_semantic_network.html`, `sepsis_clustered_graph.html`).
- **Clinical diagnosis demo (`app.py`)** — end-to-end flow: extract biomarker query parameters from a clinical case → query an external evidence hub → generate a final clinical assessment with RAG-style retrieval.

## Quick start

```bash
# 1. create environment (Python 3.10+)
conda create -n sepsis-ter python=3.10
conda activate sepsis-ter

# 2. install dependencies
pip install -r requirements.txt

# 3. run the notebooks (jupyter) in order
jupyter notebook
# 2.2_Data.ipynb → 2.10_Data_Processing.ipynb → OpenRouter.ipynb → 3.15.ipynb

# 4. try the clinical diagnosis demo
python app.py
```

The application reads `GOOGLE_API_KEY` from the process environment. Keep credentials outside version control. The offline notebook checks use saved records and require no API credentials.

## Repository layout

```
├── 2.2_Data.ipynb                    # per-paper logic chain extraction
├── 2.10_Data_Processing.ipynb        # data cleaning + prompt design (Gemma)
├── OpenRouter.ipynb                  # sepsis paper analysis pipeline (OpenRouter)
├── OpenRouter_Data Collection.ipynb  # data collection via OpenRouter
├── 3.15.ipynb                        # evidence chain construction
├── 3.22_improvement_on_automation.ipynb
├── app.py                            # clinical diagnosis demo (biomarker → evidence → report)
├── batch_processor.py                # PDF text extraction & cleaning (PyMuPDF)
├── sepsis_dataset.json               # processed dataset
├── sepsis_knowledge_graph.ttl        # knowledge graph (Turtle)
└── *.html                            # interactive visualizations
```

## Dependencies

See `requirements.txt`. Key libraries: `google-genai`, `openai` (OpenRouter), `pydantic`, `requests`, `PyMuPDF`.

## Notes

- Raw PDF collections, datasets and API secrets are **not** included in this repo (see `.gitignore`)
