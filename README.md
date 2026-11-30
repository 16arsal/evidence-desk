# Evidence Desk

A case study in AI-assisted policy review. A reviewer needs to answer a deceptively simple question: which words in this policy support the requirement, and what is still missing?

In the broader project, hospital teams compare policies with applicable requirements and investigate possible gaps. A suggested match can save reading time. It can also hide an omission if a reviewer sees only a green status. The design puts the requirement, the passage and the reviewer's reasoning together.

[Try the interactive review](https://16arsal.github.io/evidence-desk/)

## Try a decision

The example uses a fictional equipment handover rule. A handover must name the receiving coordinator and record the time. The first draft captures only the person's name. Read the suggested match, mark the coverage partial, and record what is missing. Then switch to the revised passage and decide whether the new wording covers both details.

Switch back to the first draft. Its decision still belongs to the text you actually reviewed. The history lets another reader reconstruct why the two revisions received different decisions.

## Product decisions

- Keep the source passage within reach. A reviewer can challenge a suggestion using the exact wording.
- Ask for a reason alongside the verdict. A policy owner who gets “partial” needs to know which detail to fix.
- Bind each decision to a revision. A favorable decision on an older passage should never silently approve new wording.

This standalone demonstration uses authored suggestions and invented text. It illustrates a review interaction, with decisions held in memory until the page reloads. It makes no determination about real hospital policy or regulatory compliance.

## When a clinician can't find a policy

My work on the broader project included designing the request flow after an unanswered question or an empty library search. A clinician needs a way to ask for the missing guidance. The quality team needs enough context to triage the request, and a policy owner needs to know what to produce.

I mapped the handoffs through triage, authoring and closure. The important distinction was between someone taking responsibility for the request and the clinician actually receiving an answer. I documented that flow as a proposal. The interactive review above explores the separate decision of whether a passage supports a requirement.

## Run locally

Open `index.html` in a browser. The example runs entirely on the device.
