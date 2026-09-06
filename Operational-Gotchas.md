# Operational gotchas

Three ways this proxy can be wrong without saying so. All three are tracked; none is fixed at 2.1.0.

## 1. The health probe answers for every host

[#50](https://github.com/fabriziosalmi/aidlp/issues/50), open.

The probe matches on path alone:

```python
if flow.request.path == "/_health" and flow.request.method == "GET":
```

This is a **forward proxy**, so that fires for any host. A request to `https://any-upstream/_health` gets the proxy's own answer instead of being forwarded.

Two consequences, and the second is the dangerous one:

- A real endpoint at `/_health` on any upstream becomes **unreachable** through this proxy
- **Monitoring aimed at an upstream's `/_health` silently reports the proxy's health instead.** Your dashboard is green because the proxy is alive, and it would stay green if the upstream were on fire

**What to do now.** Do not health-check an upstream through this proxy at `/_health`. Use a different path for upstream probes, or check them without going through the proxy at all.

## 2. Dead ML workers stay dead

[#52](https://github.com/fabriziosalmi/aidlp/issues/52), open.

The engine spawns four ML worker tasks at start and does not watch them. Nothing respawns a worker that exits unexpectedly.

An earlier fix stopped the specific bug that killed them and added `ml_timeout`, so a dead pool degrades into fail-closed 500s rather than hanging forever. That is a floor, not a recovery: **once the workers are gone they stay gone, and every request fails until the process restarts**.

**How to notice.** A sustained wall of `DLP Policy Violation` 500s, with no corresponding change in traffic, is this until proven otherwise.

**What to do now.** Make the process restartable and let your orchestrator do it: a container with a restart policy, or a systemd unit with `Restart=on-failure`. Alert on the 500 rate rather than waiting for a user to report it. There is no live-worker gauge to watch yet, which is part of what the issue asks for.

## 3. Stale terms from Vault are invisible

[#53](https://github.com/fabriziosalmi/aidlp/issues/53), open.

When a Vault fetch fails, the engine keeps the last known good term list and logs an error rather than wiping the list. That is the right behaviour: an empty term list would mean redacting nothing.

But it is **silent to everything except a log reader**. The proxy can run indefinitely on stale terms, and a secret added to Vault today is simply never picked up. Nothing in the metrics says so, and the health probe does not reflect it.

This is a quiet failure in exactly the component whose job is not to be quiet: it keeps redacting what it knew yesterday, and everything looks normal.

**What to do now.** Watch the logs for term-reload errors and alert on them, since there is no metric yet. After rotating or adding a term in Vault, verify it is actually in effect rather than assuming the 60-second poll worked:

```bash
curl -x http://localhost:8080 -H "Content-Type: application/json" \
  -X POST http://httpbin.org/post \
  -d '{"prompt": "the new secret value"}'
```

If it comes back unredacted, the reload did not happen.

## What you can monitor today

From `/metrics`:

| Metric | Use |
| --- | --- |
| `dlp_requests_total` | Traffic. The denominator for everything else |
| `dlp_redacted_total` | Requests that contained something sensitive. **A sudden drop to zero is a signal**, not good news |
| `dlp_pii_detected_total` | Entities by type. Shifts here mean the ML side changed behaviour |
| `dlp_active_connections` | Live connections |

The most useful alert is the least obvious one: **redaction rate falling to zero while traffic continues**. That is what an empty term list, a broken ML pipeline or a misconfiguration all look like from outside, and none of them raises an error on its own.

Logs are structured JSON on stdout, so the error conditions above are greppable, which is currently the only way to catch gotchas 2 and 3 early.
