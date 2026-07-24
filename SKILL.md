---
name: utm-builder
description: Use when the operator wants a UTM-tagged / campaign-tracking URL - pastes a URL and says "utm link", "tracking link", "campaign url", "tag this for the newsletter/LinkedIn/social", or asks to add utm params to a link.
---

# UTM Builder

Interactive. Operator pastes URL plus (maybe) context. You guess params, present them for correction, and only finalize after the operator responds. Chat output only — never modify code or files.

## Workflow

1. Parse the URL. If it already carries `utm_*` params, show them and ask: replace or keep?
2. Best-effort guess each param from the operator's context (platform named, content type, prior links this session).
3. Reply with a guess table and the assembled URL, then STOP and wait for corrections. Do not present the URL as final on the first pass.
4. Operator corrects or approves. Re-emit the final URL in a fenced code block, URL-encoded.

## Guess heuristics

| Param | Guess from | Examples |
|---|---|---|
| `utm_source` | Platform or origin site. Bare host when it is a website | `newsletter`, `linkedin`, `github`, `localvintagestores.com` |
| `utm_medium` | Channel class | `email`, `social`, `referral`, `cpc`, `qr` |
| `utm_campaign` | Purpose or content slug; offer date variant when recurring | `best-vintage-shops-des-moines`, `2026-07-newsletter`, `network`, `attribution` |
| `utm_term` | Paid-search keywords only — omit otherwise | `vintage stores iowa` |
| `utm_content` | Variant/position differentiation only — omit otherwise | `header-cta`, `variant-b` |

## Conventions

- Lowercase everything; hyphens, never spaces (URL-encode anything that needs it).
- Omit empty params — never emit `utm_term=` placeholders.
- Preserve the URL's existing non-UTM query params and fragment.
- Cross-site links between sites the operator owns: `utm_medium=referral`, `utm_source=<bare host of the linking site>`, campaign named for purpose (e.g. `network`, `attribution`). A repo README or issue linking to an owned site uses `utm_source=github`, `utm_medium=referral`.
- Standard five utm keys only, no custom keys — portable across analytics platforms (GA4, SimpleAnalytics, etc.).

## First-pass reply shape

```text
| param | guess | why |
|---|---|---|
| utm_source | newsletter | going in email newsletter |
| utm_medium | email | newsletter = email channel |
| utm_campaign | best-vintage-shops-des-moines | post slug, self-identifying |

https://example.com/page/?utm_source=newsletter&utm_medium=email&utm_campaign=best-vintage-shops-des-moines

Corrections? Or good as-is?
```

## Common mistakes

- Emitting a final URL without the correction pause — the pause is the point.
- Adding all five params reflexively — `term`/`content` are usually omitted.
- Dropping an existing query string or `#fragment` when appending utm params.
- Uppercase or spaces in values.
