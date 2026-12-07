# Badger Supports Public — case study

**What it is.** The public website for Badger Supports, a student-run
peer-support organisation at UW–Madison.
**Live:** [public.badgersupports.org](https://public.badgersupports.org).
**Code:** public — [Badger-Gather/badgersupports](https://github.com/Badger-Gather/badgersupports).
**My role.** Product owner, designer, and director of the build: I specified
the system, set the rules it had to meet, reviewed the work, and decided what
shipped.

## The problem

The organisation needed a public site that students who have never heard of it
can understand in one visit: what peer support is, what is on offer, and how
to reach it. It also needed a public route for records requests, forms that
are open when they say they are open, and a design a future student leader
can maintain without rebuilding it.

```mermaid
flowchart LR
    A[Change built and checked] --> B[Dress rehearsal in a clean copy]
    B --> C[Publish run]
    C --> D[Live site]
```

## What I decided

**Everything sits in a container.** Every section of every page sits inside a
panel with a real, visible boundary. Changing a background colour does not
count as a container; a reader should be able to see where one section ends
and the next begins.

**A photo is used once.** No photograph appears twice across the site — the
one exception is directions photography, where several pages show the way to
the same place. Where a duplicate had to be replaced, a recent photo from the
organisation's library took its place.

**Publishing is a rehearsal, then a confirmation.** Before a publish file is
used, the whole publish runs once in a clean copy of the site — fresh install,
real build, a test deploy that does not go live. The real run then repeats a
run that already worked. Check failures are reported in full; they do not
silently stop the publish, and a failed deploy still stops it.

**Records requests get a public page.** The site carries a records page so a
request has a stated route instead of an email address and a hope.

## How it was verified

This is the one project where a reader can check the verification directly:
the code, the commit history, and the check suites are public in the
repository linked above. The December 2026 publish passed 777 tests,
including 312 accessibility and live-form checks.

One failure the checks caught — in the checks themselves: the workshop-form
check used fixed dates in early November 2026. Once those dates had passed,
the check reported the form broken while the form was applying its stated
rule (a workshop date at least 14 days ahead) correctly. The check was fixed
to count from the day it runs. A check that can fail for the wrong reason
teaches people to ignore it; fixing the check mattered more than passing it.

## Outcome

The site is live at public.badgersupports.org and is the organisation's
public face, including its Mental Health Hub pages, its forms, and its
records page.

## What I would do differently

The address most people would guess, www.badgersupports.org, still serves the
organisation's older Google Sites site. Moving it to the new site is deferred
deliberately, with no date set — the new site is complete, but the address
change is a separate decision I would sequence more deliberately, with the
redirects and references checked first.

## How it was built

Built with AI coding agents under my direction: I wrote the specifications
and acceptance rules, reviewed every change against them, and approved each
release. The code is public, so on this project the claims above can be
checked against the repository itself.
