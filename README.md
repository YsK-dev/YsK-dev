# Yusuf Sertkaya

**AI Engineer · RAG, LLM agents, fine-tuning · Python backend and deployment**

I build LLM applications in Python and take them from the model to a tested service: question answering over documents with retrieval-augmented generation (RAG), multi-agent assistants, and small language models fine-tuned for one task. I measure each system against a baseline and report where it loses as well as where it wins. I also work on Turkish-language NLP.

[Website](https://ysk-dev.github.io) · [LinkedIn](https://www.linkedin.com/in/yusuf-sertkaya-87888a244/) · [Hugging Face](https://huggingface.co/YsK-dev) · [Kaggle](https://www.kaggle.com/yusufsertkayaysk) · [Email](mailto:yusufsertkayaysk@gmail.com)

## Selected projects

| Project | What it does | Built with |
| :--- | :--- | :--- |
| [Local RAG Q&A](https://github.com/YsK-dev/Rag-case-study-) | Ask questions about your own documents, fully on your machine. Hybrid search (semantic + BM25) with a reranker, streamed answers with sources. Search measured on the SciFact benchmark: with the default settings, a correct passage is in the top 3 for 67% of 300 test claims. The test exposed a keyword-search bug, which I fixed. Measuring also led me to a better embedding model, which improves search by meaning on two separate datasets. It also runs on Kubernetes: every change is installed on a test cluster and has to answer a real question. | FastAPI, Ollama, ChromaDB, Docker, Kubernetes, Helm |
| [Öz: Turkish stemmer](https://github.com/oz-stemmer/oz) ([write-up](https://ysk-dev.github.io/post/2027-01-02-turkish-stemmer-in-rust/)) | Finds the stem of a Turkish word by removing its suffixes. On 17,895 words from Turkish sentences whose dictionary forms were marked by people (Universal Dependencies), it finds the right stem for 85.8%, against 50.7% for Snowball and 33.9% for its own first version. This set was also studied while choosing the last suffixes, so 85.8% may be a little high; a fresh test set comes next. In BM25 search on WebFAQ (10,000 questions, measured before the last suffixes were added) it is a little ahead of Snowball: nDCG@10 0.552 against 0.535. Its root list comes from openly licensed sources. Python, Node.js and WebAssembly builds and a Tantivy analyzer. | Rust, Tantivy, PyO3, napi-rs, WebAssembly |
| [Multi-agent assistant](https://github.com/YsK-dev/AgentsCase) | A supervisor agent sends each question to the agents it needs: researcher, analyst, editor. Web search, restricted Python execution, 93 unit tests. | LangGraph, Ollama, SearXNG |
| [Zima](https://github.com/YsK-dev/zima) | Health-advice assistant for people over 70. Synthetic dataset generation and LoRA fine-tuning of Qwen2.5-1.5B. | Unsloth, Transformers, Gradio |
| [Finance sentiment](https://github.com/YsK-dev/finance-sentiment-app) ([live demo](https://huggingface.co/spaces/YsK-dev/finance-sentiment)) | Labels a stock's news headlines with FinBERT, and measures it: on 2,388 labelled headlines FinBERT reaches macro F1 0.668, a simple model trained on the same kind of text 0.761. Tests, CI, one Docker image. | FastAPI, React, Docker |
| [Datathon 2025](https://github.com/YsK-dev/datahon25) | Predicts how much each e-commerce session is worth from user events. | pandas, CatBoost |
| [ALS recommender](https://github.com/YsK-dev/Bigdata-ALS-Pyspark) | Movie recommendations with collaborative filtering on Spark. | PySpark |

## Models on Hugging Face

- [TurkWeb-Edu Classifier](https://huggingface.co/YsK-dev/TurkWeb-Edu-Classifier-V5) scores the educational quality (0–5) of Turkish web text. It is a Turkish counterpart of the FineWeb-Edu classifier.
- [TurkWeb-Edu Student](https://huggingface.co/YsK-dev/TurkWeb-Edu-Student-Qwen1.5B-SOTA) is a 1.5B Qwen model that writes its reasoning in Turkish before it gives the score.
- [Zima](https://huggingface.co/YsK-dev/zima-qwen-geriatric-1.5b) and its [training dataset](https://huggingface.co/datasets/YsK-dev/geriatric-health-advice).

## Tools I use

Python · PyTorch · Hugging Face Transformers · LangChain / LangGraph · Ollama · FastAPI · React · ChromaDB · scikit-learn · PySpark · Docker · Kubernetes · Helm · GitHub Actions
