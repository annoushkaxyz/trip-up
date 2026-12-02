# TripUp

**Plan trips together, decide fast, and split the bill fairly.**
Product design task for Bending Spoons (round 3) · Anna Nedospasova · December 2026

| | |
|---|---|
| **Live prototype** | https://annoushkaxyz.github.io/trip-app/ |
| **Figma** (user flows, wireframes, hi-fi screens, competitors, decisions) | [TripUp – Anna Nedospasova](https://www.figma.com/design/szCs0QaS8mC0JIOzyn9SkY/TripUp-%7C-Anna-Nedospasova?node-id=1-2944) |
| **Code** | this repository (`index.html` is the whole prototype) |

Open the prototype on a **computer** to see Ari's phone next to a demo panel (friends' phones, scenario checklist, shortcuts). Open it on a **phone** and it runs full screen as the app.

![Desktop view of the prototype](docs/prototype/desktop.png)

---

## The scenario

It's the last evening of a four-day trip to Lisbon. Ari, Cheryl, Yoko and Nic have spent the trip together. Tonight their friend Ren joins them for dinner only.

The group needs to:
1. **decide where to eat**, quickly, with everyone's say, and
2. **split the dinner bill fairly.** Ren and Nic don't drink, so they shouldn't pay for the wine.

Then the whole trip's costs should be settled with as few payments as possible.

## Try it in two minutes

Follow these steps as Ari. They match the wireframes in Figma one to one.

| # | Step | In the prototype |
|---|---|---|
| 1 | Open Home with Ari's trips | Lisbon trip is "Happening now" |
| 2 | Tap into the current trip | Trip page: people, expenses, quick actions, today's activities |
| 3 | Add Ren for the final dinner only | **Invite** → "Some plans" → Dinner → **Add Ren** |
| 4 | Pick a poll type | **Poll** → "Where to eat" |
| 5 | Create a poll with three restaurants | Options, closing rule, **Create poll** |
| 6 | Watch the leader update live | Vote. Friends vote over the next few seconds, the crown moves, the poll closes when everyone has voted, and the winner lands in tonight's plan |
| 7 | Split the bill, wine without Nic and Ren | Dinner row → **Split** → Scan the receipt → tap Nic and Ren off the wine → **Save the bill** |
| 8 | Balances update with smart settle | Who owes whom in the fewest payments → **Settle** with MB Way, bank transfer, Revolut or cash |
| 9 | Everything is squared up | Once you pay, the others pay too and the confirmation appears |

On a computer, the **Jump to** shortcuts in the side panel go straight to "Poll just created", "Dinner decided" or "Bill saved".

## Deliverables

| Deliverable | Where |
|---|---|
| User flows and wireframes (9 screens) | Figma → *User flows*, *Wireframes* |
| High-fidelity screens | Figma → *High-fidelity screens*, also in [`docs/hifi`](docs/hifi) |
| Interactive prototype | This repo, live at the link above |
| Competitor research | Figma → *Competitors* (Lambus, Airbnb, Splitwise, Tricount, Pezzo, BananaSplit, WhatsApp, Telegram) |
| Decisions | Figma → *Decisions and comments*, summarised below |

### High-fidelity screens

| Home | Live poll | Option details | Split the bill |
|---|---|---|---|
| ![](docs/hifi/home.png) | ![](docs/hifi/live-poll.png) | ![](docs/hifi/option-details.png) | ![](docs/hifi/split-the-bill.png) |

### The same moments in the prototype

| Home | Trip | Live poll | Option details | Split the bill |
|---|---|---|---|---|
| ![](docs/prototype/01-home.png) | ![](docs/prototype/02-trip.png) | ![](docs/prototype/03-live-poll.png) | ![](docs/prototype/04-option-details.png) | ![](docs/prototype/05-split-the-bill.png) |

| Balances | + menu | Wishlist | Expenses | Profile |
|---|---|---|---|---|
| ![](docs/prototype/06-balances.png) | ![](docs/prototype/07-add-menu.png) | ![](docs/prototype/08-wishlist.png) | ![](docs/prototype/09-expenses.png) | ![](docs/prototype/10-profile.png) |

## Key decisions

**Deciding where to eat**
- **A poll built for places, not text.** Each option shows a photo, rating, price range and travel time, so people vote on the place, not the name. Tapping the photo opens more photos and a Vote button without leaving the poll.
- **Live, social feedback.** Faces show who voted for what, the bar moves as votes arrive, and a crown marks the leader. The checkmark always means *your* vote, so "my choice" and "winning" never get confused.
- **The poll closes itself.** When everyone has voted, the winner is added to tonight's plan automatically. There's no separate "close and copy into the calendar" step.
- **Vote without opening the app.** A long press on the notification shows the three places as actions. A Live Activity keeps the score on the Lock Screen and in the Dynamic Island. Both are on Nic's phone in the demo panel and Ari's Dynamic Island.

**Splitting the bill**
- **Scan first, type second.** Ari has the receipt, so scanning it is the main path. Manual entry is always one tap away, and the receipt stays attached for everyone to check.
- **Faces instead of checkboxes.** Each item shows who shares it as avatars. Tap a face to leave someone out. A share bar in their colours and per-person totals update immediately.
- **People keep their colour everywhere:** avatars, votes, bill shares and totals.
- **Smart settle.** Debts across the whole trip are simplified, so five people need four payments instead of a tangle of small transfers.

**Guests and the group**
- **Ren can join a single plan.** He only shares the costs of the plans he joins (dinner), not the Airbnb or the car.
- **Ren doesn't need the app.** The brief doesn't say whether he has it, so both cases are designed. Switch "Does Ren have TripUp?" to "No, a link" to see his second phone: a WhatsApp link, a web page to vote, then "Your share €25.20" and paying Nic, all in the browser.

**Visual design**
- Native iOS: SF Pro, Apple's text styles, 44 pt touch targets, inset grouped lists, glass navigation (Liquid Glass) over solid content cards.
- Soft pastels used for people and emoji tiles, with black for primary actions. Light mode only.

## Assumptions

- The story takes place on **Tuesday 24 November 2026**, the last day of a 21–24 November trip. Amounts are in euros.
- Ari paid for dinner and has the paper receipt.
- Ren may or may not have the app; both cases are designed.
- Restaurant names are real Lisbon places, but no details are invented about them (no reviews, hours or dishes). Photos are placeholders.

## What's real and what's simulated

**Real in the prototype:** all interactions and navigation, poll logic (votes, ties, auto-close), the bill split and its maths, balances, debt simplification, settling up, adding expenses, places, plans and activities, and the Wishlist, Expenses and Profile tabs.

**Simulated:** friends' votes and payments (scripted, or tap as them in the demo panel), the receipt scan, Google Maps data, notifications and Live Activities (shown in the demo panel and on Ari's phone), and payment providers. Nothing is sent, charged or stored. Reloading the page restarts the demo.

## Running it

It's a single HTML file with no build step.

```bash
git clone https://github.com/annoushkaxyz/trip-app.git
cd trip-app
open index.html        # or: python3 -m http.server and visit localhost:8000
```

It needs an internet connection the first time to load React from a CDN.

**Files**
- `index.html`: the prototype (React 18 + htm, no build).
- `lisbon.jpg`: the trip cover photo.
- `docs/hifi/`: the high-fidelity screens from Figma.
- `docs/prototype/`: screenshots of the prototype.

## How it was made

- **Research, user flows, wireframes, high-fidelity screens and design decisions:** by me, in Figma.
- **Prototype code:** written with Claude (Anthropic), working from my wireframes, hi-fi screens and direction. The prototype also borrows structure from my own iOS group-travel app (SwiftUI), which I built and use with friends.

## Credits

- Icons: [Lucide](https://lucide.dev) (ISC licence), plus SF Symbols–style tab icons drawn for this prototype. The real app would use Apple's SF Symbols.
- Typeface: SF Pro, via the system font on Apple devices.
- Cover photo: Alfama, Lisbon.
