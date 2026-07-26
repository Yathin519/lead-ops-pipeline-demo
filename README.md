# Lead Ops Pipeline — live demo output

A raw lead export in, a client-ready report out. **[View the report](https://yathin519.github.io/lead-ops-pipeline-demo/)**

This pipeline ingests a CSV or webhook payload, then:

- validates and classifies every email (corporate vs role-inbox vs free-mail, with a rejection reason attached)
- normalises company names
- deduplicates exactly **and** fuzzily — matching the same person across different email addresses, while deliberately **not** merging two different people at the same company
- scores each lead for readiness
- drafts a personalised opener per lead
- renders a branded HTML report

**This run:** 30 leads in → 25 cleaned, 3 discarded with reasons, 2 duplicate pairs merged, average readiness 64/100.

Built with **zero runtime dependencies** — it runs anywhere Node runs. Verified by 15 automated tests, including a deliberate-failure test that proves the suite can actually fail.

All data here is synthetic sample data.

Files: [`index.html`](index.html) (the report) · [`cleaned.csv`](cleaned.csv) · [`discarded.csv`](discarded.csv) · [`drafts.csv`](drafts.csv) · [`summary.json`](summary.json)

---

## Deployment

**Live:** https://yathin519.github.io/lead-ops-pipeline-demo/

GitHub Pages, branch `master`, path `/`, legacy build. Push to `master` and Pages rebuilds
automatically — there is no build step and no other host involved.

Published under GitHub user `Yathin519`; the Pages hostname is lowercase `yathin519.github.io`.

This URL is the only publicly linkable proof asset in the ServicesFirst GTM package. It is
referenced by every proposal template, the Upwork portfolio, and the Fiverr gig specs. Full
record: `D:\CompanyOS\BUSINESS-INDEX.md` §0.
