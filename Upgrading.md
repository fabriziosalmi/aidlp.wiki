# Upgrading

Two releases changed behaviour in ways that can alter what your deployment does without any change on your side. Both are worth reading even if you are already past them, because both are cases of a setting not meaning what it said.

## 2.0.0: upstream TLS certificates are now verified

Up to and including 1.x, `proxy.ssl_bump` defaulted to `true`, and its only actual effect was passing `--ssl-insecure` to mitmproxy, which **disabled verification of the upstream server's certificate**.

The name promised TLS interception and delivered the opposite of what it sounded like. Every stock deployment accepted whatever certificate an upstream presented, which means the prompts this proxy exists to protect could be intercepted in transit by anything positioned between the proxy and the provider.

**From 2.0.0, verification is on by default.** `ssl_bump` is deprecated and inert: setting it only prints a warning.

**If you use a private CA upstream and change nothing, connections will now fail** with a certificate error. That is the intended behaviour, not a regression. To reach an upstream with an untrusted certificate deliberately, a private CA or a test endpoint, opt in explicitly:

```yaml
proxy:
  upstream_insecure: true
```

or `--upstream-insecure`. The proxy warns on every startup while it is on, which is the correct amount of nagging for a setting that turns off certificate checking.

Migration notes are in [#65](https://github.com/fabriziosalmi/aidlp/issues/65). HTTPS interception towards **clients** is unaffected.

## 2.1.0: configuration precedence was inverted

Environment variables now beat `config.yaml`. Before 2.1.0, `config.yaml` silently won, despite the documentation always claiming the opposite.

If you have both, the values that apply after this upgrade may not be the ones that applied before. The proxy logs a warning naming every `config.yaml` key an environment variable overrides: read it on the first start.

The deployments most affected are the ones that look most correct: a `config.yaml` committed to a repository, plus environment overrides per environment. Before 2.1.0 the per-environment overrides were the ones being ignored.

## A pattern worth noticing

Both changes are the same kind of fix: **a setting whose name promised one thing while the code did another**, corrected in favour of the safe behaviour, with the old name kept inert so nothing breaks silently.

If you are auditing this proxy, that is a good sign about how it is maintained, and also a hint about where to look: check what each setting actually does in the code rather than trusting its name. The project has done that at least twice on its own configuration.
