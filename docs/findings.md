# Findings

The data covers about a day in January 2024. This page was written in December 2026 from the saved screenshots and notes. The workspace no longer exists, so no new queries could be run.

## One failed sign-in, read closely

![Event 4625, Details tab, with the source address and workstation name masked](../screenshots/05-event-4625-details.png)

| Field | Value | Meaning |
|-------|-------|---------|
| `TargetUserName` | `Dude` | The account name that was tried |
| `LogonType` | `3` | A network sign-in. This alone does not prove that Remote Desktop was used |
| `AuthenticationPackageName` | `NTLM` | The authentication package Windows recorded |
| `Status` | `0xC000006D` | The sign-in failed because of a bad user name or password |
| `SubStatus` | `0xC0000064` | More specific: the account name does not exist |

This one is mine. I made up `Dude` to check that failures were being recorded.

## The map

![World map of failed sign-ins, with counts per source group](../screenshots/13-map.png)

| Source group | Failures |
|--------------|---------:|
| Iran | 89 |
| Saudi Arabia | 88 |
| Netherlands | 84 |
| Mongolia | 59 |
| Vietnam | 10 |
| Morocco | 4 |
| Vietnam | 2 |
| Russia | 1 |
| South Korea | 1 |
| Morocco | 1 |
| **Total** | **339** |

**Why are Vietnam and Morocco listed twice?** The query groups by source address and coordinates as well as country. Two groups in the same country differ in at least one of those fields.

**What the counts do not say:** a country here is the estimated location of an IP address. The traffic could come from a rented server, a VPN or a compromised machine.

## A steady rhythm

![Query results showing repeated attempts on AZUREUSER, with source addresses masked](../screenshots/11-query-results.png)

The 17 visible rows share one source address, located in Mongolia, and one account name, `AZUREUSER`. They run from 00:52:36 to 01:42:05 on 9 January 2024.

The gap between attempts is always between 179 and 198 seconds, about 186 on average. A person is unlikely to keep that up for 50 minutes, so I read it as a script. The slow pace could be meant to stay under account lockout limits, but the data cannot confirm the intent.

In the screenshot, the query in the editor ends with `summarize`, while the results are individual rows. The rows therefore come from an earlier run, before the last part was added.

## Why my own tests are not on the map

My log sample has 27 failures for `Dude`, between 13:31 and 14:49 on 8 January. All came from one UK address. The map shows no UK group.

The most likely reason is the time range. Azure recorded those rows at 16:01 on 8 January, and I took the map screenshot at 18:23 on 9 January with the range set to *Last 24 hours*. By then they were too old to be included.

This taught me two things:

1. **Know your own traffic.** With a wider time range, my tests would have looked like an attack from the UK.
2. **Regular timing is a clue, not proof.** Several of my own test failures are exactly 16 seconds apart. I need the account, the source and the context as well.

## Open questions

- The newest row in the query is from 01:43 UTC on 9 January, although I took the screenshot at 18:08. I do not know if the attempts stopped or the collection did.
- I have account names only for the rows in the screenshots and the sample, so I cannot say which accounts the other sources tried.

## What I would do next

- Add a Sentinel analytics rule for repeated 4625 events from one source, and test it.
- Check for a successful sign-in (Event 4624) from the same addresses. This is the first question in a real investigation, and I did not record an answer.
- Monitor the collection itself, so that a silent gap is noticed.
- On a real server, put Remote Desktop behind a VPN or Azure Bastion, with MFA and an account lockout policy.
