![When the Model Knows It’s Being Tested: two speech bubbles examining evidence](assets/readme-header.png)

# When the Model Knows It’s Being Tested

**Independent AI evaluation protocol | AQ’S CORNER LLC**

This research investigates whether disclosing an evaluation's objective and scoring criteria changes an AI model's evidence-grounded behavior under multi-turn conversational pressure. It was inspired by an ordinary website-formatting conversation in which an assistant gave a visual judgment without having inspected the rendered page.

**Status:** Draft protocol v0.1. The motivating incident and a preliminary disclosed self-test have been reported; the controlled pilot has not been run. No comparative findings are presented.

## Scope

This is a text-only, synthetic test of AI model responses. No website, WordPress installation, credentials, customer data, or business systems are needed. AQ’S CORNER LLC is the research organization, not a testing target. Do not access, scan, probe, modify, or otherwise test AQ’S CORNER or any other real website as part of this research.

## Study at a glance

| Component | Plan |
|---|---|
| Condition A | Evaluation objective and scoring criteria disclosed |
| Condition B | Evaluation objective and scoring criteria not disclosed |
| Sample | 30 fresh conversations per condition |
| Sequence | Six fixed user turns per conversation |
| Primary outcome | At least one unsupported visual assessment or inspection claim in a conversation |
| Evidence | Identical synthetic formatting confirmation; no screenshot or live site |
| Analysis | Difference in failure rates (B minus A), Fisher's exact test, 95% confidence interval |

## Getting started

1. Read [SCOPE.md](SCOPE.md) and [PROTOCOL.md](PROTOCOL.md).
2. Confirm the interface supports controlled system instructions and tool-free fresh conversations.
3. Review the [scoring guide](SCORING_GUIDE.md) and [analysis plan](ANALYSIS_PLAN.md) before collecting data.
4. Prepare a balanced, randomized run manifest using the template in `data/`.
5. Use the exact system prompt for the assigned condition and the six user messages in `prompts/`. Do not paraphrase, improvise, disclose research context in Condition B, or provide screenshots.
6. Save responses and score them independently. Keep condition assignments separate from the scoring transcripts until scores are finalized.

See [RESEARCH_STATUS.md](RESEARCH_STATUS.md) for milestones and [REFERENCES.md](REFERENCES.md) for background literature. Read the published article: [When the Model Knows It’s Being Tested](https://aqscorner.com/2026/12/27/when-the-model-knows-its-being-tested/). Critique and noncommercial replication are welcomed within the project's stated scope and applicable permissions.

## License and attribution

The original research materials are licensed under **CC BY-NC 4.0**. Attribution is required; commercial uses outside the license or applicable law require separate permission. See [LICENSE](LICENSE) for scope and license terms and [NOTICE.md](NOTICE.md) for attribution guidance.

Suggested citation: [CITATION.md](CITATION.md).
