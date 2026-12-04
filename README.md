# AI Research Agent

A local Gradio-based research workspace that transforms research questions into structured Markdown reports. Gemini handles search planning and report generation, while DDGS retrieves web results and page excerpts.

The application is designed to make the research process more transparent by allowing users to inspect search queries, review source links, and evaluate the generated report.

**Example use case:** Compare SQLite and PostgreSQL for a small single-user application. Select a research mode, inspect the retrieved sources, and download the resulting Markdown report.

## Features

- **Three research modes:** Quick, Standard, and Deep.
- **AI-powered planning:** Gemini generates targeted research queries.
- **Web research:** DDGS retrieves relevant search results and page extracts.
- **Structured reporting:** Generates Markdown reports with source references.
- **Caching:** Reuses matching reports to reduce unnecessary API calls.
- **Export:** Downloads research reports in Markdown format.
- **Error handling:** Includes provider timeouts, search fallbacks, and URL validation.

## Technology Stack

| Component | Technology |
|---|---|
| Interface | Gradio |
| Language | Python |
| AI model integration | Gemini API |
| Search | DDGS |
| Data validation | Pydantic |
| Configuration | python-dotenv |
| Testing | Python unittest |

## Run Locally

Use Python 3.12. From the repository root:

```bash
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the automated tests:

```bash
python -m unittest discover -s tests -v
```

Copy `.env.example` to `.env` and configure `GOOGLE_API_KEY` using a key from [Google AI Studio](https://aistudio.google.com/apikey).

`GEMINI_API_KEY` is accepted as an alternative. The configured default model is `gemini-3.5-flash-lite`.

Start the application:

```bash
python check_connection.py
python app.py
```

Open http://127.0.0.1:7860 in your browser.

The connection check makes a live Gemini API request. Automated unit tests are offline and do not require an API key.

## Research Modes

| Mode | Search Queries | Results per Query | Page Extracts | Target Length |
|---|---:|---:|---:|---:|
| Quick | 2 | 4 | 1 | ~650 words |
| Standard | 3 | 5 | 2 | ~1,000 words |
| Deep | 4 | 6 | 2 | ~1,400 words |

A successful uncached run typically uses one Gemini call for planning and one for report generation. A matching cached report can avoid additional provider calls.

## Project Structure

- `app.py` – Gradio interface, research controls, progress display, and report download.
- `research_manager.py` – Research planning, search, extraction, and report generation.
- `config.py` – Application settings and research mode configuration.
- `models.py` – Typed workflow and report data models.
- `storage.py` – Local report caching and Markdown exports.
- `styles.py` – Interface styling.
- `tests/` – Automated tests for research and storage functionality.

## Verification

The project includes automated unit tests covering URL validation, search result processing, Gemini integration logic, source handling, report generation, timeout handling, caching, and Markdown export.

**Latest local test result:** 13 tests passed.

These tests use offline/mock responses and do not independently verify live API availability.

## Scope and Limitations

Search snippets may be used when page extraction fails. A failed search does not necessarily invalidate other findings. Source content is treated as untrusted input, but prompt injection and factual errors cannot be ruled out entirely.

URL checks reject unsupported schemes, localhost names, and non-public literal IP addresses; they are not a complete network security boundary.

Always review cited sources before relying on generated claims. This application is a local research prototype, not an independently validated fact-checking system.

## Collaboration and Attribution

This project reflects collaborative development by **M P Jagruth** and **Kaushik Santhosh**.

This repository is maintained by M P Jagruth as a separate portfolio version, published with permission from Kaushik Santhosh.

Original project contributions and historical Git authorship are preserved. Credit is retained for the original project and its contributors.

## License and Rights

Refer to the [LICENSE](LICENSE) file for copyright, permissions, and licensing terms. Earlier MIT-licensed material and third-party notices remain subject to their applicable terms.

