# LangChain Documentation Helper Bot

A Streamlit chatbot for asking questions about documents. It searches a Pinecone index for relevant excerpts, uses an OpenAI chat model to answer from that context, and lists the source URLs below each answer. Follow-up questions can use earlier messages from the same Streamlit session.

## How it works

1. **Index the docs.** `ingestion.py` reads a local copy of the documentation, splits it into chunks, and stores the chunks, their OpenAI embeddings, and their source URLs in Pinecone.
2. **Answer a question.** `backend/core.py` uses LangChain to retrieve relevant chunks from Pinecone and pass them to the chat model. It returns the answer and the retrieved documents.
3. **Display the result.** `main.py` renders the conversation and lists the unique source URLs from the retrieved documents.

This pattern is called retrieval-augmented generation (RAG). Indexing runs separately from the chat app.

## Getting started

You’ll need Python 3.11.0, Pipenv, an OpenAI API key, and access to a Pinecone project compatible with the legacy `pinecone-client` API. The checked-in `Pipfile.lock` pins the original dependencies, including LangChain 0.1.0 and `pinecone-client` 2.2.4. A Pinecone project that requires a newer client may need code changes before it can run this version.

### 1. Install dependencies

```bash
git clone https://github.com/rislaazeez/Document_Helper_Bot.git
cd Document_Helper_Bot
pipenv sync
```

### 2. Configure your API access

Set these variables in the shell you’ll use to run the project. Replace the placeholder values with your credentials and Pinecone environment.

```bash
export OPENAI_API_KEY='your-openai-api-key'
export PINECONE_API_KEY='your-pinecone-api-key'
export PINECONE_ENVIRONMENT_REGION='your-pinecone-environment'
export PINECONE_ENVIRONMENT="$PINECONE_ENVIRONMENT_REGION"
```

Set both Pinecone environment variables to the same value. The chat backend reads `PINECONE_ENVIRONMENT_REGION`, and the Pinecone client used by the ingestion script reads `PINECONE_ENVIRONMENT`.

Use a Pinecone index named `pinecone-index`, or set `INDEX_NAME` in [consts.py](consts.py) to match your index. If you create an index, set its dimension to **1536** for the repo’s default embedding model, `text-embedding-ada-002`. An existing index should use the same embedding model for its stored vectors. [LangChain embedding defaults](https://github.com/langchain-ai/langchain/blob/v0.1.0/libs/community/langchain_community/embeddings/openai.py#L175) · [OpenAI embedding dimensions](https://developers.openai.com/api/docs/guides/embeddings)

### 3. Populate the index

If you already have a compatible index populated with the documentation, skip to step 4. Otherwise, place a local HTML copy of the LangChain docs under the following path, relative to the repository root. The documentation files are supplied separately from this repository.

```text
langchain-docs/langchain.readthedocs.io/en/latest/
```

Run ingestion from the repository root.

```bash
pipenv run python ingestion.py
```

If you use a different documentation snapshot or directory layout, update both the loader path and the source URL conversion in [ingestion.py](ingestion.py).

### 4. Start the app

```bash
pipenv run streamlit run main.py
```

Open the local URL printed by Streamlit. Try “What is a retriever?” followed by “How do I create one?” to see how the bot uses chat history.

## Project structure

| File | Role |
| --- | --- |
| [`main.py`](main.py) | Streamlit chat interface, session history, and source formatting |
| [`ingestion.py`](ingestion.py) | Documentation loading, chunking, embedding, and indexing |
| [`backend/core.py`](backend/core.py) | Pinecone retrieval and conversational answer generation |
| [`consts.py`](consts.py) | Shared Pinecone index name |
| [`Pipfile`](Pipfile) and [`Pipfile.lock`](Pipfile.lock) | Python version, dependencies, and locked versions |

## License

[Apache License 2.0](LICENSE)
