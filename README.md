# Hi, I'm Wei-Ting Yen 👋

**Data Science student @ UC San Diego** · seeking internships in ML / data engineering.

I like questions I can answer with real data, and tools that keep running after the demo: ML on real datasets, LLM retrieval and evaluation, and data pipelines with tests and CI.

---

## 🔧 Featured Projects

**On real data**

| Project | What it does | Stack |
| --- | --- | --- |
| **[top-lane-impact](https://github.com/weitingyen168/top-lane-impact)** · [site](https://weitingyen168.github.io/top-lane-impact/) | Does winning top lane matter less in pro League of Legends? 150k rows of 2022 match data: permutation tests, missingness analysis (MAR on league), a tuned logistic regression (62.2% → 64.8% accuracy from the top laner's 15-minute state alone), and a fairness check. | Python · pandas · scikit-learn · Plotly |
| **[stock-dashboard](https://github.com/weitingyen168/stock-dashboard)** · [live](https://weitingyen168.github.io/stock-dashboard/) | A page I built for my family that rebuilds every weekday through GitHub Actions: prices, a year of quarterly results, and a next-week range with its own 50-week walk-forward track record, for US and Taiwan tech stocks. | Python · GitHub Actions · Pages · TWSE open data |

**LLM systems**

| Project | What it does | Stack |
| --- | --- | --- |
| **[AI-eval](https://github.com/weitingyen168/AI-eval)** | RAG Q&A service with an evaluation harness (hit_rate@k / MRR@k for retrieval, LLM-as-judge for faithfulness and relevance) and hybrid vector + BM25 retrieval fused with RRF. | Python · FastAPI · Chroma · Streamlit |
| **[rag-mcp-server](https://github.com/weitingyen168/rag-mcp-server)** | Document search exposed as a Model Context Protocol tool, with SQLite FTS5 or Chroma backends and hash-based incremental ingestion. | Python · MCP · SQLite FTS5 · Chroma |
| **[llm-tool-agent](https://github.com/weitingyen168/llm-tool-agent)** | Provider-agnostic tool-using agent where side-effecting tools need human approval before they run. | Python · OpenAI-compatible |

**Data engineering and analytics**

- **[earthquake-elt](https://github.com/weitingyen168/earthquake-elt)**: live USGS feeds → DuckDB → dbt staging/marts with data tests, orchestrated by Prefect. *(real data)*
- **[ab-test-analysis](https://github.com/weitingyen168/ab-test-analysis)**: SRM check, two-proportion z-test, Welch's t-test, CIs and power, each formula tested against SciPy. *(synthetic data)*
- **[churn-prediction](https://github.com/weitingyen168/churn-prediction)**: gradient-boosting churn model, 0.826 ROC AUC / 0.677 PR AUC vs a majority-class baseline. *(synthetic data)*
- **[usage-pulse](https://github.com/weitingyen168/usage-pulse)**: stdlib-only CLI that audits a messy usage log and writes a weekly health report. *(synthetic data)*

**Games:** [dino-surf](https://github.com/weitingyen168/dino-surf) · [play](https://weitingyen168.itch.io/dino-surf), a Godot 4 jam game (Tri10Ware) where you steer the water, not the dino. I did the game design and code (AI-assisted); teammates did the art.

---

## 🛠️ Tech

**Languages:** Python, SQL, TypeScript
**Data & analysis:** pandas, dbt, DuckDB, Prefect, matplotlib
**ML & stats:** scikit-learn, experimentation / A/B testing, SciPy, model evaluation
**LLM:** RAG, retrieval evaluation, MCP, FastAPI, Chroma
**Tooling:** Docker, GitHub Actions (CI), pytest

---

## 📫 Contact

- GitHub: [@weitingyen168](https://github.com/weitingyen168)
- Email: [weitingyen168@gmail.com](mailto:weitingyen168@gmail.com)
- LinkedIn: [wei-yen](https://linkedin.com/in/wei-yen-00480538a)
