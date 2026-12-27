# Developer notes: Phase 2 (advanced features)

Scope from the PRD (section 13): extended visitor statistics, occupancy and activity heatmaps where reliable, permanent Story Highlights, advanced story analytics, national rankings, detailed Business Score breakdown, challenges and customer retention, employee management.

## What this repo contains
- `screens/`: 45 new business screens (rows 30 to 32) and the admin screens for Phase 2 controls (scan checks, highlights, challenges, awards, Germany-wide ranking, data and privacy).
- `updated-phase-1-screens/`: 12 Phase 1 screens that got new entry points (links only).
- See `SCREENS.md` and `CLIENT_REQUIREMENTS.md`.

## Requirement to screen map
| PRD item | Design |
|---|---|
| Extended statistics | Year view, weekdays, new vs returning, cohorts, audience groups, reports (export, schedule) |
| Occupancy and activity heatmaps | Activity map, estimated occupancy with a setup screen (capacity), a "not enough data" state, busy times on the public page |
| Story Highlights | Create, pick stories, edit, done; admin review |
| Advanced story analytics | Story results, best stories, replies |
| National ranking | Germany-wide ranking, rank history, awards and sharing an award |
| Business Score breakdown | Score parts and benchmarks |
| Challenges and retention | Create challenge (setup, reward, done), results, end; retention and regular-customer levels |
| Employee management | Employees, permissions, activity, scan log, shifts, disabling an account, printable check-in QR poster |

## Rules to implement
- Occupancy: show only with a capacity set by the business and enough verified check-ins (default 30 a month). Show the "not enough data" state otherwise. Label it an estimate.
- Activity map: needs enough check-ins (default 50 a month), aggregated by weekday and hour only.
- Employees only scan and redeem. They never see statistics. Managers can manage employees' permissions as set by the Owner.
- Challenges are reviewed by admin (reward fair and real, paid in Conactivy points, not cash).
- Highlights are reviewed by admin before they appear on a business page.
- Monthly awards (best per category) are drafted from the score and published by an admin after a fraud check.

## Decisions already made (confirmed with the client's contact)
- **Mobile app only for now.** The business side lives in the same app as a business mode. Business bottom navigation: Home, Stats, + Create, Ranking, More. The admin dashboard is a web page for our team.
- **One point system for businesses: Reward Points.** They replace the old stamp cards. One verified QR check-in earns 1 point, once a day per business (configurable). **XP** is separate, only for guest levels, and is never shown to businesses and never redeemable.
- **Reward wizard:** templates first (percentage, fixed amount, free product, 2 for 1, event access, challenge, special promotion), with "More options" for limits, dates and terms.
- **A visit is a verified visit.** Only a QR check-in counts as a physical visit. Profile views, map taps and story views are digital interactions and are always shown separately. Never label them "visits".
- **Occupancy** is shown only when the business has set a capacity and there are enough check-ins. Otherwise use the words "check-in activity" or "activity indicators".
- **Privacy:** businesses only see aggregated numbers. No names, no private location history. Favorites are shown as a count only. Statistics for groups smaller than 10 people are hidden.
- **Business Score (0 to 100)** uses the client's weights: visitor activity 25%, user interactions 25%, ratings 20%, events and promotions 15%, customer retention 15%. Normalised for business size, recency-weighted, shows "Insufficient data" when there is too little. **Paid promotions, Heatwaves and ads never change the organic score or rank.**
- **Roles in the business app:** Owner / Admin, Manager, Employee, as in the PRD. Admin dashboard roles (our proposal): Owner, Support, Finance, Moderator.
- **Style:** dark theme, violet accent, glass cards, no unnecessary shadows. Fonts: Bricolage Grotesque (headings) and Instrument Sans (text). English only for now.

## Suggested numbers (ours, to confirm with the client)
| Item | Value |
|---|---|
| Packages | Basic 120 EUR, Pro 250 EUR (matches the client's 250 EUR idea), Business 590 EUR, per month |
| Free trial | 14 days |
| Heatwave | 10 EUR per hour (client example: 50 EUR for 5 hours) |
| Sponsored ads | about 12 EUR per 1,000 people reached, smallest budget 20 EUR |
| VAT | 19% |
| Smallest group shown in statistics | 10 people |
| Check-ins needed before occupancy / activity map shows | 30 / 50 a month |
| History needed before forecasts show | 60 days |

All names, numbers and photos in the designs are sample content.

## Backend notes
- **QR check-in:** use a signed, rotating or per-venue token and validate on the server. Rules we designed for: one scan per guest per business per day, scans only while open, guest near the venue, and flag many scans in a short time. Flagged scans are held until the admin decides (see "Scan checks" in the dashboard).
- **Reward redemption QR:** unique and single-use, expires, validated on the server. Prevent reuse, screenshots, expired codes and duplicate transactions.
- **Payments:** the designs show card and PayPal. Package changes are charged fairly (only the difference for the rest of the month). Failed payments are retried 3 times, then the service pauses.
- **Audit log:** every admin action (who, what, target, detail) must be stored and can't be edited.
- **GDPR:** opt-in location, data minimisation, deletion and export requests answered within 30 days, retention policy to be defined with the client.

## Open questions for the client
1. How exactly are physical visits verified at launch (QR only, or also another method)?
2. Business Score: the formula details and the anti-manipulation rules need a final review.
3. Which payment provider? Card and PayPal are shown in the designs.
4. Google Business Profile: should reviews and posts be synced? (asked in the first brief)
5. Data retention periods.
6. Launch city and scale: Frankfurt first, then Germany.
