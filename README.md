# CAF-ai

A recommender that matches people to the MCP connectors they actually need. Instead of making users search a catalog, they describe what they're working on in plain words and get up to five explained recommendations, including an optional discovery suggestion, plus a "not needed now" list.

**Live (sample mode):** https://cafai-xi.vercel.app. The live app runs on a labeled sample catalog; nothing in sample mode is a real recommendation.

## Highlights

- **Retrieval and ranking** over a connector catalog, with LLM integration for the explanations. Ranking keeps recommendation fit separate from evidence confidence: see [`src/engine/match.ts`](src/engine/match.ts) and its regression tests in [`src/engine/pipeline.test.ts`](src/engine/pipeline.test.ts).
- **Evaluation built in.** Evaluation measures precision@3, capability recall@5, p95 latency and estimated inference cost, so model or prompt changes are compared on numbers, not impressions.
- **Tested like a product.** 116 browser checks and 8 accessibility checks run in GitHub Actions on every change.

[Development guide](docs/DEVELOPING.md) · [Test coverage](docs/TEST_CASES.md) · [Evaluation metrics](src/eval/metrics.ts)

## Stack

TypeScript · React · Next.js · Node.js · PostgreSQL · Vercel · Neon · GitHub Actions
