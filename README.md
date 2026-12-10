# Trust Manager

Trust Manager helps lay trustees of UK family trusts keep their records and meet their obligations under UK trust and tax law. A lay trustee is someone with legal duties as a trustee who isn't a tax or legal professional. The app is built so they can manage without professional software.

**Status:** in testing. Tax calculations were checked against the legislation and HMRC's manuals in October to December 2026. Some questions are still open for a trust accountant to confirm.

## What it does

- **Records:** trusts, beneficiaries, trustees, income, expenses, payments to beneficiaries, trustee decisions and capital gains.
- **Tax:** works out the trust's income tax (from 2024/25), the tax pool, capital gains tax, and inheritance tax 10-year and exit charges.
- **Forms:** working copies of the SA900 tax return, R185 (Trust Income) certificates and an Annual Account, laid out like HMRC's forms so the trustee can copy the figures across. Nothing is filed automatically.
- **Deadlines:** tax returns, payments on account, IHT100s, Trust Registration Service updates and the 60-day CGT deadline for UK property.
- **Guide:** plain-English explanations of trust law and tax for trustees.

## How to use it

Open the website and follow the setup steps on the Home screen. Data is saved in your own browser, so use the same browser and device each time. Use **Download backup** regularly, and **Import a backup** to move your records to another browser.

The forms are working copies. Check every figure, or ask an accountant, before copying it onto HMRC's official forms.

## How the site works

- The whole app is one file, `index.html`. There is no build step and no server.
- It is published with GitHub Pages from this repository. The file must be named exactly `index.html`, or GitHub shows this README instead.
- Optional cloud sync with Supabase (EU West London) is built in but not switched on yet.

## Updating the site

1. Download the new `index.html`.
2. In this repository, choose **Add file**, then **Upload files**, and upload it. Keep the name `index.html` so it replaces the old one.
3. Commit the change. The live site updates within a few minutes.

Users' saved records are not affected, because they live in each user's browser rather than in this file.

## Testing

The calculations are covered by automated tests (`tests-*.js`) and independent cross-checks written in Python (`reference_*.py` with `crosscheck*.js`). These are kept alongside the app rather than in this repository. To run them:

    npm i jsdom@24
    for f in tests-*.js; do node $f | tail -1; done
    python3 reference_iht.py && node crosscheck.js

Run them again with `TZ=Europe/London` in front of each command, to check dates in UK summer time.

The methods, test cases and open questions are recorded in the doc "Trust Manager: tax calculation tests and methods".

## Disclaimer

Trust Manager is not a regulated tax or legal adviser. Its figures are estimates to help trustees and their advisers, and should be checked before relying on them. Contains public sector information licensed under the Open Government Licence v3.0.
