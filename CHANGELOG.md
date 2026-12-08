# Changelog

## Claude plugin 1.1.1

- The plugin directory refused 1.1.0 with "Files outside the allowed list accepted only from Verified organizations" and "Plugin couldn't be read completely", and says no more. The repository is the Claude plugin's folder too. Against 1.0.1 (published), 1.1.0 added two kinds of file: a second shell script, `scripts/check.sh` (`openai/build.sh` was already in 1.0.1), and the `check` workflow that runs it, a `.yml` file. 1.1.1 removes `scripts/check.sh`, and the workflow runs the same two checks inline.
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
