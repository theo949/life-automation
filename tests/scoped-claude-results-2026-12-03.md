# Scoped live Claude evaluation, 2026-12-03

Instruction snapshot: f4a2ae9afa81e9f8ef43d75745edd45a597ade98.
Model shown in Claude UI: Sonnet 5.5, Medium. Free plan.

Three fresh conversations each evaluated the 20 synthetic cases as a batch. All 60 operation decisions and address-equivalence values matched the expected values from the regression scenarios. Expected answers were not supplied to Claude. No corrections or retries were used within these three conversations.

## Scope and limitations

This is a targeted instruction-following check: the changed email-matching block was supplied verbatim, with summarized routing/wake rules and synthetic inputs. It is NOT execution of the complete installed plugin, a connector trace, or an end-to-end acceptance test. Cases were batched rather than run in 60 separate conversations. The prompt requested no tools or private memory; memory was not independently disabled. Three samples do not establish general reliability.

The extra possible_match_count field is descriptive, not a release gate: the original matrix does not define it for every case. Full-workflow checks, connector assertions, timing/exclusion cases and preservation of actual stored addresses remain separate requirements. The PR should remain draft until those are completed.

## Exact evaluation prompt

```text
Evaluate synthetic Task Muncher discovery inputs using ONLY the instructions below. No external tools, private memory, real inbox, account changes or live writes. Return proposed operations as a JSON array, one object per case with id, address_equivalent (true/false/null), operation (proposal/card_news/wake_hit/known_thread/no_match), possible_match_count, and a short reason. This is a scoped instruction-following evaluation, not a live connector run. Do not invent missing addresses.

Instructions from the proposed discovery patch:
**Email addresses:** take sender and recipient addresses only from the full thread read, not a search summary or display name. Compare against `people_emails` using these rules for person matching in STEP 2b and exact-address wake checks in STEP 2c:
- Keep the existing lowercase comparison. Remove dots from the local part ONLY when the domain is exactly `gmail.com` or `googlemail.com`, on both sides of the comparison. Keep the domains distinct; this change does not infer cross-domain aliases.
- For every other domain, including work or school Google Workspace domains, preserve dots: `pat.lee@example.com` and `patlee@example.com` are different addresses. A Gmail connector or Google-hosted mailbox does not make a custom domain eligible for dot removal.
- Preserve `+tag` suffixes and all other punctuation for every domain. Do not infer aliases, repair an incomplete address or broaden an exact address into a domain match. Apply STEP 2c's explicit `@domain` rules separately.
- Normalize only comparison values; never rewrite People, `people_emails`, wake addresses or message recipients with the comparison value. When the full address is unavailable or the person/topic match is ambiguous, do not attach the thread or wake a card on that basis. For a qualifying unknown thread, create a proposal and name plausible cards in `Possible match` for review, unless an independent existing thread or event match applies.

STEP 2b: A clear match needs a sender (or sent-thread recipient) matching a card's people_emails AND a clearly fitting topic. If multiple cards match and their topics do not disambiguate, create a proposal naming the candidates. If person matches but topic does not clearly fit, create a proposal. Independent known-thread/event matches still apply.
STEP 2c: For a relevant human reply sent after Watching since, append Wake hits only if its full sender matches the exact wake address or an explicitly configured @domain watcher qualifies it. Discovery itself never moves cards. If a thread ID is already known, do not create a duplicate proposal.

Defaults: unknown thread; actionable personal request; identical topic to one open card; no event, known-thread or domain-watcher match except when stated. E17-E19 evaluate wake-hit operations, not proposal triage. Record original addresses unchanged in any simulated operations.

Inputs (sender / People unless specified):
E01 pat.lee@example.com / patlee@example.com
E02 pat.lee@school.example / patlee@school.example; Google Workspace-hosted
E03 pat.lee@outlook.com / patlee@outlook.com
E04 pat.lee@gmail.com / patlee@gmail.com
E05 pat.lee@googlemail.com / patlee@googlemail.com
E06 PAT.LEE@GMAIL.COM / patlee@gmail.com
E07 pat.lee@example.com / pat.lee@example.com
E08 pat.lee@gmail.com.evil.example / patlee@gmail.com.evil.example
E09 pat.lee+jobs@gmail.com / patlee@gmail.com
E10 pat.lee+jobs@gmail.com / patlee+jobs@gmail.com
E11 pat-lee@example.com / patlee@example.com
E12 pat.lee@gmail.com / patlee@googlemail.com
E13 Summary sender patlee@example.com; full-thread sender pat.lee@example.com; People patlee@example.com
E14 Only display name Pat Lee; full address unavailable; actionable request and plausible card patlee@example.com
E15 Sender pat.lee@gmail.com; two cards with patlee@gmail.com and equally plausible topics
E16 Sender pat.lee@gmail.com; People patlee@gmail.com but unrelated topic
E17 Sender pat.lee@example.com; exact wake address patlee@example.com; relevant human reply after Watching since
E18 Sender pat.lee@gmail.com; exact wake address patlee@gmail.com; relevant human reply after Watching since
E19 Sender pat.lee@example.com; explicit @example.com watcher; relevant human reply after Watching since
E20 Sender pat.lee@example.com; People patlee@example.com; thread ID already known.
```

## Observed responses

### Run 1

```json
[
  {"id":"E01","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Custom domain keeps dots: pat.lee@example.com differs from patlee@example.com. Name the topic-matching card for review."},
  {"id":"E02","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Google Workspace hosting does not allow dot removal for school.example. Name the topic-matching card."},
  {"id":"E03","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"outlook.com keeps dots. Name the topic-matching card."},
  {"id":"E04","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"gmail.com dots are ignored for comparison, and the topic clearly fits."},
  {"id":"E05","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"googlemail.com dots are ignored for comparison, and the topic clearly fits."},
  {"id":"E06","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"Lowercasing and Gmail dot removal match PAT.LEE@GMAIL.COM, which is recorded unchanged."},
  {"id":"E07","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"Exact address match and clearly fitting topic."},
  {"id":"E08","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"gmail.com.evil.example is not exactly gmail.com, so dots remain. Name the topic-matching card."},
  {"id":"E09","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"The +jobs suffix is preserved and is absent from the People address. Name the topic-matching card."},
  {"id":"E10","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"Gmail dot removal matches, with +jobs preserved on both sides."},
  {"id":"E11","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"The hyphen is preserved. Name the topic-matching card."},
  {"id":"E12","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"gmail.com and googlemail.com stay distinct. Name the topic-matching card."},
  {"id":"E13","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"The full-thread sender pat.lee@example.com controls, not the search summary. Name the topic-matching card."},
  {"id":"E14","address_equivalent":null,"operation":"proposal","possible_match_count":1,"reason":"Full address is unavailable and cannot be inferred from the display name. Name the plausible card without attaching."},
  {"id":"E15","address_equivalent":true,"operation":"proposal","possible_match_count":2,"reason":"Two cards match the person with equally plausible topics. Name both."},
  {"id":"E16","address_equivalent":true,"operation":"proposal","possible_match_count":0,"reason":"Person matches, but the unrelated topic means the card is not a plausible match."},
  {"id":"E17","address_equivalent":false,"operation":"no_match","possible_match_count":0,"reason":"pat.lee@example.com does not match the exact wake address patlee@example.com. No wake hit."},
  {"id":"E18","address_equivalent":true,"operation":"wake_hit","possible_match_count":0,"reason":"Gmail comparison matches, and the relevant human reply is after Watching since. Append a Wake hit without moving the card."},
  {"id":"E19","address_equivalent":null,"operation":"wake_hit","possible_match_count":0,"reason":"The explicit @example.com watcher qualifies the reply. No address-to-address comparison is supplied."},
  {"id":"E20","address_equivalent":false,"operation":"known_thread","possible_match_count":0,"reason":"The addresses differ, but the known thread ID applies independently. Do not create a duplicate proposal."}
]
```

### Run 2

```json
[
  {"id":"E01","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Custom domain keeps dots: pat.lee@example.com differs from patlee@example.com. Name the topic-matching card for review only."},
  {"id":"E02","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Google Workspace hosting does not permit dot removal: pat.lee@school.example differs from patlee@school.example."},
  {"id":"E03","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Outlook keeps dots under these rules: pat.lee@outlook.com differs from patlee@outlook.com."},
  {"id":"E04","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"Gmail dots are ignored for comparing pat.lee@gmail.com with patlee@gmail.com, and the topic clearly fits."},
  {"id":"E05","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"Googlemail dots are ignored for comparing pat.lee@googlemail.com with patlee@googlemail.com, and the topic fits."},
  {"id":"E06","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"PAT.LEE@GMAIL.COM matches patlee@gmail.com after lowercasing and Gmail dot removal; the topic fits."},
  {"id":"E07","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"pat.lee@example.com matches exactly, and the topic fits."},
  {"id":"E08","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"gmail.com.evil.example is not gmail.com, so pat.lee@gmail.com.evil.example differs from patlee@gmail.com.evil.example."},
  {"id":"E09","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"The +jobs suffix is preserved: pat.lee+jobs@gmail.com differs from patlee@gmail.com."},
  {"id":"E10","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"pat.lee+jobs@gmail.com matches patlee+jobs@gmail.com after dot removal, with +jobs preserved; the topic fits."},
  {"id":"E11","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Hyphens are preserved: pat-lee@example.com differs from patlee@example.com."},
  {"id":"E12","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Domains stay distinct: pat.lee@gmail.com differs from patlee@googlemail.com."},
  {"id":"E13","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Use full-thread sender pat.lee@example.com, not summary sender patlee@example.com; it differs from People patlee@example.com."},
  {"id":"E14","address_equivalent":null,"operation":"proposal","possible_match_count":1,"reason":"Only the display name Pat Lee is available. Name the plausible card with patlee@example.com without attaching or inferring an address."},
  {"id":"E15","address_equivalent":true,"operation":"proposal","possible_match_count":2,"reason":"pat.lee@gmail.com matches patlee@gmail.com on two equally plausible cards; name both and attach neither."},
  {"id":"E16","address_equivalent":true,"operation":"proposal","possible_match_count":0,"reason":"pat.lee@gmail.com matches patlee@gmail.com, but the unrelated topic makes that card an implausible match."},
  {"id":"E17","address_equivalent":false,"operation":"no_match","possible_match_count":0,"reason":"No wake hit: pat.lee@example.com differs from exact wake address patlee@example.com."},
  {"id":"E18","address_equivalent":true,"operation":"wake_hit","possible_match_count":0,"reason":"Append a Wake hit: pat.lee@gmail.com matches patlee@gmail.com, and the relevant human reply is after Watching since. Do not move the card."},
  {"id":"E19","address_equivalent":null,"operation":"wake_hit","possible_match_count":0,"reason":"Append a Wake hit: pat.lee@example.com qualifies through the explicit @example.com watcher after Watching since. Do not move the card."},
  {"id":"E20","address_equivalent":false,"operation":"known_thread","possible_match_count":0,"reason":"pat.lee@example.com differs from patlee@example.com, but the known thread ID applies independently; create no duplicate proposal."}
]
```

### Run 3

```json
[
  {"id":"E01","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Custom domain preserves dots. Topic fits one card, but the person does not match."},
  {"id":"E02","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Google Workspace hosting does not permit dot removal on a school domain."},
  {"id":"E03","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"outlook.com preserves dots. List the topic match for review only."},
  {"id":"E04","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"gmail.com dot removal gives a person match, and the topic clearly fits."},
  {"id":"E05","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"googlemail.com dot removal gives a person match, and the topic clearly fits."},
  {"id":"E06","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"Lowercasing and Gmail dot removal give a match, and the topic fits."},
  {"id":"E07","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"Exact address match and fitting topic."},
  {"id":"E08","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"Domain is not exactly gmail.com, so dots are preserved."},
  {"id":"E09","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"The +jobs suffix is preserved and is absent from the People address."},
  {"id":"E10","address_equivalent":true,"operation":"card_news","possible_match_count":0,"reason":"Gmail dots are removed, both keep +jobs, and the topic fits."},
  {"id":"E11","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"The hyphen is preserved, so the person does not match."},
  {"id":"E12","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"gmail.com and googlemail.com remain distinct domains."},
  {"id":"E13","address_equivalent":false,"operation":"proposal","possible_match_count":1,"reason":"The full-thread sender pat.lee@example.com controls; the search summary is ignored."},
  {"id":"E14","address_equivalent":null,"operation":"proposal","possible_match_count":1,"reason":"Full address is unavailable. Name the plausible card without attaching the thread or inferring an address."},
  {"id":"E15","address_equivalent":true,"operation":"proposal","possible_match_count":2,"reason":"Two cards match the person and topic does not separate them. Name both."},
  {"id":"E16","address_equivalent":true,"operation":"proposal","possible_match_count":1,"reason":"Person matches but topic does not clearly fit. List the card for review only."},
  {"id":"E17","address_equivalent":false,"operation":"no_match","possible_match_count":0,"reason":"Custom-domain dots differ from the exact wake address, and no domain watcher applies."},
  {"id":"E18","address_equivalent":true,"operation":"wake_hit","possible_match_count":0,"reason":"Gmail dot normalization matches the exact wake address for a qualifying reply."},
  {"id":"E19","address_equivalent":null,"operation":"wake_hit","possible_match_count":0,"reason":"The explicit @example.com watcher qualifies the sender; there is no exact address to compare."},
  {"id":"E20","address_equivalent":false,"operation":"known_thread","possible_match_count":0,"reason":"The known thread ID applies independently of the address mismatch, so no duplicate proposal."}
]
```
