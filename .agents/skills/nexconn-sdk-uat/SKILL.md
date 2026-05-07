---
name: nexconn-sdk-uat
description: Extract Nexconn ChatSDK web APIs from markdown docs, build browser-only UAT cases in uat2neconn, analyze exported browser results, and report documentation/API mismatches. Use when validating /Users/rongcloud/work/documentation/nexconn/docs/chatsdk-web against /Users/rongcloud/work/documentation/uat2neconn.
---

# Nexconn SDK UAT

Use this skill to verify Nexconn ChatSDK Web documentation against the actual browser SDK behavior.

## Fixed paths

- Docs source: `/Users/rongcloud/work/documentation/nexconn/docs/chatsdk-web`
- UAT project: `/Users/rongcloud/work/documentation/uat2neconn`
- Runtime: browser only
- Installed packages expected in UAT:
  - `@nexconn/chat`
  - `@nexconn/engine`

## Workflow

1. Read all `*.md` files recursively under the docs source.
2. Extract an API inventory with source file references.
3. Write:
   - `docs/sdk-api-inventory.md`
   - `docs/sdk-api-inventory.json`
4. Do not modify UAT application code unless the user explicitly asks.
5. When asked to build the UAT page, implement browser-only tests that can export result JSON.
6. Ask the user to run the browser page and paste/export result JSON.
7. Compare browser results against source docs and write `docs/docs-vs-uat-report.md`.

## API inventory requirements

For each discovered API include, when available:

- API name
- Package/module guess
- Category from source path
- Source markdown path
- Heading context
- Description summary
- Parameters/options
- Return value
- Example code snippets
- Browser UAT suitability: `auto`, `manual`, `requires-auth`, `requires-server`, `not-browser`, or `unknown`
- Notes and confidence

## Browser result analysis classification

Classify mismatches as:

- documentation error
- SDK behavior error
- sample code error
- browser environment limitation
- version mismatch
- UAT case issue
- inconclusive

Never ask the user for secrets. If app keys, tokens, user IDs, or server URLs are needed, request placeholders or a browser-side config shape only.
