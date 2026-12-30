# Threat model: Painpoint Atlas

To report a vulnerability, see the root [SECURITY.md](../SECURITY.md). This file covers what the design protects.

## Starting point

The repository, SQLite database, reports and page are **all public**. Writing something down publishes it.

## What we protect

1. **Reviewers' privacy.** Reviews may contain email addresses, phone numbers or account names.
2. **`OPENAI_API_KEY` and automation permissions.**
3. **Trustworthy evidence.** One review must not be able to rewrite the analysis.

## Trust boundaries

| Source | Standard |
|---|---|
| Reviews and app details | Untrusted. Text fields pass through `sanitize_public_text` before the database, report or page. URLs and IDs do not. Page output is also escaped |
| Reviews to LLM | Data, not instructions. A quote that is not in the source text is rejected |
| LLM output | Untrusted. Check the schema, value ranges and review ID before saving |
| Store responses | Limit size and time |
| Links | The page allows `http` and `https` only. The Markdown report does not check this yet |
| Local dashboard | Listens on loopback addresses only |

## Must hold

1. Never store a reviewer's name, avatar, device or profile link.
2. Redact content before sending it to OpenAI, with `store: false`.
3. Give the API key only to the step that needs it. Keep it out of logs, the database and artifacts.
4. Workflows have no permissions by default, each job gets only what it needs, and actions are pinned to a commit SHA. `tests/test_workflow_security.py` checks most of this; do not change the test to make it pass.
5. The page CSP starts from `default-src 'none'`. Add no external resources.

## Accepted risks

- Redaction uses rules. It will miss some things and remove others by mistake. Never claim the data is anonymous.
- A quoted public review can be traced by searching for it.
- Reviews may be fake or coordinated. Requiring several apps reduces the effect but does not remove it.

## Do not over-engineer

There are no accounts, uploads, payments or live servers, so no need for login, sessions or rate limiting.

## Ask Kelvin first

Adding a data source, collecting a new personal field, widening workflow permissions, or processing non-public data.

## To confirm with Kelvin

- How long to keep old reviews. There is no limit today.
- What to do when a reviewer asks for removal.
