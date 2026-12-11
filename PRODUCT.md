# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

**Primary: recruiters, hiring managers and portfolio visitors** who reach HAVING fun from Mikhail Orlov's portfolio (portfolio-mo.vercel.app) and judge his work by it. They are evaluating a business-analyst candidate: they skim, click into a page or two, and decide whether the tool, and the person who built it, is careful and credible. Many will not write a query.

**Also served, and the product's real working users:**
- Mikhail himself, practicing for SQL interviews in long, focused sessions (the diagnostic, then topic practice, then free querying).
- People who copy the open-source template (github.com/Mahabala-O/sql-lab) to build practice around their own gaps.

## Product Purpose

A SQL diagnostic and practice set that runs entirely in the browser. The diagnostic finds where someone's SQL breaks down; the practice set trains those gaps topic by topic, Easy to Hard; the playground runs any query on a dataset without grading. Success: a visitor understands within seconds what the tool does and that it was built with unusual care, and a learner can work through a problem without friction.

## Positioning

Answers are graded the way an interviewer would grade them (column names, a required ORDER BY, rounding), against hidden tests that target one mistake each and a generated dataset of hundreds to thousands of rows. An automated check proves every requirement in every prompt has a test behind it (342 across 45 problems) and that no answer depends on row order. It is a personal, open-source build by a business analyst, not a commercial course platform.

## Operating Context

- Three working pages plus a landing page: diagnostic (`sql-lab.html`), practice (`sql-practice.html`), playground (`sql-playground.html`), landing (`index.html`). Hosted on the portfolio at /sql-lab, /sql-practice, /sql-playground, and on GitHub Pages.
- The task workspace: prompt, test tabs (sample data, failed hidden tests, custom data), tables with first rows and row counts, a SQL editor, Run/Submit/Hint/Show solution, a CTE step menu, and side-by-side "Your output" and "Expected" grids with differing rows highlighted.
- Practice topics have a lesson with a live worked example, quick checks, and problems tagged with a type and a fictional-company scenario (ClinicFlow, Brightcart, TaskPilot, Wardwise, CareScript, Meridian Health Plan).
- Used on desktop for real practice; visitors also open it on phones from a portfolio link.

## Capabilities and Constraints

- Plain HTML, CSS and JavaScript, no framework or build step; the same files are mirrored byte-for-byte in the portfolio repo (`public/`) and the template repo.
- SQLite runs client-side via sql.js loaded from jsDelivr; MySQL syntax is rewritten to SQLite. Nothing leaves the browser; progress lives in localStorage.
- Content lives in `public/sql/lab-bank.js`, `practice-bank.js` and `datasets.js`; checks in `checks/` must keep passing.
- Light and dark themes (dark follows the system setting).
- Practice and diagnostic are dense working tools: tables of data, code, and results must stay legible and scannable.

## Brand Commitments

- Name: **HAVING fun** (formerly SQL Lab). Written with the SQL keyword in capitals: "HAVING fun". Its own identity, distinct from the portfolio site's look; it may link back to the portfolio.
- Personality comes from Mikhail's background: **analyst work** (operations reporting, dashboards and KPI reviews in healthcare operations and e-commerce) and **human-computer interaction** training (care for who reads a screen and why).
- Voice: plain, precise, American English.

## Evidence on Hand

- Real numbers that may be stated: 14 diagnostic tasks, 11 concept checks, 4 practice topics with 31 problems, 342 requirements covered across 45 problems, about 240,000 generated test rows, a 74-film Hollywood dataset in the playground.
- Screenshots in `docs/images/`.
- No testimonials, user counts, endorsements or company logos exist; do not invent any.

## Product Principles

1. Credibility through visible rigor: the testing behind the grading is the story, so show it, don't decorate around it.
2. The data is the interface: tables, queries and results are first-class content, never shrunk to make room for ornament.
3. Respect the reader's time: a visitor should grasp the tool in one screen; a learner should never hunt for the next action.
4. Honest about scope: a personal project and template, stated plainly, with no invented scale or social proof.

## Accessibility & Inclusion

Readable code and data at small sizes, sufficient contrast in both themes, keyboard use of the editor (Run with Ctrl/Cmd+Enter, Tab inserts spaces), no horizontal page scroll on phones.
