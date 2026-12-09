# TransitAlert changelog

Every TransitAlert update since the first commit on 13 April 2026: 548 entries, up to version 1.103.489. The same notes are in the app at [transit-alert.com/changelog](https://transit-alert.com/changelog).

## Milestones

- **13 April 2026**: First commit.
- **22 September 2026**: Google Play developer account verified.
- **30 October 2026**: Android beta: the first app download (version 1.102).
- **3 November 2026**: Google Play accepts TransitAlert for production.
- **6 November 2026**: TransitAlert's Google Play listing gets its content rating and goes live.
- **7 November 2026**: Work on the iPhone app starts.
- **22 November 2026**: New Google Play listing and screenshots.
- **29 November 2026**: Apple developer account set up, ready for the App Store.
- **8 December 2026**: iPhone beta sent to Apple for TestFlight review.
- **9 December 2026**: iPhone beta open to testers on TestFlight, with notifications, widgets, the Live Activity and an Apple Watch app.

## Every week and month

| When | Updates |
| --- | --- |
| [8–14 December 2026](changelog/2026-12-08.md) | 18 |
| [1–7 December 2026](changelog/2026-12-01.md) | 106 |
| [22–30 November 2026](changelog/2026-11-22.md) | 220 |
| [15–21 November 2026](changelog/2026-11-15.md) | 65 |
| [8–14 November 2026](changelog/2026-11-08.md) | 42 |
| [1–7 November 2026](changelog/2026-11-01.md) | 34 |
| [October 2026](changelog/2026-10.md) | 23 |
| [September 2026](changelog/2026-09.md) | 9 |
| [July 2026](changelog/2026-07.md) | 3 |
| [June 2026](changelog/2026-06.md) | 6 |
| [May 2026](changelog/2026-05.md) | 15 |
| [April 2026](changelog/2026-04.md) | 7 |

## 8–14 December 2026

### v1.103.489 · On your locked bus, the trip says where to get off; your stops stand out on the map
<sub>9 December 2026</sub>

- Locked onto a bus and on it? Once it leaves the departure board, the trip card says "Get off at Confait Ct/Telford Dr". It no longer says the next bus is in 33 minutes or that your bus has gone.
- Bus and tram stops now sit above the journey line, and the stops where you get on and off are drawn larger in yellow.
- Your own location dot sits above the journey line.

### v1.103.488 · Shorter arriving alerts; no "you might miss this one" once you're at the stop
<sub>9 December 2026</sub>

- Arriving alerts fit on a lock screen: "🚌 839 in 4 min" then "Berwick Station · 8:42 pm", with the right icon for a bus, tram or train.
- Once you're at the stop for your next leg, the trip card no longer warns that you might miss the bus you locked, even as it pulls in.

### v1.103.487 · Your trip: no stations dropped early, the bus bay, and Plan a trip shows the trip you're on
<sub>9 December 2026</sub>

- The trip card no longer skips a station early. When the live feed jumped a stop ahead, it read "Between Hallam → Berwick" while the train hadn't reached Narre Warren yet. The train's GPS now decides.
- On a phone the trip card takes about half the screen at most, so your train stays in view above it.
- Open Plan a trip with a trip under way and it's at the top, with Show on map and End trip.
- A bus leg shows its interchange bay where the timetable says which one ("Berwick Station · Bay G").
- Already on your locked bus? No more "you might miss this one". If it left without you, it says you've missed it and shows the next one.
- During works where trains start and end at South Yarra, outbound Pakenham and Cranbourne trains show South Yarra as their start instead of Sunbury.

### v1.103.486 · iPhone Live Activity and Dynamic Island show your trip again; the journey card says when you're at a platform
<sub>9 December 2026</sub>

- A journey started in Plan a trip locked onto the train by PTV's run number, which the live feed never matches. So the Live Activity and Dynamic Island said "Live updates unavailable" for the whole trip, with no next station or stops left. It now follows the train you locked onto.
- While your train sits at a platform, the journey card says "Now at Caulfield · 4 stops to Berwick" instead of "Between" two stations. Moving, it adds how many stops to go.

### v1.103.485 · "Your train is arriving, 2 stops away", a follow-my-vehicle button, and more rider reports
<sub>9 December 2026</sub>

- On a journey or with Remind me set, you now get "Your Frankston train is arriving" about 3 minutes out, with how many stops away it is and the platform.
- On iPhone, the Live Activity moves to the next station as soon as your train passes one, even with the phone locked. It also shows how many stops are left.
- A new yellow button beside the GPS button follows the vehicle you're on: your journey's train, the one you're following, or the train or tram your GPS puts you on. The GPS button still shows where you are, so on foot it works as before.
- Ride stamps now need you to be moving with the vehicle, so you can't stamp a train from the platform before you get on.
- More things to report on board, in clear groups: skipping stops, standing room only, broken seats or windows, Myki readers not working, medical emergencies, no announcements, lifts out of order, and Authorised Officers checking tickets, getting on or helping passengers. Always travel with a valid ticket: top up before you go and ask staff if you're unsure.
- Sharing a journey once you're on board now sends a link that follows your actual train, tram or bus live.
- The X'Trapolis destination sign spells the words out ("FLINDERS STREET VIA LOOP") and scrolls them, like the real sign. Thanks Lachlan for the draft.

### v1.103.484 · Delays: the whole network at a glance
<sub>9 December 2026</sub>

- Delays right now opens with every mode side by side (trains, trams, buses, V/Line, each with how many are within 5 minutes of the timetable) and the five most delayed lines and routes across all of them. Tap one to jump to its list.

### v1.103.483 · Late buses stay on the board until they reach your stop; followed buses stay on the road
<sub>9 December 2026</sub>

- A late bus no longer disappears from the board once its timetable time passes. If its live GPS shows it hasn't reached your stop yet, it stays listed as "Running late · still on its way, about 600 m away".
- Trams and buses with no live time yet stayed on the board for only 90 seconds after their timetable time. They now stay as long as they could still be coming (10 minutes), matching the rest of the app.
- Following a bus or tram, its route line used to be cut at the nearest corner of the road, which on long straight roads could be hundreds of metres away. It then drew a straight line through houses to the bus. It's now cut at the bus's spot on the road.

### v1.103.482 · Up and down tracks for the Sandringham, Werribee and Williamstown line at Southern Cross; every line on Delays
<sub>9 December 2026</sub>

- Live map: through Southern Cross the pink line's up and down tracks sat on top of each other on one track. They now run side by side on the two Through Suburban tracks, with Frankston beside them.
- Delays right now: every row has its line's colour, and the Trains and V/Line tabs list every line, with the quiet ones at the bottom as "No live trains" instead of missing.

### v1.103.481 · Alerts look like real phone notifications, even with the app open; a calmer Plan a trip
<sub>9 December 2026</sub>

- In the iPhone and Android apps, an alert that arrives while TransitAlert is open now shows as a normal phone notification (it was a plain grey pop-up). Tap it to open what it's about.
- "Send me a test notification" now sends it after 10 seconds, so you can lock your phone and see it arrive the way real alerts do.
- Plan a trip: the options are quieter and easier to read. Plain labels ("Travel by", "Avoid riding through", "Which train", "Metro or V/Line"), no outlined pills or ON/OFF badges, and the option you've picked is filled in with a tick.

### v1.103.480 · A bus waiting at your stop no longer flips to "already passed"
<sub>9 December 2026</sub>

- Following a bus, tram or train, a late one sitting near your stop could flip between "This bus has already passed" and "At your stop now" as its GPS position wandered (a 630 at Begonia Rd/Gardenvale Rd). It now only says passed once it has moved on towards the next stop.

### v1.103.479 · Notifications one tap away; the Werribee, Williamstown and Sandringham line joined up at Southern Cross
<sub>9 December 2026</sub>

- Notifications now have their own entry in the menu, next to Settings, and open straight to the notification settings.
- When notifications are off, a big "Turn on notifications" button sits at the top of them. If the iPhone is blocking them, a button opens TransitAlert's page in iPhone Settings.
- With notifications on, "Send me a test notification" sends one to your phone straight away, so you can check they arrive with the app closed.
- The pink Werribee, Williamstown and Sandringham line had a 40 m gap in the middle of Southern Cross. It now runs unbroken along the platform.
- Get the app: big buttons for the Android app on Google Play and the iPhone app beta on TestFlight. The Android app file for phones without Play is rebuilt from the current app (it was months old).

### v1.103.478 · Metro lines run through Southern Cross's real platforms; iPhone notifications switched on
<sub>9 December 2026</sub>

- Through Southern Cross the Metro lines curved across the station, up to 90 m from the real tracks, so trains on platforms 9 to 14 sat beside the lines. Each line now runs straight along its own real track (the Through Suburban tracks and the three City Loop tracks), in the same order as the track diagram, and joins the diagram again either side of the station.
- Notifications in the iPhone app can now be turned on. The server was missing Apple's notification key, which gave "App notifications aren't set up on the server yet".

### v1.103.477 · Trains stay on the line through the city; no install card in the app
<sub>9 December 2026</sub>

- In the city the train lines follow the track diagram's lanes, which can sit a little way from the track the trains' GPS follows. Trains just past that distance were left at their raw position and slid across corners. They now stay on their line, and Mernda trains use the Clifton Hill line's lanes through the Loop, which they share.
- The iPhone and Android apps no longer show the "Use TransitAlert like an app: Add to Home Screen" card. It's only for Safari.

### v1.103.476 · Metro tracks at Southern Cross back on the track diagram
<sub>9 December 2026</sub>

- 1.103.475 moved the Metro lines at Southern Cross towards the surveyed tracks, but that bent them out of line and made them hard to follow. They're back on the city track diagram's lanes, one per group of lines, the same as the Track map. The country platform tracks and the phone menu from 1.103.475 stay.

### v1.103.475 · Southern Cross platform tracks joined up, and a tidier phone menu
<sub>9 December 2026</sub>

- The ten country platform tracks now join the V/Line lines they fan out from, instead of starting in mid-air.
- On phones the menu is now a floating panel clear of the status bar, notch or Dynamic Island and the home bar, a little narrower, with rounded corners. Everything in it is the same, and it still scrolls to the bottom.

### v1.103.474 · The Overland on the boards, every country platform at Southern Cross
<sub>9 December 2026</sub>

- The Overland, Journey Beyond's Melbourne–Adelaide train, now shows on the boards at Southern Cross, North Shore (Geelong), Ararat, Stawell, Horsham, Dimboola and Nhill, as a regional train rather than V/Line. It runs four days a week: to Adelaide on Mondays and Fridays, to Melbourne on Thursdays and Sundays. The times come from Journey Beyond's published timetable, with no live tracking. Book with Journey Beyond: myki isn't accepted.
- Dimboola and Nhill only have coach stops in PTV's data, so the Overland is listed on the coach stop's board, with a note that it boards at the station. The coaches to Ararat for train connections still show beside it.
- At Southern Cross the map now draws all ten terminating tracks at the country platforms (1–8) to their buffer stops, instead of one line that stopped short.
- The heritage page lists Steamrail's next trips: Tocumwal Trekker (23 January), Diesel Rail & Sail (21 February), Diesel Eureka Express (6 March) and the Bendigo Easter Festival train (28 March).

### v1.103.473 · A clearer next step when no reset email arrives
<sub>9 December 2026</sub>

- After asking for a password reset, the page now says what to do if nothing turns up: try the email you signed up with, or create an account. It still never says whether an email has an account, so nobody can use it to find out.

### v1.103.472 · The iPhone app keeps clear of the Dynamic Island
<sub>9 December 2026</sub>

- In the iPhone app, pages and menus no longer run under the Dynamic Island, the notch or the home bar. The map already made room for them; now every page does.

Older updates: pick one above, or go straight to [1–7 December 2026](changelog/2026-12-01.md).
