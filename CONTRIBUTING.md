# Contributing to ASTREA

ASTREA is alpha software maintained by one person. Small, focused PRs get merged fastest.

## Setup

1. Fork ASTREA, clone your fork and enter the repository directory.
2. `cp .env.example .env` and fill in your own keys.
3. `npm install`
4. `npm run dev`

## What helps most

- Ingestion reliability (resumable crawls, dedupe, rate limiting)
- Retrieval quality and the eval harness
- Citation grounding — every claim traceable to a chunk id
- Docs, `.env` handling, error messages

## Before opening a PR

- One concern per PR. Keep unrelated refactors separate.
- For retrieval or ingestion changes, include a sample input and the expected and actual results. The project has no automated test suite yet.
- Say what you ran and what you saw.

## Issues

Issues labelled `good first issue` are scoped for newcomers. Comment before starting so two people don't collide.

## License

Contributions are accepted under the ISC license in [LICENSE](LICENSE).
