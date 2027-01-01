# Plan: trip planner

Status: approved 2026-12-31. Nothing is built yet.

## Goal

Plan a trip in three steps: first decide which attractions are worth visiting and
mark them on a map, along with a few must-eat places, then build a day-by-day
itinerary around those, then find good local food near each day's stops for the
remaining meals. Plan on a computer, use it on a phone during the
trip, and share it with travel companions.

## Step 1: Choose attractions and must-eats

1. Create a trip: destination, dates, number of travelers, interests, pace, budget.
2. AI suggests attractions only, not places to eat. The user can also search for and
   add their own.
3. Each place has a card with:
   - Pictures
   - Reasons to visit, tied to the user's interests, and any reason to skip it
   - Typical visit length, opening hours and estimated cost, where known
4. The user marks each place Must go, Maybe or Skip.
5. Must go and Maybe places appear on the map in different colors. Selecting a
   card highlights its pin, and selecting a pin opens its card.
6. After the attractions, the user can add a short list of must-eats: top places worth
   planning a day around. They can search for one by name or pick from the local
   dishes AI suggests, which Google Maps matches to real places. Must-eats have their
   own color on the map.

## Step 2: Build the itinerary

1. The user confirms the chosen places, where they are staying, and when each day
   starts and ends.
2. The app drafts the days using:
   - Distance: places near each other go on the same day
   - Travel time and convenience: walking, transit or driving, avoiding backtracking
   - Visit length, with open gaps left for meals and breaks
   - Opening hours and days
   - The chosen pace
3. Must go attractions and must-eats are scheduled first, with each must-eat in a
   mealtime when it is open. Maybe places fill the gaps. Anything
   that does not fit is listed with the reason, never silently dropped.
4. Each day shows its timeline, its route on the map, travel time between stops,
   costs, and a short explanation of why it is arranged that way.
5. The user can reorder, move, lock or remove stops. Travel times update, and a
   redraft leaves locked stops alone.
6. Going back to step 1 to change places does not discard edits. The app shows what
   would change and asks first.

## Step 3: Fill in the other meals

1. Once the itinerary is set, the user fills the remaining meal gaps, one meal at a time or
   a whole day at once.
2. AI suggests local dishes and specialties worth trying at the destination, using
   the free sources.
3. Google Maps finds places that serve them close to the stops before and after the
   meal, and open at that time. Cards show Google's own pictures, rating and price.
4. The user picks one, and travel times update. Attractions and must-eats never
   move to fit these meals unless the user asks.

## What does which job

- AI: suggests attractions, writes the reasons to visit, explains the day's
  arrangement, suggests local dishes.
- Free sources (Wikimedia): pictures and facts for tourist attractions.
- Map service (Google): restaurants, small places, anything the free sources lack,
  distances and travel times.
- App code: groups places into days and checks timings, so the result can be tested
  and does not depend on AI guessing distances.

## Data

- Trip: title, destination, time zone, dates, currency, travelers, preferences,
  where they are staying
- Place: name, address, coordinates, map service ID, pictures with credits, reasons,
  visit length, opening hours, estimated cost, kind (attraction or food),
  choice (must go, maybe or skip; a must-eat is food marked must go)
- Day: date, start and end time, notes
- Stop: day, place, order, start time, duration, locked, notes
- Booking: stop, confirmation number, link
- Member: trip, person, role (owner, editor or viewer)

## Build order

| Stage | What it delivers | How it is checked |
| --- | --- | --- |
| 1. Choose attractions | Attraction cards with pictures and reasons, must-eats, choices, map | Choices survive a restart; every suggestion matches a real place in Wikimedia or the map service |
| 2. Build itinerary | Drafted days from chosen places, travel times, editing | Tests for grouping, opening hours, must-eats at mealtimes, locked stops and places that do not fit |
| 3. Other meals | Local dishes, nearby places for each meal gap | Suggestions are open at the meal time and near the stops; attractions and must-eats stay put |
| 4. Trip details | Bookings, notes and trip cost total | Totals are tested |
| 5. Share and go online | Invites, roles, phone access | A person who is not invited cannot open a trip; viewers cannot edit |

Every stage is designed for both computer and phone screens. Until stage 5, the app
runs only on the owner's computer.

### First version of stage 1

Built with sample places and a fake AI adapter, so it needs no accounts or keys:

- Browse attraction cards with pictures and reasons to visit
- Mark each one Must go, Maybe or Skip
- Add must-eats as a separate short list

The real Google map, saved trips and live AI suggestions follow, once the Neon, Google
Maps and Claude accounts are set up.

## Risks

- AI can invent places. Only show suggestions that are found in Wikimedia or the
  map service.
- Hours, prices and visit lengths can be wrong or missing. Label estimates, show
  when something is unknown, and tell users to confirm details.
- Pictures have usage rules. Use a source that permits display in the app, show the
  required credits, and follow its limits on storing copies.
- Booking details are private. Protect them on the server, and do not send
  confirmation numbers to the AI.
- AI, maps, pictures and hosting may cost money. Check current prices and set
  spending limits before signing up for any of them.
- Phone signal can be poor while traveling. Offline access is not in this version.

## Not in this version

Making bookings, payments, offline mode, splitting costs, public trips, companions
voting on places.

## Open decisions

1. Map and picture sources. Decided in
   `docs/decisions/0002-map-and-picture-service.md`.
2. Database and AI provider. Decided in `docs/decisions/0003-database.md` and
   `docs/decisions/0004-ai-provider.md`. Hosting can wait until stage 5.
3. How companions get in, needed by stage 5. Recommended: email sign-in for invited
   people only, because trips hold booking details. The alternative is a private
   link per trip, which is simpler, but anyone who gets the link can open the trip.
