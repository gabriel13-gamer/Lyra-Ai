# Lyra Parallel Mind — backend contract

The included frontend module sends:

`POST /api/parallel-mind` (same-origin, JSON)

```json
{
  "prompt": "user's prompt",
  "perspectives": ["Inventor", "Analyst", "Builder", "Critic", "Synthesizer"]
}
```

Expected successful response:

```json
{ "result": "Markdown/text synthesis..." }
```

## Suggested backend workflow

1. Validate prompt and authenticated user's quotas.
2. Generate independent drafts from Inventor, Analyst and Builder (parallel requests if supported).
3. Have Critic evaluate the drafts, identify assumptions, weaknesses and disagreements.
4. Have Synthesizer produce a final answer using the drafts and critique. Include uncertainty and unresolved disagreements rather than claiming consensus.
5. Return `{ "result": "..." }`.

The archive supplied for this edit contained the built frontend assets only, not the backend source, so this endpoint is not implemented in this bundle.
