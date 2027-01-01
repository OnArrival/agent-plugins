<!-- OnArrival Travel for Claude, plugin 1.1.6. This branch is generated from main by OnArrival's release tooling: change main, not this branch. -->
<h1 align="center">OnArrival Travel for Claude</h1>

<p align="center">
  <strong>Book flights and hotels with Claude.</strong><br>
  Claude searches live fares, compares options and holds the booking on your OnArrival account. You pay with one link.
</p>

<p align="center">
  <a href="https://agents.onarrival.com"><strong>Sign in</strong></a> ·
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#interactive-cards">Interactive cards</a> ·
  <a href="#security-and-privacy">Security</a> ·
  <a href="#faq">FAQ</a>
</p>

> [!NOTE]
> Use your [OnArrival account](https://agents.onarrival.com) to sign in. New travellers can [request an invitation](https://agents.onarrival.com/waitlist).

## What Claude can do on your behalf

When you connect your OnArrival account, Claude can search flights and hotels, read your bookings and use your saved travellers. Depending on the tools available on your connection, it can also take these actions.

- **Manage travellers.** Claude can create, edit or delete saved traveller profiles. Changes apply to your OnArrival account. Adding a contact to a booking can also save their phone number and email to their profile.
- **Hold a flight or room.** Claude can add travellers and contact details, choose seats, meals and bags, and request a payment link. OnArrival emails you the link. You pay on OnArrival’s secure page. Claude cannot pay for you.
- **Release a hold or cancel a booking.** Releasing an unpaid hold disables its payment link. For an eligible paid booking, Claude can cancel after showing you the refund amount and getting your confirmation.
- **Send a support request.** Claude can send booking details and your request to OnArrival support. Support replies by email. A request for a change leaves the booking as it is until support confirms the change.
- **Manage WhatsApp alerts.** Claude can start or stop flight and hotel price alerts and request a flight landing alert. OnArrival sends the messages to you on WhatsApp with your consent.

## Just ask

> *"Find me a morning flight from Bengaluru to Delhi on 12 October for two adults, non-stop, under ₹6,000."*

> *"What's the cheapest day to fly Bengaluru to Goa next week?"*

> *"Bengaluru to Delhi on the 5th, Delhi to Jaipur on the 8th, back to Bengaluru on the 12th."*

> *"Book a 4-star hotel near Connaught Place for 12–14 October with free cancellation."*

> *"Goa for three nights: these flights and that hotel. What's the total?"*

> *"I've paid. Is my booking confirmed? Send me the PNR."*

> *"Tell me on WhatsApp if Bengaluru to Delhi on 12 October gets cheaper."*

> *"Cancel my Delhi flight. How much do I get back?"*

> *"It's a work trip: show me corporate fares."*

Claude does the searching and the forms. You stay in control of the money: **nothing is booked until you pay**.

| | Flights | Hotels |
| --- | --- | --- |
| **Search** | One way, round trip and multi-city, and the cheapest day across several | Cities, areas, landmarks, a brand or one hotel by name, with live prices for your dates |
| **Compare** | Price, times, stops, duration, and each fare's bags and cancellation and date-change charges | Star rating, guest rating, reviews, rooms, inclusions, cancellation terms |
| **Book** | Travellers from your saved profiles, plus seats, meals and bags where the flight has them | Guests from your saved profiles. A stay abroad that needs a PAN takes it from the guest's saved profile |
| **Pay** | One payment link, paid on OnArrival's secure payment page | Same |
| **After** | PNR and e-ticket | The hotel's confirmation |
| **Trip plans** | Flights and a hotel together, with the total and the dates checked to fit | |
| **Cancel** | Ask Claude to cancel: it shows the refund first, and cancels only after you say yes | |
| **Price alerts** | Watch a route and date, and hear on WhatsApp when the fare drops | |
| **Corporate fares** | For work trips within India | |

## Compare a return flight and a stay

> “Compare Bengaluru to Jaipur returns with a refundable room near City Palace for two adults for two nights from next Friday. Show the total and what we’d pay at the hotel. Don’t hold anything.”

On supported connections, ask for a shortlist ranked by price, flight time or flexible cancellation. Other connections can search separately and combine your choices. Check which charges are included and ask for a fresh quote before booking. A saved itinerary or preview holds nothing. Flights and hotels have separate orders and payment links.

## How it works

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant Claude
    participant OA as OnArrival
    You->>Claude: "Morning flight BLR → DEL, 12 Oct, 2 adults"
    Claude->>OA: Search live fares
    OA-->>Claude: Options
    Claude-->>You: The best matches
    You->>Claude: "Hold the 7:00 IndiGo at that fare and send a payment link"
    Claude->>OA: Hold the fare, add travellers
    OA-->>Claude: Payment link
    Claude-->>You: Pay ₹10,468 (link and QR code)
    You->>OA: Pay on OnArrival's secure payment page
    OA-->>You: Confirmed, with PNR and e-ticket
```

1. **Claude searches** OnArrival's live inventory and shows you the best options.
2. **You choose.** Claude holds the fare with your approval. Choose saved travellers or [add a profile on OnArrival](https://agents.onarrival.com/app/travellers).
3. **Request a payment link.** It also goes to your email. You pay on OnArrival's secure payment page; Claude never pays or sees card details.
4. **It's confirmed.** Claude follows the booking to confirmation and hands you the PNR and e-ticket, or the hotel's confirmation.

## Interactive cards

In Claude's apps, results appear as native-looking cards right in the conversation ([MCP Apps](https://github.com/modelcontextprotocol/ext-apps)), in Claude's own light and dark theme. In Claude Code, Claude gets the same information as text.

<table>
  <tr>
    <td width="52%" valign="top"><img src="assets/flights.png" alt="Flight options as cards with times, stops, fare labels and a Select button"></td>
    <td width="48%" valign="top"><img src="assets/pay.png" alt="Payment card with the total, a QR code, copy, WhatsApp and email sharing, and a Pay button"></td>
  </tr>
  <tr>
    <td valign="top"><strong>Compare and choose.</strong> Swipe through options, or open full screen to sort by price, speed or time and filter by stops. Review the fare and your saved travellers before you request a hold and payment link.</td>
    <td valign="top"><strong>Pay.</strong> Pay in one tap, or scan the QR code to pay on your phone. The card follows the payment live.</td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/booked.png" alt="Confirmed booking with progress steps, PNR, total and an E-ticket button"></td>
    <td valign="top" align="center"><img src="assets/pay-phone-dark.png" alt="Payment card on a phone in dark mode" width="62%"></td>
  </tr>
  <tr>
    <td valign="top"><strong>Booked.</strong> Held → paid → confirmed, with the PNR and your e-ticket a tap away.</td>
    <td valign="top"><strong>At home on phones.</strong> Full-width, thumb-friendly and in the app's dark mode.</td>
  </tr>
</table>

## Install

**Claude (web and desktop).** Add OnArrival in Claude and sign in to OnArrival when asked. No key is needed.

**Claude Code.**

```
/plugin marketplace add OnArrival/agent-plugins
/plugin install onarrival@onarrival
```

Or from a terminal: `claude plugin marketplace add OnArrival/agent-plugins`, then `claude plugin install onarrival@onarrival`. The first time you use it, Claude Code asks you to sign in to OnArrival; you can also run `/mcp` and choose **onarrival**. No key is needed. Check the connection with `claude mcp list`. The plugin brings the MCP server and both skills.

Then ask for a trip. That's it.

## Paying for a booking

- **One link per booking.** It opens OnArrival's secure payment page, and it's also emailed to you.
- **Pay on your phone.** Scan the QR code on the payment card.
- **You pay, not Claude.** Claude hands you the link; the payment itself happens on OnArrival's secure payment page.
- **Fares are checked again** when Claude holds the booking.

## Security and privacy

- **One key per connection.** Each connection is its own, so you can revoke one without touching the others. Revoking takes effect within a minute.
- **Keys are stored hashed.** OnArrival shows a connection link once and stores only a hash of it. Treat it like a password, and revoke it at [agents.onarrival.com](https://agents.onarrival.com) if it leaks.
- **Claude never sees card details.** Payment happens on OnArrival's secure payment page. Claude only ever gets the payment link.
- **Nothing is booked until it's paid,** so Claude can't spend money on its own.

## FAQ

<details>
<summary><strong>Do I need a new account?</strong></summary>

Sign in with your existing OnArrival account or [request an invitation](https://agents.onarrival.com/waitlist). Bookings made through Claude appear under **Bookings** at [agents.onarrival.com](https://agents.onarrival.com).

</details>

<details>
<summary><strong>What if Claude picks the wrong option?</strong></summary>

Nothing is booked until the payment link is paid, and the payment page shows the trip and the total first. Ask Claude to search again, or just don't pay the link.

</details>

<details>
<summary><strong>How do I stop Claude booking?</strong></summary>

Revoke its connection at [agents.onarrival.com](https://agents.onarrival.com). It stops working within a minute, and your other connections keep working.

</details>

## What's inside

| Path | For |
| --- | --- |
| `.claude-plugin/` | The plugin's manifest, its marketplace entry and its icon |
| `.mcp.json` | OnArrival's MCP server, `https://mcp.onarrival.com/mcp`, with sign-in |
| `skills/` | The flight and hotel skills ([Agent Skills](https://agentskills.io) format) |
| `assets/` | The pictures in this README |

Built on open standards: the [Model Context Protocol](https://modelcontextprotocol.io), [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) and [Agent Skills](https://agentskills.io).

## Help

See your bookings, manage your connections or contact support at [agents.onarrival.com](https://agents.onarrival.com). New here? [Request an invitation](https://agents.onarrival.com/waitlist).
