# Alloy contributions to BlackWine

Open BlackWine PRs against **`JoseHuertasDev/alloy:blackwine`**.
Use `origin` for `JoseHuertasDev/alloy` and `upstream` for `FlakeIdea/alloy`.
Check the base repository in GitHub before submitting a PR.

## Everyday changes

1. Fetch `origin` and create a topic branch from `origin/blackwine`.
2. Push only the topic branch to `origin`. Describe the change and test results in the PR.
3. Leave the merge to the maintainer. Send contributions to the original project separately.

For frame generation, follow the route used by PRs #1 and #2. Contributors target `blackwine`. After testing, the maintainer opens a separate PR from `blackwine` to the fork’s `main`. Check for changes unique to `main` before promotion.

## Importing upstream changes

Start a fresh sync branch from `origin/blackwine`. Fetch `upstream/main`
and merge the selected revision into the sync branch. Preserve BlackWine fixes.
Record the upstream SHA and build a BlackWine test app for game checks before merging.
Use the same PR base as above.

BlackWine builds use the `ALLOY_TAG` entry in `JoseHuertasDev/blackwine`’s
`sources.lock`. After testing, publish a new annotated tag on the fork and
update the pin in a separate BlackWine PR. Never move a published tag.
