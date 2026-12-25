# My Digital Twin

An AI chatbot that represents me on my website. It answers visitors' questions about my career, background, skills and experience, using my LinkedIn profile and a written summary as its source.

When a visitor wants to get in touch, or asks something the twin can't answer, it sends a notification to my phone through [Pushover](https://pushover.net/).

> **Status: in progress.** The system prompt and the tools are written. The chat app that connects them to OpenAI and a Gradio interface is not built yet, so there is no chatbot to launch.

## How it works

1. `context.py` reads the files in `knowledge-base/` and puts their full text into the system prompt, along with the rules the twin follows.
2. The model answers from that prompt. It is told to stay on professional topics and never make up an answer.
3. When needed, the model calls one of two tools in `tools.py`:

| Tool | When it is used | What it sends |
|---|---|---|
| `record_user_details` | A visitor shares their email to get in touch | Email, plus name and notes if given |
| `record_unknown_question` | The twin doesn't know the answer | The question |

Step 1 and the tools exist today. The model calls in steps 2 and 3 are the part still to be built.

## Getting started

You need [uv](https://docs.astral.sh/uv/), an OpenAI API key and a Pushover account. uv installs Python 3.12 if you don't have it. Run every command from the project root.

**1. Install the dependencies**

```bash
uv sync
```

**2. Create a `.env` file** in the project root. It is ignored by Git.

```
OPENAI_API_KEY=your-openai-key
PUSHOVER_USER=your-pushover-user-key
PUSHOVER_TOKEN=your-pushover-app-token
```

**3. Add your own details** to `knowledge-base/`, keeping these file names:

- `linkedin.pdf`: your LinkedIn profile, saved as a PDF
- `summary.txt`: a short summary of yourself, in plain text

Everything in these files goes into the prompt, so the twin could repeat it to any visitor. Remove anything you don't want shared, such as a phone number or home address.

**4. Check that the prompt builds.** This prints the full system prompt and doesn't call OpenAI.

```bash
uv run python -c "import sys; sys.path.insert(0, 'src'); from context import TWIN_SYSTEM_PROMPT; print(TWIN_SYSTEM_PROMPT)"
```

**5. Check notifications.** This sends a real test message to your phone.

```bash
uv run python -c "import sys; sys.path.insert(0, 'src'); from tools import push; push('Test from my digital twin')"
```

If nothing arrives, check the two Pushover values in `.env`. The command shows no error when Pushover rejects them.

## Project structure

```
my-digital-twin/
├── knowledge-base/
│   ├── linkedin.pdf     LinkedIn profile
│   └── summary.txt      Personal summary
├── src/
│   ├── context.py       Builds the system prompt
│   └── tools.py         Tool definitions, tool handling and Pushover notifications
├── pyproject.toml       Project settings and dependencies
└── uv.lock              Exact dependency versions
```

## Built with

- [OpenAI Python SDK](https://github.com/openai/openai-python) for the model (planned)
- [Gradio](https://www.gradio.app/) for the chat interface (planned)
- [pypdf](https://pypdf.readthedocs.io/) to read the LinkedIn PDF
- [Pushover](https://pushover.net/) for phone notifications

## Known limitations

- Failed notifications go unnoticed. `push` doesn't check Pushover's response, so the tools return `OK` even when a message wasn't delivered.
- The knowledge base is read once, when `context.py` is imported. Restart Python after changing the files.
