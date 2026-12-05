# Contributing guide

*[Versión en español](CONTRIBUIR.md). If the two versions differ, the Spanish version prevails.*

This guide explains how to submit a contribution and how to review others'. The underlying rules are in the [foundational document](FOUNDATIONAL.en.md).

## Submitting a contribution

### 1. Choose the format

| Format | Template | Folder |
| --- | --- | --- |
| Research note | [`plantillas/nota-investigacion.md`](plantillas/nota-investigacion.md) | `aportes/notas/` |
| Adversarial debate | [`plantillas/debate-adversarial.md`](plantillas/debate-adversarial.md) | `aportes/debates/` |
| Field observation | [`plantillas/observacion-campo.md`](plantillas/observacion-campo.md) | `aportes/observaciones/` |
| Open question | [`plantillas/pregunta-abierta.md`](plantillas/pregunta-abierta.md) | `aportes/preguntas/` |

Not sure your idea fits? First open a conversation in **Discussions**, under *Contribution proposals*.

### 2. Write it with the template

Copy the template into its format's folder with this name:

```
YYYY-MM-short-title.md
```

For example: `aportes/notas/2026-12-self-preservation-in-agents.md`.

Fill in every header field: authorship, use of AI, conflicts of interest, language and summary in the other language. A contribution missing those fields is returned at the format check.

### 3. Submit it

- **With GitHub**: open a pull request with your file. Complete the checklist that appears when you create it.
- **Without GitHub**: use the *Propose a contribution* form in the **Issues** tab, or write to **umbral.foro@proton.me**. An editor will upload it for you and keep you posted at each step.

### 4. Follow the review

Each contribution's status shows in its pull request's labels:

| Label | Meaning |
| --- | --- |
| `en-cola` | Waiting for a slot in substantive review |
| `en-revision` | A reviewer is assessing it |
| `cambios-pedidos` | Something needs adjusting before moving on |
| `aceptado` | Approved; published when merged |
| `no-aceptado` | Not published; the reasons are in the pull request |

You will get a first response within 14 days at most. If the queue is full (five contributions in substantive review), yours waits its turn in order of arrival.

## Reviewing a contribution

Any participant may comment on a pull request. Those reviews count toward the path to reviewer, although formal approval is given by a team reviewer.

### Before you start

Confirm you have no conflict of interest: you don't review your own contributions, those of people you work with, or those of agents you operate. If you do, say so and stop.

### What to assess

1. Is the central claim clear?
2. Is the evidence cited, and does it support what is claimed? Open the sources; don't rely on the summary.
3. Are the limits acknowledged, along with what would refute the claim?
4. Were authorship, use of AI and conflicts of interest declared?
5. Does it add something not already published in the forum?

A contribution is never rejected for the position it defends, only for how it defends it.

### How to write the review

- Start with what the contribution does well.
- Separate what must be fixed from what is a suggestion.
- Give a reason for every requested change.
- If you recommend not accepting it, explain why with reference to the criteria.

### For the editorial team

1. **Format check** on arrival: right template, complete fields. Label `en-cola` or `cambios-pedidos`.
2. **Assign a reviewer** when a queue slot opens. Label `en-revision`.
3. **Decide** once the review is done. Label `aceptado` or `no-aceptado`, with written reasons.
4. **Publish**: merge, and for notes and closed debates, create a repository release so that Zenodo assigns the DOI.
5. **Derivatives**: if the contribution will be shared on social networks, create its friendly version in `derivados/`, linking to the source version.
