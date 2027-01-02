# 0006: register the National Standards for Personal Financial Education, codes and links only

- **Status:** proposed, 2027-01-02. The owner agreed to the proposal that day; merging and releasing
  are the owner's decisions after the comment window. The owner confirmed
  the id `national-personal-finance-2021` the same day.
- **Changes:** `SPEC.md` §6.2 (one registry row), EKG-SPEC-173 and EKG-SPEC-174 added;
  `src/frameworks.ts`
- **Kind:** additive (minor, `SPEC.md` §12.1). 7-day comment window; the specification editor and
  one product maintainer sign off.

## Context

Open Degree is planning a personal finance subject. No registered framework covers it as a standard:
`dsst` and `ap` are exam outlines, which an outcome may align to only as `narrower` or `related`
(EKG-SPEC-142), and the mathematics standards fit a few outcomes that are really mathematics.
Aligning to an unregistered framework is a V-22 warning on every build.

The source was opened on 2027-01-02:
[the standards, PDF](https://www.councilforeconed.org/wp-content/uploads/2021/10/2021-National-Standards-for-Personal-Financial-Education.pdf),
ISBN 978-1-7348096-2-6.

- **Title:** "National Standards for Personal Financial Education" (title page). No year is in it.
- **Publishers:** the copyright notice names the Council for Economic Education and the Jump$tart
  Coalition for Personal Financial Literacy, 2021. The introduction says it builds on, and is
  substantially similar to, their separate standards of 2013 and 2015.
- **Structure:** six topics, each with standards for the end of grades 4, 8 and 12; 135 standards by
  our count of the printed labels. Each standard has lettered learning outcomes.
- **Codes:** the numbering note (printed p. 5) gives the form `4-1`, and `4-1a` for a learning
  outcome. The tables print the topic beside the number: "Saving 8-5". Every topic has an 8-1.
  Topic V is headed "Managing Credit" and its standards are labelled "Credit"; topic VI's are
  labelled "Managing Risk".
- **Rights:** "All rights reserved. The Standards and Benchmarks in this document may be reproduced
  for noncommercial educational and research purposes. Notice of copyright must appear on all pages."

## Decision

1. **Add the row.** `national-personal-finance-2021`, the exact title, both publishers as authority,
   kind `standards`, jurisdiction `US`, subject `personal finance`, and the PDF as its `url`, because
   that file is the 2021 edition. The year is in the id, as in `cip-2020`. EKG-SPEC-140's id form is
   for state frameworks and does not apply.
2. **A code names its topic (EKG-SPEC-173).** `Saving 8-5`, never `8-5`. The label is the one printed
   beside the standard, so `Credit 8-5`, not `Managing Credit 8-5`. A learning outcome adds its
   letter, `Saving 8-5a`; there the document prints only `8-5a`, and the topic is added for the same
   reason.
3. **The text stays out (EKG-SPEC-174).** Curriculum content here is CC BY-SA 4.0, which allows
   commercial use; the notice allows noncommercial reproduction only. So no statement or learning
   outcome enters the graph, an import bundle or the commons. This is a reading of the notice, not
   legal advice.

## Rejected alternatives

- **New York's personal finance objectives.** The state education department's
  [questions and answers](https://www.nysed.gov/standards-instruction/personal-finance-education-faq)
  say it is not creating new standards; these are learning objectives that support an instruction
  rule, and their numbers (1.1, 1.2) start again in each grade band. They also serve one state, where
  these standards are national. They can be proposed separately under EKG-SPEC-140 if a use appears.
  (From the subject research of 2027-01-02. The page could not be re-opened for this record: the
  site's certificate did not verify.)
- **Exam outlines only (`dsst`, `ap`).** They describe a college exam and a mostly business course,
  and cannot carry an `exact` alignment.
- **Leave it unregistered.** Every alignment would warn, and spellings would drift.
- **The bare number as the code.** It names up to six different standards.
- **Put the year in the name.** EKG-SPEC-32 asks for the published name, and the title has no year.
- **Link to the publisher's standards page.** It covers the economics standards too, and will move to
  the next edition.
- **Import or paraphrase the standards as reference data.** The notice does not cover it, and a
  reference `standard` is never paraphrased (§3.9).
- **A validation rule for the code form.** The package checks no framework's codes today. A reviewer
  does (§9.4, question 5).

## Consequences

- No schema, export or validation rule changes. An exact match stops warning. A name that differs only
  in case becomes a V-22 error; the live Open Degree artifact had no alignment to this framework on
  2027-01-02, so no published content is affected.
- **Open Degree** may align personal finance outcomes once it pins the release, and writes outcome
  statements in its own words (EKG-SPEC-34).
- **DIY Degree** needs the new pin to know the row; nothing in its import changes.
- **The commons** may hold the `framework` record, and no `standard` records under it. A learner or
  teacher sees the code and follows the link to read the standard.
- **InstructOS:** nothing.
- A later edition under the same title cannot share this name, because registry names are unique. It
  will need its own decision.

## Follow-ups

- The owner decides the release. This change does not bump the package version, as the change that
  added the last frameworks (#8) did not. By §12.1 the next release is a minor, 0.5.0, and
  EKG-SPEC-169 and V-33 promise that a missing `publisher` or `license` in an evidence file becomes
  an error from 0.5.0. The owner decided on 2027-01-02
  that this is made first, before the tag (#45, pull request #50).
- After the release, Open Degree and DIY Degree move their pins.
- Optional: ask the publishers for written permission to reproduce the text. If given, EKG-SPEC-174
  is amended.
