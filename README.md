# Local Document Search

A Python command-line tool that searches plain-text documents by meaning. It returns the best matching passage in the original wording, so you can compare the answer directly with its source.

## Try it locally

Use a Python environment with Microsoft Foundry Local, the Python SDK that provides `foundry_local_sdk`, and access to the `qwen3-embedding-0.6b` model.

1. Place at least one readable `.txt` file in [documents/](documents/).
2. From the repository root, run `python main.py` to build the local index.
3. Enter a question at the `You >` prompt. Type `exit` to end the session.

For example, add a text file containing a short FAQ and ask a question that uses different wording from the original entry. The terminal prints the top passage or a fallback message if no match qualifies.

## How search works

| Stage | Implementation |
| --- | --- |
| Load | [Document loader](document_loader.py) reads text files and the [chunker](chunker.py) splits them into passages. |
| Embed | [Embedding manager](embedding_manager.py) encodes passages and questions with the same local model. |
| Store | [Database](database.py) persists the chunks in SQLite. |
| Rank | [Retriever](retriever.py) scores candidates using cosine similarity and topic matching. |

The [command-line entry point](main.py) requests one result with `top_k=1`. It displays the selected passage without a separate text generation step.
