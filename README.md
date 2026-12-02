# TripUp

**Plan trips together, decide where to go, and split costs fairly.**

| Explore the project | Link |
|---|---|
| **Current interactive prototype** | [Open the TripUp scenario](https://tripup-presentable.annshka.chatgpt.site) |
| **Functional iOS app** | [Download on TestFlight](https://testflight.apple.com/join/yt8EsBtk) |
| **Figma** | [User flows, wireframes, high-fidelity screens, research and decisions](https://www.figma.com/design/szCs0QaS8mC0JIOzyn9SkY/TripUp-%7C-Anna-Nedospasova?node-id=1-2944) |

## About

TripUp brings group trips, saved places, decisions and shared expenses into one app. The interactive prototype follows Ari and friends through their final evening in Lisbon: invite a dinner-only guest, choose a restaurant together, divide the bill fairly and settle the trip.

The functional SwiftUI app is available on TestFlight. The browser prototype demonstrates the assigned scenario with simulated friends, notifications and payments.

The current prototype is designed on a **402 × 874 pt iPhone 17 canvas**, scaled proportionally to fit the window. Its description panel includes a 14-step journey, guest-mode controls and shortcuts. Choose **Yes, the app** or **No, a link** to try Ren’s invitation experience; switching starts a fresh demo.

## Walk through the scenario

| # | Step | In the current prototype |
|---|---|---|
| 1 | Open Home with Ari’s trips | Lisbon is the current trip. |
| 2 | Open the group view | Tap **Lisbon trip** to see people, expenses and activities. |
| 3 | Add Ren for the final dinner only | **Invite** → **Some plans** → select **Dinner** → **Add Ren**. Ren does not share earlier trip costs. |
| 4 | Create a restaurant poll | **Poll** → **Where to eat**. The dinner poll includes all five people, including Ren. |
| 5 | Review three nearby restaurants | Cervejaria Ramiro, Sihi mama dumpling and Maria Food Hub are prefilled, with different vibes and Google Maps details. The scenario’s three options are fixed. |
| 6 | Notify everyone | Leave **Notify everyone (5)** on and create the poll. The demo shows the four friends receiving notifications. |
| 7 | Watch the leader update live | Cast Ari’s vote, watch friends vote, or interact with their simulated notifications. In browser mode, Ren joins through his invitation link. |
| 8 | Add the winner to the itinerary | When the poll closes, the winning restaurant becomes tonight’s dinner plan. |
| 9 | Log Ari’s dinner expense | Open **Add the bill** from dinner and use the sample receipt. |
| 10 | Exclude Ren and Nic from wine | Choose **By item**, remove Ren and Nic from the wine, then **Save the bill**. |
| 11 | Update trip balances | The €168 dinner updates everyone’s share and remaining balance. |
| 12 | Minimize transfers | **Who pays whom** consolidates the debts into fewer transfers. |
| 13 | Settle everyone’s shares | Ari’s outgoing actions say **Pay**; other friends’ actions say **Settle**. Choose a method in the simulated payment sheet. |
| 14 | Confirm everything is squared up | The confirmation appears when all outstanding transfers are marked paid. |

The **Jump to** controls open **Poll just created**, **Dinner decided** or **Bill saved**. **Start over** resets the scenario.

For the sample dinner, wine is €42 shared by Ari, Cheryl and Yoko; the remaining €126 is shared by all five. Ari, Cheryl and Yoko each owe €39.20 for dinner, while Nic and Ren each owe €25.20. The trip’s balances consolidate into four transfers.

## Key design decisions

1. **Place-based polls.** Photos, ratings, price information and Maps links help the group compare real places. The three restaurant choices remain fixed in this demo so the scenario is easy to review.
2. **Your vote and the leader are distinct.** A checkmark represents your choice, a crown marks the leader, and avatars show who voted for each option.
3. **A clear end to the decision.** Polls can close when everyone votes or by a selected closing rule. The winner goes into the itinerary; a tie returns the decision to the organiser.
4. **Guests can join individual plans.** Ren joins only the final dinner, through the app or a browser invitation, without inheriting accommodation or earlier expenses.
5. **Review the receipt, then allocate by item.** A sample receipt makes the full review and payer-selection flow accessible without requiring an upload. Each item shows who shares it.
6. **Keep the maths visible.** Item shares feed trip balances, debt consolidation reduces transfers, and remaining balances update as payments are recorded.
7. **Familiar iOS presentation.** System typography, rounded grouped lists, emoji, consistent participant colors and glass navigation controls connect the prototype to the native app.
8. **Separate paying from recording a settlement.** Ari uses **Pay** for their own transfers; **Settle** records another participant’s payment. Payment providers are simulated in the browser prototype.

## What works in the current prototype

- Home, trip details, Wishlist, Expenses, Profile and the separate Past trips screen.
- Dinner-only invitations and Ren’s browser guest journey.
- Poll voting, leading results, closing rules and itinerary updates.
- Google Places details and photos for the supplied restaurants, with Maps links.
- Manual expense entry and a sample-receipt review flow with editable items and payer selection.
- Equal or item-based splits, per-person balances, debt consolidation and settlement confirmation.

Friends’ votes, notifications, Live Activities and payments are simulated. No real money is transferred. Receipt upload is optional; the sample receipt covers the review flow. The scenario intentionally disables adding activities and changing its three restaurant options. Reloading starts a fresh demo.

## Design references

| Home | Live poll | Option details | Split the bill |
|---|---|---|---|
| ![Home reference](docs/hifi/home.png) | ![Live poll reference](docs/hifi/live-poll.png) | ![Place details reference](docs/hifi/option-details.png) | ![Bill split reference](docs/hifi/split-the-bill.png) |

Figma contains the user flows, wireframes, high-fidelity screens, competitor research and design decisions. The images in `docs/prototype/` document an earlier iteration; use the current interactive prototype above for the latest UI and behavior.

## Repository contents

This repository preserves the original self-contained browser implementation and design documentation. The current hosted prototype has continued to evolve separately; `index.html` is not its latest source, and the native iOS app’s SwiftUI source is not included here.

- `index.html`: the original React 18 + htm browser implementation.
- `lisbon.jpg`: the trip cover photo.
- `docs/hifi/`: high-fidelity design references.
- `docs/prototype/`: screenshots from an earlier prototype iteration.

To inspect the implementation kept in this repository locally:

```bash
git clone https://github.com/annoushkaxyz/trip-up.git
cd trip-up
python3 -m http.server 8000
```

Open `http://localhost:8000`. This version has no build step and loads React from a CDN, so it needs an internet connection.

## What I’d test next

- Do people review receipt items before saving, or trust recognition blindly?
- Is “when everyone has voted” the right default during a trip?
- Can dinner-only guests understand their share and settle easily from a browser link?

## How it was made

Research, flows, wireframes, high-fidelity screens and design decisions were created by Anna Nedospasova in Figma. The initial prototype was developed with Claude; the current hosted version was refined with Codex, following the native app and updated design references. The functional iOS app was built in SwiftUI and is available through the TestFlight link above.

## Credits

- Icons: [Lucide](https://lucide.dev) (ISC licence), plus SF Symbols–style navigation icons in the prototype.
- Typography: the system font stack, using SF Pro on Apple devices.
- App icon: the supplied TripUp artwork.
- Restaurant details and photography in the current prototype: Google Maps / Google Places, with source links and photo attribution in place details.
- Cover photo: Alfama, Lisbon.
