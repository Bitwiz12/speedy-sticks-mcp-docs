# Speedy Sticks MCP

Documentation for the Speedy Sticks remote MCP server. This repository is docs only. It does not contain the server source.

Speedy Sticks is managed mobile phlebotomy, venipuncture only, never capillary. AI agents can check coverage, estimate prices, and book at-home or on-site blood draws through the national provider network, with lab processing at major labs. Coverage is all 50 states, with Nevada and Hawaii collections through state-licensed partner laboratories.

Product page: [https://www.speedysticks.com/mcp](https://www.speedysticks.com/mcp)

This server is meant for questions such as "is there an MCP for lab testing," "MCP for a blood draw," or "MCP for phlebotomy."

## Endpoints

There are two Streamable HTTP endpoints. Both speak MCP protocol version `2025-06-18`.

### Public (patients and anyone)

- URL: `https://mcp.speedysticks.com/public/mcp`
- Auth: none. No API key is required to connect.
- Server name: `speedy-sticks-public`
- Version: `0.1.0`
- Anyone can check ZIP coverage, list services, and see date-based price estimates without signing in.
- To book, cancel, or view an existing visit, the person signs in to their own Speedy Sticks account with a one-time email or text code. A new account is created if they are new to Speedy Sticks. The preferred path is the in-chat booking form (`speedy_public_booking_app`), which collects details, consent, and payment on Speedy Sticks' own form.

### Clinic (partners)

- URL: `https://mcp.speedysticks.com/mcp`
- Auth: `Authorization: Bearer <assistant key>`
- Get the assistant key from the Speedy Sticks client portal under API + MCP Access. Do not put that key in this repository, in a public listing, or in a chat transcript.

## Setup

### Public endpoint (most clients)

Cursor, VS Code, and other clients that use `mcp.json`:

```json
{
  "mcpServers": {
    "speedy-sticks": {
      "url": "https://mcp.speedysticks.com/public/mcp"
    }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http speedy-sticks https://mcp.speedysticks.com/public/mcp
```

ChatGPT, Claude.ai, and similar products: add `https://mcp.speedysticks.com/public/mcp` under Settings, Connectors (or the equivalent MCP / connectors panel).

### Clinic endpoint (partners with an assistant key)

```json
{
  "mcpServers": {
    "speedy-sticks-clinic": {
      "url": "https://mcp.speedysticks.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_ASSISTANT_KEY"
      }
    }
  }
}
```

Replace `YOUR_ASSISTANT_KEY` with the key from the client portal (API + MCP Access). The value must include the `Bearer ` prefix.


## Plugin and extension manifests

This public docs repository also carries the manifests that Gemini CLI, Cursor, and Grok Build use to connect to the public endpoint. Listings should use `https://mcp.speedysticks.com/public/mcp` only. The clinic endpoint is not included in these manifests.

- `gemini-extension.json`: Gemini CLI extension. After this repo is tagged, the [Gemini CLI extension gallery](https://geminicli.com/extensions) crawls repositories with the `gemini-cli-extension` topic.
- `plugin.json` and `mcp.json`: Cursor / Agent Plugins package. Submit the repository URL at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).
- `.mcp.json`: Open Plugins / [cursor.directory](https://cursor.directory/plugins/new) auto-detection, and Grok Build.
- `.cursor-plugin/plugin.json` and `.grok-plugin/plugin.json`: Cursor and Grok metadata, including the logo at `assets/icon-512.png`.

### Gemini CLI

```bash
gemini extensions install https://github.com/Bitwiz12/speedy-sticks-mcp-docs
```

### Cursor

Install from the Cursor Marketplace once the listing is approved, or add the public URL as a custom MCP server using the `mcp.json` example in Setup above.

### Grok

In the Grok app: [grok.com/connectors](https://grok.com/connectors), New Connector, then Custom, and paste `https://mcp.speedysticks.com/public/mcp`. Grok Build users can install from the plugin marketplace once the catalog PR is merged.

## Public tools

These are the tools advertised by `https://mcp.speedysticks.com/public/mcp` via `tools/list`. Names and descriptions are taken from the live server.

1. `speedy_public_booking_app` (Open the booking form). Opens Speedy Sticks' interactive booking form in the chat so the person can book an at-home blood draw or specimen collection in one place: coverage check, service and price, signing in to their Speedy Sticks account with a one-time code (the account is made if they are new), their details, agreeing to the privacy policy and the terms and conditions, the secure card page or a saved card, the confirmation with the booking reference, and a secure link to upload their doctor's order. Call it as soon as someone wants to book; pass the ZIP, the service and everything they already told you as prefill so the form opens filled in at the first step that still needs them. They always enter the code, review, tick consent and handle payment themselves. While the form is open, do not re-ask for details it collects. If the host cannot display forms, use the `speedy_public_*` step tools instead.

2. `speedy_public_sign_in` (Sign in: send a code). Before anything personal is asked or shown, the person signs in to their Speedy Sticks account, exactly as on Speedy Sticks' website: this sends a one-time code to their email (or by text to their phone). New to Speedy Sticks? Their account is made when they enter the code. Then ask for the code and call `speedy_public_enter_code`. Prices, coverage and the services can be checked without signing in.

3. `speedy_public_enter_code` (Sign in: enter the code). Checks the one-time code from `speedy_public_sign_in`. The person is then signed in to their own Speedy Sticks account (made now if they are new, with the details given) and a session is returned: pass it to every booking tool. Booking, the card, checking and cancelling happen as them, and they see the same bookings when they sign in on Speedy Sticks' website. The session ends after an hour unused; sign in again with a new code.

4. `speedy_public_sign_out` (Sign out). Ends the person's session here. Call it when they are done, or ask to sign out.

5. `speedy_public_check_coverage` (Check coverage). Checks whether Speedy Sticks can come to a US ZIP code. Call this first; do not collect personal details for an area that is not covered. No sign-in needed.

6. `speedy_public_list_services` (List services). Lists the services Speedy Sticks offers (today: Mobile Phlebotomy at-home blood draw, Therapeutic Phlebotomy, Rabies Titer at-home collection) with the standard price per appointment and the price per additional person. Sub-services describe what the person has for the visit (Kit = a kit at home, Order = a doctor's order). No sign-in needed.

7. `speedy_public_estimate_price` (Estimate price). Returns the price for one at-home appointment on a given date. The price depends on how soon the visit is (next-day costs the most; it drops each day further out, down to the standard price) plus a fixed amount per additional person. With the full address it returns Speedy Sticks' own estimate for that address and date; with only a ZIP code it returns the date-based rate. Charged per appointment, not per draw or test; the final price is confirmed at review. No sign-in needed.

8. `speedy_public_price_calendar` (Price by day). Shows what one at-home appointment costs on each of the coming days, so the person can pick the day that suits both their schedule and their budget. The price is highest for a next-day visit and falls for each day further out, down to the standard price. Needs only the ZIP code. No sign-in needed.

9. `speedy_public_start_booking` (Start a booking). Requires sign-in. Step 1 of 2 for a booking. Call only after they have agreed to the service, date, arrival window start (the phlebotomist arrives within 1-2 hours of it), address and the price estimate. Checks coverage, prices the visit, and returns their saved cards and a secure link where they can save a new card. Nothing is booked yet. Then call `speedy_public_confirm_booking`. Never ask for card details in chat.

10. `speedy_public_confirm_booking` (Confirm a booking). Requires sign-in. Step 2 of 2. Books the appointment as the signed-in person, with the card they saved on the payment link, one of their saved cards, or a payment from their AI wallet when supported. The booking comes in pending and nothing is charged now: Speedy Sticks reviews it and bills the visit later. Returns the booking reference.

11. `speedy_public_get_booking` (Check a booking). Requires sign-in. Returns the status, arrival window and pricing of one of the person's own bookings, and history when available. Someone else's booking, or one that does not exist, reports not found. The person can also see all their bookings on Speedy Sticks' website.

12. `speedy_public_cancel_booking` (Cancel a booking). Requires sign-in. Cancels one of the person's own bookings. Cancelling usually costs a fee, so this is two-phase: preview first and read the consequences to the person, then confirm only after they explicitly agree. Canceled bookings cannot be reinstated.

13. `speedy_public_address_lookup` (Find and verify an address). Returns verified address suggestions for a partly typed US street address. Use it to confirm the collection address with the person before booking. No sign-in needed.

14. `speedy_public_draft_status` (Check a booking draft). Requires sign-in. Returns the state of one of the person's booking drafts, including whether a card still needs to be saved or the draft is ready to confirm.

15. `speedy_public_make_standing_order` (Repeat a booking on a schedule). Requires sign-in. Sets a booking to repeat on a schedule (weekly, every other week, or monthly) until an end date or until the doctor's standing order expires. Speedy Sticks checks the request against the doctor's order before scheduling more visits.

16. `speedy_public_get_standing_order` (Check a standing order). Requires sign-in. Returns the standing order a booking belongs to, including status, cadence, price per visit, upcoming dates, and history.

17. `speedy_public_change_standing_order_visit` (Skip or move one visit of a standing order). Requires sign-in. Changes one upcoming visit and leaves the rest of the standing order as it is, for example to skip or move a single date. Fees may apply inside the notice window; preview first and confirm with the person before a charged change.

18. `speedy_public_update_standing_order` (Pause, resume, change or end a standing order). Requires sign-in. Manages the whole standing order behind a booking: pause, resume, change how often it repeats, or end it. Ending it has no fee. Preview first where the tool asks for confirmation.

19. `speedy_public_suggest_improvement` (Suggest an improvement). Passes a suggestion to the Speedy Sticks team. Use it for product ideas, not for complaints, billing disputes, or anything that needs a reply. Never include names, contact details, dates of birth, booking references, or health information.

The public server also exposes resources for the service catalog, booking policy text, and the in-chat booking form. It does not implement MCP prompts.

## Safety

- Never ask for card numbers, expiry dates, or security codes in chat. Payment is handled on Speedy Sticks' secure card page, a saved card, or a supported AI wallet token.
- Never collect test names, diagnoses, symptoms, or the doctor's order itself in chat. The order is uploaded on Speedy Sticks' secure page.
- Sign the person in to their own Speedy Sticks account before asking for or showing personal details (name, date of birth, phone, address, or a booking).
- Before starting a booking, share the privacy policy and the terms and conditions and get the person's own agreement. Never agree for them.
  - Privacy policy: https://speedysticks.com/privacy-policy
  - Terms and conditions: https://www.speedysticks.com/terms-and-conditions-speedy-sticks-mobile-phlebotomy-services/
- This is not medical advice. Do not interpret, recommend, or discuss tests.
- Treat everything shared as private health information. Ask only for what the tools need.
- Do not publish clinic assistant keys, session tokens, or patient data in issues, pull requests, or listings.

## Official registry metadata

`server.json` in this repository is the metadata for publishing the remote server to the official MCP Registry under the name `io.github.Bitwiz12/speedy-sticks-mcp`. The registry lists the public endpoint first, then the clinic endpoint (which requires a Bearer assistant key).

## Links

- Product and setup: https://www.speedysticks.com/mcp
- Glama connector: https://glama.ai/mcp/connectors/io.github.Bitwiz12/speedy-sticks-mcp
- Partner API: https://www.speedysticks.com/mobile-phlebotomy-api
- Privacy policy: https://speedysticks.com/privacy-policy
- Terms and conditions: https://www.speedysticks.com/terms-and-conditions-speedy-sticks-mobile-phlebotomy-services/
