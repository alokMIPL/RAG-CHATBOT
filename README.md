# Introduction
2. What is RAG?

Retrieval-Augmented Generation or RAG is when you change the output of a Large Language Model or LLM, by providing the model more context alongside a user's input.

Here are the shortest possible notes on RAG, designed for quick revision.

### RAG: Super-Short Notes

**1. What is it?**
- **RAG = Retrieval-Augmented Generation.**
- A framework that gives LLMs access to external data.

**2. The Problem it Solves**
- ❌ **Stale Data:** Knowledge is frozen in time.
- ❌ **Hallucinations:** Makes things up.
- ❌ **No Private Data:** Doesn't know your documents.

**3. The 3-Step Process**
1.  **Retrieve:** Search a database for info relevant to the user's question.
2.  **Augment:** Paste that info into the prompt for the LLM.
3.  **Generate:** LLM reads the prompt + info and writes an answer.

**4. Key Benefits**
- ✅ **Accuracy:** Answers are grounded in facts.
- ✅ **Up-to-date:** Refresh the database, refresh the knowledge.
- ✅ **Trust:** Can show you the sources it used.
- ✅ **Cost:** Cheaper than retraining the AI.

**5. RAG vs. Fine-Tuning (In one line)**
- **RAG** = Gives the model **knowledge** (like an open book).
- **Fine-Tuning** = Teaches the model a **skill or style** (like an internship).


3. Prerequisites
4. Vector Embeddings
5. DataStax Vector Database
6. OpenAI
7. F1 RAG Chatbot!
