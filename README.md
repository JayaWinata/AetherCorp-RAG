# AetherCorp-RAG

## Overview

This is a Retrieval-Augmented Generation (RAG) system developed to enable advanced question answering and summarization based on a custom knowledge base on a fictional company called AetherCorp. Although AetherCorp is a fictional company, this project is designed as a reference implementation for enterprises that want to build intelligent systems that can leverage internal documents in a context-aware conversational AI setting.

This system combines **LangChain**, **OpenAI and HuggingFace models**, and the **Chroma vector database** to deliver intelligent, domain-specific answers. It is suitable for use cases like internal knowledge retrieval, executive briefing generation, and investor communications.

## Key Features

- **Knowledge Base Loading**
  Automatically loads Markdown documents from a predefined `knowledge-base` directory. Each document is tagged with metadata based on its type, improving filtering and retrieval quality.

- **Optional Document Chunking**
  Documents can optionally be split into smaller chunks, enhancing the precision of semantic search and improving the effectiveness of embeddings during retrieval.

- **Semantic Embeddings with Vector Storage**
  Embeddings are generated using the HuggingFace `all-MiniLM-L6-v2` model. These embeddings are stored persistently in a **Chroma** vector database, enabling fast and scalable semantic search over the knowledge base.

- **Conversational Retrieval Chain**
  Integrates OpenAI’s GPT-4o-mini with LangChain’s retrieval chain to allow users to ask questions conversationally. Relevant chunks are retrieved from Chroma and appended to the prompt to ensure accurate, grounded responses.

- **Prompt Engineering**
  Multiple prompt templates are available to tailor outputs based on the target audience, such as technical summaries for internal staff or high-level overviews for investors.


## Technology Stack

- **Programming Language**: Python
- **LLM Framework**: LangChain
- **Models**: OpenAI GPT-4o-mini, HuggingFace all-MiniLM-L6-v2
- **Vector Database**: Chroma (persistent client)
- **Environment Management**: dotenv
- **User Interface**: Jupyter Notebook

## Use Cases

- Generate high-level **executive summaries** of internal documentation
- Produce **investor-ready reports** on products and roadmaps
- Enable **internal team members** to retrieve answers from company documentation in a chat interface

## Future Improvements

- Add support for multi-format document ingestion (e.g., PDF, HTML, Notion)
- Include feedback-driven re-ranking and retrieval improvement mechanisms
- Integrate LangChain Agents to enable tool use beyond document retrieval
- Develop a Streamlit or Gradio UI for broader accessibility
- Add multi-user authentication and chat history logging for production deployment
