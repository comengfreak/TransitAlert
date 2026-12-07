# TransitAlert changelog

Every TransitAlert update since the first commit on 13 April 2026: 530 entries, up to version 1.103.471. The same notes are in the app at [transit-alert.com/changelog](https://transit-alert.com/changelog).

## Every week and month

| When | Updates |
| --- | --- |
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

## 1–7 December 2026

### v1.103.471 · Geelong and Shepparton bus notices stay with their riders
<sub>7 December 2026</sub>

- "All bus routes" in your alert settings means Melbourne's buses, and now says so. This morning a Geelong route 23 diversion and a Shepparton stop closure were aimed at everyone on the default settings. A town's bus notices now go only to riders who picked that route.
- V/Line's times read the way you'd say them: "the 9:40am Southern Cross to Traralgon", not "09:40am".

### v1.103.470 · Easier-to-read notice link on the coach card
<sub>7 December 2026</sub>

- On Plan a trip's replacement bus and coach cards, the "PTV's notice" link was the browser's default blue on a dark amber card, hard to read. It now matches the card, underlined in amber.

### v1.103.469 · Alerts reach the right riders and finish their sentences
<sub>7 December 2026</sub>

- Some PTV notices come with no route attached, like "Due to heavy traffic, Route 477 services are experiencing delays". They went to everyone following network-wide notices, titled "Network". They now go to the route or V/Line line the notice names, under its name.
- Alerts no longer stop mid-sentence at "Select services may…". They show whole sentences, and Metro's stock lines are shorter: "Some trains may start or end part-way", "Trains may wait at stations or between them".
- Bus diversions read "buses are diverting and won't stop at …" instead of PTV's "services is doing a diversion and will not servicing stops".
- The 40-minute reminder for City Loop changes says "No City Loop in 40 min", not "Works start".
- The service panel no longer risks saying "line line" after a train line's name.

### v1.103.468 · Cancellation alerts name the train
<sub>7 December 2026</sub>

- A cancelled train's alert now says which one: "Frankston line: 9:37am from Frankston cancelled", not "Frankston line: service cancelled". On a busy morning, three alerts with the same title looked like one alert sent three times.

### v1.103.467 · Alerts say what actually happened
<sub>7 December 2026</sub>

- Last night, Craigieburn line riders were told "service cancelled" twice when trains were running up to 15 minutes late after debris got caught in the overhead wires. Metro's live notices that start with "Delays up to" are now pushed as delays.
- Ambulance and other emergency calls are pushed as an "emergency services request", not a "police request".
- V/Line alerts and reminders say "coaches replace trains" when it's coaches.

### v1.103.466 · Frankston line no longer says buses replace trains while trains run
<sub>7 December 2026</sub>

- A PTV note at Mordialloc says where replacement buses will leave from during works on 8 to 16 December. The app took it as buses replacing trains now, so Disruptions showed the Frankston line as "Buses replace trains" all day today while trains ran normally. Notes about where replacement buses board are now station changes. The works themselves still show on their own dates.

### v1.103.465 · Guessed addresses go straight to the right page
<sub>7 December 2026</sub>

- transit-alert.com/disruptions, /plan, /departures and /map now send you straight to the right page. The page already got you there, but the server first said "not found", so shared links could show up as broken in previews and search.
- On Disruptions, the Frankston line's group is headed "Frankston group", so it no longer reads "Frankston, Works, Frankston, Works".

### v1.103.464 · Disruptions say what changes tonight, and V/Line coaches are coaches
<sub>7 December 2026</sub>

- Lines with works starting later today now say what starts, in PTV's words: "Buses replace trains from 8:45pm" or "No City Loop trains from 9pm", instead of just "Changes from 9pm".
- V/Line lines with coaches replacing trains now say "Coaches replace trains", not "Buses replace trains", and the notice is headed "Replacement coaches", so you look for a coach.
- Plan a trip no longer says coach times are in PTV's notice, as they often aren't. It points you to the notice or V/Line on 1800 800 007.
- Notices saying trains may "terminate/originate at intermediate stations" add a plain line: some trains won't run the whole line, so check the screens before you board.

### v1.103.463 · Works with a break in the middle stop showing during the break
<sub>7 December 2026</sub>

- Some notices skip days, like the Ballarat line coaches "from Monday 30 November to Sunday 6 December and on Thursday 17 December and Friday 18 December". The app used to treat that as every day from 30 November to 18 December, so it said coaches replaced trains this week when trains were running. Now it only counts the dates the notice lists.

### v1.103.462 · V/Line coach works show up in your trip
<sub>7 December 2026</sub>

- When coaches replace V/Line trains on your line, Plan a trip now says so at the top, with PTV's notice. During this week's Ballarat line works, Southern Cross to Ballarat said only "No direct V/Line service found", as if nothing ran.

### v1.103.461 · Replacement buses start where the trains stop
<sub>7 December 2026</sub>

- During works like tonight's Hurstbridge and Mernda line buses (Parliament to Macleod and Reservoir), a trip that would reach the works part-way, such as Flinders Street to Jolimont, now takes the bus from the stop before. It no longer tells you to ride a train to a station inside the works.

### v1.103.460 · Tap any train near you
<sub>7 December 2026</sub>

- Near me: tap a train or V/Line row (or your home station's) to see that service: live status, platform and every stop. Before, only tram and bus rows could be tapped.
- Plan a trip shows what's leaving near you before you pick where you're going, soonest first, if you've already let the app use your location. It never asks for it there.
- Replacement buses: when the first train is after the works, the train steps are headed "Or wait for the first train after the works", so the bus is clearly the plan for now. The bus step says to allow at least 20 extra minutes, the same as the tips.
- Train details say "To Hurstbridge · Hurstbridge line" instead of "Hurstbridge Hurstbridge", and "No live location yet" instead of "Not out on the network yet".
- Flinders Street's card no longer says Town Hall "works either way": they're linked underground but run different lines.

### v1.103.459 · Replacement buses show up in your trip
<sub>6 December 2026</sub>

- When buses replace trains on part of your trip, Plan a trip now lays it out step by step: train to Dandenong, replacement bus from Dandenong to Officer, and the train again if there's more. Before, it showed one train ride that wasn't running and left the buses in a notice.
- If the first train through is after the works finish (say 5:17 am), it says so, and still shows the bus for going sooner.
- New in Settings → Notifications: App updates. One "What's new" note a week, Saturday morning, never one per update. It's off until you turn it on.
- Release notes got a bit more fun: each update gets its own emoji and a conductor's call ("Fresh out of the depot", "Ding ding!").

### v1.103.458 · Clearer train, tram and station panels
<sub>6 December 2026</sub>

- Trains are named "the 9:00 pm from Flinders Street" instead of "the 9:00 pm Flinders Street service", which read like the destination.
- A train's current trip shows its live end time, the same as the arrival line under it.
- Tram and bus stop boards say "To" before each destination: "Departing Flagstaff Station" read like a tram leaving Flagstaff.
- A station's alert box no longer leads with works at other stations (Richmond's showed Mordialloc and car park closures). Those are folded under "notices about other stations on these lines".
- V/Line rows on station boards drop PTV's route name, which reads both ways and named towns the train doesn't reach, and only give the timetable time when the train is running late or early.
- Trams placed from Yarra Trams' predictions say whether they have steps.
- The badge next to a train's carriages says "planned set" rather than just "planned".

### v1.103.457 · Train, tram and board details agree with each other
<sub>6 December 2026</sub>

- A train's "min late" at the top now matches its stop list. A Mernda train read 4 min late above stops that all said 3 min late.
- "Arrives at Mernda at 10:00 pm" now gives the live time when there is one ("10:03 pm (timetable 10:00 pm)").
- A Sandringham train to Southern Cross was labelled "Alamein line" on station boards. Trains ending in the city no longer get another line's name.
- Tapping a tram with no GPS on a stop board opens the tram already on the map, instead of a second estimate somewhere else.
- Trams with no stop list now still say how late they are, and say once (not twice) that the stops aren't published.
- Plainer wording: "not the kind of tram the timetable listed" instead of a note about allocation and verification, and the warning box is headed "Heads up" rather than "Data quality".

### v1.103.456 · Guessed addresses go to the right page
<sub>6 December 2026</sub>

- transit-alert.com/departures, /disruptions, /plan and /map now open Departure boards, Disruptions, Plan a trip and the live map instead of "No such page".

### v1.103.455 · Trams from Yarra Trams' predictions say where they're due next
<sub>6 December 2026</sub>

- Tapping a tram placed from Yarra Trams' predictions now shows a stop it's due at and when ("Due at Egerton Rd/Dandenong Rd, stop 43 · 4 min").

### v1.103.454 · Trams PTV's feeds miss are back on the map
<sub>6 December 2026</sub>

- When a tram route has nothing in PTV's live feeds, its trams are now placed from Yarra Trams' own arrival predictions. On 6 December route 64 showed no trams while Yarra Trams listed three running. These trams are marked as estimated positions.
- The stop PTV calls Wells St/Park St now shows as Anzac Station/Park St, stop 64a, the name on Yarra Trams' stop displays.
- A trip's service changes put the most serious and most recent first. Notices that have been open for months with no end date go last and say how long they have been open.

### v1.103.453 · Trip times say what they count from
<sub>6 December 2026</sub>

- A trip's time now says what it counts from ("32 min from now, arriving 6:46 pm"). It includes the wait for the first train, so it used to look longer than the train ride.
- Service changes on a trip lead with the first one ("Mordialloc Station: Major changes until further notice and 4 more changes on your lines") instead of only a count.
- The "Fastest estimate" label is now "Quickest".

### v1.103.452 · Trip instructions give the time at every step
<sub>6 December 2026</sub>

- A train through the City Loop now gives the time at each Loop station: "It stops at Flinders Street first (6:19 pm), then goes round the City Loop: Southern Cross 6:22 pm, Flagstaff 6:24 pm and Melbourne Central 6:26 pm."
- Fixed: a train that goes to Flinders Street before the Loop was described as going round the Loop first, with its stations in the wrong order.
- Changing trains now says when you arrive and which train you're changing to: "Change trains at Richmond: you arrive 6:09 pm, and the Frankston line train towards Frankston leaves 6:12 pm from Platform 5."
- A train that ends partway gives its arrival time and the time and platform of the next train. Staying on the same train gives the arrival time.
- Express trains say how many stations they skip. The live time says how late the train is running, in minutes. The Metro and V/Line trip gives the V/Line's time at the Southern Cross change.

### v1.103.451 · Where to catch the replacement bus
<sub>6 December 2026</sub>

- Buses-replace-trains notices list each station in the section with its replacement bus stop: the stop number and bay where the timetable data has them, whether it's step-free, and a map link. These are the official replacement stops from the timetable's stop list.
- Fixed: a section ending at a two-word station ("between Dandenong and East Pakenham") wasn't recognised, so its notice had no Avoid box. It now shows which other lines you can use instead.

### v1.103.450 · Plan from or to any stop on the map
<sub>6 December 2026</sub>

- Tram and bus stops on the map now have Plan from here and Plan to here, and stations have Plan to here as well as Plan from here.
- Disruptions: an incident happening now shows when it was last updated ("updated 12 min ago"), so you can tell a fresh notice from an old one.

### v1.103.449 · Auckland boards say where the service is going
<sub>6 December 2026</sub>

- Beta: Auckland departure boards show the destination ("Pukekohe", "Swanson via Waitemata") instead of Auckland Transport's whole route code ("Newmarket 2 Anti Clockwise To Pukekohe 2 Via NKT 4, PPK 1").
- Beta: a map link to a place in Auckland or Wellington opens there, instead of jumping back to the middle of the city.

### v1.103.448 · Disruptions say which section and why
<sub>6 December 2026</sub>

- Metro works name the line and the section buses replace trains on ("Pakenham line: Buses replace trains between Dandenong and East Pakenham") and give the reason from Metro's live feed, such as construction work. The reason is under Why when you open the notice.
- Other notices show a reason too when Metro's or Yarra Trams' feed gives one, such as police activity or a technical problem. Notices without one don't show a reason.
- Fleet PIDS: the EDi Comeng orange screen scrolls long messages across, like the real one, instead of cutting them into pages. It still pages if your device asks for reduced motion.
- Fleet PIDS: the Siemens Nexas and Comeng screens no longer stretch across the whole window on a wide screen.
- The HCMT's outside destination sign has smooth lettering, like the real sign, instead of a dot grid.
- Ride Journal: a bare car number ("179M", "8108") now counts towards the fleet achievements.

### v1.103.447 · Sydney, Brisbane and Adelaide disruptions laid out like Melbourne's
<sub>6 December 2026</sub>

- Disruptions for Sydney & NSW, Brisbane & Gold Coast and Adelaide now open with a plain summary ("Buses replace trains on Blue Mountains, T5 Cumberland and T1 North Shore & Western"), a count of each kind of notice to tap and filter by, and the lines affected right now, before the full list.
- Brisbane and Adelaide list every train and tram line, with good service on the ones that have no notice. Sydney's feed doesn't list its lines, so Sydney shows the ones with notices and says so.
- Each notice says what kind it is and until when, in that city's own time, with its lines as coloured tags. Notices titled just "General update" show their first sentence instead.
- Adelaide's train and tram notices name their line ("Gawler line", "Glenelg tram") instead of a route code, and Brisbane's say "Gold Coast line" and "Sunshine Coast line".
- Melbourne's V/Line card lists each disrupted line and what's wrong with it in full-size text, and tapping it goes to the V/Line board. Before, it was a small grey list cut off after three, and tapping it did nothing you could see.
- Ride Journal achievements: 31 to earn from the journeys you log, from the City Loop (open since 1981) and the Metro Tunnel to chasing X'Trapolis 2.0, Siemens and HCMT sets, commuting all week, and Sydney Metro under the harbour or Perth's airport line.
- Station Passport: new history stamps for the City Loop stations, Flinders Street and Southern Cross, and the Metro Tunnel stations. Some achievement names were changed to be our own.
- Beta: Auckland and Wellington timetables on the map, from Auckland Transport and Metlink.

### v1.103.446 · Five more station screens
<sub>6 December 2026</sub>

- Which platform?: a tile for each place trains are going next, its platform number as big as the tile allows. For a concourse where people only need to know where to walk.
- Plain words: the next trains told in full sentences ("The next train goes to Frankston. It leaves from platform 3 at 12:20pm, in 4 minutes."), for anyone who finds boards hard to read.
- E-paper: a grey, still screen like an e-ink stop display, changing once a minute.
- Night (dim): dim amber on black, for a screen left on late at night.
- News ticker: the next train big, the ones after it scrolling along a yellow bar. It stays still if your device asks for reduced motion.
- On beta, Plain words said a train leaving now "leaves from platform 7 at 1:36pm, now". It says "It's leaving from platform 7 now."

### v1.103.445 · V/Line notices find their trains
<sub>6 December 2026</sub>

- On beta, Line status still said "No V/Line disruptions listed" at Southern Cross while coaches were replacing Ballarat line trains: the V/Line timetable names its lines differently from PTV's notices. They're matched up now.
- A screen reader on the departures board heard a train leaving now as "departs in Now". It says "departing now".

### v1.103.444 · Lift notices on station screens
<sub>6 December 2026</sub>

- When PTV lists a lift, ramp or step-free access notice for a station, a blue band along the bottom of its platform display says so, on every look.
- Line status now shows V/Line notices too, for the V/Line lines calling at the station or naming it. Trains and service updates lists them as well.
- Screen readers hear each row of the departures, arrivals and teletext boards as one sentence (time, destination, pattern, platform, how it's running), not cell by cell.
- The carousel holds still while you're pointing at or reading it, and stays on one view if your device asks for reduced motion.
- A notice for Ringwood East no longer shows at Ringwood: notices now match the station's whole name.
- The privacy policy now covers the platform display: no account, no location, and your choice of look kept in the page address and your browser.

### v1.103.443 · A shorter look menu
<sub>6 December 2026</sub>

- With 26 looks, the platform display's look menu now lists eight first (platform, concourse cards, concourse board, departures board, line diagram, portrait, high contrast, service updates) and the one showing now; "More looks…" opens the rest.
- The platform display itself could still sign a Metro Tunnel train "City (Metro Tunnel)". It says Town Hall there too, until the train it carries on as is known.

### v1.103.442 · Four more station screens
<sub>6 December 2026</sub>

- Carousel: a screen for a TV left on all day, showing the concourse board, line diagram, service updates and next hour timeline in turn, 15 seconds each.
- Arrivals board: trains coming in, where each is from, how it's running, and whether it ends here or where it goes next.
- Line status: a tile per line group with PTV's worst current notice for it (or that none is listed) and its next two trains.
- Teletext: the next trains as an old TV text page, in blocky capitals and eight colours.

### v1.103.441 · Five more station screens
<sub>6 December 2026</sub>

- High contrast: yellow on black, very large and bold, for low vision or reading from far away.
- Next hour timeline: every train in the next 60 minutes on a time axis, a row per line group, so gaps in the service show at a glance.
- Trains and service updates: the next trains beside PTV's current notices for the station's lines (and the station itself), worst first.
- Countdown ring: the next train's minutes in a ring that empties over its last 20 minutes.
- Pocket screen: a small square with the next two trains, for a little second screen or an old phone.

### v1.103.440 · No more "City (Metro Tunnel)"
<sub>6 December 2026</sub>

- PTV ends Metro Tunnel runs underground and signs them "City (Metro Tunnel)". Boards and screens now show the train it carries on as (Sunbury, Pakenham and so on), and when that can't be found yet, Town Hall, as Metro's own screens would, instead of "City (Metro Tunnel)" or "Metro Tunnel service".

### v1.103.439 · Three more station screens
<sub>6 December 2026</sub>

- Portrait screen: for a tablet or TV on its side, the next train big, its stops down one tall column with interchange circles, then the three after.
- Station clock: a round clock face with a sweeping second hand, the next four trains beside it.
- Slim strip: one bar for the bottom of a TV or a long narrow screen, the next train and the two after.

### v1.103.438 · Two more station screens
<sub>6 December 2026</sub>

- Departures board: every platform's next eight trains on one dark board like a big station's, each saying whether it's on time, how late, or cancelled, from the live times ("Scheduled" when there's only the timetable).
- Line diagram: the next train's run drawn along a line, a tick where it stops, greyed where it runs past, a circle where you can change lines, and where it ends.
- Both are in the platform display's look menu.

### v1.103.437 · Interchanges marked on a train's stops
<sub>6 December 2026</sub>

- Tap a train and its list of stops marks the stations where you can change to other lines with a heavier ring in the line's colour and "Change for other lines", the same stations the platform display circles. Town Hall and State Library count too: they connect underground to Flinders Street and Melbourne Central.

### v1.103.436 · The Frankston line's express track is back
<sub>6 December 2026</sub>

- The third track beside the Frankston line between Caulfield and Moorabbin, the one express trains use in both directions, is drawn on the live map again, with the line's tracks at their real spacing there. 1.103.433 had taken it off as a duplicate.

### v1.103.435 · Frankston into the city reads as one line
<sub>6 December 2026</sub>

- Frankston trains reach the city both round the City Loop and direct to Flinders Street, on two sets of tracks side by side from Richmond, so the live map showed two Frankston lines. The Loop, the way most of them go, is the line now; the direct tracks are a thin dashed line, so a train going that way is still on a line you can see.

### v1.103.434 · Interchange circles on the platform display
<sub>6 December 2026</sub>

- The platform display's stopping pattern marks the stations where you can change to other lines with a circle on the line, like the station screens: Richmond, Caulfield, Clifton Hill, North Melbourne, the City Loop and the rest. Stations the train runs past don't get one.

### v1.103.433 · The Frankston line drawn as one line again
<sub>6 December 2026</sub>

- Between Caulfield and Bentleigh the live map drew the Frankston line as two separate green lines with a gap: a third track alongside it was drawn as one more line, and the line's own two tracks sat twice as far apart as everywhere else. That stretch now reads as one line like the rest.

### v1.103.432 · Station screens, old and new
<sub>6 December 2026</sub>

- The platform display draws the stopping pattern the way station screens do: a tick at each stop, stations the train runs past greyed with an arrow where the express run starts, and a foot under the station where the train ends. Long runs show "Continues to" and the last station, and the station you're at is boxed in the line's colour.
- The headline says "Limited express" or "Express" from the train's real stopping pattern.
- Five new looks for the platform display: Concourse cards (a card per line group, like the newer screens at the underground stations), Concourse board, Hanging platform sign, and the older "Trains from Flinders Street to:" board and platform list, which says "Not stopping at South Kensington".
- Late at night PTV lists some Werribee and Williamstown trains twice, the same train at the same minute. Boards now show it once.
- Trains hours away read "30 hrs" on the new screens, not "1794 min".
- Station departure lists now show the train on later Metro trains too, not just the next one: the set the timetable plans for it, from the train running its earlier trips, marked "planned" because sets do get swapped.
- With car numbers on, every Metro departure draws its set car by car. HCMTs now show all seven cars; the live feed only names their end cars, so the drawing was missing.

### v1.103.431 · A quicker menu, and every screen in one place
<sub>5 December 2026</sub>

- The menu's everyday tools are now six big tiles, two to a row, so they're easy to tap one-handed. The page you're on is the yellow one.
- New Screens page, from the menu: the train platform display, tram and bus stop screens near you, and a screen for each of your saved stops, for a TV, a tablet or a phone on a stand. Tram and bus stop screens used to be reachable only from a stop on Near me.
- Sign in now appears once, at the top of the menu, instead of at the top and the bottom. The Simple mode switch is in Settings.
- Metro trains more than a few hours away now show their usual platform, marked as usual, where every timetabled train on that line and direction uses the same one. PTV only gives Metro platforms a few hours ahead, so late-night boards had a third of their trains with none. The platform display says "Usually platform 1" for these too.
- Bus stop screens name a bus that ends short by its last stop's place, "Hastings SC" rather than "Hastings SC/King St", the same as tram stop screens.
- The live map draws each Metro line to the end of its track, past the last station. A train at the far end of the platform at Sunbury, Cranbourne or another terminus was drawn beyond the end of its line.

### v1.103.430 · A new look: charcoal and signal yellow
<sub>5 December 2026</sub>

- TransitAlert's default colours are now charcoal with signal yellow, like the yellow line along a platform edge, instead of blue on navy. Buttons, highlights and the loading screen all follow.
- Prefer the old blue? Pick Classic blue in Settings → Theme. It's free. If you'd already chosen a theme, you keep it.
- When you're signed in, free themes now save to your account and follow you to your other devices. Before, without Premium they only stayed on the device you picked them on.

### v1.103.429 · Trains you can't board are off the V/Line boards
<sub>5 December 2026</sub>

- On weekends when Gippsland trains don't run, the V/Line boards at Flinders Street, Richmond and other suburban stations listed Monday's city-bound trains to Southern Cross as trains you could catch. They only let passengers off there, so you couldn't get on. They're no longer listed as trains to catch, and trains leaving the city now say again that you can't get off until Pakenham.

### v1.103.428 · Fewer pauses
<sub>5 December 2026</sub>

- The Metro and V/Line timetables now load in the background without holding up anything else. While they loaded, the whole app used to pause for up to 5 seconds, a few times after each update and twice a day; now the longest pause is about a quarter of a second.

### v1.103.427 · No long wait after an update
<sub>5 December 2026</sub>

- The first person to open a train's details or the V/Line map after an update no longer waits up to 20 seconds while the timetable loads. It now loads before anyone asks.
- V/Line times and positions stay quick when the V/Line timetable refreshes twice a day, instead of pausing while it reloads.
- Passport: VoiceOver and other screen readers now read out every check-in result, including a pending one. A pending check-in also says how it gets counted: a normal check-in within half an hour backs it up, or a review does.

### v1.103.426 · See which stations you missed
<sub>5 December 2026</sub>

- Passport: tap a line under "Network coverage by line" to see the stations you haven't stamped yet, in order from the city out. Rode the whole Frankston line and missed a few check-ins? Now you can see which ones.
- The live map shows where trains and trams were a few minutes ago, faded, while it connects, instead of opening empty.

### v1.103.425 · One question at a time
<sub>5 December 2026</sub>

- "Is TransitAlert useful?" no longer pops up the moment you close What's new, and no longer sits on top of the "Set your home station" card on the map. It waits its turn.

### v1.103.424 · Access on your trip, before you go
<sub>4 December 2026</sub>

- A planned train trip now says if a station where you get on, change or get off has stairs only, a steep ramp, a low platform or no staff, from Metro's station list. It sits under the trip, folded away, so it's there when you need it.
- Once the trip's trains are known, low-platform warnings only appear when your train uses the low platform: getting off at Flinders Street platform 7 warns you, platform 1 doesn't.

### v1.103.423 · What each Metro station has, on its own card
<sub>4 December 2026</sub>

- The "Help for Metro trains" card now opens with that station's own answers from Metro's station list: step-free, steep ramp or stairs only, lifts and escalators, and whether it's staffed (and when, for the 28 stations staffed only some of the time).
- It says which platforms have a raised boarding point you can roll straight onto, and warns where a low platform means the ramp may be steeper than 1 in 8. Flinders Street platforms 7 and 12 are two of them.
- Hearing loops, accessible toilets and parking, drop-off zones, tactile edges, departure screens and wide paths are listed for all 226 Metro stations.

### v1.103.422 · Help at Metro stations too
<sub>4 December 2026</sub>

- Every Metro station now has a "Help for Metro trains" card: wait at the boarding point at the end of the platform the train is heading towards, and the driver brings a ramp to the first door and asks where you're getting off. Staff help you off there, or where you change trains.
- It covers where the wheelchair space and priority seats are, the red Customer Help Point button, the 800 mm ramp width, Transport Victoria's number and TTY line, Sunflower and the Companion Card. Flinders Street and Southern Cross also list their Travellers Aid hub, Parkville its connection help, and Stony Point line stations the conductor who helps you on.
- V/Line trains to Warrnambool, Swan Hill, Shepparton, Albury and Bairnsdale are marked as reserved in the planner, so you know to book the wheelchair space or a seat for your assistance animal with your ticket.

### v1.103.421 · More help at V/Line stations
<sub>4 December 2026</sub>

- The V/Line help card now says whether your wheelchair or scooter will fit (V/Line's size and weight limits, and the extra coach limits), that most coaches have a lift but replacement coaches may not, and which lines let you reserve an accessible space when you book.
- It links V/Line's seating plans for each train, which show the accessible spaces and toilets, and says V/Line accepts the Victorian Companion Card, so a carer travels free.
- Stations that hand out Sunflower lanyards, and the four with Travellers Aid, now say so on their card. There's also V/Line's free Try Before You Ride practice sessions.

### v1.103.420 · Help at V/Line stations, right where you need it
<sub>4 December 2026</sub>

- Every V/Line station now has a "Help for V/Line trains" card: where to wait for help getting on (the Boarding Assistance Zone, on platforms 3A and 15A at Southern Cross), a button to call V/Line on 1800 800 007 to arrange help, and where V/Line staff are at Southern Cross.
- It also opens that station's own 360° tour from V/Line for the 33 stations that have one, points to GoodMaps step-by-step directions at Geelong, Bendigo and Tarneit, and links V/Line's guides to what to expect.
- V/Line trips in the planner say where to wait for boarding help at the station you leave from.
- Also in this update: the bus stop positions from 1.103.419 are now used every time, not just the first time a stop loads.

### v1.103.419 · Bus stops shown where the pole is
<sub>4 December 2026</sub>

- Every bus stop in and around Melbourne was checked against OpenStreetMap, where volunteers map each stop at its pole. About 6,400 stops the timetable placed somewhere else, sometimes in a traffic lane, a car park or out on the grass, are now shown at the pole: 1,700 of them had been 15 m to 100 m out.
- The map, the stop card, trip plans and the stops of the bus you're following all use the new position.
- Where the map and the timetable are more than 100 m apart, or name different stops, the timetable's position is kept: that usually means the stop has moved.

### v1.103.418 · Balcombe Grammar bus stop where the bus stops
<sub>4 December 2026</sub>

- The Frankston-bound stop at Balcombe Grammar School on Nepean Highway, Mount Martha, was shown about 20 m short, at the entry to the bus bay. It now shows at the shelter, where the 788 stops and riders wait.

### v1.103.417 · Buses are back in the trip planner
<sub>4 December 2026</sub>

- Since 28 November the trip planner couldn't read the stops of most Melbourne buses, so it left them out. A trip from Mornington to Frankston said no bus covered the way and sent you via Baxter, when the 781, 784 and 785 go straight there. Buses from Monash, Box Hill, Werribee, Rosebud and elsewhere were affected too. They're back in trips now.

### v1.103.416 · Metro to V/Line trips planned all the way
<sub>4 December 2026</sub>

- A trip from a Metro station to a V/Line-only one, such as Ringwood to Geelong, now shows the Metro train to Southern Cross, the change there and the V/Line train as one trip with one arrival time. The other way round, Geelong to Ringwood, works too. The old advice still shows if no V/Line train connects.
- Train changes now follow your walking pace. At normal pace a change takes 4 minutes at most stations and 5 at Flinders Street and Southern Cross, and 2 minutes when the next train leaves from the same platform. Unhurried, or carrying a bike or scooter, keeps the longer 5 and 7 minutes. A Sandringham train reaching Richmond at 11:53 now connects with the 12:00 Belgrave train instead of the 12:29.

### v1.103.415 · Train times in Melbourne time on any phone
<sub>4 December 2026</sub>

- A train's "Whole journey" times and the "this train runs through" hint used the phone's own time zone, so on a phone set to Perth or overseas they were hours out while the rest of the app showed Melbourne time. They now show Melbourne time too.
- A ride journal downloaded before 11 am was named with yesterday's date. It now uses today's date in Melbourne.

### v1.103.414 · Geelong is just Geelong in the trip planner
<sub>4 December 2026</sub>

- Geelong, Rockbank and Springhurst showed as "Geelong Railway Station" and so on, unlike every other V/Line station. They now read like the rest.
- Planning from a Metro station to a V/Line one with no direct train said "V/Line trains run from Southern Cross: change there for Ringwood", naming the station you start from. It now says to take a Metro train from Ringwood to Southern Cross and change there.
- A V/Line train without a platform yet said "Platform Not yet assigned". It now says "platform not yet assigned".

### v1.103.413 · Stop names written properly, not in capitals
<sub>4 December 2026</sub>

- Saved stops on Glance and the direction headings on tram stop boards were set in capitals, so street names came out as "CHEDDAR RD" or "TO MALVERN (BURKE RD)". They now read as written: "Dole Ave/Cheddar Rd", "To Malvern (Burke Rd)".

### v1.103.412 · Less data with Sydney trains switched on
<sub>4 December 2026</sub>

- With Sydney and NSW trains switched on, the live map downloaded every NSW train every 20 seconds, even while you were looking at Melbourne. When the map only shows Victoria it now asks for just the NSW trains running here, like the XPT to Southern Cross. Scroll north of the Murray and the rest appear as before.

### v1.103.411 · Smaller download after each update
<sub>4 December 2026</sub>

- The "What's new" card used to download TransitAlert's whole release history (about 100 KB) just to show the latest notes. It now fetches only the notes for your version, a few hundred bytes. The full history still loads if that can't be reached.

### v1.103.410 · No false "disruption updates unavailable" warning on new trips
<sub>4 December 2026</sub>

- Planning a trip showed "Disruption updates are unavailable or out of date" for the first few seconds, while the service changes were still loading. The warning now only shows when they really couldn't be loaded or are more than four minutes old.

### v1.103.409 · No pop-ups over station displays
<sub>4 December 2026</sub>

- Screens left running on their own (the TV board, Glance, the platform display and stop screens) could open with the "Turn on disruption alerts?" question or the pick-your-lines card over the departures. None of TransitAlert's prompts or cards open on those screens now.

### v1.103.408 · Live map no longer crashes on iPhone while you drag a panel
<sub>4 December 2026</sub>

- The live map saved its position into the page address every time the map changed size. Dragging a panel or scrolling Safari's toolbar resized it on every frame, and after 100 of those in ten seconds Safari stopped the page with an error. The address now updates once the map settles, at most a few times a second.
- Fixed a second error that could follow it, when the map tried to redraw after it had already closed.
- Trains that carry on round the City Loop as their next trip (a Lilydale train going round the Loop and back out, for example) were labelled "via Metro Tunnel". Only trains that actually run through the tunnel say that now, and the whole-journey card says "same train the whole way" for the others.

### v1.103.407 · Every line on its own track between Flinders Street and Richmond
<sub>4 December 2026</sub>

- On the live map, the lines between Punt Road and Richmond were squeezed together into one band that sat 20 to 40 metres off the real tracks, so Sandringham and Frankston were drawn over the Caulfield and Burnley tracks. Each line now follows its own track the whole way, including where the Caulfield Loop track crosses over the Burnley lines near Jolimont.
- Trains on the map snap to these lines, so they sit on the right track there too.

### v1.103.406 · Sandringham and Racecourse lines drawn on their own tracks
<sub>4 December 2026</sub>

- On the live map, the pink Sandringham line ran along the Frankston track for the last few hundred metres into Richmond. It now stays on its own track.
- Racecourse trains were drawn on the Werribee track at North Melbourne; they're now on the Craigieburn track they actually use.
- Pakenham trains that run via Richmond and South Yarra instead of the tunnel are now placed on the Pakenham tracks rather than the Sandringham and Frankston ones.

### v1.103.405 · Burnley lines stay on their own tracks beside Punt Road Oval
<sub>3 December 2026</sub>

- On the live map, part of the dark blue Belgrave, Lilydale, Alamein and Glen Waverley line between Flinders Street and Richmond crossed over the Frankston tracks onto the Caulfield tracks beside Punt Road Oval. It now stays on the Burnley tracks the whole way.

### v1.103.404 · Frankston line trains that go quiet heading out are shown at Kananook
<sub>3 December 2026</sub>

- A Frankston line train that drops off the feed on a run towards Frankston, past Mordialloc, now reads "Probably stabled at Kananook Stabling Facility" instead of just "Edithvale". That's where X'Trapolis 2.0 Set 8005 goes after its early-afternoon run most days.
- Trains heading towards the city, or that go quiet closer in, still show only where they were last seen.

### v1.103.403 · Trains that go quiet in a yard now name the yard
<sub>3 December 2026</sub>

- When a train drives into a stabling yard and stops reporting, the fleet tracker now says which yard ("Probably stabled at Frankston Stabling") instead of the nearest station. The X'Trapolis 2.0 tracker's "Last seen" list does the same.
- A train that goes quiet away from any yard still shows where it was last seen, with no guess.
- Recorded workings in fleet history now carry their line colour, on a stripe beside each run and on its TDN. Through services show both lines.

### v1.103.402 · Burnley lines back on their own tracks at Richmond
<sub>3 December 2026</sub>

- On the live map, the dark blue Belgrave, Lilydale, Alamein and Glen Waverley line ran across the Frankston and Pakenham tracks through Richmond. It now stays on the Burnley tracks the whole way through the station.

### v1.103.401 · Weather warnings are clearer and easier to use
<sub>3 December 2026</sub>

- Weather warnings on Disruptions no longer use emoji. Each warning shows its type, the area it covers, the lines it may affect and when the Bureau issued it.
- Warnings outside Melbourne fold into a one-line summary, so they don't push the service status down the page. Tap Show for the details. Warnings for Melbourne open straight away.
- Fire weather warnings now name their district, and the lines in it.
- Weather alerts on your phone no longer start with an emoji, and only say to allow extra time when the warned area has lines we know of.
- Opening a weather alert takes you straight to the warning. Bigger tap targets and screen reader labels throughout.

### v1.103.400 · Trams get their own section on Disruptions, and the boards say what's really happening
<sub>3 December 2026</sub>

- New Trams right now section, straight after Metro, grouped by the street each route runs along: Swanston St and St Kilda Rd, Elizabeth St, Collins St, Bourke St and the rest. A disrupted route gets a full card with how many trams are running on it; the rest fold into small route tiles.
- Trams running on a diversion now say Diverted rather than Delays.
- Lift, car park and entrance notices no longer show as works on every line. Lines read Good service with a station notice, and a weather advisory is one line at the top of the tram section instead of works on every route.
- Notices that come through both PTV and the live feed are counted once, so a route with one notice no longer says Works · 2.
- V/Line and buses have their own sections too, and V/Line lines with good service fold into tiles you can still tap.
- Bigger buttons on a phone, proper headings for screen readers, and the V/Line update banner only counts notices that change the trains.

### v1.103.399 · Train lines on the real tracks, and shared track in both colours
<sub>3 December 2026</sub>

- Every Metro and V/Line line on the live map now follows the surveyed track, matched against the satellite photo. Corners that used to cut across streets or swing wide of the rails at Footscray, North Melbourne, Richmond and South Yarra are gone, and trains sit on the line they're running on.
- Each line's two tracks are drawn at their real spacing. At Richmond the Sandringham, Frankston and Burnley tracks no longer run on top of each other.
- Where trains of different lines run on the same track, it's drawn in every colour: Craigieburn and the Showgrounds line through Kensington, and V/Line on the Sunbury, Craigieburn and Pakenham lines out past the tunnel portals.

### v1.103.398 · More City Loop trains carry on, and Flinders Street in platform order
<sub>3 December 2026</sub>

- Frankston, Craigieburn, Upfield and Burnley group trains going round the City Loop now carry on in their stopping pattern too. The timetable often starts the next trip back inside the Loop, so these were ending at Flinders Street or Parliament before. The pattern shows the platform the train actually leaves from.
- On the track map, the lines into Flinders Street now sit in platform order from the river up: V/Line purple, Frankston green, then Craigieburn and Upfield gold.
- The track map's photo and data credits sit under the map, where you can always see them.
- The BETA tag is a small tab at the top edge and no longer covers buttons.
- The map layers menu opens above the Live bar instead of behind it.
- Station board buttons sit in two tidy columns on a phone, and the What's new title no longer runs under the close button.

### v1.103.397 · City Loop trains carry on past Flinders Street
<sub>3 December 2026</sub>

- A train going round the City Loop now shows where it actually goes next. The timetable ends it at Flinders Street, but it's the same train carrying straight on (for example round the Loop, then out to Frankston), so its stopping pattern and destination continue.
- Trains that turn back at Flinders Street still end there.

### v1.103.396 · City track map, and tidier live map labels
<sub>3 December 2026</sub>

- The City Loop pop-up has a Track map view: central Melbourne's train lines drawn on the real tracks over the satellite photo, from North Melbourne and Southern Cross round the Loop to Richmond, Jolimont and the Metro Tunnel.
- Lines sit side by side in the order of the platforms they use: Mernda and Hurstbridge on the city side into Flinders Street platform 1, the Burnley group on the north side through Richmond, V/Line on the regional side into Southern Cross, and Upfield dashed beside Craigieburn.
- Track positions come from Vicmap Transport (Victorian Government, CC BY 4.0). The photo is Esri's live imagery.
- Vehicle names on the live map no longer pile up on each other or slide under the search bar and buttons.
- Belgrave, Lilydale, Alamein and Glen Waverley's dark blue now has a light edge, so it shows on the Midnight and Satellite maps.

### v1.103.395 · City Loop diagram for the time of day
<sub>3 December 2026</sub>

- Map layers has a City Loop diagram: which way each line runs round the City Loop and where to change for the Metro Tunnel.
- It opens on the pattern running now, because directions change during the day (the Burnley and Northern groups swap around midday). Tabs show the AM peak, AM off-peak, PM off-peak, PM peak, evening and weekend patterns. Late on Friday and Saturday nights it says Night Network trains don't use the Loop.
- Adapted from the Public Transport Users Association's April 2026 diagrams (CC BY-SA 4.0).

### v1.103.394 · Satellite map
<sub>3 December 2026</sub>

- The live map has a new Satellite look: the real aerial photo, softened and darkened so the coloured train, tram and bus lines and the vehicles stand out on top.
- Pick it, or Midnight or Daylight, under the map's layers button (Map appearance). The map still opens on Original unless you choose another look, and it remembers your choice.

### v1.103.393 · Sydney line filters include Metro and light rail
<sub>2 December 2026</sub>

- Published Sydney lines stay in the filters even when no vehicle on that line is reporting.

### v1.103.392 · Sydney rail lines and a three-sign-in Premium limit
<sub>2 December 2026</sub>

- The map shows coloured Sydney train, Metro and light rail routes. Premium supports three active sign-ins across app installations and browser profiles.

### v1.103.391 · Sydney direction arrows can use observed movement
<sub>2 December 2026</sub>

- When the feed has no bearing, two recent positions on the same trip can show its direction of movement.

### v1.103.390 · Sydney trains are easier to read on the map
<sub>2 December 2026</sub>

- Sydney train markers have a clearer cab shape. Direction arrows use recent position data, and selected services put the next station and published platform up front.

### v1.103.389 · Bus bay links explain when departures are unavailable
<sub>2 December 2026</sub>

- The station page shows when a bay is opening, when the link no longer matches, and when you can retry the lookup.

### v1.103.388 · Bus bay departures open from Departure Boards
<sub>2 December 2026</sub>

- Choose a bay from a station’s Departure Boards page to open that bay’s departures on the map.

### v1.103.387 · Tap anywhere on a bus bay row for departures
<sub>2 December 2026</sub>

- The whole bay row opens its departure board. Routes and destinations are visible in the list, and route filters are available on the board.

### v1.103.386 · More reliable boarding points and vehicle tracking
<sub>2 December 2026</sub>

- Search checks that a stop pole matches the requested bay. A selected vehicle stays visible when its route is hidden.
- Stopping patterns retain repeat calls after a train continues. The TV board opens directly to departures without app prompts.

### v1.103.385 · A clearer departure board for TV
<sub>2 December 2026</sub>

- Station controls have stronger focus outlines, and alternating rows make it easier to read across to the platform and departure time.

### v1.103.384 · Departure boards say when they can’t refresh
<sub>2 December 2026</sub>

- Saved Stops and the TV board identify offline times. Service details distinguish station listings, timetables and usual platforms.

### v1.103.383 · Saved stops can show disruptions even when the board is empty
<sub>2 December 2026</sub>

- The saved board can match alerts using the route’s feed ID or a stop named in the notice. You can also save a stop when no departures are due.

### v1.103.382 · Switching stops cancels the previous vehicle lookup
<sub>2 December 2026</sub>

- Picking another stop or using Back cancels the previous bus or tram search. A departure from a chosen time no longer tries to follow an unrelated live vehicle.
- Saved stops warn when the boarding side is unconfirmed. The TV departure board is labelled Metro trains.

### v1.103.381 · Bus and tram tracking follows the departure you picked
<sub>2 December 2026</sub>

- Closing Details cancels the lookup. If the position lookup fails, the app lets you know and keeps the departure board available.

### v1.103.380 · Replacement bus notices lead with the affected section
<sub>2 December 2026</sub>

- Disruptions show the stations and direction where Transport Victoria confirms them. Bus bay changes stay separate from rail replacements.
- A selected disruption opens even when the list is filtered. Single notices on Saved Stops link directly to the matching alert.

### v1.103.379 · Saved bus and tram departures open service details
<sub>2 December 2026</sub>

- See the time and boarding point even when the vehicle has no live position. Use Follow on map to look up the vehicle.

### v1.103.378 · Saved stops open the right boarding point
<sub>2 December 2026</sub>

- Saved bus and tram stops keep their bay, direction and routes when opened on the map. Clear route filter brings back the other routes at the boarding point.
- The Saved panel opens above map details, and platform and bay labels stay readable on departure buttons.

### v1.103.377 · Replacement bus boarding points match the notice
<sub>2 December 2026</sub>

- The map marks replacement boarding points at stations named in the active notice. Links to older PTV notices open their Transport Victoria articles.
- The journey planner finds bus stops by name, and map stop labels separate cross streets for easier reading.

### v1.103.376 · Bus tracking follows the selected trip
<sub>1 December 2026</sub>

- The map searches beyond the visible area for a selected bus and switches an estimated position to GPS when live data arrives.
- Train details label scheduled platforms, and bus bay searches rank the interchange above similarly named roadside stops.

### v1.103.375 · Clearer live tracking and replacement bus information
<sub>1 December 2026</sub>

- A bus that drops out of the feed is marked with its last known position. Train stopping patterns only mark progress when the position is fresh.
- Metro replacement notices link to Transport Victoria’s tracker for planned works.

### v1.103.374 · Live bus positions refresh when you go back
<sub>1 December 2026</sub>

- The map refreshes as you return from a bus detail view or navigate back, so you don’t have to wait for the next scheduled refresh.

### v1.103.373 · Stopping patterns show when train progress is unknown
<sub>1 December 2026</sub>

- Check a station distinguishes a listed stop from a stop still ahead when the train’s progress can’t be confirmed.

### v1.103.372 · Check whether a Metro train stops at your station
<sub>1 December 2026</sub>

- Search for a station in the selected train’s stopping pattern. See whether the train is listed to stop there, has already passed it, is skipping it, or has an incomplete pattern.
- A planned continuation is marked as planned until confirmed.

### v1.103.371 · Usage periods show the right totals
<sub>1 December 2026</sub>

- Usage shows a loading message while switching reporting periods, so old totals can’t appear under the newly selected period.

### v1.103.370 · Clearer departures in Saved Stops
<sub>1 December 2026</sub>

- Saved Stops shows whether a bus is reporting its position. Screen readers hear the timing status and platform when they focus a departure.

### v1.103.369 · Sticker link opens in Usage
<sub>1 December 2026</sub>

- Usage shows sticker link opens separately from page loads. Opening a sticker link no longer adds an extra page load for the redirect.

### v1.103.368 · Clearer platform and overnight information
<sub>1 December 2026</sub>

- Blank platform assignments fall back to available platform data. The TV board says Not listed when no number is available.
- The TV board names the day for departures after midnight and keeps the last available times marked if a refresh fails.

### v1.103.367 · More departures at a glance
<sub>1 December 2026</sub>

- The TV board fits seven departures on a Full HD display and labels where each platform number came from.
- Use Jump to letter to find a station faster with the TV remote.
- The bus bay picker lists every destination supplied for each boarding point.

### v1.103.365 · Departures on your TV
<sub>1 December 2026</sub>

- Android TV and Google TV open a large departure board with a remote-friendly station picker that remembers your choice.
- The train tracker shows the live platform when a trip update differs from the timetable.

Older updates: pick one above, or go straight to [22–30 November 2026](changelog/2026-11-22.md).
