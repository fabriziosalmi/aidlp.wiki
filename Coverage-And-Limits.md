# Coverage and limits

What this proxy inspects, and what it does not. Read this before you rely on it as a control.

## One direction only

**Outbound requests are redacted. Responses from the LLM are not inspected at all.**

In `src/proxy_core.py`, the addon's `response()` handler is an empty `pass`. Nothing coming back from the provider is examined.

This is a reasonable design for preventing data leaving your organisation, and it is tracked openly as [#49](https://github.com/fabriziosalmi/aidlp/issues/49), whose title says the thing plainly: document or close the gap.

What it means in practice:

- **PII the model echoes back** in its answer reaches your user unredacted, including data that was in the prompt before redaction only because someone typed it into a different session
- **A compromised or hostile endpoint** can inject anything into a response and this proxy will pass it through
- Any control you need on the way **in** has to live somewhere else

If you are drawing a data-flow diagram for a review, draw the arrow in one direction. That is what the code does.

## What redaction catches

Two engines run on the same original text and their results are merged:

**Static terms** (FlashText) match exactly what is in your term list, loaded from a file or from Vault. Deterministic, fast, and only as good as the list. This is where your own secrets, customer names, internal project codenames and API keys belong.

**ML entities** (Presidio with spaCy) recognise categories such as `PERSON` and the other entity types the model supports. Contextual, and therefore both more capable and less predictable than the static list.

Both find offsets in the original text; the offsets are merged and deduplicated, and replacement happens end to start so the indices stay valid. Matches are replaced with `[REDACTED]`.

## What redaction does not catch

Worth being explicit, because "DLP" invites more confidence than any redactor deserves:

- **Anything not in your term list and not recognised as an entity.** A novel internal identifier, an unusual secret format, a customer name spelled differently
- **Meaning rather than strings.** Describing a confidential plan in your own words is not a pattern match, and no term list catches it
- **The wrong language.** The default model is `en_core_web_sm`. Entity recognition on text in another language will be markedly worse
- **Binary payloads**, which are deliberately skipped rather than mangled
- **Data that never passes through the proxy.** A client configured to bypass it, an SDK with its own connection, or a browser tab

## Structure is preserved on purpose

For `application/json`, the engine walks the structure and redacts only string **values**. Keys and the shape of the document survive, so what reaches the provider is still valid JSON and still means the same thing minus the sensitive parts.

That matters more than it sounds: a redactor that flattens the payload breaks the API contract with the provider, and one that redacts keys produces a document nothing can parse.

## Failure is closed

When the pipeline fails, the request does not silently pass through unredacted. The proxy returns a clean JSON 500:

```json
{"error": {"message": "DLP Policy Violation"}}
```

The shape matters: a plain error page would crash downstream SDK parsers that expect JSON. If you see a burst of these, read [Operational gotchas](Operational-Gotchas) before assuming it is a client problem.

Fail-closed is the right default for this kind of component, and it has a consequence worth planning for: **when this proxy is unhealthy, your LLM traffic stops**. It is on the critical path.
