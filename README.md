# Does Retrieval Reduce Medical Hallucination? A Pilot Test on Med-HALT

A small research project by four students at NUTECH, Islamabad.
We test what happens when an AI model can read PubMed papers before answering Med-HALT "trap" questions.

**Authors:** Haseeb ur Rehman, Zafarullah Khan, Ebadurahman Azimi, Kamran Khan Ahmadzai

---

## What is this project?

AI chatbots can give medical answers that sound sure but are wrong. This is called **hallucination**.
[Med-HALT](https://medhalt.github.io) (Pal et al., CoNLL 2023) tests this, but only when the model answers from its own memory ("closed-book").

We ask a simple question: **what happens if the model can first read real medical papers (RAG)?**

We also check the sources the model cites: do they exist, were they retrieved, and do they really support the answer?

## What we did

- **Data:** 100 NOTA ("None of the above") questions and 100 Fake questions from Med-HALT (random sample, seed 42).
- **Model:** Gemini 3.5 Flash-Lite (`gemini-3.5-flash-lite`), temperature 0, one run.
- **Evidence:** top 5 PubMed abstracts per question, found with the free NCBI E-utilities (keyword search).
- **Three setups on the same 200 questions:**
  - **A:** closed-book (no papers)
  - **B:** with PubMed abstracts
  - **C:** with abstracts and strict rules (answer only from the evidence, cite only given papers, refuse if unsure)
- **Hand check:** 60 citations labelled by the four authors ("does the abstract support the answer?").

## Main results

| | A (no papers) | B (papers) | C (papers + rules) |
|---|---|---|---|
| NOTA questions correct | 53% | 30% | 17% |
| NOTA questions refused | 10% | 45% | 74% |
| Fake questions refused | 73% | 78% | 88% |
| Cited ID exists | 100% | 100% | 100% |
| Cited from the retrieved list | 0% | 100% | 100% |
| Cited paper really supports the answer (hand check) | 0% (n=4) | 31% (n=26) | 23% (n=30) |

**In simple words:**
1. Papers did not make the model more correct. It said "I do not know" much more often.
2. Strict rules gave fewer confident wrong answers, but the model refused too much.
3. Every cited paper was real, but only about 1 in 4 really supported the answer. **A real source is not the same as a helpful source.**

> This is a small pilot: one model, one run, 200 questions. Do not treat it as a clinical result.

## Files in this repository

| File | What it is |
|---|---|
| `MedHALT_RAG_Experiment.ipynb` | Google Colab notebook that runs the whole experiment |
| `evidence.json` | PubMed abstracts retrieved for each question (saved so B and C use the same papers) |
| `results_gemini.jsonl` | Raw model answers for all 600 calls (200 questions x 3 setups) |
| `summary_all.csv` | Final summary table |
| `annotation_sheet_gemini_labeled.csv` | The 60 citations labelled by hand (yes/no) |
| `Research_Paper_Complete_Final.docx` | The full paper |

## How to run it

1. Open `MedHALT_RAG_Experiment.ipynb` in [Google Colab](https://colab.research.google.com).
2. Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).
3. In Colab, click the key icon (Secrets) on the left. Add a secret named `GEMINI_API_KEY` and turn on "Notebook access".
4. In the settings cell, set your own NCBI email and (optional) NCBI API key. Use your own, not ours.
5. Use these settings to repeat our run: `PROVIDERS = ["gemini"]`, `N_PER_TASK = 100`, `SEED = 42`.
6. Run the cells in order, from Step 1 to Step 7. The notebook saves progress, so if the free daily limit stops it, run the same cell again later and it continues.
7. Steps 8 and 9 create and score the citation sheet that you label by hand.

The Med-HALT data downloads automatically from Hugging Face (`openlifescienceai/Med-HALT`, subsets `reasoning_nota` and `reasoning_fake`).

**Never put API keys in the notebook or in this repository.** Use Colab Secrets.

## Limitations

- One model, one run, temperature 0, 200 questions, so the results have wide uncertainty.
- Simple keyword retrieval. 40 of the 100 fake questions found no PubMed abstract at all.
- NOTA questions are hard for retrieval by design (the model must show that all options are wrong).
- The citation check covers 60 citations from 35 questions, labelled by the authors, not by medical experts.
- Many Med-HALT questions are machine-translated and noisy.
- A second model (Groq `openai/gpt-oss-20b`) was started but stopped by its daily limit, so it is not reported.

## Reference

Ankit Pal, Logesh Kumar Umapathi, and Malaikannan Sankarasubbu. 2023.
*Med-HALT: Medical Domain Hallucination Test for Large Language Models.* In Proceedings of CoNLL 2023, pages 314-334.

The Med-HALT dataset has its own license. Please check its [Hugging Face page](https://huggingface.co/datasets/openlifescienceai/Med-HALT) before reusing it.

## License

Add your license here (for example, MIT for the code).
