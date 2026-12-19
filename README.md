# Yusuf Sertkaya

**AI Software Engineer · energy forecasting, LLM applications, Python backend**

I build machine-learning and LLM systems in Python and ship them as tested software: day-ahead forecasts for the power sector, question answering over documents with retrieval-augmented generation (RAG), multi-agent assistants, and small language models fine-tuned for one task. Before I quote a number, I score the system against an honest baseline, and I report where it loses as well as where it wins.

Open to AI / ML software engineer roles.

[Website](https://ysk-dev.github.io) · [LinkedIn](https://www.linkedin.com/in/yusuf-sertkaya-87888a244/) · [Hugging Face](https://huggingface.co/YsK-dev) · [Kaggle](https://www.kaggle.com/yusufsertkayaysk) · [Email](mailto:yusufsertkayaysk@gmail.com)

## What I work on

- **Energy and time series:** demand, wind and solar forecasting; backtests that use only the data known at forecast time; comparison with the official forecasts that grid operators publish.
- **LLM applications:** RAG, agents, fine-tuning, and measuring them on public benchmarks or on labelled data.
- **Software around the model:** FastAPI backends, React frontends, Docker, CI, unit tests.

## Selected projects

| Project | What it does | Built with |
| :--- | :--- | :--- |
| [Power demand forecasting](https://github.com/YsK-dev/tr-power-demand) | Day-ahead forecasts of hourly electricity demand, wind and solar, made at 10:00 the day before with only the data known then. German grid load, 516 days not used during development: 2.79% error (WAPE), against 3.77% for the grid operators' own published forecast. My wind and solar models are still behind the operators' forecasts, and the README says so. The Turkish version (EPİAŞ data) is in progress. 64 tests check, among other things, that no forecast sees future data. | pandas, scikit-learn, Open-Meteo |
| [Local RAG Q&A](https://github.com/YsK-dev/Rag-case-study-) | Ask questions about your own documents, fully on your machine. Hybrid search (semantic + BM25) with a reranker, streamed answers with sources. Search measured on the SciFact benchmark: with the default settings, a correct passage is in the top 3 for 67% of 300 test claims. The test exposed a keyword-search bug, which I fixed. Measuring also led me to a better embedding model, which improves search by meaning on two separate datasets. | FastAPI, Ollama, ChromaDB |
| [Multi-agent assistant](https://github.com/YsK-dev/AgentsCase) | A supervisor agent sends each question to the agents it needs: researcher, analyst, editor. Web search, restricted Python execution, 93 unit tests. | LangGraph, Ollama, SearXNG |
| [Turkish OCR benchmark](https://github.com/YsK-dev/turkish-ocr-bench) | Measures how well open OCR models read Turkish documents, including the letters ç ğ ı İ ö ş ü, on 127 pages with exact ground truth: generated invoices, receipts, forms and articles, and real scans from 1930 to 1980. First baseline, Tesseract 5: 5.7% word error rate. Open vision-language models are next. | Python, Tesseract, Kaggle GPUs |
| [Finance sentiment](https://github.com/YsK-dev/finance-sentiment-app) | Labels a stock's news headlines with FinBERT, and measures it: on 2,388 labelled headlines FinBERT reaches macro F1 0.668, a simple model trained on the same kind of text 0.761. Tests, CI, one Docker image. | FastAPI, React, Docker |
| [Zima](https://github.com/YsK-dev/zima) | Health-advice assistant for people over 70. Synthetic dataset generation and LoRA fine-tuning of Qwen2.5-1.5B. | Unsloth, Transformers, Gradio |
| [Datathon 2025](https://github.com/YsK-dev/datahon25) | Predicts how much each e-commerce session is worth from user events. | pandas, CatBoost |
| [ALS recommender](https://github.com/YsK-dev/Bigdata-ALS-Pyspark) | Movie recommendations with collaborative filtering on Spark. | PySpark |

## Models on Hugging Face

- [TurkWeb-Edu Classifier](https://huggingface.co/YsK-dev/TurkWeb-Edu-Classifier-V5) scores the educational quality (0–5) of Turkish web text. It is a Turkish counterpart of the FineWeb-Edu classifier.
- [TurkWeb-Edu Student](https://huggingface.co/YsK-dev/TurkWeb-Edu-Student-Qwen1.5B-SOTA) is a 1.5B Qwen model that writes its reasoning in Turkish before it gives the score.
- [Zima](https://huggingface.co/YsK-dev/zima-qwen-geriatric-1.5b) and its [training dataset](https://huggingface.co/datasets/YsK-dev/geriatric-health-advice).

## Tools I use

Python · PyTorch · Hugging Face Transformers · scikit-learn · CatBoost · pandas · LangChain / LangGraph · Ollama · ChromaDB · FastAPI · React · PySpark · Docker · GitHub Actions · pytest · AWS
