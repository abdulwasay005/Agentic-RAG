# Project Report: Agentic RAG

## Overview
Agentic RAG is a retrieval-augmented generation project that adds an agentic layer on top of standard RAG. The workflow routes queries, checks whether the retrieved context is sufficient, falls back to live web search when needed, and uses graders to detect hallucinations and answer relevance issues.

The repository is designed for NVIDIA AI Workbench and supports both hosted API endpoints and self-hosted inference paths such as NIM or Ollama.

## Purpose
The project aims to improve answer quality in RAG systems by combining:
- context-aware routing
- web-search fallback
- hallucination grading
- answer relevance grading
- configurable prompts and model choices

## Main Components
- `code/chatui/`: the chat application, UI pages, configuration, API wiring, and helper utilities
- `code/chatui/utils/graph.py`: the agentic workflow and decision logic
- `code/chatui/utils/database.py`: document ingestion, chunking, and vector database setup
- `code/langgraph_rag_agent_llama3_nvidia_nim.ipynb`: the reference notebook that demonstrates the RAG pipeline and graders
- `agentic-rag-docs/`: setup and modification guides

## Functional Flow
1. The user submits a question.
2. The router decides whether the available RAG context is enough.
3. If context is thin, the system adds web search.
4. The generator produces an answer.
5. The hallucination grader checks whether the answer is grounded in the retrieved context.
6. The answer grader checks whether the answer actually addresses the question.
7. If either check fails, the workflow retries or expands search.

## Output Metrics
The repository does not include a formal benchmark suite or a saved evaluation dataset, so the most reliable measurable outputs available in this snapshot are repository and notebook execution metrics.

### Repository Metrics
- Tracked files: 52
- Python files: 19
- Markdown files: 3
- Notebooks: 1
- JSON files: 3
- Image files: 7
- README length: 83 lines

### Notebook Execution Metrics
From `code/langgraph_rag_agent_llama3_nvidia_nim.ipynb`:
- Total cells: 21
- Markdown cells: 8
- Code cells: 13
- Executed code cells: 13
- Code cells with outputs: 8
- Execute-result outputs: 2
- `score: yes` outputs: 2

### Interpreting the Output Metrics
- The notebook shows that the grader cells executed successfully and returned positive scores in the captured outputs.
- The repository snapshot shows a compact codebase with a single notebook and a small number of Python modules centered around the chat UI and agent workflow.

## Dependencies and Inputs
The project relies on API keys and environment configuration for runtime use, especially:
- `NVIDIA_API_KEY`
- `TAVILY_API_KEY`
- optional self-hosted NIM configuration

## Risks and Limitations
- No formal accuracy, latency, or throughput benchmark is stored in the repository.
- The captured notebook outputs are useful as execution evidence, but they are not a substitute for a repeatable evaluation harness.
- Runtime behavior depends on external services, so results may vary across environments.

## Conclusion
This project provides a practical example of agentic RAG with grading, routing, and web-search fallback. Its current snapshot demonstrates a working notebook workflow and a clear UI-driven application structure, but it would benefit from a dedicated evaluation script if you want more rigorous performance reporting.