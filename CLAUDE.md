# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Public composite GitHub Action that renders animated SVG cards of a user's pull requests to other people's repositories. Consumers run `Sagargupta16/oss-contributions-card-action@v1`.

`main` is at 1.2.0 (the `style: flat` input), but the latest release and the `v1` tag are still 1.1.0 (checked 2026-12-29), so `@v1` has no `style` input yet, whatever the README says.

## Run and check

```
uvx ruff@0.17.1 check .
uv run --no-project --with pytest==9.1.1 pytest -v
```

A render by hand calls the live search API. Pass the token inline and never echo it:

```
GITHUB_TOKEN=$(gh auth token) OSS_USERNAME=<login> python oss_contributions_card.py
```

`examples/*.svg` are generated from live data; never edit them by hand. Regenerate them with the same owner and repository exclusions as the CI `action` job:

```
GITHUB_TOKEN=$(gh auth token) OSS_USERNAME=Sagargupta16 OSS_EXCLUDE_OWNERS=MCA-NITW OSS_EXCLUDE_REPOS=firstcontributions/first-contributions,emmabostian/developer-portfolios,is-a-dev/register,ossamamehmood/Hacktoberfest,SimplifyJobs/Summer2027-Internships OSS_OUTPUT_SUMMARY=examples/oss.svg OSS_OUTPUT_MERGED=examples/oss-merged.svg OSS_OUTPUT_REVIEW=examples/oss-review.svg OSS_OUTPUT_SUMMARY_MOBILE=examples/oss-mobile.svg OSS_OUTPUT_MERGED_MOBILE=examples/oss-merged-mobile.svg OSS_OUTPUT_REVIEW_MOBILE=examples/oss-review-mobile.svg python oss_contributions_card.py
```

The flat previews take the same command with `OSS_STYLE=flat OSS_OUTPUT_SUMMARY=examples/oss-flat.svg OSS_OUTPUT_REVIEW=examples/oss-review-flat.svg OSS_OUTPUT_SUMMARY_MOBILE=examples/oss-flat-mobile.svg OSS_OUTPUT_REVIEW_MOBILE=examples/oss-review-flat-mobile.svg` in place of the six output variables (flat writes no merged card).

## Not visible in the code

- `v1` is a moving major tag: after cutting `v1.x.y`, move `v1` to it.
- The `ruff` and `pytest` pins in `ci.yml` are bumped by hand, because Renovate does not read `run:` blocks. There is no `ruff.toml` on purpose.
- The CI `action` job is the only one that loads `action.yml`, and it hits the live search API, so a GitHub search outage turns it red.
- `flat_style.py` is a port of the profile repo's `scripts/kit.py` and `scripts/cards/oss.py`; when the profile's open-source cards change, port the change. Two differences are deliberate: the phone ledger loops on 12 s for up to three rows and 24 s otherwise, and a review chip leaves room for the `+N more` chip after it.
- The classic cards are frozen: the profile renderer they came from has moved to the newer design, so there is nothing to sync them with.

## Gotchas

- A new input touches three places: `inputs` in `action.yml`, its `env` block and `load_config`. An output also needs `value: steps.render.outputs.<name>`, or it resolves to an empty string.
- The username env var is `OSS_USERNAME`, never `USERNAME`: Windows already sets `USERNAME` to the local account name.
- Do not widen `FETCH_ERRORS` to a bare `except`: it is the list of failures that keep the existing cards.
- No shebang on purpose: a shebang on a file committed from Windows as mode 100644 trips ruff `EXE001` on Linux CI.
- `$GITHUB_STEP_SUMMARY` is a different file in every step, so the CI `action` job cannot check it; `test_main_writes_the_step_summary` does.

## Rules here

- The default `style: classic` stays byte-identical for everyone on `@v1`. Never change a classic render function's output or update `CLASSIC_SHA256` to make a test pass; a new look goes behind `style`.
- Keep the script stdlib-only: `action.yml` has no install step, so a third-party import breaks every consumer.
- Never print the token, and send it only in the `Authorization` header of a request to an `ALLOWED_HOSTS` URL.
