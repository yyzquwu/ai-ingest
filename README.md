# AI Ingest

I wanted one short reading list for AI papers, engineering write-ups, and job posts. AI Ingest takes turns pulling from each feed, ranks new items in batches, and groups the picks by source. Each link gets a one-line summary and a takeaway.

The default [source list](sources.toml) includes Hugging Face, Latent Space, Simon Willison, Eugene Yan, Chip Huyen, and AI/ML roles from Hacker News’ *Who’s Hiring?* threads. I keep the feed limits and hiring query in that file so I can adjust the mix without touching Python.

## Preview a digest

Use Python 3.11 or newer. From the repository root, run

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e '.[dev]'
cp .env.example .env
```

Set `INGEST_MODEL` in `.env` to a LiteLLM model identifier such as `openai/gpt-4o-mini` and configure the provider’s credentials. The same ranking code can use Anthropic, xAI, Vertex AI, OpenRouter, or an OpenAI-compatible endpoint.

```bash
python -m ai_ingest --dry-run --print
```

**A dry run skips email only.** It still fetches feeds, calls the model, and records all candidates in `state/seen_ids.json`, including items below the cutoff. A second run can therefore find nothing new. A successful digest writes `out/latest.md`, `out/latest.html`, and `out/latest.json`.

## Tune the list

| Setting | Default | Controls |
| --- | ---: | --- |
| `INGEST_MAX_ITEMS` | 60 | New candidates per run |
| `INGEST_BATCH_SIZE` | 12 | Candidates per ranking call |
| `INGEST_SCORE_THRESHOLD` | 5 | Minimum score to keep an item |
| `INGEST_TOP_N` | 10 | Maximum items in the digest |

## Send by email

Set `SMTP_HOST`, `SMTP_FROM`, and `INGEST_TO` in `.env`. Add `SMTP_USERNAME` and `SMTP_PASSWORD` if your server requires authentication. The default is SMTP over SSL on port 465. For STARTTLS, set `SMTP_USE_STARTTLS=true` and the appropriate `SMTP_PORT`.

Run `python -m ai_ingest` to send the next digest. Without SMTP settings, it still writes the files. Run `python -m pytest` to check feed handling and rendering.
