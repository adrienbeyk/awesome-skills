---
name: 01-build-context
description: Build or refresh one private, timestamped, verbatim context document from relevant Claude, Codex and other chat history plus local work. Use for Build Context, a prompt inventory or a faithful handoff.
---

# 01 - Build - Context

Gather the full context for the subject before judging the work. Keep it in **one readable local document**, so another agent can recover the full picture without relying on memory or a retold summary.

Start with the named chat and current request. Find the relevant earlier conversations, continuations, forks and related work across Claude, Codex and other available sources. Follow renamed chats and linked threads within the sources the user has authorized. Use the [history guide](references/native-history.md) to locate original messages. Do not build a custom extraction framework or impose a data schema.

Copy the user's prompts **verbatim**, in time order, with their original dates and source references. Keep spelling, punctuation and wording intact. Include replies to questions, selected choices and later corrections. Read full messages, not just search previews or compaction summaries. Separate the user's words from assistant claims, tool output and injected context. Mark anything whose authorship or completeness is uncertain.

In that same document, explain the intended outcome, what the user likes and dislikes, rejected approaches, frustration and correction points, and how their thinking changed. Tie each conclusion to the exact supporting prompts. Show what was wanted before, what changed, and what is wanted now. A later correction replaces only the part it addresses; an assistant's suggestion is not a user decision.

Inspect the relevant local instructions, documents, files and work to understand the actual situation. Record what exists, what was done, and what remains unclear. Keep observed facts separate from historical claims. Work in manageable batches and update the document as you go. Refresh the existing document for the subject rather than creating competing copies.

Keep the record outside shared folders and public repositories. Omit secrets and mark any redactions. Do not change accounts, interrupt other work or modify the project while gathering context. Report missing history and unreviewed material honestly; do not call a partial collection complete.

Before finishing, compare the saved quotations with their sources, check chronological coverage and repeated or missing records, and make sure the document can be followed by another agent. Return its location and any material gap briefly. Assess delivery against this context only when asked, using **02 - Context - Alignment**.

[Why I use this skill](references/user-request.txt).
