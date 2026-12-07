# Badger Supports Connect — a members' intranet that outlives its builders

**Outcome.** Connect is live and in daily use by the organisation's members.
Its records page — where members can request their records and one
accountable handler answers — went live in December 2026, on a release that
ran 124 check steps with 13,557 assertions passing.

![Badger Supports Connect's public sign-in page](assets/shot-connect.svg)

*Connect's sign-in page — the only part of a members-only system a visitor
sees. No member details appear in this portfolio.*

| | |
| --- | --- |
| **Live** | [home.badgersupports.org](https://home.badgersupports.org) |
| **Code** | Private — a members-only system |
| **My role** | Product owner, designer, and director of the build: I specified the system, set the rules it had to meet, reviewed the work, and decided what shipped |
| **On record** | December 2026 records release: 124 check steps, 13,557 assertions passing; accessibility and confidentiality audits with findings fixed in later sets |

## The problem

The organisation's members needed one place for the directory, internal
records, announcements, and admin tools, behind a sign-in that students would
actually use. Student organisations turn over every year, so the system also
had to be operable by whoever holds a role next — knowledge in guided screens
and recorded rules, not in one person's memory.

```mermaid
flowchart LR
    A[Member enters email] --> B[Google sign-in]
    B --> C[Inside]
    C --> D{Sensitive action}
    D -- Yes --> E[Passkey step-up]
    D -- No --> F[Continue]
```

## What I decided

**Google is the normal door; the passkey is a step-up, not the front door.**
Members sign in with their university email through Google. A passkey is
required as an additional proof for sensitive actions — for example, viewing
the site as another member while helping them — and the account password
exists only as a recovery fallback. New members sign in through Google from
their first day; there are no temporary passwords to hand out and lose.

**One named person answers records requests.** Requests for records are
routed to a single accountable handler rather than a shared queue, so every
request has one person responsible for it from receipt to answer.

**The directory is visible to signed-in members.** Member profile fields are
visible to the membership inside the intranet. That was reviewed and decided
as the organisation's own choice for a members' system, and it is recorded as
a decision rather than left as a default.

**Every word on the site is editable in the site.** All user-visible text can
be changed through the site's own text editor, so a wording fix never waits on
a code change or a developer.

## What the checks caught

If one of the app's files stumbled during the first load after sign-in, the
retry could draw the page's header and footer twice, leaving stacked empty
bands above the real page. The fault was reproduced, traced to the retry
re-running files that had already loaded, and fixed so a retry asks only for
the file that failed — and the fix was proven against the same stumble that
caused it, including the case where the member still has to land inside.

## How it was verified

Changes are checked by the intranet's own suite before they are published;
the December 2026 records release ran 124 check steps with over 13,000
assertions passing. The site has also been through accessibility and
confidentiality audits, with the findings fixed in later sets.

## What I would do differently

A file that hangs — neither loading nor failing — can still stall the
sign-in hand-over; reloading the page recovers it. The next change I would
make is a load timeout that feeds the existing retry, so that case recovers
on its own.

## How it was built

Built with AI coding agents under my direction: I wrote the specifications
and acceptance rules, reviewed every change against them, and approved each
release. The code is not public because it is a members-only system; the live
sign-in screen and this write-up are the evidence I can share.
