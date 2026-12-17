# Ticket Effort Scorer

An LLM scorer that estimates customer effort on open support tickets, and an evaluation that measures whether its scores agree with human judgment.

## Documents

- `SPEC.md` is approved. It is the source of truth for scope and behavior.
- `ADAPTING.md` is a draft, set aside until the core is done. It gives the steps to adapt the scorer to a real team's data, before integrations. Do not review it or keep it in step with `SPEC.md` until then.

## Rules

- This is a public repository. Use only synthetic data. Do not add real customer data or real company names.
- `SPEC.md` says what the system does, not how. Do not add implementation details to it: no languages, libraries, file formats, repository layout or commands. Put implementation choices in a separate document.
- Changes to `SPEC.md` need the maintainer's approval.
- Build only the core scorer and evaluation in `SPEC.md`. Do not add demo views, videos or chat outputs.
- Keep the metrics few: the two metrics, the cost per ticket and the one baseline in `SPEC.md` section 7. Ask before you add a metric.
