# Badger SPILL — the whole service runs on it

**Outcome.** Badger SPILL's supporters and coordinators run the service's
intake, screening, assignments, drafting, review, and delivery on this
platform, live in production at [badgerspill.org](https://badgerspill.org).
It is a full operating system for the service — not a website with a form
attached.

![Badger SPILL's public homepage: "Need to vent? Spill it to a fellow Badger"](assets/shot-spill.svg)

*SPILL's public homepage. The service is confidential, so only its public
face is ever shown — no case, member, or queue content appears in this
portfolio.*

| | |
| --- | --- |
| **Live** | [badgerspill.org](https://badgerspill.org) |
| **Code** | Private — the service is confidential |
| **My role** | Product owner, designer, and director of the build: I specified the system, set the rules it had to meet, reviewed the work, and decided what shipped |
| **On record** | 97 database migrations behind the current release; a full automated check suite on every set of changes; separate audits of live behaviour, confidentiality, accessibility, and live records, all in December 2026 |

## The problem

The service runs on written exchanges that have to stay confidential. The
students who write in, the supporters who answer, and the coordinators who
oversee them each need different access, and none of them should see more than
their part requires. Before this platform, the work ran on shared documents
and inboxes, where who could see what depended on habit rather than on the
system. The platform had to carry the whole operation — intake, screening,
assignment, response drafting and review, delivery — with the access rules
built in.

```mermaid
flowchart LR
    A[Student writes in] --> B[Screening queue]
    B --> C[Assignment to a trained supporter]
    C --> D[Response drafted]
    D --> E[Coordinator review]
    E --> F[Response delivered]
```

## What I decided

**The service is confidential, not anonymous, and the system is built to that
standard.** The platform holds what it needs to deliver a response, and access
to it is limited by role: supporters work with the submissions assigned to
them, coordinators see the queues they oversee, and a submitter's identity is
kept apart from the supporters who answer them. Describing the service as
"anonymous" would promise more than any real system delivers; "confidential"
states what the controls actually do.

**A records request is answered only after the record set is proven.**
Requests for records are handled inside the platform. Before a requester is
told that a search found nothing, an automated verification pass has to prove
the record set is empty — a person is never told "no records" on the strength
of a search that might have missed something.

**Accessibility settings stay on the visitor's device.** The site carries a
settings panel with seven controls — text size, contrast, theme, reduced
motion, spacing, underlined links, and a stronger focus outline. The choices
are stored on the visitor's own device and are never sent to the server, so
using an accessibility setting creates no record of the visitor.

**Every error carries a reference the user can quote.** Each error message
ends with a two-part reference: a number naming the kind of error and a short
code identifying that one occurrence in the logs. A user reporting a problem
can quote the reference, and the exact event can be found.

**Records are kept indefinitely, and that was a decision, not a default.**
Retention was reviewed and settled at indefinite for this platform. The honest
gap is in the write-up below.

## What the checks caught

The operations health page had been returning an error since late November
2026 because it read a database table that does not exist in production. The
live-records audit found the cause, the page was fixed, and the fix shipped in
the next set. The page had looked fine in every test environment; only
checking the live system against its own database told the truth.

## How it was verified

No change ships on its own. Each set of changes passes an automated check
suite before it publishes, and the publishing run itself is a confirmation of
a set that has already passed, not a first test. The platform has also been
through separate audits of its live behaviour, its confidentiality controls,
its accessibility (checked with axe-core against the rendered pages, at
desktop and phone widths), and its live records.

## What I would do differently

The retention decision is settled, but the published privacy policy does not
yet state the retention period in those terms. Bringing the policy in line
with the decision is the next change I would make: a rule a reader cannot find
is only half a rule.

## How it was built

Built with AI coding agents under my direction: I wrote the specifications
and acceptance rules, reviewed every change against them, and approved each
release. The code is not public because the service is confidential; the live
site and this write-up are the evidence I can share.
