# AI Research Agent

A local Gradio workspace that turns a research question into a Markdown brief. Gemini plans the searches and writes the report; DDGS gathers web results and excerpts. I built it to make the search plan, sources and final report easier to inspect than a single chat answer.

**Example brief:** “Compare SQLite and PostgreSQL for a small single-user application.” Choose **Quick**, inspect the source links, then download the Markdown and check whether the citations support the report.

## Run locally

Use Python 3.12. From the repository root:

```bash
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

Copy [`.env.example`](.env.example) to `.env` and set `GOOGLE_API_KEY` to your [Google AI Studio key](https://aistudio.google.com/apikey). `GEMINI_API_KEY` is accepted as an alternative; the configured default model is `gemini-3.5-flash-lite`. Keep the key, cached reports and exports out of Git.

```bash
python check_connection.py  # optional: makes a real Gemini API request
python app.py
```

Open <http://127.0.0.1:7860>. The unit tests are offline; live research needs internet access, an available Gemini model and a working DDGS backend.

## Workflow and modes

| Mode | Search queries | Results per query | Page extracts per query | Target length |
| --- | ---: | ---: | ---: | ---: |
| Quick | 2 | 4 | 1 | ~650 words |
| Standard | 3 | 5 | 2 | ~1,000 words |
| Deep | 4 | 6 | 2 | ~1,400 words |

A successful uncached run uses one Gemini call to plan and one to write. Web search is separate from Gemini grounding; provider quotas and availability still apply. A matching cached report avoids new provider calls. To verify the cache, repeat the same question, mode, audience and style, then use the refresh option to bypass the cached result.

## Code map

- [app.py](app.py): research controls, progress, report view and Markdown download.
- [research_manager.py](research_manager.py): plan, search, extract and synthesize.
- [config.py](config.py) and [models.py](models.py): mode settings and typed workflow records.
- [storage.py](storage.py) and [tests](tests): local cache/export and offline verification.

## Scope and limitations

Search snippets can stand in for failed page extracts, and a failed search does not necessarily invalidate other findings. Source text is treated as untrusted, but prompting cannot guarantee protection from prompt injection or factual errors. URL checks reject unsupported schemes, localhost names and non-public literal IPs; they are not a complete network security boundary. Read the cited pages before relying on generated claims. This is a local research prototype, not an independently validated fact-checker.

See [LICENSE](LICENSE) for current rights and earlier MIT-licensed material.
