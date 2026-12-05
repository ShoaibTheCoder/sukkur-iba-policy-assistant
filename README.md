# Trustworthy Multilingual Policy Assistant for Sukkur IBA

Deep Learning (Fall 2026) course project. Authors: Maheen, Shoaib Ahmed, Ahmed Saeed.

A document-based chatbot (RAG) that answers student questions from official Sukkur IBA documents. It shows the source (document and page), says "I don't know" when the evidence is weak, and accepts English, Urdu and Roman Urdu.

## Files
- `policy_assistant.ipynb`: full pipeline, experiments and results (with outputs).
- `demo_policy_assistant.ipynb`: starts the Gradio demo only (needs the files saved in Drive by the main notebook).
- `results/`: result tables (CSV) and chart.
- `data/test_verified.csv`: the 60 test questions and answers.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/policy_assistant.ipynb)

## Versions compared
1. LLM only (no documents)
2. Basic RAG (bge-m3 meaning search)
3. Hybrid (BM25 keyword + meaning search)
4. Hybrid + re-ranker (bge-reranker-v2-m3)
5. Full (adds an "I don't know" threshold and a prompt-trick guard; optional question rewrite for Urdu / Roman Urdu)

## Main results (English, Qwen3-4B, judged by Gemini)
| System | Correct | Made-up | Out-of-scope refused |
|---|---|---|---|
| LLM only | 22.0% | 78.0% | 10% |
| Basic RAG | 88.1% | 10.2% | 100% |
| Hybrid | 88.1% | 11.9% | 90% |
| Hybrid + re-ranker | 88.1% | 10.2% | 80% |
| Full | 86.7% | 10.0% | 80% |

Roman Urdu: question rewriting raised correct answers from 30.0% to 76.7% (first 30 questions). With a small test set (60 questions), differences of a few percent may be noise. See the report for limitations.

## How to run
1. Open `policy_assistant.ipynb` in Google Colab (free T4 GPU).
2. Optional: add a free Gemini key as a Colab secret named `GEMINI_API_KEY` (judge and question drafting). Without it, the local model is the judge.
3. Run the cells in order. PDFs are downloaded from the Sukkur IBA Student Resources page into Google Drive. Missing files can be added by hand to `MyDrive/policy_assistant/docs`.
4. Results are saved to `MyDrive/policy_assistant/out`. The last cell launches the Gradio demo.

To show only the demo, open `demo_policy_assistant.ipynb` and choose Runtime > Run all.

## Models and tools
Qwen3-4B (4-bit), bge-m3, bge-reranker-v2-m3, FAISS, BM25, Gradio, optional Gemini API.

## Data
Public documents from https://www.iba-suk.edu.pk/student-resources. The documents are not included in this repository and belong to Sukkur IBA University.
