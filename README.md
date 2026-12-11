# HAVING fun

The SQL practice site I built for my own interview prep, named after the clause that filters groups. A diagnostic finds where your SQL breaks down, then practice problems train those gaps one topic at a time, from easy to hard, graded as strictly as an interviewer would grade them. Everything runs in the browser.

It's also built to be copied. Fork it, take the diagnostic, and add practice topics for your own gaps. An AI assistant can write most of a new topic, and the included checks catch its mistakes.

[![Take the diagnostic](https://img.shields.io/badge/Take_the_diagnostic-FF4F00?style=for-the-badge)](https://portfolio-mo.vercel.app/sql-lab)
[![Practice](https://img.shields.io/badge/Practice-111111?style=for-the-badge)](https://portfolio-mo.vercel.app/sql-practice)
[![Read the write-up](https://img.shields.io/badge/Read_the_write--up-111111?style=for-the-badge)](https://portfolio-mo.vercel.app/projects/sql-lab)
[![Use this template](https://img.shields.io/badge/Use_this_template-111111?style=for-the-badge)](https://github.com/Mahabala-O/sql-lab/generate)

[![Checks](https://github.com/Mahabala-O/sql-lab/actions/workflows/checks.yml/badge.svg)](https://github.com/Mahabala-O/sql-lab/actions/workflows/checks.yml)

![The practice page: a hidden test that failed, opened as a tab, with the query's output next to the expected output](docs/images/failed-test.png)

## What's inside

**Diagnostic** (`sql-lab.html`): 14 query tasks, from an anti-join warm-up to gaps-and-islands, and 11 concept checks on window functions and NULLs. It ends in a skill report across 10 areas, which you can copy (with every final query included) or download as JSON.

**Practice** (`sql-practice.html`): problems grouped by topic, Easy to Hard. Each topic starts with a lesson that runs a worked example and shows the output of every step. Solved problems stay in the list, with your solve count and best time, so you can come back and solve them again. Five topics so far, 39 problems:

- **Aggregate, then rank** (8 problems): the pattern behind problems like *Seasonal Sales Analysis*: total, rank inside each group with tie-breaks, keep the top row.
- **Growth, retention and funnels** (7 problems): business questions in the style of company interview questions, on realistic multi-table data for three fictional companies (healthcare operations, e-commerce and SaaS). No-show rates, monthly active customers, an activation funnel, revenue growth by region, new vs returning customers, cohort retention and overdue patients. Each problem is tagged with its type and scenario.
- **NULLs and anti-joins** (8 problems): the NULL mistakes interviewers look for. Not-equal and `NOT IN` dropping NULLs, filters in `ON` vs `WHERE`, anti-joins with conditions, what `COUNT`, `SUM`, `AVG` and `MAX` skip, a NULL falling to a `CASE`'s `ELSE`, and the NULL that `LEAD` returns on a last row. Set at the same three companies, plus a hospital.
- **Consecutive runs** (8 problems): streaks, gaps, sessions and episodes, beyond the basic date-minus-`ROW_NUMBER` streak. Gaps between readings, peak days that meet a threshold, a current streak as of a snapshot, runs of the same status, web sessions with a 30-minute timeout, consecutive paid months, overlapping insurance coverage merged into episodes, and therapy persistence with a grace period. Set at a clinic, an online store, a SaaS app, a pharmacy and a health insurer.
- **Window details** (8 problems): the frame and ordering details that make a window function quietly wrong. A running total over tied timestamps, admitting and discharge units with `FIRST_VALUE` and `LAST_VALUE`, record days with a frame that ends one row back, three ED visits within 30 days with `LAG(x, 2)`, month over month when a month is missing, a 7-day rolling window over calendar days with `RANGE`, the top 10% with `CUME_DIST` and ties, and a week-over-week trend on a zero-filled calendar. Set at a pharmacy, a hospital, an online store, a SaaS app, a health insurer and a clinic.

**Playground** (`sql-playground.html`): run any query, nothing graded. Pick a ready-made dataset (it starts with 74 Hollywood films from 2007–2011, NULLs and inconsistent studio names included) or paste your own setup script; MySQL scripts with `CREATE DATABASE`, `USE` and `AUTO_INCREMENT` work as they are. Each dataset comes with questions to try. To add a dataset, add an entry to `public/sql/datasets.js`.

**In every task:**

- **Run** checks your query against the selected data; **Submit** checks it against the sample data and every hidden test.
- **Every problem has a large hidden test**: hundreds to thousands of generated rows with realistic messiness (duplicate names, NULLs, ties at every level, same-day events, data on both sides of every date range), like the big test cases on LeetCode. Large tables show their first rows and a row count, results show the rows around the first difference, and the whole dataset can be copied as SQL.
- **A hidden test that fails opens as a tab.** It shows the rows it adds and the expected output, and Run uses that data while you fix your query.
- **Custom data:** add your own rows, and the expected output is worked out for you.
- **Show one step:** if your query uses CTEs, a menu next to Run shows what any one of them returns.
- Hints in three steps, a timer with a target per level, and the reference solution with an explanation once you're done.

![A lesson's worked example, with the output of each step](docs/images/lesson.png)

## How answers are checked

As strictly as an interviewer would:

- Column names and their order must match the prompt (letter case doesn't matter).
- If the prompt asks for an order, the final query needs an `ORDER BY`, even when the rows happen to come out sorted.
- Numbers are compared to 6 decimals, so a missing `ROUND` fails.

**Every requirement in every prompt has a test behind it, and that's checked automatically.** `checks/mutate.js` breaks each reference solution one requirement at a time: it removes the final `ORDER BY`, flips each sort key, drops each `ROUND`, and applies each edit listed for that task (a filter, a boundary, a tie-break, the choice of `RANK` or `DENSE_RANK`, what the query groups by). Then it fails unless some test returns a wrong result. Right now that's 416 requirements across 53 tasks, all covered.

**No answer depends on luck.** With hundreds of rows, ties a prompt doesn't settle become likely. `checks/harness.js` rebuilds every table with its rows stored in reverse order and fails if any reference solution's answer changes.

This exists because the first version of the diagnostic let answers through that were missing an `ORDER BY` or a `ROUND`: the sample data happened to come out sorted and round. Writing tests by hand misses cases like these, so now the checks look for them.

## Use it

### Your own copy, hosted free on GitHub Pages

1. Click **Use this template** (or fork the repo).
2. In your copy, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`, or run the "Deploy to GitHub Pages" workflow from the Actions tab. The site is published at `https://<you>.github.io/<repo>/`.

Any static host works: the site is the `public/` folder, with no build step.

### On your computer

Open `public/index.html` in a browser. It needs an internet connection the first time, to load the SQL engine from a CDN. Or serve the folder:

```bash
npm start
```

## Tailor it to your gaps

1. Take the diagnostic and click **Copy results** on the Report page.
2. Ask an AI assistant to read your queries and rank your gaps, then to write a practice topic for the top one. [docs/tailor-with-ai.md](docs/tailor-with-ai.md) has the prompts.
3. Add the topic to `public/sql/practice-bank.js` and run the checks. When they fail, give the output back to the assistant and ask it to fix the task.
4. Solve a couple of the problems yourself, then publish.

To write topics by hand, or to change the diagnostic, see [docs/writing-tasks.md](docs/writing-tasks.md). It covers the task format, the rules the checks enforce, and how to choose hidden tests.

![Showing the rows one step of a query returns](docs/images/step.png)

## Checks

```bash
npm install
```

```bash
npm test
```

```bash
npx playwright install chromium
```

```bash
npm run e2e
```

| Check | What it does |
|---|---|
| `checks/harness.js` | Every reference solution passes its tests; every wrong answer in `checks/probes.js` fails on the test meant to catch it; every alternative correct answer passes. |
| `checks/mutate.js` | Every requirement stated in a prompt has a test behind it (see above). |
| `checks/macros.js` | The MySQL function rewriter, `ORDER BY` detection, the CTE step runner and result comparison. |
| `checks/e2e.js` | Both pages in a headless browser, at desktop and phone width. |

GitHub Actions runs all four on every push and pull request. The Pages workflow runs `npm test` before it publishes.

## How it works

- **SQLite in the browser** through [sql.js](https://github.com/sql-js/sql.js) (WebAssembly), loaded from jsDelivr. Nothing is sent anywhere; progress is saved in the browser's local storage.
- **MySQL syntax**, as on LeetCode. `YEAR`, `MONTH`, `QUARTER`, `HOUR`, `DATEDIFF`, `TIMESTAMPDIFF`, `DATE_ADD(d, INTERVAL n DAY)`, `DATE_SUB`, `IF`, `LEFT`, `RIGHT`, `CONCAT` (NULL if any argument is NULL, as in MySQL), `FIELD`, `ISNULL`, `GREATEST`, `LEAST`, `CAST(x AS DATE)` (SQLite alone would return just the year), `TO_DAYS`, `FROM_DAYS`, `UNIX_TIMESTAMP`, `PERIOD_DIFF`, `PERIOD_ADD`, `EXTRACT(unit FROM d)`, `TIME_TO_SEC`, `CEILING` and `MOD` are rewritten into native SQLite expressions before a query runs, as is the NULL-safe `a <=> b` (to `a IS b`); `DATE_FORMAT`, `DAYNAME`, `MONTHNAME`, `TIMEDIFF` and `STR_TO_DATE` are JavaScript functions. A window frame over a date such as `RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW` (SECOND, MINUTE, HOUR, DAY or WEEK) runs as a numeric `RANGE` over the date in seconds. A select item `t.col` without an alias gets `AS col`, so `ORDER BY col` after a self-join resolves as in MySQL instead of being ambiguous. (The rewrite exists because sql.js returns every number from a JavaScript function as a float, so `CONCAT('Q', QUARTER(d))` would give `'Q2.0'`.)
- **Two differences from MySQL:** integer ÷ integer is an integer (`1/3 = 0`), so write `1.0 * a / b`; and `d + INTERVAL 1 DAY` isn't supported, so use `DATE_ADD`.
- **Expected output is never typed by hand.** Each task has a reference solution, and every test only adds or removes rows. The expected result for any data, including your custom rows, comes from running the reference solution on it.
- **Plain HTML, CSS and JavaScript**, with no framework and no build step.

```
public/
  index.html            landing page
  sql-lab.html          the diagnostic
  sql-practice.html     the practice page
  sql-playground.html   free-form querying on a dataset
  sql/core.js           engine, MySQL rewriter, answer checking, the task workspace
  sql/core.css          styles (light and dark)
  sql/lab-bank.js       diagnostic tasks and concept checks
  sql/practice-bank.js  practice topics, lessons and problems
  sql/datasets.js       playground datasets
checks/                 the checks above
docs/                   writing tasks, tailoring with AI, screenshots
```

## Credits

Built by [Mikhail Orlov](https://portfolio-mo.vercel.app). Uses [sql.js](https://github.com/sql-js/sql.js) (MIT) and [SQLite](https://sqlite.org) (public domain). Problems are original; LeetCode problems are linked as follow-up practice, not copied.

MIT licensed. See [LICENSE](LICENSE).
