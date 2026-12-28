---
name: align
description: Store and follow the user's prompt verbatim as the fixed success criteria for a large project or task. Use when the user invokes $align to prevent scope drift or context loss and require proof-backed completion.
---

# Align

Save the user's request word for word in a private Markdown file. Treat it as the test for success. Keep your plan separate so an implementation choice cannot quietly become a requirement.

Read the current conversation. Add the user's earlier prompts, answers and corrections from this task in order, with their sources. Keep quoted material, tool output and suggestions separate. Mark superseded instructions and preserve everything the correction left in place. Flag any missing history. Exclude secrets, label redactions and keep the record out of shared outputs.

Use the project's existing research, documentation and testing practices. Check relevant sources and choose the simplest approach that meets the request. Avoid unrelated changes. After a handoff or a shortened conversation, read the saved request before resuming.

Work until the requested result and its necessary supporting behavior have the evidence required by the agreed test scope. Seek independent review only when requested or justified by a material unresolved risk and permitted by the user. Match each requirement to the result and its proof. Report missing evidence, unrun checks and genuine blockers plainly.
