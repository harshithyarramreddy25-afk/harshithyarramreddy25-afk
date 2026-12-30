# Yarramreddy Harshith Chowdary

**MSc Web and Data Science student in Germany building data products with Python, SQL and interactive dashboards.**

I turn raw data into clear, usable tools — from collecting and cleaning data to modelling it and presenting the results. My projects focus on the German job market, energy forecasting, semantic matching, retrieval-augmented generation and business intelligence.



🌐 Portfolio: https://harshithyarramreddy25-afk.github.io


## Featured projects

### [Germany Energy Demand Forecast](https://github.com/harshithyarramreddy25-afk/germany-energy-demand-forecast)

Hourly forecast of Germany's total grid load on **real SMARD/Bundesnetzagentur data**. Gradient boosting with calendar/holiday/lag features beats a seasonal-naive baseline on the held-out last 14 days: **MAE 3,535 MW (MAPE 6.84%) vs 6,367 MW (12.40%)**. FastAPI serving, Streamlit dashboard, Docker, tests/CI.

`Python` · `scikit-learn` · `Time Series` · `FastAPI` · `Streamlit` · `Docker`

### [Predictive Maintenance API](https://github.com/harshithyarramreddy25-afk/predictive-maintenance-api)

Industrie 4.0 failure-risk API (gradient boosting + Isolation Forest anomaly detection), Dockerised FastAPI with tests/CI. **Synthetic telemetry demo** — labelled as such; ROC-AUC 0.97 on held-out simulated machines (PR-AUC 0.32: failures are rare, so precision/recall are the honest constraint).

`Python` · `FastAPI` · `scikit-learn` · `Docker` · `Anomaly Detection`

### [Enterprise RAG Demo](https://github.com/harshithyarramreddy25-afk/enterprise-rag-demo)

Document Q&A with local TF-IDF retrieval, chunking and cited extractive answers. It refuses to guess when nothing relevant is found — no API key required. Tested with pytest and GitHub Actions CI. (Deliberately no LLM: grounding is verifiable sentence by sentence.)

`Python` · `RAG` · `TF-IDF` · `Streamlit` · `pytest` — [Live demo](https://enterprise-rag-yc.streamlit.app)

### [Germany Job Market Analyser](https://github.com/harshithyarramreddy25-afk/Germany-job-market-analyser)

Interactive dashboard analysing 700+ data and AI job postings in Germany from the Bundesagentur für Arbeit API, broken down by city, employer and home-office share.

`Python` · `pandas` · `DuckDB` · `Streamlit` · `REST API` — [Live demo](https://harshithyarramreddy25-afk-germany-job-market-anal-srcapp-9xhuj9.streamlit.app)

### [German Job Match AI](https://github.com/harshithyarramreddy25-afk/german-job-match-ai)

Semantic CV-to-job matching for the German market using multilingual sentence embeddings, so a CV written in English can match German job titles and search terms by meaning rather than keywords. (Full descriptions are not embedded yet — see the repo README.)

`Python` · `sentence-transformers` · `Streamlit` — [Live demo](https://german-job-match-ai.streamlit.app)

### [Maintenance BI Pipeline](https://github.com/harshithyarramreddy25-afk/maintenance-bi-pipeline)

End-to-end business intelligence pipeline on synthetic aircraft maintenance data: ETL automation, data cleaning and validation, star-schema modelling in SQLite, KPI analysis and an interactive Plotly Dash dashboard. Dockerised.

`Python` · `SQL` · `SQLite` · `pandas` · `Plotly Dash` · `Docker`

Each project includes a `LEARNING.md` explaining how the code works and how to run it.

## Skills

- **Languages & data:** Python, SQL, SQLite, DuckDB, pandas, matplotlib
- **ML & forecasting:** scikit-learn, gradient boosting, time-series features, honest baselines, anomaly detection
- **Dashboards & apps:** Streamlit, Plotly Dash, FastAPI, Docker, HTML, CSS, JavaScript
- **Data engineering:** ETL pipelines, data cleaning and validation, star-schema modelling, KPI analysis
- **Applied AI:** RAG, TF-IDF retrieval, multilingual sentence embeddings, semantic search and matching
- **Working with data sources:** REST APIs (Bundesagentur für Arbeit, SMARD/Bundesnetzagentur)

## Currently
💼 LinkedIn: https://www.linkedin.com/in/harshith-chowdary-yarramreddy-19aa9a395/ — Werkstudent / intern (Data & AI), 20h/week, available immediately, open to relocate in Germany. English C1 · German B1.

Honest scope: Power BI dashboards so far are from coursework; LLM work is proof-of-concept level. The projects  above are the level I can evidence with code, tests and documented limitations.

- 🎓 MSc in Web and Data Science at the University of Koblenz, Germany
- 🔭 Building practical data projects and learning by shipping them
- 🌱 Interested in data analytics, business intelligence and applied AI roles

## Contact

- GitHub: @harshithyarramreddy25-afk
- Portfolio: https://harshithyarramreddy25-afk.github.io
- Based in Germany

Feel free to explore the projects above — feedback and collaboration are welcome.
