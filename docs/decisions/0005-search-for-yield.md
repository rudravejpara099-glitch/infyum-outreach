# 0005: Prospect search is tuned for usable prospects per result, and its rules are not loosened or tightened without the owner

Date: 2026-11-28 · Status: decided by the owner · PRs #122 (kit), #123 (app)

## Context
Most runs ended with few or no qualified prospects. Instagram's user search, which the kit uses through Apify, matches **names only**, not bios, and returns no country or follower filter. The kit sent every result to a Chrome profile visit before checking it.

A test of 28 search phrases (about 500 real Apify results, scored with the repo's own `toCandidate` and `evaluateProspect`) showed:
- The **phrase** is the biggest lever: yield ran from about 1 usable in 3 results (credit coach) to none (small business consultant, online course creator), at the same cost.
- Hashtag search returns hashtag statistics, not accounts. Popular-reels and live search return no follower counts or bios. Market words in a phrase ("coach USA") match usernames ("usama"). None of these help.
- Apify charges per result ($0.0027 each on the free tier), so a 60-result search costs the same per result as a 20-result one.

## Decision
- Search with the **user** search type only, using the ranked phrase list in guide 4.1 (use first / next / avoid), several phrases per search, 20 to 60 results each.
- **Screen** results on the data Apify already returns (followers, bio language, private flag, last 12 posts, error placeholders) before any profile visit.
- Qualification loosened by the owner: followers **1,000 to 150,000** for the INFYUM team (was 2,000 to 70,000), active = **1 post in 14 days** (was 2), niche match includes mentors, strategists, advisors and trainers who sell their expertise online.
- Unchanged: private, non-English market, agency/brand/competitor, can pay, DMs open, not connected to INFYUM, duplicate check, and every hard rule.

## Result (measured on real search data, before a live run)
| | Before | After |
|---|---|---|
| Usable prospects per 100 search results | about 12 | about 29 |
| Apify cost per usable prospect | about 2.3 cents | about 0.9 cents |
| Apify cost per person per month at 35 first messages a day | about $24 | about $10 |

"Usable" means passing every check that search data can answer; the profile visit in guide 4.2 still drops some, before and after.

## Known gap
Apify's free credit (about $5 a month) covers roughly 500 usable prospects a month at this yield, about half of what the daily aim of 35 first messages needs.

## Rule
No session changes the follower range, the activity rule, the niche match or the phrase tiers without the owner saying so in that session. Re-measure before changing the phrase tiers, and record any change here and in `docs/kit-changelog.md` (`npm run kit:lock`).
