# Product principles: Painpoint Atlas

## Who it is for

Independent developers and small product teams looking for a problem worth solving, who do not want to rely on instinct or read hundreds of bad reviews.

## The question it answers

"Which complaints keep appearing across different apps, and are worth validating?"

It does not answer "will this make money".

## Evidence standards

1. **Every opportunity has at least 3 reviews from at least 2 apps.** Otherwise it is not listed. Today the iOS and Android versions of one product count as 2, which needs fixing.
2. **Every problem shows its evidence.** A quote is an exact sentence from the redacted review, with a link to the app's source.
3. **Complaints are not a market.** Conclusions say "worth validating", not "worth building".
4. **Scores only rank.** They are not a probability of success or a market size. Weights are fixed in `opportunity_radar/scoring.py`. A PR that changes them explains why and compares the rankings before and after.
5. **Missing data is shown as missing.** Never let a model guess an app description, a user group or willingness to pay.
6. **State the scope.** The data is 1–3 star reviews from the US App Store and Google Play. Never call it "the whole internet".

## Output standards

- Each opportunity explains who has the problem, where they get stuck, why, what it costs them and how to validate it.
- There are only three decisions: validate first, use as a pitfall to avoid, or do not pursue yet.
- If a new run finds nothing that qualifies, keep the previous issue. Never lower the bar to fill the page.

## Engineering trade-offs

- Python 3.11+ and the standard library only. Before adding a dependency, explain why the standard library is not enough.
- Keep the package name `opportunity_radar` so existing commands work.
- The scale is one small SQLite file. Do not design for growth that has not happened.

## Not doing

Login, favorites, user uploads, real-time monitoring, or generated business plans.

## To confirm with Kelvin

- The "Not doing" list is inferred from the current scope.
