# ProofStack Open Dataset

Evidence-linked indie product business cases and pricing benchmarks, released as open data by [ProofStack](https://proofstack.leisuremaking.org).

## What's inside

| File | Contents |
|---|---|
| `data/cases.json` | Published business cases (53 in the 2026-10-10 export; see `count` and `generated_at` in the data files): pricing tiers, revenue disclosures, market analysis, acquisition operations, what-to-copy / what-not-to-copy, and linked public sources and evidence limits |
| `data/benchmarks.json` | Pricing benchmarks overall and per category: median first paid tier, price range, free-tier prevalence, paywall-capability distribution |
| `data/benchmarks.csv` | The benchmark table in CSV for spreadsheets |

## Data honesty rules

- Every revenue and pricing claim links to a public source (pricing page, founder post, transparency dashboard) with an evidence grade (A/B/C) and observation date.
- Revenue that is not publicly disclosed is recorded as `unknown` — **never estimated**.
- Acquisition narratives come from first-party sources; cases not yet researched say so explicitly instead of carrying template text.
- Benchmarks are counted from pricing pages we opened and verified; products without a public price are excluded from the statistics.

## Scope and limits

These records are research summaries, not financial audits. A case being published does not establish revenue, customers, or successful replication. Source coverage and translation completeness vary in historical records; follow each record’s evidence limits and links, and treat missing facts as unknown. Benchmark sample sizes are reported separately from the case count.

## Freshness

Regenerated from the live library. The `generated_at` field in each file states the export time; the live versions are always at [/api/cases](https://proofstack.leisuremaking.org/api/cases) and [/benchmarks](https://proofstack.leisuremaking.org/benchmarks).

## Query it live via MCP

AI assistants can query this data directly (with citations) via the official MCP Registry entry `org.leisuremaking.proofstack/proofstack`, or the endpoint:

```
https://proofstack.leisuremaking.org/mcp
```

Also listed on: [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/proof-stack-lake-vercel-app-mcp-b24b957a) (install configs + shareable badge).

Docs: [proofstack-mcp](https://github.com/lttxzmj/proofstack-mcp)

## Related free tool

[AI-visibility check](https://proofstack.leisuremaking.org/ai-check) — test whether AI crawlers can actually read your site; results get a shareable scorecard and README badge.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt this data for any purpose, including commercially, **with attribution**: credit "ProofStack" and link to https://proofstack.leisuremaking.org.

Citation example:

> Pricing data: ProofStack (https://proofstack.leisuremaking.org), CC BY 4.0.
