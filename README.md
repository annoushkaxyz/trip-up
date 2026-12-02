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

## About

TripUp is a group-travel app. This prototype covers the brief's scenario end to end (the last evening in Lisbon: choosing dinner with a poll, then splitting the bill and settling up) and the rest of the app around it.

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

The brief describes *what* happens. These are the choices about *how*, and why.

1. **Poll options are places, not text.** In WhatsApp or Telegram an option is just a name, so the real discussion happens in the chat around it. Each option shows a photo, rating, price and walking time, and tapping it opens more photos with a Vote button. Options can come from places the group already saved in the Wishlist, or from a pasted Maps link.
2. **"My vote" and "winning" are separate signals.** The checkmark only ever means your vote, a crown marks the leader, and faces show who voted for what.
3. **The organiser chooses how a poll ends:** when everyone has voted (default), in 30 minutes, or at a set time, so one missing person doesn't hold up dinner. People who haven't voted can be nudged, and a tie goes to the organiser instead of a re-vote.
4. **Voting without opening the app.** Long-press the notification to vote, and a Live Activity shows the score on the Lock Screen and in the Dynamic Island.
5. **Guests belong to plans, not trips.** Ren joins Dinner only, so he never shares the Airbnb or the car. A new friend is unlikely to install an app for one dinner, so there's also a no-app path: a link opens a web page where he votes, sees his share and pays.
6. **The receipt is the source of truth.** Scanning is the default because Ari is holding it, and manual entry is one tap away. The split is per item: each line shows who shares it as faces, and you tap a face to take someone out. Splitwise and Tricount make you type unequal amounts per person, which means doing the maths yourself. The receipt stays attached so anyone can check it.
7. **One colour per person, everywhere:** avatars, votes, bill shares and balances.
8. **Pay with what people already use.** The app never holds money. Each transfer opens MB Way, Revolut or a bank transfer with the amount filled in, using the payment details the payee set in their profile.
9. **Native iOS.** SF Pro, Apple's text styles and components, with glass only on navigation and controls. The personality comes from the person colours, emoji and trip photos.
10. **Beyond the scenario:** the Wishlist (saved places that feed polls), a + menu for adding anything from anywhere, an Activity page, Expenses across all trips, and a Profile with payment details.

## What I'd test next

- Do people check scanned items, or trust them blindly?
- Is "when everyone has voted" the right default, or does a time limit work better mid-trip?
- Do guests who arrive by link actually pay?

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
