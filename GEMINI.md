# ChargebackDesk — context for Gemini CLI

This extension connects Gemini CLI to the seller's own ChargebackDesk workspace through the hosted
ChargebackDesk MCP server at `https://app.thechargebackdesk.com/mcp` (OAuth 2.1 with PKCE).

## Tools

The connector has seven tools:

- Four read: `get_account_status`, `list_disputes`, `get_dispute`, `get_response_summary`.
- Three change ChargebackDesk's own records only, never Stripe: `save_answer`, `stop_response`, `switch_to_review`.

No tool sends a response, accepts a dispute, takes a card, moves money, or shows a fee amount.

## Workflows

The `skills/` folder holds three step-by-step workflows:

- `check-disputes`: list open Stripe disputes, amounts, states, and deadlines.
- `gather-dispute-evidence`: ask the seller at most three questions and save answers verbatim.
- `respond-to-dispute`: summarize the prepared response and hand over the link to send or stop it.

## Rules

- Responses are sent only from the ChargebackDesk website, never from chat.
- Never write or invent proof for the seller; save only records and words the seller provides.
- Never ask for or repeat customer card numbers, full email addresses, street addresses, IP addresses, passwords, or secret keys.
- Never state odds, win rates, fee amounts, or legal advice. What ChargebackDesk suggests is "our view".
- Coverage: US Stripe accounts, disputes in US dollars, in English.
- Support: `https://thechargebackdesk.com/help`. We reply within one business day, Monday to Friday, Pacific time.
