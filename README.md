# Notes Q&A Assistant

A small RAG assistant that answers questions from my own study notes. The notes are split into sections and indexed with BM25, a keyword-ranking algorithm implemented from scratch in Python. Claude calls a `search_notes` tool through the Anthropic Messages API, answers from the retrieved sections, and cites the source file.

This project is a hands-on exercise built after completing Anthropic's "Building with the Claude API" course, and it covers retrieval-augmented generation (RAG) and tool use.

## How it works

1. `notes.md` is split into sections at each `# ` heading.
2. Each section is added to a `BM25Index` instance.
3. The user's question is sent to Claude together with the `search_notes` tool definition.
4. When Claude calls the tool, the index is searched and the top matching sections are returned to the model as text.
5. Claude answers using only those sections. If nothing relevant is found, it replies that the information is not in the notes.

## Setup

Requirements: Python 3.10+

```bash
python -m venv .venv
.venv\Scripts\activate
pip install anthropic python-dotenv
```

Create a `.env` file in the project root:

```env
ANTHROPIC_API_KEY=your_api_key_here
```

Never commit your `.env` file.

## Usage

Write your notes in `notes.md`. Each topic starts with a `# ` heading:

```markdown
# What is RAG
RAG combines ...

# Tool use
Tool use lets the model ...
```

Then run:

```bash
python main.py
```

Right now `main()` asks a fixed question. You can change it to read input from the terminal.

## Limitations

- The index is rebuilt on every search call, which gets slow with large notes.
- The tokenizer is basic: it lowercases the text and splits on non-word characters. There is no stemming.
- The model only sees the first 200 characters of each matching section.

## Roadmap

- [ ] Interactive question loop in the terminal
- [ ] Build the index once and reuse it
- [ ] Hybrid search with embeddings