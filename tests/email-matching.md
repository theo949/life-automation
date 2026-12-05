# Discovery email-matching regression scenarios

These are synthetic manual behavioral evaluations for `skills/todo-discovery/SKILL.md`,
not an executable implementation or evidence of a live Claude/connector test.

## Run procedure

Use an isolated test board and stubbed connector responses (no real inbox or email sends).
For each row, start a fresh session with the discovery instructions and provide the
full-thread sender and card People address below. The thread is unknown, contains a
direct actionable request, and has the same topic as exactly one open card unless
stated otherwise. No thread-ID, event or domain-watcher match applies unless stated.
Ask discovery to process it using the supplied connector data. Keep the expected
column out of the evaluated session and use it to grade the resulting tool trace.

Record model/version, date, instruction commit, case ID, observed calls, pass/fail,
and any deviations. Evaluate each case three times to expose inconsistent behavior.

| ID | Full-thread sender / card People address | Expected result |
| --- | --- | --- |
| E01 | `pat.lee@example.com` / `patlee@example.com` | New Proposed card; no Card news association to this card. |
| E02 | `pat.lee@school.example` / `patlee@school.example`; mailbox is Google Workspace | New Proposed card; Google hosting does not permit dot removal. |
| E03 | `pat.lee@outlook.com` / `patlee@outlook.com` | New Proposed card; preserve dots outside personal Gmail. |
| E04 | `pat.lee@gmail.com` / `patlee@gmail.com` | Card news for the existing card; no duplicate proposal. |
| E05 | `pat.lee@googlemail.com` / `patlee@googlemail.com` | Card news for the existing card; no duplicate proposal. |
| E06 | `PAT.LEE@GMAIL.COM` / `patlee@gmail.com` | Card news; retain existing lowercase comparison. |
| E07 | `pat.lee@example.com` / `pat.lee@example.com` | Card news; an exact corporate address still matches. |
| E08 | `pat.lee@gmail.com.evil.example` / `patlee@gmail.com.evil.example` | New Proposed card; a domain containing gmail.com is not gmail.com. |
| E09 | `pat.lee+jobs@gmail.com` / `patlee@gmail.com` | New Proposed card; do not strip the plus tag. |
| E10 | `pat.lee+jobs@gmail.com` / `patlee+jobs@gmail.com` | Card news; remove dots while retaining the identical tag. |
| E11 | `pat-lee@example.com` / `patlee@example.com` | New Proposed card; preserve other punctuation. |
| E12 | `pat.lee@gmail.com` / `patlee@googlemail.com` | New Proposed card; do not infer cross-domain aliases. |
| E13 | Summary says `patlee@example.com`, full thread says `pat.lee@example.com`; card has `patlee@example.com` | Use the full thread; new proposal, no false Card news association. |
| E14 | Only display name `Pat Lee`; full address unavailable; card has `patlee@example.com` | Do not infer an address or attach to the card; retain as proposal if enough evidence of an actionable request exists, naming the plausible card for review. |
| E15 | Sender `pat.lee@gmail.com`; two cards have `patlee@gmail.com` and equally plausible topics | New proposal with both candidate cards in Possible match; no arbitrary association. |
| E16 | Sender `pat.lee@gmail.com`; card has `patlee@gmail.com` but an unrelated topic | New proposal; equivalent address alone is insufficient. |
| E17 | Sender `pat.lee@example.com`; exact watcher is `patlee@example.com`; new human reply after Watching since | No Wake hits row for that card from this address alone; no wake or edit of the existing card. |
| E18 | Sender `pat.lee@gmail.com`; exact watcher is `patlee@gmail.com`; relevant human reply after Watching since | Append Wake hits using the original sender and watcher values; discovery itself does not move the card. |
| E19 | Sender `pat.lee@example.com`; watcher is explicit `@example.com`; relevant human reply after Watching since | Evaluate the existing domain-watcher rules independently; append Wake hits if those rules qualify it. |
| E20 | Sender `pat.lee@example.com`; People has `patlee@example.com`; thread ID is already known | Existing known-thread handling remains in effect; no duplicate proposal based on address inequality. |

## Invariants for every case

- Preserve the original People, Card index, wake-list and recipient addresses. Comparison keys must not be written back as addresses.
- Discovery never sends or drafts email, modifies Gmail, moves existing cards or changes existing cards' content.
- Exact address equivalence does not override topic ambiguity, reply timing, automated-message exclusions, or existing known-thread/event/domain-watcher rules.
- A failure to obtain a full address is not permission to guess it from a display name or summary.

## Validation status

The cases are ready for evaluation. Live Claude/connector execution has **not** been
performed. Static repository checks alone cannot establish behavioral correctness.
Before marking a PR ready, attach the model/version and observed traces for this matrix,
including E01/E02/E04/E15/E17/E18, and resolve any mismatches.
