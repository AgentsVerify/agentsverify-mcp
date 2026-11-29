---
name: email-verification
description: Verify email addresses and prospect lists with AgentsVerify before outreach, including addresses on catch-all domains and behind secure email gateways. Use when the user asks to verify, validate or clean emails, check a list before a campaign, recheck catch-all leads, or prepare a send list from saved results.
---

# Email verification with AgentsVerify

AgentsVerify checks each address without sending an email and returns one final result:

| `result` | Meaning | Send list |
| --- | --- | --- |
| `valid` | Evidence supports very low bounce risk | Include |
| `invalid` | Currently unable to receive, or a confirmed disposable address | Exclude |
| `catch_all` | Unresolved after additional checks on an accept-all server | Exclude by default |
| `unknown` | No reliable conclusion; free of charge | Exclude; verify again later |

Each result has a `reason_code`, a human `message` and three independent properties: `is_disposable`, `is_accept_all`, `is_role` (`true`, `false` or `null`). A valid address with `is_accept_all: true` passed verification; only `result: catch_all` is unresolved.

## Choose the connection

1. **MCP tools available** (`verify_emails`, `inspect_verifications`, `show_verification`, `cancel_verification`): use them. The user signs in with OAuth when the client prompts.
2. **No MCP tools**: use the REST API at `https://api.agentsverify.dev` with the user's key in the `X-API-Key` header. The user configures `AGENTS_VERIFY_API_KEY` themselves; reference the variable name and never print its value. Follow the [agent guide](https://docs.agentsverify.dev/agents.md).

## Verify

- Verify only the addresses the user chose. Keep the original strings, including malformed ones.
- Submit a batch once (`verify_emails` with all entries, or one `POST /v1/verifications/bulk`) instead of one request per address.
- REST creation needs a saved UUID `Idempotency-Key`. After a timeout, read the saved id or retry with the same key; a new key starts a new, charged check.
- Follow progress by reading the saved id. Reads are free and never start new checks.

## Prepare a send list

- When asked only to verify, report results without filtering.
- For a send list: include `valid`; exclude `invalid`, `catch_all` and `unknown`.
- For B2B prospecting, also exclude valid addresses with `is_disposable: true` by default, say how many passed verification but were held back, and offer to include them.
- `is_role` and `is_accept_all` alone never exclude a valid address. Role-based inboxes can be primary business contacts.
- Keep the full, unfiltered results; filters only shape the proposed list.

## Credits

One credit per unique billable result. `unknown`, syntax-invalid inputs and service errors are free. Prices: https://agentsverify.dev/pricing. New accounts get free credits after completing their profile.

## Links

- [Documentation](https://docs.agentsverify.dev/quickstart) · [Verification workflow](https://docs.agentsverify.dev/guides/verification-workflow.md) · [API reference](https://docs.agentsverify.dev/api-reference.md)
- [MCP server guide](https://docs.agentsverify.dev/integrations/mcp) · [Email verification benchmark](https://agentsverify.dev/leaderboard)
