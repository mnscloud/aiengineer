# AI Engineer Learning Path
Learning path to become respectful AI Engineer

This schedule is broken into **4 quarters (13 weeks each)** . Each week has a specific focus, blending theory with hands-on projects.

---

### 🗓️ Year 1 Master Schedule: AI Engineering

#### Phase 0: The Foundation (Weeks 1-4)
*Goal: Set up your environment and nail the basics of software engineering.*

- **Week 1:** **Dev Environment Setup.** Python (advanced), Docker, Git, VS Code/Cursor, and Linux basics.
- **Week 2:** **Software Engineering Fundamentals (Part 1).** Data structures, algorithms, and time/space complexity.
- **Week 3:** **Software Engineering Fundamentals (Part 2).** REST APIs (FastAPI), unit testing (`pytest`), and CI/CD pipelines (GitHub Actions).
- **Week 4:** **Machine Learning Foundations (Intro).** Train a simple sklearn model (Linear Regression/Random Forest) to understand inference.

---

#### Phase 1: LLM Foundations & Prompting (Weeks 5-13)
*Goal: Understand how LLMs work internally and how to talk to them.*

- **Week 5:** **LLM Foundations (Theory).** Transformer architecture, Attention, Tokenization, and Embeddings.
- **Week 6:** **LLM Foundations (Practice).** Using OpenAI/Anthropic APIs. Understanding temperature, top-p, and system prompts.
- **Week 7:** **Prompt Engineering.** Zero-shot, few-shot, chain-of-thought, and structured output (JSON mode).
- **Week 8:** **Using Coding Agents.** Set up and use GitHub Copilot or Cursor. Learn to "vibe code" effectively.
- **Week 9:** **Shaping the Build (Part 1).** Using LLMs to write unit tests and documentation.
- **Week 10:** **Shaping the Build (Part 2).** Code review with AI and automated refactoring.
- **Week 11:** **Project 1: CLI Tool.** Build a command-line tool that summarizes Git diffs or writes commit messages.
- **Week 12:** **Project 1 Polish.** Add error handling, logging, and a basic README.
- **Week 13:** **Review Week.** Revisit Week 4 (ML) and Week 5 (Transformers) to solidify concepts.

---

#### Phase 2: Data, RAG, and Evaluation (Weeks 14-26)
*Goal: Connect models to external data and measure performance.*

- **Week 14:** **Grounding Models with Data (Vector DBs).** Introduction to ChromaDB/Pinecone. Chunking strategies.
- **Week 15:** **RAG Architecture.** Build a "Chat with your PDF" script using LangChain/LlamaIndex.
- **Week 16:** **Advanced RAG.** Hybrid search, re-ranking, and metadata filtering.
- **Week 17:** **Evaluation-driven Development (Part 1).** Metrics: ROUGE, BLEU, and BERTScore.
- **Week 18:** **Evaluation-driven Development (Part 2).** Using `DeepEval` or `Ragas` to test RAG pipelines.
- **Week 19:** **Grounding with Structured Data.** Text-to-SQL pipelines and querying relational databases.
- **Week 20:** **Project 2: Internal Knowledge Bot.** Build a RAG bot for a specific dataset (e.g., company policy docs).
- **Week 21:** **Project 2 Evaluation.** Set up an evaluation harness to measure retrieval accuracy.
- **Week 22:** **ML Foundations (Deep Dive).** Fine-tuning basics (LoRA, QLoRA) vs. RAG.
- **Week 23:** **Fine-tuning Practice.** Fine-tune a small model (Mistral 7B) on a custom dataset using Unsloth.
- **Week 24:** **Model Quantization.** Learn GGUF and GPTQ for running models locally.
- **Week 25:** **Project 3: Fine-tuned Classifier.** Fine-tune a model for a specific task (e.g., sentiment analysis).
- **Week 26:** **Review Week.** Compare RAG vs. Fine-tuning. Which is better for what use case?

---

#### Phase 3: Agentic Systems & Production (Weeks 27-39)
*Goal: Build autonomous agents and prepare for deployment.*

- **Week 27:** **Building Agentic Systems (Concepts).** Tools, function calling, and ReAct agents.
- **Week 28:** **Building Agentic Systems (Practice).** Build a single-agent research assistant using LangGraph.
- **Week 29:** **Multi-Agent Systems.** CrewAI or AutoGen: Agent handoffs and delegation.
- **Week 30:** **Agent Memory.** Short-term vs. long-term memory; using Redis/Upstash.
- **Week 31:** **Project 4: Automated QA Agent.** Build an agent that writes, runs, and debugs Python code.
- **Week 32:** **Operating in Production (Part 1).** Model serving with vLLM or Ollama.
- **Week 33:** **Operating in Production (Part 2).** Monitoring: Prompt tracking with LangSmith or Arize.
- **Week 34:** **Operating in Production (Part 3).** Cost optimization (caching responses with Redis).
- **Week 35:** **Operating in Production (Part 4).** Security: Prompt injection prevention and PII masking.
- **Week 36:** **Project 5: Production API.** Deploy your RAG bot as a public FastAPI service on AWS/GCP.
- **Week 37:** **Project 5: Observability.** Add logging, metrics, and a simple dashboard (Grafana).
- **Week 38:** **ML Ops for AI.** Versioning data, models, and code (DVC + Hugging Face Hub).
- **Week 39:** **Review Week.** Stress-test your deployment. Handle rate limiting and scaling.

---

#### Phase 4: Advanced Integration & Capstone (Weeks 40-52)
*Goal: Combine all skills into a production-grade, end-to-end application.*

- **Week 40:** **Advanced RAG (GraphRAG).** Using knowledge graphs to improve retrieval.
- **Week 41:** **Streaming & Websockets.** Implement streaming responses (SSE) for your API.
- **Week 42:** **Frontend for AI.** Build a simple Streamlit/Gradio UI for your agent.
- **Week 43:** **A/B Testing.** Testing two different prompts/models in production.
- **Week 44:** **Synthetic Data Generation.** Use LLMs to generate training/eval datasets.
- **Week 45:** **Project 6 (Start): Capstone Planning.** Define a complex problem (e.g., "Automated Financial Analyst").
- **Week 46:** **Capstone Build (Backend).** Implement RAG + Agentic tool calling.
- **Week 47:** **Capstone Build (Evaluation).** Implement rigorous evals on every PR.
- **Week 48:** **Capstone Build (UI).** Wrap it in a polished user interface.
- **Week 49:** **Capstone Build (DevOps).** Containerize (Docker) and deploy to the cloud.
- **Week 50:** **Capstone Hardening.** Add security, monitoring, and cost guardrails.
- **Week 51:** **Capstone Presentation.** Record a demo and write a technical blog post.
- **Week 52:** **Career Week.** Update your resume/GitHub. Practice system design interviews for AI roles.

---

### 📌 Key Principles to Follow Daily

1.  **Code Every Day:** Even if it's just 20 minutes.
2.  **Read Source Code:** Don't just use LangChain; read how it works internally.
3.  **Evals First:** Before you write a feature, write the test for it.
4.  **Run Locally:** Practice with open-source models (Mistral, Llama 3) to avoid API costs during learning.

### 🎯 Recommended "Stack" to Learn
- **Languages:** Python (mandatory), TypeScript (optional but good for prod).
- **Frameworks:** LangChain / LangGraph (for agents), FastAPI (for serving).
- **Infra:** Docker, AWS/GCP, Redis, PostgreSQL, Pinecone/Chroma.
- **Tools:** Cursor (IDE), GitHub Copilot, Docker Desktop, Postman.
