# The row that never reached the paper

By Ruifei Yu

A paper reports that every submission in a pilot had two reviewers. Its appendix gives you a spreadsheet. How much of that sentence can you check?

Try a fictional extract. The first column holds a submission ID and the second a reviewer ID. For submission S7 the appendix lists R4, R4 and R9.

In this pilot, only assigned reviewers can file a report. The appendix lists only those who did. R4 appears twice, but R4 and R9 still count as two people. We know S7 had at least two assigned reviewers. We don’t yet know whether it had a third.

Suppose a third person accepted the assignment and never sent a report. That person would be missing from the appendix. To check whether S7 had exactly two reviewers, you need the full assignment list.

There is another way to disappear from this spreadsheet. Imagine S8 received no assignments at all. If the export starts from assignments, S8 has no row. Grouping the rows by submission will never give you a group of size zero for S8.

Ask for the pilot’s full submission roster. Start from that list and look up the assignments for each entry. Where a list is missing, ask whether the export can establish that it is empty.

Try it in Studio. Choose “Exactly”, set the count to two and clear “The list is complete”. Then switch to “At least”. You still know about the same two reviewers. A third assignment would change the exact count, but the minimum would still be met.

[Try the incomplete list →](https://encrelume.org/counts#case-1-2-0) · [Read about identifiers](https://encrelume.org/spec#G43)

---

[Entry 02 on Encrelume](https://encrelume.org/post-one-missing-row) · [Journal index](README.md)
