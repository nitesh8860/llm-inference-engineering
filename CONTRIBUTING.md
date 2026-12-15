# Contributing

Corrections are welcome — open an issue or PR.

## Rules

1. **Every claim needs a primary source** (official docs, upstream GitHub repo,
   arXiv paper, or vendor docs). No facts from memory.
2. **Pin versions.** Metric names, CLI flags, and YAML fields change between
   releases. Each `/day-NN/README.md` states the pinned versions, and every
   metric/flag/field must exist in that release.
3. **Fact vs opinion.** Opinions are labeled `My take:`.
4. **Attribute all numbers.** Benchmarks carry source, model, and hardware —
   never generalized.
5. **No invented URLs, metric names, flags, versions, or statistics.** If you
   cannot verify something after two attempts, put it in `VERIFICATION_LOG.md`
   as UNVERIFIED — do not put it in the content.

## Structure

- `/day-NN/README.md` — one summary paragraph, 3–5 verified facts, one hands-on
  exercise with expected output, a "Common mistakes" list.
- `/dashboards/` — Grafana JSON.
- `/manifests/` — Kubernetes YAML (vLLM, KServe, KEDA).

## Process

1. Research → collect URL, title, and the exact fact it supports.
2. Write → only use facts the researcher returned.
3. Verify → open each source; mark VERIFIED / UNVERIFIED / WRONG in
   `VERIFICATION_LOG.md`.
4. Review → check structure and beginner-friendliness.
