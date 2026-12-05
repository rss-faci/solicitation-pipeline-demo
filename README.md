# Solicitation Pipeline Demo

A solicitation pipeline dashboard built on sample data. It shows how federal notices move from Sources Sought to solicitation, which capabilities they fit, and what is due when.

**Live demo:** https://rss-faci.github.io/solicitation-pipeline-demo/

![Solicitation pipeline dashboard](screenshot.png)

## What it shows

- **Pipeline board.** Every notice staged by what it calls for:
  - **Shape:** Sources Sought and RFIs. The requirement is still being written.
  - **Prepare:** Presolicitations and Industry Days. The RFP is coming.
  - **Respond:** Solicitations. The proposal window is open.
  - **Decided:** Submitted or no-bid, waiting on the award.
- **Deadline calendar.** Response deadlines, Industry Days, Q&A cutoffs, and expected RFP dates for the next eight weeks.
- **Capability alignment.** Which capabilities have live work at each stage, and the estimated value behind them.
- **Notice table.** Every notice with NAICS, PSC, set-aside, fit, value, and due date. Sortable, with search and filters.

## About the data

Every notice, office, solicitation number, and value is fictional. Dates are set relative to the day the page is opened, so the demo always looks current.

In live use, the same view is fed by SAM.gov notices pulled and staged with [govcon-intel-toolkit](https://github.com/rss-faci/govcon-intel-toolkit), and the stages follow the [three-layer framework](https://github.com/rss-faci/federal-market-intel-framework).

## Run it

Open `index.html` in a browser. It is one self-contained file with no build step.

## License

MIT
