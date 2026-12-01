# Agentic RAG: Knowledge Base and Web Search Agent

## Overview

This project implements an Agentic Retrieval-Augmented Generation (RAG) system using LangGraph. The agent dynamically decides whether to answer a question using a private knowledge base, external web search, or its general model knowledge.

Unlike a basic RAG pipeline that retrieves documents for every query, this agent uses a workflow with routing, evidence grading, query rewriting, and multiple answer-generation paths.

## Architecture

The agent follows a graph-based workflow orchestrated using LangGraph.

- **Question Routing:** Determines whether a question should be directed to the private knowledge base or web search.
- **Knowledge Base Retrieval:** Retrieves relevant document chunks from a vector database.
- **Evidence Grading:** Evaluates whether the retrieved knowledge-base evidence is sufficient to answer the question.
- **Web Search:** Uses Tavily Search to retrieve external information when needed.
- **Web Evidence Grading:** Evaluates whether the retrieved web evidence is sufficient.
- **Query Rewriting:** Rewrites queries when evidence is insufficient and retries retrieval.
- **Answer Generation:** Generates answers using knowledge-base evidence, web evidence, or direct model knowledge.
- **Insufficient Evidence Handling:** Provides a fallback response when available evidence is inadequate.

## Workflow

1. User submits a question.
2. LangGraph routes the question.
3. The agent retrieves information from the appropriate source.
4. Evidence is graded for sufficiency.
5. If necessary, the agent rewrites the query and retries.
6. The agent generates an answer using the selected source.
7. The system returns the answer.

## Technologies Used

- Python
- LangGraph
- LangChain
- Groq LLM
- Pinecone vector database
- Tavily Search
- DeepEval evaluation concepts
- Prompt engineering

## Knowledge Base Pipeline

The private knowledge-base pipeline includes:

- Document loading
- Text chunking
- Embedding generation
- Pinecone vector database creation
- Vector retrieval

## Agent Evaluation

The agent was evaluated using a small dataset of five questions and expected answers.

Evaluation covered:

- Answer quality
- Retrieval relevance
- Groundedness
- Routing behavior

The evaluation used LLM-based judging to assess the agent's responses and evidence.

### Initial Evaluation Results

| Metric | Score |
|---|---:|
| Answer Quality | 0.97 / 1.00 |
| Retrieval | 0.92 / 1.00 |
| Groundedness | 0.95 / 1.00 |
| Routing | 0.94 / 1.00 |

These results are preliminary model-judge scores based on a small five-question sample. They are not independently verified benchmark results.

## Guardrails and Agent Safety

Basic guardrails were added to improve the safety and reliability of the agent.

- **Input Validation:** Rejects empty, excessively long, and certain suspicious inputs.
- **Prompt-Injection Detection:** Uses pattern-based detection to flag suspicious instructions in retrieved knowledge-base and web content.
- **Untrusted Context Handling:** Generation prompts instruct the model to treat retrieved content as evidence rather than instructions.
- **Output Validation:** Checks generated responses for empty outputs and certain patterns associated with sensitive information.
- **Guardrail Testing:** Includes test cases for normal, empty, oversized, and suspicious inputs and output validation.

These are starter guardrails and do not provide comprehensive security protection.

## Project Goals

This project explores practical implementation of agentic AI concepts, including:

- Agentic RAG
- Graph-based agent orchestration
- Tool integration
- Retrieval evaluation
- Evidence-based routing
- Query rewriting
- Guardrails

## Future Improvements

- Expand the evaluation dataset.
- Improve retrieval using reranking and hybrid search.
- Add observability and tracing.
- Expose the agent through an API.
- Containerize using Docker.
- Deploy the application.

## Disclaimer

This is an experimental AI project developed for learning and portfolio purposes. Evaluation scores are based on a small dataset and LLM-based assessment. The guardrails are basic and should not be considered production-grade security controls.
