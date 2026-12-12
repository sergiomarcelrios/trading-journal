# trading-journal

**A trading journal that treats every trade as a data point: test the setup first, size from the variance, grade the process, not the outcome.**

![Overview](docs/overview.png)

> This repo is a showcase: architecture, screenshots and design notes. The source is private.
> Every trade, ticker, setup result, review and account figure in the screenshots is synthetic (tickers are
> `TKR-NN`, the account size is a sample). The drill charts use public historical prices.

## The problem

Most people who start trading skip straight to the part where money moves. No written rules, no test, no idea
what a normal losing streak looks like, and a journal that records P&L but not whether the plan was followed.
Then a run of six losses feels like proof the setup is broken, when it's just variance. I wanted the boring
version: a year-long plan with gates, setups that have to survive a test on hundreds of historical instances
before a dollar goes in, and a journal that keeps me honest.

## What it does

- **Phased plan with gates.** Six phases from setup to options and (maybe) day trading. Each phase has a reading
  list, a weekly cadence and a gate; several gates check themselves from the journal (trades logged, expectancy,
  rule-following above 90%, drawdown inside the limit).
- **Journal in R, not dollars.** Entry, stop, shares, thesis ("who is on the other side, and why are they
  wrong?"), exit, plan followed, execution grade, lesson. The trade form suggests a size from the 1R budget.
- **Stats that judge the batch.** Expectancy, win rate, profit factor, max drawdown, the cumulative R curve, the R
  distribution, and the same numbers by setup, side and grade.
- **Variance simulator.** 5,000 Monte Carlo runs over R-multiples: expected range after 100 trades, typical
  losing streak, chance of hitting the drawdown stop, and how many trades it takes to tell an edge from luck.
  Risk per trade comes out of this page, not out of a gut feeling.
- **Replay drills.** Blind charts from real history, ticker and date hidden, prices rescaled. Take or pass, say
  how likely +1R is before the stop, pick an exit plan, then see what the rule did. Calibration is tracked over
  time.
- **Weekly review and reading schedule.** Hours by block against a baseline, what went well, what to fix, and a
  reading queue that projects finish dates from the pace I actually keep.

## How it works

```mermaid
flowchart TD
    subgraph R[Research pipeline, offline in Python]
      direction LR
      U[Listed stocks<br/>daily bars] --> SC[Scanner<br/>signals · near-misses · random-entry controls]
      SC --> T[Pre-registered test<br/>training period, then one holdout run]
      SC --> EX[Drill export<br/>blind, rescaled charts]
    end

    EX --> APP[Vanilla JS app<br/>journal · stats · variance · drills · plan]
    APP <--> API[Cloudflare Worker API]
    API <--> DB[(D1 / SQLite)]
    SSO[SSO in front of everything] -.-> API
```

**Pre-register, then test.** Each setup's rules and pass criteria are written down before any test runs. The
test has to beat random entries taken on days that pass the same filters, with the same stops and exits, because
a long-only rule makes money in a rising market with no skill at all.

**Respect the holdout.** The holdout test runs once and refuses a second run without a force flag. Drill export
stops before the training period ends, so no drill leaks holdout prices.

**Honest confidence intervals.** The lower bound resamples whole calendar months, since trades opened in the
same month aren't independent.

**No build step.** The app is plain JS modules served as static assets; the Worker only handles `/api`. Schema
creates itself on first request.

## Screenshots

| | |
|---|---|
| ![Journal](docs/journal.png) | ![Trade form](docs/trade-form.png) |
| Journal: every trade in R, with plan followed and execution grade | Trade form: risk per share, 1R budget and a suggested size before entry |
| ![Stats](docs/stats.png) | ![Variance](docs/variance.png) |
| Stats: expectancy, cumulative R, R distribution, results by setup | Variance simulator: the middle 50% and 90% of 5,000 runs |
| ![Drill](docs/drill.png) | ![Plan](docs/plan.png) |
| A replay drill after the answer: the rule's exit, my result, and what the chart was | The plan: phase timeline, ground rules and weekly cadence |
| ![Weekly review](docs/weekly-review.png) | |
| Weekly review: hours by block against the 7h baseline, and what to fix next | |

## Stack

| Layer | Tools |
|---|---|
| App | Vanilla JS modules, SVG charts, no framework, no build step |
| API | Cloudflare Workers, D1 (SQLite), SSO with JWT checks on every call |
| Research | Python, pandas, parquet; scanner, pre-registered test, drill export |
| Event data | SEC EDGAR offerings index, with Claude Code (headless) extracting deal terms |

## What I learned

- **Write the rules before the test.** Once results exist, it's too easy to tweak a parameter until they look
  good. Pre-registration made the failed setup's retirement a non-event.
- **Beat a random baseline, not zero.** The random-entry control is what separates a real edge from a rising
  market.
- **Size from the bad case.** Seeing a typical six-loss streak and a 95th-percentile drawdown before trading made
  the actual streaks boring, which is the point.
