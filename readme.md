<img src="assets/hero.svg" width="100%" alt="Divyansh Rana. I build LLM systems, measure them and improve them." />

I'm an MSc Artificial Intelligence student at the University of Salford, looking for AI engineering roles in the UK. I work mostly on retrieval, agents, fine-tuning and evaluation. If a technique doesn't improve the results, I leave it out and write down why.

## Featured Projects

| Project | What it does | Measured results | Stack |
|---|---|---|---|
| [**KubePilot**](https://github.com/Divyanshrana01/KubePilot) | Answers Kubernetes operations questions from runbooks, incident records and live data. The model can write SQL, but nothing runs until a person approves it | Faithfulness **0.775 → 0.867**, context precision **0.370 → 0.465** on a 31-question test set | LangGraph · FastAPI · Qdrant · Postgres · Redis · React |
| [**MedScript-AI**](https://github.com/Divyanshrana01/MedScript-AI) | Answers clinical questions from NICE guidelines with citations. Includes a QLoRA fine-tuned Llama 3.1 8B; the app currently answers with GPT-4o mini while I connect it | Fine-tuned model: BERTScore F1 **0.90**, ROUGE-L **0.23**. Retrieval: recall **0.975** on 80 questions, using a reranker **13x faster** than the largest one tested | Unsloth · TRL · QLoRA · BGE-M3 · Qdrant · FastAPI · React |
| [**DeepEquity**](https://github.com/Divyanshrana01/DeepEquity) | Researches a stock: one agent argues for it, another against it, from the same evidence. A third writes a cited note | Precision@5 **0.70 → 0.86**, nDCG **0.71 → 0.85** on 22 queries | LangGraph · MCP · Groq · pgvector · Redis · FastAPI |
| [**multi-agent-research**](https://github.com/Divyanshrana01/multi-agent-research) | Four agents search, summarise, write and check a report. Reuses cached answers and past reports before paying for a full run | Scheduled red team: **30** attack prompts across **8** categories, with timeouts never counted as blocked | LangGraph · TensorZero · Bedrock Guardrails · pgvector · Redis · Terraform · AWS |

I also compared chunked retrieval with a vectorless approach in [**PageIndex_RAG**](https://github.com/Divyanshrana01/PageIndex_RAG).

## What I Work With

| Area | Tools |
|---|---|
| Agents and LLMs | LangGraph, LangChain, MCP (FastMCP), human-in-the-loop, OpenAI, Groq, Llama 3.1 |
| Retrieval | Qdrant, pgvector, FAISS, BM25 + RRF, cross-encoder reranking, HyDE, CRAG, Self-RAG |
| Fine-tuning | Unsloth, TRL, QLoRA, DPO, Hugging Face Hub, MLflow |
| Evaluation and safety | RAGAS, LLM-as-judge, LangSmith, PyRIT, llm-guard, Bedrock Guardrails |
| Apps | Python, FastAPI, Pydantic, PostgreSQL, Redis, React, TypeScript |
| Infrastructure | Docker, Terraform, AWS, GitHub Actions, pytest |

<p align="center">
  <img src="https://cdn.simpleicons.org/python/3776AB" height="45" width="55" alt="Python" title="Python" />
  <img src="https://cdn.simpleicons.org/typescript/3178C6" height="45" width="55" alt="TypeScript" title="TypeScript" />
  <img src="https://cdn.simpleicons.org/fastapi/009688" height="45" width="55" alt="FastAPI" title="FastAPI" />
  <img src="https://cdn.simpleicons.org/langchain/768390" height="45" width="55" alt="LangChain" title="LangChain" />
  <img src="https://cdn.simpleicons.org/langgraph/768390" height="45" width="55" alt="LangGraph" title="LangGraph" />
  <img src="https://cdn.simpleicons.org/modelcontextprotocol/768390" height="45" width="55" alt="MCP" title="MCP" />
  <img src="https://cdn.simpleicons.org/huggingface/FFD21E" height="45" width="55" alt="Hugging Face" title="Hugging Face" />
  <img src="https://cdn.simpleicons.org/pytorch/EE4C2C" height="45" width="55" alt="PyTorch" title="PyTorch" />
  <img src="https://cdn.simpleicons.org/mlflow/0194E2" height="45" width="55" alt="MLflow" title="MLflow" />
  <img src="https://cdn.simpleicons.org/qdrant/DC244C" height="45" width="55" alt="Qdrant" title="Qdrant" />
  <img src="https://cdn.simpleicons.org/postgresql/4169E1" height="45" width="55" alt="PostgreSQL" title="PostgreSQL" />
  <img src="https://cdn.simpleicons.org/redis/FF4438" height="45" width="55" alt="Redis" title="Redis" />
  <img src="https://cdn.simpleicons.org/react/61DAFB" height="45" width="55" alt="React" title="React" />
  <img src="https://cdn.simpleicons.org/docker/2496ED" height="45" width="55" alt="Docker" title="Docker" />
  <img src="https://cdn.simpleicons.org/terraform/844FBA" height="45" width="55" alt="Terraform" title="Terraform" />
  <img src="https://cdn.simpleicons.org/githubactions/2088FF" height="45" width="55" alt="GitHub Actions" title="GitHub Actions" />
  <img src="https://cdn.simpleicons.org/pytest/0A9EDC" height="45" width="55" alt="pytest" title="pytest" />
  <img src="https://cdn.simpleicons.org/git/F05032" height="45" width="55" alt="Git" title="Git" />
</p>

## Contribution snake

<img src="https://raw.githubusercontent.com/Divyanshrana01/Divyanshrana01/output/snake.svg" width="100%" alt="Snake animation eating my GitHub contribution graph" />

## Connect with me

<div align="center">
  <a href="https://www.linkedin.com/in/divyanshrana991/" target="_blank">
    <img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="linkedin logo" />
  </a>
  <a href="mailto:divyanshr141@gmail.com" target="_blank">
    <img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="gmail logo" />
  </a>
  <a href="https://www.instagram.com/__divyanshrana/?hl=en" target="_blank">
    <img src="https://img.shields.io/static/v1?message=Instagram&logo=instagram&label=&color=E4405F&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="instagram logo" />
  </a>
</div>
