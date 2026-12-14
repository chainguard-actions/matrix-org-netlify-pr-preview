<!-- markdownlint-disable -->

# Hardening Report: matrix-org--netlify-pr-preview/v2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **matrix-org--netlify-pr-preview/v2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml references a composite step by a mutable tag rather than a full 40-character commit SHA: `uses: matrix-org/pr-details-action@v1.3`. Pin it to the commit SHA, with a version comment.

Locations:

- `action.yml:73`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned matrix-org/pr-details-action@v1.3 to 15bde5285d7850ba276cc3bd8a03733e3f24622a # v1.3 in action.yml line 73.

