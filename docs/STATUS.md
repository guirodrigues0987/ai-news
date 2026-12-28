# Status

Last updated: 2026-12-28

## Current state
- The whole pipeline is implemented: collection, script, audio, email and CronJob. The owner reports it is running.
- There are no automated tests.

## Next
- Confirm that the `ai-news-secrets` Secret exists on the cluster and tick the last item in `README.md`.
- Tests for deduplication and filtering in `fetch_news.py`, which need no API keys.
