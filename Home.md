# AI DLP Proxy Wiki

A forward proxy that redacts sensitive data out of prompts before they reach an LLM provider, combining static term matching with NLP entity detection.

The [documentation site](https://fabriziosalmi.github.io/aidlp/) is the reference: getting started, architecture, deployment, configuration, metrics, and the concepts behind redaction and secrets. This wiki covers what an operator needs to know that the reference does not put in one place: **what the proxy does not cover**, where it fails quietly, and what changed in the last two major versions.

Current version: **2.1.0**.

## Read this first

**Traffic is inspected in one direction only.** Prompts going out are redacted; **responses coming back from the LLM are never examined**. That is a defensible design for a DLP proxy, and it is not what most readers assume from the name. Details in [Coverage and limits](Coverage-And-Limits).

## Pages

- **[Coverage and limits](Coverage-And-Limits)**: what is inspected, what is not, and what redaction can and cannot catch
- **[Operational gotchas](Operational-Gotchas)**: three ways this proxy can fail without telling you, and how to notice
- **[Configuration](Configuration)**: precedence, environment variables, and the settings that matter
- **[Upgrading](Upgrading)**: the two behaviour changes in 2.0.0 and 2.1.0, both of which can silently alter what your deployment does

## What it actually does

For every outbound request body, in parallel rather than in sequence:

1. **Recursive traversal** of JSON, targeting string values so keys and structure survive intact
2. **Static extraction** with FlashText against your term list, and **ML extraction** with Presidio and spaCy, run concurrently on the original text
3. **Overlap resolution**, merging and deduplicating the offsets from both
4. **Replacement from end to start**, so earlier offsets stay valid as later ones are replaced

Doing both passes on the original text, rather than chaining them, is the point: a sequential redactor destroys the context the NLP model needs to recognise the next entity.

Heavy ML work runs in a bounded queue with dedicated workers, so inference does not block the proxy loop.
