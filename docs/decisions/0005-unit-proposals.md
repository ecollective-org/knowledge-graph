# 0005: a unit of connected outcomes may be one pull request

- **Status:** accepted by the owner, 2026-12-31
- **Changes:** `SPEC.md` EKG-SPEC-60

## Context

EKG-SPEC-60 allowed one node, or one node's resources, per pull request. The Python domain (13
outcomes) took eleven pull requests in one day, most merged about a minute after they opened. The
rule was meant to make every node reviewable, and at that size it did the opposite: a reviewer saw
each node without the ones before and after it, which is where wrong prerequisites, gaps and
overlaps show.

Open Degree has one maintainer. Content now arrives in planned units, so the maintainer's attention
is the limit on growth.

## Decision

A unit is one proposal: up to 15 outcomes of one domain, connected by prerequisites, with their
resources and the course, assessment and credential built on them. Three conditions keep it
reviewable: every entity is listed, a reviewer other than the author has already checked it against
§9.4, and any single entity can be declined without declining the rest.

## What does not change

A person decides on every pull request (EKG-SPEC-88), nothing arrives above `draft`, and a pull
request of unrelated nodes is still rejected on sight.

## Consequences

- The maintainer reads one connected piece of work instead of many fragments.
- A larger diff can hide a weak node. The prior independent check, and its findings in the pull
  request, are the answer to that.
- The limit of 15 is a judgement about one sitting's review, not a technical bound.
