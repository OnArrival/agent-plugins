# Changelog

## Claude Code 1.1.6

- Explain what Claude can do on your OnArrival account before you install the plugin. This includes deleting saved travellers, sending support requests, managing alerts, releasing holds, cancelling bookings and requesting payment links. You complete payment yourself.
- The connection, permissions and tools are unchanged.

## GitHub plugins · Claude Code 1.1.5 and Codex, Cursor, Gemini and Kiro 1.1.2

- Compare return flights and a stay using the tools available on the current connection. Show known costs, unresolved charges and cancellation terms. Use separate searches where needed.
- Saved itineraries and checkout previews create no bookings. Confirm each order separately and check the booking after uncertain changes. Cards have text alternatives.
- Keep the current MCP connection and sign-in settings. Directory releases are separate.

## GitHub plugins · Claude Code 1.1.4 and Codex, Cursor, Gemini and Kiro 1.1.1

- For flights and hotels, choose saved travellers from the list. Add a missing profile on [OnArrival's Travellers page](https://agents.onarrival.com/app/travellers), then refresh the list. The skills use this flow even on hosts that also offer profile creation.
- The skills keep children's and infants' names and dates of birth out of chat. The OpenAI submission and Claude directory branch are unchanged.

## OpenAI plugin 1.0.6

- OpenAI turned down 1.0.5 on 9 Dec 2026 under its guideline 4.2b–c: traveller-create and traveller-update asked for infants' names and dates of birth in ChatGPT.
- In ChatGPT and Codex, travellers' details, children's and infants' included, are now added on OnArrival's Travellers page (agents.onarrival.com/app/travellers), not in the chat. The app no longer lists traveller-create or traveller-update, never asks for or takes a child's or an infant's name or date of birth, and shows a saved child by name only. The booking card adds adults (13 or older) only. This is OnArrival's server change (onarrival-flight-mcp), not a change in the plugin's files.
- The release notes start with this. The listing, the test cases (5 positive, 3 negative, with dates relative to today, none adding or changing a traveller) and the assets are 1.0.5's.

## Claude plugin 1.1.3

- Claude's plugin directory refused 1.1.2 on 10 Dec 2026 as needing a person's approval, the rule for a plugin that may send data elsewhere, fetch its instructions from a server or run a little-known package. It named no file. The one new finding against 1.0.1, which is published, isn't shown.
- The Claude plugin's README no longer tells people to paste a personal MCP URL, with its key, into a custom connector with no sign-in. Claude's connector and the plugin both connect to OnArrival's own server at mcp.onarrival.com and sign in with OAuth.
- The plugin itself is 1.1.2's: the same skills, manifest and MCP connection.

## Claude plugin 1.1.2

- A new version number for Claude's plugin directory, with no change to the plugin: 1.1.1 is also the number of the scan the directory refused (836b0ce), and its approved build from the `claude` branch couldn't be published under it.

## Claude plugin 1.1.1

- The plugin directory refused 1.1.0 with "Files outside the allowed list accepted only from Verified organizations" and "Plugin couldn't be read completely", without naming a file. This repository is the Claude plugin's folder: its marketplace lists the plugin with source `./`.
- Against 1.0.1, which is published, 1.1.0 added three files: a second shell script, `scripts/check.sh` (`openai/build.sh` was already in 1.0.1); the GitHub workflow that ran it, `.github/workflows/check.yml`, the repository's only YAML file; and this changelog.
- 1.1.1 removes the script and the workflow, so its kinds of file are 1.0.1's again: JSON, Markdown, PNG images, the license and one shell script, `openai/build.sh`, unchanged. Whether either caused the refusal isn't known until the directory scans this version.
- The two checks they ran (the Kiro power's skills equal `skills/`; every manifest is valid JSON) move to OnArrival's own release tooling, outside this repository.
- The plugin itself is 1.1.0's: the same skills, manifests and MCP connection.

## OpenAI plugin 1.0.5

- The OpenAI plugin's MCP configuration declares its OAuth, as OpenAI now requires for a public submission: `extensions["com.openai"].auth` with OnArrival's authorization and token endpoints (agents.onarrival.com) and a Client ID Metadata Document client.
- The hotel review case asks for the 20th to the 22nd of next month: its fixed November dates had passed.
- The release notes start with the reviewer's sign-in: email and password, with no emailed code.

## 1.1.0 (Claude Code, Codex, Cursor, Gemini CLI, Kiro, MCP Registry) · OpenAI plugin 1.0.4

Every plugin now says only what OnArrival does today.

**Flights**
- The flights skill covers every step: the cheapest day across several (`flight-flexible-dates`, `flight-fare-calendar`), multi-city trips (`flight-trip-search`), places to go (`flight-explore`), a flight's fares with their bags and charges (`flight-fare-options`), a fare's rules where the app lists `flight-fare-rules`, corporate fares for work trips within India, seats, meals and bags, booking in the card, cancelling a paid booking after a yes, and fare-drop alerts on WhatsApp.

**Hotels**
- The hotels skill uses today's tool names: `hotel-listing` takes the place in words, and `hotel-destination-search` is only for places that share a name. It adds `hotel-find` (a brand, or near a place), `hotel-info` (one hotel by name), `hotel-compare`, `hotel-reviews-get` and `hotel-recommend`.
- Booking a stay: hold it, add the guests (a stay abroad that needs a PAN takes it from the guest's saved profile, never from chat), and a payment link.
- Flights and a hotel together as one trip, with the total (`trip-plan`).

**Listings**
- Every description, the README and the OpenAI listing say the same thing. Cards are described for Claude and ChatGPT.
- Live flight status, hotel price alerts, support requests and the company GST step on the payment page are no longer described.
- The README names one payment page, OnArrival's secure payment page, and no longer says that anyone with the link can pay it.
- The OpenAI plugin and the Codex plugin describe only the tools ChatGPT and Codex have today: no fare rules there, and the 1.0.3 review cases are back.

**Repo**
- `scripts/check.sh` fails if the Kiro power's copy of the skills differs from `skills/`, or a manifest isn't valid JSON. The `check` workflow runs it on every pull request.
