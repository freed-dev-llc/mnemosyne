# Infrastructure State Pack (template)

Mirror your own infrastructure state into the general pack so the assistant can answer
"what runs where / what happens when X fails" with citations. Keep the REAL values in a
gitignored `*.local.md` next to this file (e.g. `aria-infra-state.local.md`); this tracked
template documents the shape and is safe to publish.

Suggested sections (one short paragraph each, dated, with pointers to the canonical
records rather than duplicated detail):

- **Serving** — what runs in production, on which hosts/roles, and how failover behaves
  (primary/backup, health checks, maintenance modes and their windows).
- **Router / gateway** — the lanes clients use, how they map to backends, auth model,
  and resilience settings (retries, cooldowns, health checks, fallback chains).
- **Voice / edge services** — resident models and utility services, their roles and
  rough performance envelopes (warm vs cold latency, known constraints).
- **Agent platform** — orchestration state that changes how agents may act
  (permission gates, token scopes, coordination channels, standing rules).
- **Open work** — the current short list of approved-but-unfinished items.

Keep it knowledge-shaped: dated facts and decision-relevant constraints, not logs.
Rebuild the pack after editing (`mnemosyne ingest general`) and restart the service.

Private details to keep ONLY in the `*.local.md` overlay: IP addresses and hostnames,
ports, file paths on real hosts, security posture (flags, token scopes, patch state,
backup locations), provider/account names, and anything about paid services.
