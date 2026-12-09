# ChargebackDesk

ChargebackDesk prepares responses to payment disputes (chargebacks) on your own Stripe account. This plugin lets you check them and answer our questions from a conversation. Responses are sent from our website: with one tap on a response's page, or by Autopilot if you turn it on there.

## What you can do

- **See your disputes.** "Check my disputes" gives the same list as our website: what needs you, the amounts and the deadlines.
- **Answer a few questions.** For one dispute the assistant asks only for the records it needs (at most three), such as a sign-in log or your refund policy, and saves your answers exactly as you give them.
- **Read a summary.** The assistant sums up the response: what it says, the proof it uses and how strong it is, with a link to read all of it on our page.
- **Send it or stop it.** The assistant cannot send a response. Responses are sent from our website, with your tap or by Autopilot if you turned it on there, and you can ask the assistant to stop one. Stripe accepts one response per dispute.

## The tools

Four read: `get_account_status`, `list_disputes`, `get_dispute`, `get_response_summary`. Three change ChargebackDesk's own records only, never Stripe: `save_answer`, `stop_response`, `switch_to_review`. No tool sends a response, accepts a dispute, takes a card or shows a fee amount.

## What it contains

- A connector to the ChargebackDesk server at `https://app.thechargebackdesk.com/mcp`. You sign in with your ChargebackDesk account and connect your Stripe account once.
- Three skills: `check-disputes`, `gather-dispute-evidence` and `respond-to-dispute`.

## What it does not do

- It does not write proof for you. Responses are built from Stripe's facts about the payment and from your own records and words.
- It does not see card numbers, move money, send a response or take a card. Files are added on our page, never in chat.
- It does not predict or guarantee outcomes. Banks and card networks decide every dispute.

## Data

The connector reads disputes, the disputed charge and its customer from your Stripe account through the ChargebackDesk Stripe app, and stores the answers you give so it can build the response. A customer's email or IP address is never repeated back into the chat. Privacy policy: https://thechargebackdesk.com/privacy. Security and data: https://thechargebackdesk.com/security.

## Requirements

A ChargebackDesk account and a Stripe account. Skills need a Claude plan that supports plugins; the connector alone works wherever custom connectors do.

## Support

https://app.thechargebackdesk.com/support

## Install

In Claude: Customize > Plugins > Add marketplace, then enter `dheerajitbhu/chargebackdesk-plugin`. Or add the connector alone by URL: `https://app.thechargebackdesk.com/mcp`.
