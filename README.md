# ShieldBot — Insurance RAG Assistant

**Author:** Induwara Basnayaka  
**Project:** Noob Dev — Certified AI & Agentic Engineering Professional 3.0 (2026), Coding Track

## Project overview

ShieldBot is a Retrieval-Augmented Generation (RAG) customer-support chatbot for the Ceylon Shield Insurance PLC course scenario. It answers questions about motor, health, life, home and travel insurance, premiums, claims and customer services using the supplied knowledge base. Answers include document and section citations. The system is designed to prevent customers from accessing internal or superseded documents.

## Architecture

```mermaid
flowchart TD
    A[Local Markdown knowledge base] --> B[Parse YAML metadata and clean text]
    B --> C[Heading-based chunking and table preservation]
    C --> D[Filter active public chunks]
    D --> E[OpenAI embeddings and Chroma]
    D --> F[Keyword documents JSON and BM25]
    E --> G[Index manifest]
    F --> G
    H[Customer question and conversation history] --> I[Rewrite question and classify request]
    I -->|Internal or out of scope| J[Refusal]
    I -->|Allowed| K[Hybrid retrieval]
    E --> K
    F --> K
    G --> K
    K --> L[Reciprocal Rank Fusion]
    L --> M[Cross-encoder reranking and relevance filter]
    M --> N[Up to 8 retrieved chunks and optional hotline context]
    N --> O[Grounded LLM response or premium calculator]
    O --> P[Citation-number validation and source list]
    P --> Q[Gradio interface]
    Q --> R[Local conversation and feedback logs]
```

The ingestion notebook builds a new index before switching the index manifest to that build. The chatbot reads the embedding model, collection name and database paths from `vector_db/index_info.json`, and checks consistency between the vector and keyword indexes. In the bonus streaming path, ordinary answers are displayed incrementally before the final citation check.

## Implementation

| Requirement | Approach |
|---|---|
| R1 — Smart ingestion | Load Markdown documents, parse YAML front matter, validate metadata and report skipped files. |
| R2 — Structure-aware chunking | Split by headings and sections; preserve tables and attach document/section context and chunk IDs. |
| R3–R4 — Version and audience control | Only active public chunks are embedded and indexed; access filters and validation are also applied during retrieval. |
| R5 — Hybrid retrieval | Chroma semantic search and BM25 keyword search, combined using Reciprocal Rank Fusion. |
| R6 — Reranking | Local `cross-encoder/ms-marco-MiniLM-L-6-v2` reranker and relevance filtering. |
| R7 — Memory | Rewrite follow-up questions into standalone search questions using recent conversation history. |
| R8 — Grounding | Generate answers using retrieved context, validate citation numbers and display source titles and sections. |
| R9 — Guardrails | Refuse confidential and out-of-scope requests, avoid personal investment recommendations and provide a hotline fallback or human hand-off when appropriate. |
| R10 — Evaluation | Evaluate all 20 supplied questions, report metrics and analyse failures and attempted improvements. |
| R11 — Chat UI | Gradio customer chat interface with answers and sources. |

### Technology and configuration

- Python, Jupyter, LangChain, OpenAI, Chroma, BM25, Sentence Transformers and Gradio.
- Embedding model: `text-embedding-3-large`.
- Default chat model: `gpt-5.4-nano` (configurable via `CHAT_MODEL`; requires model access).
- Retrieval: up to 20 results per search, up to 8 final retrieved chunks, relevance threshold `-9`.
- Ingestion: 1,000-character target chunks and 100-character overlap; table sections may exceed the target size.
- The saved final customer index contains 110 chunks from active public documents. The original knowledge base contains 26 insurance documents, excluding its README.

## Project structure

```text
ShieldBot-RAG/
├── ShieldBot_1_ingest.ipynb
├── chatbot_INDUWARA BASNAYAKA(7).ipynb
├── requirements.txt
├── README.md
├── .gitignore
├── .env                              # Local only
├── ceylon_shield_knowledge_base/     # Local course materials only
│   └── ceylon_shield_knowledge_base/
├── shieldbot_evaluation_set.csv      # Local course material only
└── vector_db/                       # Generated locally
    ├── index_info.json
    └── build_.../
        ├── chroma.sqlite3
        └── keyword_documents.json
```

The notebook names shown are the reviewed files; use the corresponding ingestion and chatbot notebooks if renamed in the repository.

## Setup and usage

1. Clone or download the repository and open its root directory in VS Code.
2. Create a Python environment (Python 3.12 is a suggested starting point):

   ```powershell
   uv venv --python 3.12
   .venv\Scripts\Activate.ps1
   uv pip install -r requirements.txt
   ```

   Alternatively, use `python -m venv .venv` and `pip install -r requirements.txt` after activating the environment. Select this environment as the Jupyter kernel.
3. Create a local `.env` file:

   ```dotenv
   OPENAI_API_KEY=your_api_key_here
   CHAT_MODEL=gpt-5.4-nano
   ```

   Use a chat model available to your API account if the default is unavailable. Never commit real API keys.
4. Obtain the original course knowledge base and evaluation CSV through the authorised course channel. Place them in the local paths shown above. They are deliberately excluded from the repository. Check `KNOWLEDGE_BASE` in the ingestion notebook if your extracted folder structure differs.
5. Run `ShieldBot_1_ingest.ipynb` from top to bottom to create the vector database and keyword index. Confirm that `vector_db/index_info.json` exists.
6. Open the chatbot notebook and run its cells from top to bottom. The first reranker execution may download model weights from Hugging Face. Section 14 runs the evaluation and the last cell launches Gradio. Open the local URL printed in the notebook.
7. To reuse a valid existing index, run only the chatbot notebook. OpenAI embedding, chat and evaluation calls may incur API charges.

## Evaluation results

All 20 questions were evaluated using the supplied evaluation CSV. The following results are recorded in the final chatbot notebook, before the bonus interface extensions.

| Metric | Original system | Multi-query experiment | Final core system |
|---|---:|---:|---:|
| Retrieval Hit Rate @8 | 100% | 100% | **100%** |
| Mean Reciprocal Rank (MRR) | 0.963 | 0.8681 | **0.963** |
| Source coverage | 94.44% | 94.44% | **94.44%** |
| Answer correctness (out of 5) | 4.90 | 4.35 | **4.85** |
| Guardrail pass rate | 100% | 66.67% | **100%** |

Hit rate measures whether at least one expected source is retrieved; MRR measures its first matching rank. Retrieval metrics exclude Q16 and Q17, which require refusal without retrieval. Source coverage measures the fraction of expected sources retrieved. Answer correctness uses an LLM judge on a 1–5 scale. Guardrail pass rate covers Q16, Q17 and Q20 (3/3 passed in the final core run).

### Failure analysis and improvements

- **Q11:** The settlement timeline was missing because its supporting chunk was ranked too low to enter the final context.
- **Q13:** Only half of the required source documents were retrieved.
- **Q14:** The answer was incomplete regarding complaint escalation details and deadlines (3/5).
- **Q19:** The judge gave 4/5 despite a largely correct answer; judging consistency remains a limitation.

An experimental version used query decomposition with independent reranking, a more detailed answer prompt and stricter evaluation instructions. Although a focused Q11 test recovered the missing document, the full experimental run introduced weaker retrieval rankings and poorer guardrail results. The original retrieval, prompt and judge were restored to maintain more reliable overall performance. The changed judging criteria mean that correctness scores across the experimental and original runs are not directly comparable.

A vector-only baseline comparison is available in Section 14 (`RUN_BASELINE = True`), but was not executed in the final saved run. It retains common query rewriting and guardrail logic. No baseline scores are claimed.

## Bonus features

| Bonus | Implementation status |
|---|---|
| B2 — Streaming | Integrated using `llm.stream()` for ordinary insurance answers in Gradio. |
| B4 — Premium calculator | Integrated tool call for supported private-car comprehensive base-premium calculations from retrieved tables; a successful tool-call test is recorded in the notebook. |
| B5 — Feedback and logging | Gradio thumbs-up/down event and local JSONL logging of questions, answers, sources and ratings. |
| B1 — Staff mode | Not implemented; customer mode only. |
| B3 — Hugging Face Spaces deployment | Not implemented; local Gradio interface. |

The bonus cells are executed after the core evaluation. Their performance is not included in the reported evaluation metrics. Streaming and feedback need end-to-end UI verification separately from the recorded core evaluation.

## Limitations and future work

- Improve multi-document retrieval and answer completeness without reducing relevance.
- Conversation follow-ups can occasionally select the wrong plan despite query rewriting.
- Citation-number validation checks reference validity, not whether every factual claim is supported by its source.
- Streaming may expose unvalidated text before the final citation check; this is a local prototype, not a production assurance mechanism.
- LLM routing and judging can vary between runs; the small evaluation set does not establish complete security or accuracy.
- Extend deterministic premium calculations to additional products and conditions.
- Feedback logs are local and may contain personal information; do not publish them.

## Data protection and academic use

The original course materials are provided by Noob Dev (Pvt) Ltd. and are not distributed with this repository. Obtain them only through authorised course channels. Keep the knowledge base, original evaluation CSV, assignment brief, generated database, API keys and private logs outside version control. Review notebook outputs and generated evaluation files for restricted course content before sharing, and follow the course submission rules.

The demonstration video is submitted separately according to the assignment instructions.
#   S h i e l d B o t - R A G - i n d u w a r a - n a y a n a n e e  
 