# Decision register / execution handoff
## 1. Owner decisions
D01 — Feed retains original human speech; News separate aggregated summaries. Neither replaces the other.
D02 — No name, initials, author ID, avatar, profile data; source-side minimization before infrastructure. No intentional identification or profiles.
D03 — Use designated collection posts with prior notice; no indiscriminate harvesting. Permission to use original text anonymously needs formalization.
D04 — No automatic publish of comments with identifying details; no editing accepted original.
D05 — Financial downside in millions is unacceptable; prefer demonstrable risk reduction, not reliance on low enforcement.
D06 — Final technical decisions delegated to Pavel; deviations from D01–D05 need explicit owner agreement. This public handoff grants no production authorization.

## 2. Codex investigation (read-only first)
1. Map actual repository/code paths, config, API calls, token type (never token value), version, responses, data flow, tables/columns, queues, logs, AI providers, hosting region, public frontend, retention and deletion. Separate verified facts from hypotheses. Do not attach actual user content or secrets publicly.
2. Check allowed official method and permissions. Compare standard getComments, Callback, execute/source-side projection if available; show current documentation, synthetic HTTP response and negative cases. No real data import for test. Use controlled test source only, not mixed thread unless real records can be excluded before retrieval under lawful basis. If no permitted safe route, document blocker.
3. Demonstrate projection BEFORE project receives bytes; test schema including nested fields and error responses. Inspect DB/queues/logs/backup/AI paths. Inventory existing legacy data and propose lawful removal/retention without destructive changes yet.
4. Propose variants with cost, limits, completeness, editing/deletion behavior, failure mode, residual privacy and platform risk. Recommend one and document tradeoffs; no unsupported claim of anonymity. No production changes until review.
5. Run acceptance matrix, return reproducible synthetic fixtures, expected/actual, counts, version, evidence location, remaining issues. Keep actual evidence private.
6. Pavel reviews technical constraints, owner reviews tradeoffs, counsel reviews real implementation and platform permission, then explicit release gate.

## 3. Acceptance matrix
| ID | Test | Expected |
|---|---|---|
| T01 | Authorized interface | Official documented methods, own credentials, permitted use; no bypass |
| T02 | Wire payload | Only allowlisted row fields; no author/other user IDs or profile data, including nested replies/errors |
| T03 | Leakage | No identifiers/raw payloads in DB, cache, logs/APM, queues, crash reports, backups, prompts |
| T04 | Fail closed | Unexpected field/API change stops or rejects import, no raw logging |
| T05 | Verbatim Feed | Accepted text preserved, safe rendering, no author/link/exact timestamp |
| T06 | Moderation | Reject direct/indirect identifiers, third-party/child data, attachments and injection; uncertain handled under approved policy |
| T07 | Baseline corpus | 33 synthetic posts; 10 basic + 8 international + 15 complex; 33/33 retrieved once under approved isolation; no missing or invented facts |
| T08 | Geography | City aliases, abbreviations, regions, country-only, landmark, typo, multiple places and ambiguity; no guessed city |
| T09 | Medical semantics | Suspected vs known/history, symptom negation/time, verbal rating not invented numeric scale |
| T10 | Idempotency | Retry, page boundaries, identical texts from different observations, edit/delete/late event; preserve multiplicity and do not profile |
| T11 | Test isolation | No test observations enter real Feed, News, statistics, forecasts |
| T12 | Aggregation | Counts observations not users; suppression of small/rare groups; no attribution of causality/diagnosis |
| T13 | Deletion | Removal request and source deletion/edit handling per approved contract; cache/derived data lifecycle |
| T14 | Release control | Kill switch, monitoring, rollback, legal/platform clearance |
| T15 | Identity threat model | No app-supported author lookup; assess residual external search linkage without real-user tracking |

Existing 33-case set includes basic city+district, uncertain allergens, absence of symptoms; foreign city/country/abbreviation; colloquial names and inflection, region without city, landmark, typo, previous vs current location, island/country only, two suspected sources, ambiguous district and missing location. User confirmed all 33 published after adding missing #32; not independently verified by connector. Preserve exact corpus in private handoff only. For public regression fixtures use newly synthesized text not posted to a real account. Distinguish 33/33 transport completeness from semantic pass rate; semantic failures reported field-by-field (PASS/PARTIAL/FAIL). No hardcoded exceptions for test examples. Separate negative/adversarial cases.

## 4. Open questions / release gates
G1 Platform: does API permission cover automatic collection, storing original text and external republication? Need evidence or written confirmation.
G2 Technical: is true source-side allowlist possible with approved method/token? Does operator-directed VKScript itself count as processing? What about text-embedded identifiers? Verify wire, not DB only.
G3 Legal: is verbatim text+day+region from a designated public post identifiable in the relevant circumstances? If so, lawful basis for special data and dissemination? Does ch.16 apply to this specific model, what controls are sufficient? Consider operator legal form, hosting and AI providers, notice and localization. Obtain counsel's written view; if appropriate, written RKN interpretation (not immunity).
G4 Author: appropriate license and anonymous publication permission, verifiable acceptance and removal process. Prior notice alone not consent for health data.
G5 Operations: dedup/edit/delete strategy, handling of old data, security, retention, moderation and incident response. No uncontrolled real data.
G6 Product: protect live Feed and separate News; if G1–G5 cannot close, assess direct anonymous submission or appropriately licensed/aggregated alternative. No assumption that aggregation legalizes upstream collection.
GO for research/design and synthetic tests within permitted interfaces; HOLD for real automatic import/republication until all relevant release gates are cleared. No production permission inferred from this repository.

## 5. Draft notice for designated VK post (review before use)
Как вы себя чувствуете сегодня? Расскажите о городе или регионе, предполагаемых аллергенах, симптомах и самочувствии. Ваши наблюдения помогают другим участникам ориентироваться в аллергенной обстановке. Текст может публиковаться в «Ленте» Пыльца Club в оригинальном виде без имени, фото и ссылки на профиль; на его основе мы формируем региональные сводки в «Новостях». Не указывайте адрес, контакты, имена, сведения о других людях. Условия предоставления текста и порядок удаления: [ссылка и контакт оператора]. Если не хотите передачи в приложение, используйте отдельный канал обсуждения, не предназначенный для импорта.
This is transparency draft only, not sufficient statutory consent; legal review of terms and actual data flow required. Include distinct authorization where required and preserve terms version/evidence. Do not promise absolute anonymity or retroactively apply to old posts.

## 6. Prompt for partner's assistant / Codex
Read the README and linked files in full. Treat product decisions D01–D05 as constraints and legal hypotheses as unverified until supported. Inspect actual implementation first; identify any direct identifier ingress, retention or outbound transfer. Propose source-side minimization through permitted official mechanisms, otherwise report blocker and alternative. Do not publish real user data, alter production, or claim legal clearance. Deliver concise decision memo and reproducible synthetic acceptance evidence to Pavel.
