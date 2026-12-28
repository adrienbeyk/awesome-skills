---
name: review-loop
description: Get a second opinion on a deliverable against the original request. Use when the user asks for a review loop, an independent check or a concrete attempt to disprove a completion claim. Verify findings and retest any authorized repairs.
---

# Review Loop

Ask what could be wrong even if the current tests all pass. Have someone who did not build the work try to demonstrate it. Check their result against the user's words.

## Decide what can change

Read the request and its corrections in order. Quote the part that defines success. Preserve the user's limits on access, editing and testing. If they asked for feedback, leave the work untouched. If they asked for a repair, limit the change to the confirmed problem. A review grants no permission to publish or send anything.

Identify the exact version, draft or build under review. If it changes while you work, identify which observations still apply. Keep the comparison private unless the user asks to share it.

## Give the reviewer a fair test

Use a fresh reviewer only when the user permits it and the tool can provide one. Give them the request, the version to inspect, the inputs they need and the permitted test scope. Leave out your preferred answer and your explanation of why the work is correct. Remove secrets and unrelated history.

Ask the reviewer to do the following.

1. Pick the claim whose failure would matter most to the person using this.
2. Find an input or sequence of actions that could make that claim false. Include a case the existing checks might miss.
3. Show the shortest way to repeat the problem. Give the expected result, the observed result and the evidence that connects the difference to the request.
4. State any limits on what you could inspect. Separate defects from taste and ideas for additional work.

When a user requests a score, apply their scale and show the evidence for each deduction. A score cannot cancel a failed requirement. If no independent reviewer is available, say so. Do the checks you can perform directly and identify them as your own.

## Test the finding

Start from the same input and version as the reviewer. Reproduce the result yourself when the agreed scope allows it. Check whether the report relies on a decision the user later changed. If you disagree, identify the observation that would settle it and run that check. If you cannot settle it, keep it open.

For example, a search can run faster because it reads fewer files. To check a claim that speed improved without losing results, use the same files and queries on both versions. Compare the full sets of matching file paths before comparing timings. Two searches can return the same count and still disagree on which file matched. Show one missing path and a query that should have found it.

For a writing task, trace a claim in the final article to its source. Open a download link as a reader and inspect the actual file. A working link to an older version is still a failure.

## Make the smallest authorized repair

Keep evidence of the failure. Fix its cause, repeat the failing example and check the affected uses. Preserve the original constraints. If the user only requested review, describe the correction and how to verify it.

Use the agreed QA scope. With skip, run no tests and report NOT RUN. With critical-path, verify the required path. With blast-radius, also verify the affected consumers. Use full coverage when requested.

Send the changed section and the original failing case back for another independent look if the change affects the outcome or a material question remains. Stop when the request has evidence and the important objections are resolved, or when you can identify a specific constraint that prevents further progress. Repeating the same opinion adds no evidence.

End with the result in plain language. State what failed, what changed, which checks passed, and any unresolved risk. In review-only mode, put the highest-impact finding first and give enough detail to repeat it.
