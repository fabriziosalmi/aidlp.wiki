# Configuration

Configured by `config.yaml`, environment variables, or both. Validated with `pydantic-settings`, so a malformed value is a startup failure rather than a surprise later.

## Precedence

**Environment variables, then `config.yaml`, then built-in defaults.**

This changed in **2.1.0**. Before it, `config.yaml` silently beat the environment, the opposite of what the documentation had always said. If you have both and you are upgrading, check which values actually apply now: the proxy logs a warning naming every `config.yaml` key that an environment variable overrides.

That warning is worth reading once on the first start after an upgrade. It is the difference between "the environment now wins" as a sentence and knowing which of your settings just changed meaning.

## config.yaml

```yaml
proxy:
  port: 8080
  metrics_port: 9090
  upstream_insecure: false

dlp:
  static_terms_file: "terms.txt"
  ml_enabled: true
  nlp_model: "en_core_web_sm"
  secrets_provider:
    type: "vault"
    vault:
      url: "http://localhost:8200"
      path: "aidlp/terms"
```

| Key | Notes |
| --- | --- |
| `proxy.port` | Where clients point their proxy setting |
| `proxy.metrics_port` | Prometheus endpoint, separate listener |
| `proxy.upstream_insecure` | **Leave false.** See [Upgrading](Upgrading) for what this replaced and why |
| `dlp.static_terms_file` | The term list, when not using Vault |
| `dlp.ml_enabled` | Turning it off leaves only static matching: faster, much narrower |
| `dlp.nlp_model` | `en_core_web_sm` by default. Entity recognition on non-English text needs a different model |
| `dlp.secrets_provider` | `vault` or file-based |

## Environment variables

Prefix `AIDLP_`, with `__` for nesting:

```bash
export AIDLP_PROXY__PORT=8080
export AIDLP_DLP__SECRETS_PROVIDER__TYPE="vault"
export AIDLP_DLP__SECRETS_PROVIDER__VAULT__TOKEN="hvs.your_token"
```

**The Vault token belongs here, not in `config.yaml`.** It is a credential to a secret store, and `config.yaml` is the file most likely to end up committed.

## Terms and hot reload

Term sources are polled every 60 seconds and swapped **atomically**, so a rotation never leaves the proxy briefly redacting nothing.

The failure mode of that poll is covered in [Operational gotchas](Operational-Gotchas): a failed fetch keeps the previous terms and is invisible from outside.

## Two settings with outsized effects

**`ml_enabled: false`** halves what the proxy can catch. Static terms are exact matches only: no `PERSON`, no contextual entities. It is a reasonable choice on a constrained host, and it should be a deliberate one.

**`nlp_model`** determines the language you are actually protected in. The default is English. A deployment whose prompts are in Italian, German or Japanese with the default model is running ML detection that mostly does not fire, while the metrics look healthy because static matching still works.
