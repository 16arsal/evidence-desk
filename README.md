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

## Run locally

Open `index.html` in a browser. The example runs entirely on the device.
