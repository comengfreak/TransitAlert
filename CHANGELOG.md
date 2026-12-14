# TransitAlert changelog

Every TransitAlert update since the first commit on 13 April 2026: 701 entries, up to version 1.103.642. The same notes are in the app at [transit-alert.com/changelog](https://transit-alert.com/changelog).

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
| [8–14 December 2026](changelog/2026-12-08.md) | 171 |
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

### v1.103.642 · Held trains stay on the map
<sub>14 December 2026</sub>

- A Metro train whose GPS stops updating, often during a long hold at a platform, no longer disappears. It's placed from its live stop times and marked as estimated.
- On a train with old GPS, the next stop and stops left now keep moving with the live times instead of freezing.
- New report: "Long stop here (driver change or held)".

### v1.103.641 · Map taps fixed
<sub>14 December 2026</sub>

- Train stations drawn above your trip no longer block taps on V/Line stations and other things under them.

### v1.103.640 · Tap a stop to get off there
<sub>14 December 2026</sub>

- On your trip card, tap any stop in your train's stopping pattern to get off there instead. The Live Activity follows the new stop.
- Train stations on the map now show above your trip's line, so you can still see and tap them.
- New reports: held behind a V/Line or freight train, train fault (brakes, doors, power), and Authorised Officers got off. Always touch on: officers can get back on.

### v1.103.639 · Your locked train stays found
<sub>14 December 2026</sub>

- A train you've locked to is still followed when Metro reports it under a different label or a new run number, such as an HCMT that sits at the terminus a long time before heading out. Your trip card no longer gets stuck on "Waiting for live stopping pattern".

### v1.103.638 · Waiting for your train
<sub>14 December 2026</sub>

- While you wait, the Live Activity shows where your train is right now, when to be on the platform, and a countdown to stand up, with one alert when it's time.
- On board, it shows how far you are between stations.

### v1.103.637 · Press the stop button
<sub>14 December 2026</sub>

- On a tram or bus, the Live Activity now says when it's at a stop and for how long, when it's left, and when it went straight past a stop without stopping.
- Once the stop before yours is behind you, or the bus is waiting at it, the Live Activity says "Press the stop button" and your phone gets one alert to ring the bell.
- Sandringham trains cut back to Flinders Street now say Flinders Street, like the platform sign, instead of Werribee or Williamstown.
- On trains, the Live Activity stops saying "dwelling" as soon as the train starts pulling out, moves on to the next station even when Metro's times lag behind a late train, says "Now arriving" in time, and updates about every 10 seconds.
- Search no longer lists Pakenham at South Yarra or Richmond, since its trains use the Metro Tunnel. It comes back while a disruption sends them that way.

### v1.103.636 · Gippsland platforms you can trust, and a better Apple Watch
<sub>14 December 2026</sub>

- Gippsland line trains now show a platform at every station from Pakenham to Bairnsdale, including Drouin, Morwell and Traralgon, which were blank before.
- Each platform says how sure it is: "Platform 2" when the live feed says so, "Usually Platform 2" from the normal pattern, "Platform 1 or 2" when it could be either, and "Platform to be confirmed" when we don't know. A 6-car train ending at Traralgon is expected on Platform 1.
- Door sides follow the platform: "Doors open left" when it's confirmed, "Expected doors left" when it's predicted, and "Door side depends on platform" when the platform isn't settled. We don't guess a side we can't back up.
- Late trains: the delay now carries through to the last stop, so a train running 71 minutes late shows its real arrival at Traralgon, not the timetabled one. Estimated times are marked with ≈.
- Stops the train is skipping say "Not stopping", the last stop says "Final destination · All passengers must alight", and longer stops show both arrival and departure.
- Apple Watch: tap any of My vehicles to see the set, its cars and the runs it has done lately.
- Apple Watch: the Disruptions complication now fits the watch face ("8 disruptions" or "8 alerts" rather than "8 DISR…"), and the Watch uses TransitAlert's own train, tram and bus drawings instead of Apple's icons.
- Starred vehicles in widgets that aren't running open their recent runs, not just the favourites list.
- Fleet PIDS: the X'Trapolis 100 sign now looks and reads like the real one, amber text crawling across ("Service to Flinders Street stopping all stations via City Loop", "Welcome to Metro", terminating messages). Type a train's TDN to follow that run.
- Live Activity: on an X'Trapolis, Comeng or VLocity the station is drawn in LED dots, like the sign inside the train.
- Tram door sides at 59 more stops, mostly termini and island platforms, worked out from where the platform sits. These say "Expected doors left/right" until confirmed. Right-hand sides now show where the platform backs them up.
- New drawings: V/Line road coaches and rail replacement buses.

### v1.103.635 · Whole trains that follow the curves, and widgets that say where a train is stabled
<sub>14 December 2026</sub>

- Vehicles on the map → Detailed now shows whole trains even zoomed out over the suburbs, not just squares.
- Trains bend with the track round every curve, car by car, instead of a straight row of boxes cutting the corner.
- Widgets and starred vehicles say "Stabled at Kananook Stabling Facility" when a train has gone quiet in a yard, instead of "Last seen 6 h ago". Trams and buses say which depot they're in.
- Line colours: Frankston and Stony Point have their own Caulfield group.
- Trains are always drawn on top of trams and buses, so a tram's name box no longer covers a train.
- The welcome tour lets you turn alerts off line by line (Stony Point but not Frankston, say), with the same group headings as Line colours. Tap a heading for the whole group.

### v1.103.634 · Meet me in carriage …, trains that stay on the track, and lighter map options
<sub>14 December 2026</sub>

- Share the train you're on with your carriage and when you get in. Your friend's map lights up your carriage, and the link card reads "Meet me in carriage …", so they know where to stand.
- Trains on shared tracks (Burnley to Ringwood, Caulfield to Dandenong, North Melbourne into the city) now stay on the line instead of drifting beside it. Richmond's platforms 9 and 10 are drawn as a proper pair of tracks, and a stray Glen Waverley line there is gone.
- An X'Trapolis 2.0 on a Pakenham, Cranbourne or Sunbury run is never shown inside the Metro Tunnel: only HCMTs use it. X'Trapolis 2.0 set 8008 is now listed as in service.
- Settings → Vehicles on the map: choose Dots (lightest on older phones), Standard or Detailed. Trains show as coloured carriages when you zoom in.
- Tram routes have a fine dotted centre, so a tram route beside the railway doesn't look like a train track.
- Disruptions are now small cards like the map's alert card: lines on top, the headline, then when.
- Behind the scenes: a backup email sender, so sign-up and password emails keep going out on busy days, and the weekly email carries on the next day instead of skipping anyone. The privacy policy now names Brevo, the backup sender.

### v1.103.633 · Late trams keep their stops, and the one you just got on stays on the board
<sub>14 December 2026</sub>

- A tram running more than 8 minutes late, seen only through TramTracker, showed no stops when you tapped it. TransitAlert now finds its run even when it's up to 25 minutes late.
- The last tram or bus that left on each route stays on the stop board for 5 minutes, marked Just left, so if you've just got on you can still tap it and follow your trip.
- On a planned trip, if you're at the stop when your tram or bus comes and then move off with it, TransitAlert now knows you're on it. Before, once it left the stop the trip thought you'd missed it and told you about another route instead.
- Plan a trip no longer offers a bus with no route number as a change.

### v1.103.632 · Trip planner finds more tram and bus changes
<sub>14 December 2026</sub>

- Plan a trip looks at more of the trams and buses near each end when a trip needs a change, so faster tram + bus trips aren't missed. One trip was offered a 43 min bus + bus route when a tram then a bus took about 32 min.

### v1.103.631 · Last services tonight
<sub>14 December 2026</sub>

- Every station, tram stop and bus stop board has a new Last services tonight card: the last train, tram or bus tonight on each line and to each destination, with the platform.
- It's tonight's published timetable, public holidays and most planned works included, and after midnight it still shows the night that's running. Check the live board before you rely on the last one, as cancellations and late changes aren't in it.

### v1.103.630 · Terms screen works on older phones, TVs and from emails
<sub>14 December 2026</sub>

- On older iPhones (iOS 15.0 to 15.3) and older Android phones, the terms screen could run off the bottom so Accept couldn't be reached. It now always fits and scrolls.
- The Android TV app opens its departure board straight away again: big screens with only a remote don't ask for the terms. Phones and tablets always do.
- Unsubscribe, delete-your-account, email verification and password reset links open without the terms first.
- On Android, Back on the terms screen goes back or puts the app away instead of doing nothing.
- Keyboard and screen-reader focus starts inside the terms, and toasts no longer cover its buttons.

### v1.103.629 · No terms, no app
<sub>14 December 2026</sub>

- Until you accept the terms of use, the app behind the terms screen is closed: darkened, and it can't be tapped, tabbed to or read by a screen reader.
- The Glance screen and the platform and TV boards ask for the terms too when opened on a phone. Big screens that nobody can tap, like a TV showing a departure board, keep running.
- Decline now says plainly what happens: the app can't open yet, you haven't agreed to anything, and the terms will be there next time.

### v1.103.628 · Terms screen fixes
<sub>14 December 2026</sub>

- If you tapped Decline before reaching the end of the terms, then Read the terms again, scrolling to the end didn't unlock the tick box. It does now.
- With very large text, the terms screen scrolls so Accept and continue is never off the bottom.
- The privacy policy link on the terms screen opens in the same window, so it works inside the Android and iPhone apps.

### v1.103.627 · What TransitAlert is, said plainly
<sub>14 December 2026</sub>

- What is TransitAlert? now starts with what it is: all of Melbourne's public transport, not just the trains; free on Android, iPhone and the web; which train set is which; and made with riders.
- Pages that only describe the app (What is TransitAlert, About, Install) open without the terms screen first. Using the app still needs the terms accepted.
- The try-it page is now called See it before you install it.

### v1.103.626 · Terms of use, accepted before you start
<sub>14 December 2026</sub>

- The first time you open TransitAlert on a device, it shows the terms of use to read to the end and accept. A bar shows how far through you are, and Decline says plainly what that means. You're asked again only when the terms change. TV and station screens keep running without it.
- The welcome tour names your lines ("Alamein, Belgrave, Glen Waverley, Lilydale") instead of railway group names like "Burnley group".

### v1.103.625 · V/Line boards say when coaches replace trains
<sub>14 December 2026</sub>

- V/Line station boards (Ballarat, Bendigo, Geelong and the rest) now show the line's current notices above the departures. Ballarat's board listed every train as Cancelled with no word of the coaches running instead this week; now it says coaches replace trains, and until when.

### v1.103.624 · Adelaide for everyone, and draw your replacement bus from the map
<sub>14 December 2026</sub>

- Adelaide is on the map for everyone, not just beta testers: Adelaide Metro's trains, trams and buses live (pick Adelaide in the map's City menu, or it switches when you're there). Tap a vehicle for its route and where it's going, or any stop for its timetable. Trip planning, boards and alerts stay Melbourne's.
- The map's Filters panel now has My replacement buses: pick the line and two stations and the dotted stretch appears on the map you're looking at, without going to Settings.

### v1.103.623 · X'Trapolis 2.0 always in the map filter
<sub>14 December 2026</sub>

- A rider asked why X'Trapolis 2.0 trains weren't showing. They do show when one runs, but only a few new sets are in service yet, and the map's train-type filter used to hide the choice when none were running. Now X'Trapolis 2.0 stays in the filter at 0, and picking it then links to the tracker, which says when each set was last seen.

### v1.103.622 · My replacement buses tells you what it did
<sub>14 December 2026</sub>

- Adding or removing your own replacement-bus stretch now says so ("Added Belgrave line, Upwey to Tecoma. It's on the live map now."), on screen and out loud for VoiceOver and TalkBack. Adding one you already have says it's already on your map.

### v1.103.621 · Start here: a simple guide
<sub>14 December 2026</sub>

- New Start here page (transit-alert.com/start, in the menu) for anyone who isn't into tech: five plain questions like "When does my next train leave?" with a big button for each, what words like Platform and Replacement bus mean, and what to do without a smartphone.
- One tap on it turns on bigger text or the simpler menu, and another tap undoes it.

### v1.103.620 · Try TransitAlert on any device
<sub>13 December 2026</sub>

- transit-alert.com/try: see the app on an iPhone, iPad, Android phone or tablet, Apple Watch, Wear OS watch or TV before installing it. The phones, tablets and TV run the real app; beside them is every widget in every size, the iPhone Live Activity and Dynamic Island, lock-screen widgets, Android's trip notification, and the watch apps' screens and complications, filled with live times. Linked from About.

### v1.103.619 · Draw your own replacement-bus stretch
<sub>13 December 2026</sub>

- Settings → My replacement buses: pick a line and two stations (Upwey to Tecoma, say) and the live map draws that stretch dotted, like PTV's replacement buses. Tap it to remove it. It's only on your phone and doesn't change trip plans or alerts. Thanks to the rider who suggested it.

### v1.103.618 · Sharper X'Trapolis 2.0 and HCMT details
<sub>13 December 2026</sub>

- X'Trapolis 2.0: the yellow outline and black mask now run down the whole front, with the headlights below, and the driver's door wears the triangle pattern.
- HCMT: blue triangle pattern at the car ends like the real trains, a cab door and side window behind the front, and windows split into separate panes.

### v1.103.617 · Full-length X'Trapolis 2.0 and HCMT, and terms of use
<sub>13 December 2026</sub>

- The X'Trapolis 2.0 is now drawn as its whole 6-car set and the HCMT as all 7 cars, with the details checked against photos: the cab cameras, the 2.0's yellow-framed windscreen, driver's door and yellow-framed doors, and the HCMT's charcoal body.
- New terms of use, under Settings → About → Terms: what you can do with TransitAlert, what you can't (copying, scraping or reselling it, or using it to harass people or post false reports), and your rights under Australian Consumer Law.

### v1.103.616 · The X'Trapolis 2.0 gets its own drawing
<sub>13 December 2026</sub>

- The newest trains (X'Trapolis 2.0, on the Upfield, Craigieburn and Frankston lines) now look like themselves on the iPhone lock screen and Dynamic Island: blue faceted cab, the big windscreen framed in yellow, silver body with blue doors. Before, they borrowed the older X'Trapolis drawing.
- They also turn up now and then on the loading screen.

### v1.103.615 · Your line colours, everywhere
<sub>13 December 2026</sub>

- If you've picked your own line colours, the trip planner's line chips and route, the dotted replacement-bus lines on the map and your passport now use them too. Before, a few of these stayed in the official colour.

### v1.103.614 · Which side to get off
<sub>13 December 2026</sub>

- On a train, the "your stop is next" and "now arriving" notifications say which side the doors open, at stations where we know it for certain.
- iPhone: the lock screen shows LEFT DOORS or RIGHT DOORS beside the platform once your stop is next. Needs the next TestFlight build.

### v1.103.613 · A proper welcome tour
<sub>13 December 2026</sub>

- New riders get a one-minute tour: disruption alerts switched on for every line and every kind of disruption (untick any lines you never use), notifications turned on, then the map, Near me, the trip planner, disruptions and the lock screen, each with a button that opens it.
- Already using the app? Settings → About → Show the tour again.

### v1.103.612 · Your whole train on the lock screen
<sub>13 December 2026</sub>

- iPhone: under the stop track, the Live Activity draws every carriage of the train you're on, coupled the way it's running: two 3-car units on a Comeng, Siemens or X'Trapolis, 7 cars for an HCMT, 6 for an X'Trapolis 2.0, 3 on the Alamein and Williamstown shuttles. Nothing is drawn when the feed doesn't say. Needs the next TestFlight build.
- Line colours in Settings now group the lines as they run today: Sunbury with Cranbourne and Pakenham through the Metro Tunnel.
- Disruptions: buses replacing trains show the replacement bus from the loading screen, and the page has the TransitAlert icon by the date.

### v1.103.611 · Pick your own line colours
<sub>13 December 2026</sub>

- Settings has Line colours: tap any Metro line and choose a new colour. The map, departure boards, badges and trip planner all use it. Reset puts the official colour back. Only on your phone.
- iPhone: the lock screen looks more like the screen on the train you're on. X'Trapolis 100 in orange LED, HCMT with the line-colour bar, Siemens on black with the line colour, VLocity in amber. Needs the next TestFlight build.
- iPhone: the Burnley lines' navy was hard to see on the black screens, so it's lighter on the track there.

### v1.103.610 · Near me: just trains, trams or buses
<sub>13 December 2026</sub>

- Near me has Trains, Trams and Buses buttons. Tap one to see only that, tap more to add them, or Show all. It remembers your choice on your phone. Trains include V/Line.
- iPhone: when a train, tram or bus stops sending its position and your phone on board is keeping your trip moving, the lock screen and Dynamic Island say "PHONE GPS". Needs the next TestFlight build.

### v1.103.609 · A calmer map the first time you open it
<sub>13 December 2026</sub>

- The first time you open TransitAlert on a phone, the disruption banner is one line while the "Just the basics?" card is showing, so you can see the map between them. Tap the banner for the whole notice.
- Fixed: someone opening TransitAlert for the very first time got a "What's new" popup about changes they'd never seen, and never the "Just the basics?" offer. The app now tells a new rider from a returning one properly.

### v1.103.608 · Trip planner: each step in two lines
<sub>13 December 2026</sub>

- Each step of a planned trip now says what to do in two bold lines: which train or bus to take, and where to get off and when. Why this train, the next ones if you miss it and every stop are under Details.
- "Stay on the same train", live delays and "I missed this train" stay in view.
- Trips with a replacement bus no longer repeat the bus warning in the tips: the replacement bus card says it once, with the stations.

### v1.103.607 · Trip planner: replacement buses read like buses
<sub>13 December 2026</sub>

- On a replacement bus step the planner no longer calls the bus an express train ("Express · skips 6", "Worth the wait: this express train…"). Those came from the train timetable the bus replaces.
- Bus steps drop the extra "Timetable time · no live time yet" line, since the step already says the bus times are the timetable's, and a tight change onto a bus says buses leave from outside the station.

### v1.103.606 · City stations: your platform first
<sub>13 December 2026</sub>

- At Flinders Street, Southern Cross and the City Loop stations, the board now puts the platform you last opened a train on at the top, marked "your usual". No more scrolling past eight platforms to reach yours.

### v1.103.605 · Disruptions: real problems stand out
<sub>13 December 2026</sub>

- Metro line cards no longer say "station notice" when the only notice is a lift, car park or entrance change. Nearly every line had it, so the lines with buses or works were harder to spot. Open a line to see its station notices.

### v1.103.604 · Departure boards: your next train first
<sub>13 December 2026</sub>

- Station boards now show the next departures straight under the station name. On a phone you used to scroll past stamps, line badges and six buttons before the first time.
- Plan from here, Show on map, Platform screen, stamps and line badges are still there, just below the departures. Trains approaching and Just left sit under the board too.

### v1.103.603 · Freight: quick picks are places you can stand
<sub>13 December 2026</sub>

- Freight page: the quick picks are stations and platforms you can watch from (Tottenham, West Footscray, Sunshine, Broadmeadows, Seymour…). Junctions like Anzac and Manor are still in "All places".

### v1.103.602 · A Freight page, and every station a freight train passes
<sub>13 December 2026</sub>

- New Freight page (menu → For train fans → Freight): every place in ARTC's freight plan is one tap away, busiest first, with the next planned trains there. It remembers your spot.
- Open any freight train for "Every station and time": its whole planned run, place by place, with your station in bold.
- Freight used to be only inside a station's departure board, so you had to know which stations had any.

### v1.103.601 · Get home picks the stop with the shorter walk
<sub>13 December 2026</sub>

- Darwin and Alice Springs: when the same bus stops near you twice, Get home now sends you to the closer stop (it could pick one 10 minutes away for the same bus home).
- Darwin's routes, which all share one red, are drawn finer, so the stops stand out.
- A stop where buses only finish (Casuarina Bradshaw Terrace Terminus) now points to the stops nearby they leave from, instead of just "Nothing leaves here".

### v1.103.600 · Get home in Darwin and Alice Springs, and every route on the map
<sub>13 December 2026</sub>

- Darwin and Alice Springs: tap your home stop and "Set as my home stop". Then "Get home" on the map lists the buses from the stops near you that reach home, soonest home first, with the walk to each stop and the time you get home.
- Every route is drawn on the map in its colour, so the network makes sense at a glance instead of being loose dots.
- "Timetable only" sits beside the bus button, and on a stop's card the timetable note comes before the times instead of under them.
- In the menu, the Melbourne-only tools step aside while you're on another city's map, with a line on how to get back to them.

### v1.103.599 · One data credit per city on the map
<sub>13 December 2026</sub>

- Live map: after the map changed to Darwin, the credit line at the bottom named both Transport Victoria and the NT Government. It now names only the city you're looking at.
- Plan a trip: when the replacement bus is a whole step, the note above the steps says the bus times are PTV's replacement timetable, instead of saying the times don't include the bus.

### v1.103.598 · Darwin and Alice Springs, for everyone
<sub>13 December 2026</sub>

- Live map: pick Darwin / Palmerston or Alice Springs from the City menu at the top. Every bus stop is on the map; tap one for its next buses from the NT timetable, in local time.
- In Darwin or Alice Springs the map changes to that city by itself when it finds you there, and back to Melbourne when you're home.
- The menu says which tools are Melbourne only (trip planner, boards, disruptions) while you're on another city's map.
- Darwin's stop times read "Palmerston" and "Casuarina via Parap & Museum" instead of "8 PALMERSTON".

### v1.103.597 · Trip steps say "replacement bus" when trains aren't running
<sub>13 December 2026</sub>

- Plan a trip: when buses replace trains over a whole step, its instructions now say "Take the replacement bus", "the next buses are…" and "I missed this bus", instead of describing a train that isn't running.

### v1.103.596 · "Get home" says so on phones
<sub>12 December 2026</sub>

- Live map: on a phone the new Get home button showed only an arrow. It now says "Get home".

### v1.103.595 · Get home in one tap
<sub>12 December 2026</sub>

- Live map: with a home station set, a new "Get home" button plans the trip from where you are to home. You get the last train tonight, a warning if your bus is the last for hours, and walking or taxi options if a connection has already gone.

### v1.103.594 · A weekly email with what's new
<sub>12 December 2026</sub>

- If you have an account, you'll get one short email on Sundays listing that week's changes, and you can reply to it with ideas or problems. Nothing in a week without changes, and every email has a one-click unsubscribe.

### v1.103.593 · Bus replacement sections go dotted on the map
<sub>12 December 2026</sub>

- Live map: where buses replace trains ("between West Footscray and Watergardens"), that stretch of the line is now dotted, and goes back to solid where trains run again. Tap it for the notice. Thanks to the rider at Tottenham who suggested it.
- Disruptions: each train line's card now shows how late its trains are running right now, from the trains' own live times ("Mostly on time · 1 train 9 min late").

### v1.103.592 · Warns when your connecting bus is the last one for hours
<sub>12 December 2026</sub>

- Plan a trip: when the bus or tram after your train is the last one before a long gap, the trip says so, with when the next one runs, so you know not to miss your train.

### v1.103.591 · Switch to the other station in one tap
<sub>12 December 2026</sub>

- Plan a trip: in "Other ways to finish", a suggestion like "Get off at Narre Warren instead" now has a "Switch to this way" button when the planner has that route, so your journey, alerts and Live Activity follow it.

### v1.103.590 · Live Activity follows your phone when the train's GPS lags
<sub>12 December 2026</sub>

- On a train, the Live Activity could sit on "At Westall, dwelling" after you'd reached Springvale, because the train's own position was behind. Now your phone's location (while the app is open and you've been moving with the train) places the train when it's newer, so the station, "dwelling" and stops-to-go stay right. The train's GPS is still used whenever it's up to date.

### v1.103.589 · No bus at your station? Other ways to finish
<sub>12 December 2026</sub>

- Plan a trip: when no bus runs after your train, a new "Other ways to finish" card checks the other stations your train stops at near your destination for a bus that's still running ("Get off at Narre Warren instead: bus 828 at 9:31 pm"), alongside walking and a taxi or rideshare.

### v1.103.588 · No bus after your train? Walk the last bit instead
<sub>12 December 2026</sub>

- Plan a trip: late at night the planner could pick a bus that had already stopped for the night. Once it finds there's no bus after your train, it now offers "Walk from Berwick instead · 2.3 km (~30 min)". One tap swaps the bus for the walk, and the journey is confirmed and ready to start.

### v1.103.587 · Town Hall: change here for Flinders Street
<sub>12 December 2026</sub>

- Stopping patterns: Town Hall now says "Change here for Flinders Street lines (underground link)", because it's joined to Flinders Street underground. State Library does the same for Melbourne Central.

### v1.103.586 · Start your journey even before every connection is confirmed
<sub>12 December 2026</sub>

- Plan a trip: "Start journey" no longer refuses with "Journey connections aren't confirmed yet". It starts straight away so the walk to your station and your train are guided, and tells you which part isn't confirmed. Add trip card works the same way.
- When there's no bus or tram after your train at all, it now says so ("No bus 828 you can catch after your train gets in at 9:25 pm") instead of "isn't confirmed yet".

### v1.103.585 · Each line's own notice at Southern Cross
<sub>12 December 2026</sub>

- Southern Cross board: an empty Regional Trains group now shows each line's own notice with its name, like "Swan Hill Line: Coaches replace trains" and "Bendigo and Echuca lines: Service changes". Before, one line's coach notice could read as if it covered the whole group.

### v1.103.584 · Southern Cross says why a line has no trains
<sub>12 December 2026</sub>

- Southern Cross board: when coaches replace a V/Line line's trains, its group no longer just disappears from Regional Trains. It says "No trains listed" with PTV's own notice, like "Coaches replace trains for part of the journey", linked to the details. This weekend that's the Geelong, Warrnambool, Bendigo, Swan Hill, Seymour and Shepparton lines.

### v1.103.583 · Send us a photo of a train's screen
<sub>12 December 2026</sub>

- Fleet PIDS: every train screen now has a "Got a photo of the real screen? Send it" link that takes a photo. Some screens, like the X'Trapolis 100, are our best guess until riders send pictures of the real thing.

### v1.103.582 · Ask Siri for Near me or to plan a trip
<sub>12 December 2026</sub>

- iPhone: say "Near me in TransitAlert" or "Plan a trip in TransitAlert" to Siri, or use them from Spotlight, the Shortcuts app or the Action button. The app opens straight on that page. They join "Next departures in TransitAlert" and "Any disruptions in TransitAlert". Needs the newest TestFlight build.

### v1.103.581 · Special trains to follow
<sub>12 December 2026</sub>

- No favourites yet? The Favourites tab in Fleet now suggests the special ones to start with: the X'Trapolis in Aboriginal artwork, the two Ride with Pride Siemens, and the Sprinters still in the old V/Line colours. Star one and you'll be told when it's out.

### v1.103.580 · Report liveries
<sub>12 December 2026</sub>

- Spotted a train, tram or bus in a special livery, like a wrap, an all-over ad or heritage colours? Tap "Spotted a special livery?" on it, or on its page in the fleet list. It goes to the review queue like any fleet correction, and the fleet list now always shows a Livery line, with "Not known yet" until someone tells us.
- Android beta testers: the update to 1.103.579 is ready in the app.

### v1.103.579 · Get-off alarms, and widgets that open what you tapped
<sub>12 December 2026</sub>

- Get-off alarms: on a planned trip in the iPhone or Android app, your phone sounds an alarm 3 minutes before your stop (or where you change) and again when it's due, even with no signal or the phone asleep. They go by the timetable, so check where you are before you get off. Turn them off in Settings.
- If riders reported Authorised Officers on your train, tram or bus in the last 30 minutes, the Live Activity says so, with a reminder to touch on your myki. It only ever comes from riders' reports on that service.
- Tapping a widget now opens what it shows: a stop widget opens that stop, Line status opens the alert, Nearby opens Near me. They used to open the app wherever you'd left it, and lock screen widgets seemed to do nothing.
- New lock screen button: Near me, one tap to the stops around you.
- Widgets show TransitAlert's own train, tram and bus drawings in place of the stock icons, and My Vehicles shows the actual train type.

### v1.103.578 · Live Activities show your platform, and say what you're on
<sub>11 December 2026</sub>

- While you wait, the Live Activity shows your platform in a little box like the station screens ("PLAT 3"). Once you're on, it shows the platform you'll arrive at ("ARRIVES PLAT 10"). Only when the platform is known from the live feed or V/Line, never guessed.
- Once you're on board, the top line says what you're on: "You're on VLocity · Set 38", "You're on HCMT · Set 28".

### v1.103.577 · The trip planner map fills with your trip
<sub>11 December 2026</sub>

- Plan a trip: the map was always zoomed too far out. It fitted your trip but rounded the zoom down a whole level, so the trip could fill only half the map. It now zooms in quarter steps, so the trip fills the map, and on a phone the map opens a bit taller.
- V/Line: at Sunshine the board said the 10:21 pm was going to Bacchus Marsh while the map said Wendouree, for the same train. Run 8159 goes to Bacchus Marsh on some days and Wendouree on others. The map now uses the stops the live feed reports, then the exact trip the train is running, instead of whichever day's copy came first.

### v1.103.576 · Live Activities draw your actual train, tram or bus, and say "Now arriving"
<sub>11 December 2026</sub>

- The Live Activity and Dynamic Island now show our own drawings from the loading screen: your actual EDI Comeng, X'Trapolis, Siemens, HCMT or VLocity, E-class or W-class tram, or hybrid or electric bus, instead of Apple's stock icons. Your vehicle rides the stop track to where you are.
- Once your train is within 500 m of the next station: "Now arriving at Glen Huntly". At your own stop: "Now arriving · your stop · get off here", with an alert. You still get "Ormond is next" one stop before.
- The HCMT drawing has its proper raked black nose, yellow band and grey cab, matched to photos. It's on the loading screen too.
- Once you're on board, alerts about catching that service stop: no more "Train to Flinders Street in 3 min" while you're already on it. "Your stop is next", cancellations and change warnings still come.
- A bus or tram you didn't lock is picked up when you're moving along its route at bus speed (walking beside it doesn't count). And if the live feed couldn't follow your bus, the ride ends once you're well away from its route, so the walk home starts.
- Made by Tyler Noble-Day (@comengfreak), now in the menu, with an Acknowledgement of Country. The About page has the full acknowledgement and a note that TransitAlert is for everyone.
- The drawn train on the Live Activity has its set number under it.
- iPhone widgets and the Live Activity: long station names and statuses shrink to fit instead of being cut off with "…" (Apple doesn't let widgets scroll text).
- V/Line: a train on the map without GPS (position estimated) now links to its row on the station's departure board, "On the map · position estimated". Tap it to jump to the train. Matched by the service's own trip and run number on the same line, never just by which train is closest.
- V/Line Live Activity: on a Traralgon train without GPS it said "Waiting for live stops" the whole ride, while the map was showing that very train. It now follows the train the same way the map does: GPS when there is one, its estimated position from live stop times when there isn't, matched by its own trip and run number.
- A Live Activity for a trip that never got going (still "Walk to …" or "Waiting for live stops" two hours in, and well past its planned time) now ends by itself instead of sitting on your lock screen for hours.
- Freight times show without signing in, in one box: the next planned freight at the top, tap a train for its details.

### v1.103.575 · Live Activities say when your train is at a station, how long it's been there, and when it left
<sub>11 December 2026</sub>

- On a Frankston train the Live Activity kept "Next: Kananook" after the train had left it. A station stayed "next" until 30 seconds after PTV's estimate, however late that was. The next station now comes from the train's own live feed and GPS.
- At a platform it says "At Kananook" with a timer counting how long the train has been there. When it pulls out: "Departed Kananook 8:24" for two minutes, counting down to the next station. A train running express through a station is never shown as at it.
- Metro's station codes in the Dynamic Island, where names were cut off: "FKN → OMD" instead of "Franks…", and the codes on the between-stations bar. The next station is always written in full. Off by default: turn them on in Settings → Live Activity.
- Caught a different train from the one you planned? Once you lock it, the planned train's alerts stop. You got "Platform change" for the 8:26 while on the 8:11.
- The trip card finds a train locked by PTV's run number (from 1.103.574).

### v1.103.574 · The trip card finds your locked train too
<sub>11 December 2026</sub>

- A train locked from Plan a trip showed "Locked to selected service" and "Waiting for live stopping pattern…" the whole ride. The lock held PTV's run number (952986), which the card couldn't turn into the train number (4986) the live feed uses. It can now, so the card shows your train, its stopping pattern and where it is.

### v1.103.573 · Train Live Activities follow your train even if you didn't lock it
<sub>11 December 2026</sub>

- A train trip you didn't lock stayed on "Catch it at Frankston" after the train had left. From its departure time it now follows the train planned from your station, with live stops when it's on GPS.
- Unless your phone says you're still standing at the station: then you missed it, and it keeps showing the next one to catch.

### v1.103.572 · Train Live Activities find your train from Plan a trip
<sub>11 December 2026</sub>

- A train trip from Plan a trip (Frankston to Ormond) sat on "Waiting for live stops" and "Live updates unavailable" the whole ride. The trip carried PTV's run number (952990) and the live feed calls the same train 02-FKN-…-4990, so they never matched. Both hold the train number, so the Live Activity now finds your train by it.
- If your train isn't sending GPS, the Live Activity uses the train planned from your station, then that run's own stop times, instead of waiting all trip.

### v1.103.571 · Your bus's next stop is right, even when its GPS is behind
<sub>11 December 2026</sub>

- On the 788 round Mornington the app said "next Surrey St/Main St" while the bus showed The Bays Hospital. Its GPS was about a minute old, and that loop passes Surrey St twice a minute apart. The next stop now only ever moves forward, so a late position can't send it back or ahead to the other visit.
- When you're on board and your phone's location is newer than the bus's, your phone places the bus. The app sends your location every 10 seconds while it's open (was 25), and the bus card refreshes every 10 seconds (was 20).
- The bus card shows the stop you just passed, ticked and greyed, above the next one.
- A walk to the stop ends when you're at the stop (within 60 m), not 150 m away, and not because the bus you locked drove past.
- Icons instead of emoji on the trip card and journey planner: done, locked, warnings, walking, fares and accessibility.

### v1.103.570 · Bus legs no longer say "No live departures found" when buses are due
<sub>11 December 2026</sub>

- A rider waiting for the 788 at Balcombe Grammar School saw "No live departures found" with buses due. The plan said "towards Frankston Station/Young St", PTV says "Frankston Railway Station/Young St", and the names had to match exactly. They're now compared without "Railway", and a bus heading to Frankston Station counts.

### v1.103.569 · Locked buses show their real fleet number
<sub>11 December 2026</sub>

- A rider's bus said "Locked to bus 10" when it was Ventura #1594. The app took the digits from the bus's number plate (BS10SL). It now shows the fleet register's number and operator: "Locked to bus #1594 · Ventura".
- A locked bus is now followed by its whole plate. Two buses with the same digits in their plates (BS10SK is #1593, BS10SL is #1594) can no longer be mixed up.

### v1.103.568 · Your whole ride as a line of stops on the lock screen
<sub>11 December 2026</sub>

- Across the top of the iPhone Live Activity: a dot for every stop from where you got on to your stop, like the route map over a train door.
- The line fills up to the stop you just passed, and the gap you're in fills by itself between the two stops. The next stop is white, and your stop is the ringed dot at the end with your arrival time.
- Buses and trams count the stops they had already passed before the app found them, so the line starts where you got on.

### v1.103.567 · Bus Live Activity no longer stuck on "Waiting for live stops"
<sub>11 December 2026</sub>

- If the live feed can't match your bus, the Live Activity now follows the bus that left your stop at the planned time. It shows that bus's stops and times, live where PTV has them.
- If that doesn't work either, it uses your phone's location to find the bus you're on, as it already did for trams.

### v1.103.566 · How long you wait to change
<sub>11 December 2026</sub>

- On a journey with a change, the iPhone lock screen now shows the wait: "CHANGE 11 min wait · Bus 788 5:31 at Frankston". It's worked out from when you'll really get off, plus the walk between stops.
- If the connection you planned leaves before you can get there, it says so in orange and gives the next one instead.
- In the app, the journey card has the wait on its own line too: "11 min wait at Frankston: Bus 788 leaves 5:31pm".

### v1.103.565 · Live Activity from your first step, with the whole stopping pattern
<sub>11 December 2026</sub>

- The iPhone Live Activity starts as soon as you start a journey. Walking to the stop, it says when to leave, counts down to your bus, and shows the next one if you miss it. It does the same while you wait to connect.
- On board it shows the station you just passed, the next one, and a bar that fills between them. Below that are the next stops with times, ending at yours, plus the train, tram or bus type.
- Fixed "Next: Kananook" between Bentleigh and Patterson. Metro's live feed sometimes leaves stops out, so we fill them in from the timetable with the live delay carried over. Those times show with a ~.
- Departure alerts are only sent for the leg you still have to catch. A bus you've already finished won't alert you again.
- Walking directions now cross main roads at traffic lights or a pedestrian crossing where there's one nearby. They tell you where to cross, and warn you when there's nowhere safe mapped.

### v1.103.564 · X'Trapolis 100 screen in Fleet PIDS
<sub>11 December 2026</sub>

- Fleet PIDS now has the original X'Trapolis 100 too. Its orange LED sign follows a live X'Trapolis 100: "The next station is Burnley", where it runs express, and "Arriving" as it pulls in. Long messages scroll across.
- We don't have photos of the real screen yet, so this is a best guess and says so. Send us photos and we'll match it.

### v1.103.563 · X'Trapolis 2.0 screens, redrawn from real photos
<sub>11 December 2026</sub>

- Fleet PIDS: the X'Trapolis 2.0 screens now follow a rider's photos of carriage 8105. The ceiling screen shows the destination in a line-coloured box with "Stopping all stations" underneath, and "Now arriving at" as the train pulls in. The strip above the doors lists every station ahead along the line, with open circles where other lines meet, and "To Carrum · Stopping all stations" and the clock along the bottom.
- It follows a live X'Trapolis 2.0 when one is reporting. Otherwise it shows the photos' own trip, Flinders Street to Carrum.

### v1.103.562 · Platform screen fits on a phone
<sub>11 December 2026</sub>

- On a phone, the next trains under the platform screen no longer write the destination over a long stopping pattern ("Stops all stations via the Metro Tunnel · Plat 3"). The pattern now sits on its own line under the destination.

### v1.103.561 · Half of Premium is now free
<sub>11 December 2026</sub>

- Free for everyone now, no sign-in needed: every Fleet PIDS screen (Siemens, Alstom Comeng, X'Trapolis 2.0 and V/Line, not just HCMT and EDi Comeng), Passing through (expresses and altered trains about to run through your station), and all 10 retro themes (Metro, Connex, Comeng, MET, VicRail and more). Live Activities have been free since 1.103.556.
- Premium keeps spotter alerts for more than one follow, two weeks of vehicle history, and real train numbers and workings.

### v1.103.560 · The original Siemens sign, from before the refurb
<sub>11 December 2026</sub>

- Fleet PIDS: the Siemens screen has a "Before the mid-life refurb" switch that shows the original sign, matched to Lachlan's photos of 50 real signs: blocky green pixel letters on a fine LED grid, with city trains in capitals run into "viaCITY" ("SANDRINGHAMviaCITY"). Live Siemens trains keep the refurbished white sign.

### v1.103.559 · Hurstbridge scrolls on the X'Trapolis sign, like the train
<sub>11 December 2026</sub>

- Lachlan's recording of Hurstbridge showed the real sign scrolls by name length, not width: names of 11 letters or more scroll (Hurstbridge, Montmorency, Victoria Park), 10 or fewer stay still (Camberwell, Heidelberg, City Circle). Clifton Hill stays still, as in the photos.

### v1.103.558 · Long X'Trapolis destinations scroll like the real sign
<sub>11 December 2026</sub>

- From Lachlan's recordings of the X'Trapolis sign: longer names such as Montmorency, Sandringham, Diamond Creek and Upper Ferntree Gully now scroll across from the right even when they'd fit, as the train does, and about twice as fast as before. Shorter names like Camberwell and Clifton Hill stay still.

### v1.103.557 · The X'Trapolis sign looks like the real one
<sub>11 December 2026</sub>

- The X'Trapolis destination sign is matched to Lachlan's photos of 16 real signs (Lilydale, Mernda, Belgrave, Clifton Hill and more): the train's softer orange, heavy narrower capitals set closer together, and a fine LED grid with a warm glow, instead of yellow-orange letters spaced wide apart on a coarse dot.

### v1.103.556 · Live Activities for everyone, and quicker to move on
<sub>11 December 2026</sub>

- The lock-screen trip (Live Activity and Dynamic Island on iPhone, the trip notification on Android) no longer needs you to sign in. Tap Start journey in the planner, or I'm on this on a tram, train or bus, and it's on your lock screen straight away.
- It updates about every 20 seconds instead of every minute, so Next station, the countdown and Your stop is next move on soon after the tram or train does, even with the phone locked.
- TestFlight builds now come with notes on what's new and what to try.
- Android beta app (the APK from the install page): when a newer one is out, the app tells you and gives you a Download button. Install it over the old one; your saved stops stay.

### v1.103.555 · TransitAlert for Wear OS watches
<sub>11 December 2026</sub>

- A TransitAlert app for Wear OS watches (Pixel Watch, Galaxy Watch and others): your saved stops' live boards, Nearby stops, Get there (tram or bus from where you're standing to a saved stop), Disruptions with replacement buses, and your starred vehicles.
- It works on the watch's own Wi-Fi or LTE when your phone isn't with you. Your saved stops and starred vehicles come across from the Android app.
- Free, like the Apple Watch app. It arrives with the next Google Play update.
- My vehicles widgets no longer say "Stopped at near …" for a vehicle parked away from a station.

### v1.103.554 · New widgets: Disruptions and Nearby; the Watch plans trips on its own
<sub>11 December 2026</sub>

- New Disruptions widget for iPhone and Android: delays, cancellations and buses or coaches replacing trains across Melbourne. Choose everything, or just Metro trains, trams, buses, V/Line or replacement buses. Bus stop closures and works are listed, but they don't make the count.
- New Nearby widget for iPhone: the next services from the stops closest to wherever you are, no saving needed.
- Apple Watch: Get there plans a tram or bus trip from where you're standing to any saved stop (walk, wait, ride, arrive), and Disruptions shows what's wrong on the network, all without your phone. There's a Disruptions complication for the watch face too.
- Widgets, the Watch and the lock-screen trip stay free. These arrive with the next TestFlight and Android update.

### v1.103.553 · Late-night help, and no false alarms when you lose signal
<sub>11 December 2026</sub>

- Planning a trip late at night when nothing's running, or when the best option is a 40-minute walk or a 45-minute wait, the planner now says so and suggests a taxi or rideshare instead of quietly offering the walk.
- Lose signal mid-trip (a tunnel, a black spot) and your trip card says it's on timetable and last-known times, instead of warning that you've missed your tram or that it's left the board based on data that stopped updating.

### v1.103.552 · Cast the platform screen from its corner; your trip says which route
<sub>11 December 2026</sub>

- The platform screen has a cast button in the bottom corner beside the clock, so you can put it on a TV without opening the options first (a rider's idea).
- Your trip said Next tram in 6 min at Luna Park without saying which tram. It now says Next route 16 tram, or the bus number for a bus.

### v1.103.551 · On the tram you locked? The trip card knows
<sub>11 December 2026</sub>

- Riding the tram you locked, the card could still say Next tram in 12 min, and warn that your tram had left PTV's departure board, which it had, with you on it. Now when your phone is with the locked tram (twice, at least 15 seconds apart) and away from the stop you got on at, you're on board: no departed warning, and the card counts down to your stop.

### v1.103.550 · Lock screen counts your stops
<sub>11 December 2026</sub>

- Before live stop times came in, the iPhone lock screen only said To Taylor St/Hawthorn Rd. It now shows your planned ride's stop count (8 stops to Taylor St/Hawthorn Rd) and arrival time until the live ones take over.
- While you waited for the tram, the count included the stops before yours. It counts only your ride now.
- Coming in the next iPhone test build: the stop count in larger, bolder text.

### v1.103.549 · I'm on this works on every live tram
<sub>11 December 2026</sub>

- Trams the map follows by GPS often come without a trip id, and that hid the I'm on this button on them. Without it you couldn't start a trip from the tram, so there was no lock-screen trip either. Every live tram with its stops now has the button, and the trip keeps the tram's run so the lock screen still has stops if the tram drops off the map.

### v1.103.548 · iPhone lock screen: your tram's route, colour and destination
<sub>11 December 2026</sub>

- The trip on your iPhone lock screen now shows Route 64 in route 64's own colour. It used plain blue whenever the tram couldn't be found, and the generic tram colour even when it could.
- When the tram couldn't be found, the title said Destination updating. It now uses where your trip says the tram is going (East Brighton/Hawthorn Rd), and shows the tram's number instead of repeating the whole leg name.
- Coming in the next iPhone test build: the route, where it's going and the next stop each get their own line, so nothing is cut short with …, and light route colours like route 16's get dark text.

### v1.103.547 · Tram trips no longer end a stop early
<sub>11 December 2026</sub>

- A tram or bus ride counted as finished once you were within 200 m of your stop. Tram stops can be 250 m apart, so it ended as you left the stop before yours (Elmhurst Rd for Hawthorn Rd/Balaclava Rd). It's 80 m for trams and buses now; train stations keep 200 m.
- A late tram could also end your trip early, because it passed its timetabled time at your stop while you were still on board. Only a live estimate counts now, on the trip card and on the iPhone lock screen.

### v1.103.546 · Your trip knows you're on the tram
<sub>11 December 2026</sub>

- Locked to a tram you got on somewhere other than the planned stop, the trip card still said Next tram in 5 min at Luna Park while you rode it. Moving along that tram's line, past where the ride starts and the right way, now counts as on board: the card counts down to getting off instead.
- Some trams' GPS ids are long internal numbers, which showed as Locked to tram 0316505146661004. The tram's real number is used now.

### v1.103.545 · Trip card readable with larger text
<sub>11 December 2026</sub>

- With larger text on a phone, the trip card squeezed Next tram in 6 min at Luna Park/The Esplanade into a column a word or two wide beside its buttons. The buttons now move under the text when they don't fit.

### v1.103.544 · Stamp and report on trams without GPS
<sub>11 December 2026</sub>

- Stamp ride said Couldn't stamp this tram on trams shown from TramTracker because their GPS is missing. They can now be stamped, and they're collected under their fleet number like any other tram. You still need to be on board and moving with it.
- On this service now reports work on those trams too, instead of waiting on a position the GPS feed doesn't have.

### v1.103.543 · Your phone finds the tram when nothing else can
<sub>11 December 2026</sub>

- Some trams late at night send no GPS and can't be placed by TramTracker or PTV, so the iPhone trip display sat on Waiting for live stops. While a trip display is running and the app is open, your phone's location now helps: once you're moving at tram speed, TransitAlert works out which service you're on and follows its stop times for the rest of the trip, even after you lock the phone.
- Your location is only sent during a trip you started, only with the permission you already gave for Near me, and is kept in memory for that trip only. It's never stored.
- Trips planned in Plan a trip also fall back to the service you picked, if the tram itself can't be found.

### v1.103.542 · Trams to Royal Children's Hospital get their stops
<sub>11 December 2026</sub>

- TramTracker writes Royal Children's Hospital and PTV writes Royal Childrens Hospital, so trams without GPS heading there were never matched to their service. An apostrophe no longer matters.

### v1.103.541 · Late-night trips follow tonight's tram, every time
<sub>11 December 2026</sub>

- 1.103.540 fixed some late-night trips but sent others to last night's tram. The lock screen now uses whichever day's service is actually running now.

### v1.103.540 · Late-night trips follow tonight's tram
<sub>11 December 2026</sub>

- PTV reuses service numbers every day, so after midnight a trip locked in Plan a trip could show tomorrow night's tram on the iPhone lock screen. It now uses tonight's.

### v1.103.539 · Stops for trams without GPS, take two
<sub>11 December 2026</sub>

- The match added in 1.103.538 only looked at trams that had already passed nearby, so most trams without GPS still had no stops. It now looks at the trams due around the time TramTracker gives.

### v1.103.538 · Trams without GPS get their stops more reliably
<sub>11 December 2026</sub>

- A tram placed from TramTracker is now matched to its service by the stop it's due at next and when, not just roughly where it should be. Route 64 trams running off timetable showed no stops, and the iPhone lock screen sat on Waiting for live stops.
- When only the timetable is known for your tram, the lock screen says Timetabled times instead of Live updates unavailable, and still shows your stops and arrival time.

### v1.103.537 · iPhone trip display keeps going when the tram has no GPS
<sub>11 December 2026</sub>

- On iPhone, the trip display on the lock screen and Dynamic Island said Live updates unavailable and Waiting for live stops for the whole trip when your tram wasn't sending GPS, which most of route 16 wasn't on 10 December. It now follows the tram where TramTracker places it, with its next stop and when you get to yours.
- If the tram can't be placed at all but you locked onto it in Plan a trip, it uses that service's own stop times from PTV, live where PTV has them.
- The Dynamic Island's title now reads Tram 64 instead of being cut off at Tram…

### v1.103.536 · More trams on the map when their GPS is missing
<sub>11 December 2026</sub>

- Yarra Trams' GPS feed often misses trams, especially at night. Tonight route 16 showed one tram while seven were running. The app already filled empty routes from TramTracker's stop times; it now does it for every route, so a route with one tram on GPS still shows the rest, marked as estimated.
- Typing the number of one of those trams finds it too (3528 on route 16 to Kew, for one), marked EST rather than LIVE, and it opens on the map even with Trams switched off.
- You can tap I'm on this on an estimated tram as well. If its position drops out mid-trip, your trip carries on from the timetable instead of saying you missed it.

### v1.103.535 · Type a tram number and it's found
<sub>10 December 2026</sub>

- Searching a tram's fleet number (like 3528) found nothing if Trams were switched off on the map. It now finds the tram whatever the map is showing, and opening it shows it on the map.
- A tram that isn't running right now still comes up, with its class. Tap it to see where it was last seen.

### v1.103.534 · Platform screens are quicker to set up
<sub>10 December 2026</sub>

- Choosing a station for the platform screen no longer means scrolling a list of 300. Type a few letters and press Enter, tap Use my location for the closest stations, or pick one you've shown before.
- The bar along the top of the platform screen is down to five buttons: Platform, Customise, Change station, Full screen and Cast. Train length, where the screen is on the platform, screen doors and V/Line trains are now in Customise.

### v1.103.533 · Already on board? Tap I'm on this. And cast the screens to a TV
<sub>10 December 2026</sub>

- Most people open the app after they've got on. Open any live tram, bus or V/Line train on the map and tap I'm on this, then pick the stop you're getting off at. Your trip starts straight away: a countdown to your stop, a warning as it comes up next (on trams, a reminder to look for cars), and Plan the rest from there for your next connection. Metro trains are next.
- The platform screen, the stop screen and the TV board have a Cast button. In Chrome on a computer it sends the screen straight to a Chromecast or Google TV. Anywhere else it shows the link to open in the TV's browser and how to mirror your phone to an Apple TV or Android TV.
- Fixed: once your stop's time had passed, the trip card said “Get off in 1 min ago”. It now just says Get off at your stop.

### v1.103.532 · Steamrail tours in your calendar
<sub>10 December 2026</sub>

- Every Steamrail tour on the Heritage trains page, and on the stations they leave from, has an Add to calendar button. It adds the day to your phone's calendar with a reminder at 6pm the night before. Asked for on TikTok: “If you track steamrail tours I will use it”.
- Heritage trains aren't in any live feed, so there's no live position for them. If you see one running, post it in Sightings so people further down the line know.

### v1.103.531 · Nearby stops on your Apple Watch
<sub>10 December 2026</sub>

- The Apple Watch app has a Nearby screen: the stops and stations within about 500 m, closest first, with their routes and how far away they are. Tap one for its live departures, no saved stop needed. It checks your location once when you open it.
- Comes with the next iPhone beta build.

### v1.103.530 · Your starred vehicles on Apple Watch, and fairer V/Line uptime
<sub>10 December 2026</sub>

- The Apple Watch app lists your starred trains, trams and buses under your saved stops: which line each is running on and where, or where it’s parked. Comes with the next iPhone beta build.
- The Status page stopped logging a 10-minute V/Line “outage” every morning. V/Line’s feed starts about 4:34am on weekdays and just before 6am at weekends, so TransitAlert now waits until then before judging it.

### v1.103.529 · The Status page lists past live tracking outages
<sub>10 December 2026</sub>

- transit-alert.com/status now shows the last week of live tracking outages: which feed, when it went down and came back, how long it lasted and how it failed. For example, today’s SmartTrack bus outage from 7:20am to 2:56pm, when the feed had almost no buses in it.
- A feed that drops out every few minutes shows as one outage, and a feed that didn’t restart after its normal overnight pause counts from when it should have restarted, not from the middle of the night. Jury 522 asked for this.

### v1.103.528 · A “My vehicles” widget for your starred trains, trams and buses
<sub>10 December 2026</sub>

- Add the new My vehicles widget to your iPhone home screen or lock screen to see where your starred vehicles are: which line they’re running on and where, or which yard they’re sitting in. Tap one to open it on the map.
- Needs the next iPhone app update. Open the Fleet page once after updating so the widget knows your favourites.

### v1.103.527 · Shared links say what they are
<sub>10 December 2026</sub>

- Send someone a trip or a live tram, train or bus and the preview in iMessage, WhatsApp or Messenger now names it: “Follow this Route 86 tram to Bundoora RMIT live” or “Flinders Street → Box Hill”, instead of a generic TransitAlert card.
- A journey from a street address only shows the suburb in the preview, never the address.

### v1.103.526 · A welcome email when you get Premium
<sub>10 December 2026</sub>

- Whether you buy Premium on iPhone or Android or someone gives it to you, you get one email saying it's on, what's included, and where to start.

### v1.103.525 · Favourite trains: "out of Frankston Stabling, starting a run"
<sub>10 December 2026</sub>

- When a train you starred comes out, the notification says where it had been sitting and the run it's starting: "X'Trapolis 2.0 Set 5 is out of Frankston Stabling · Starting a run: Frankston 3:42pm → Flinders Street (Frankston line). First run in 3 days." If it wasn't in a yard, it says what it's running.

### v1.103.524 · Your lock screen counts down to your tram or train, with delays and disruptions
<sub>10 December 2026</sub>

- Before you're on board, the Live Activity is about catching it: "Catch it at Malvern Rd/Glenferrie Rd", a countdown to when it reaches your stop, and how far off it is ("2 stops away · 4 min late"). Once you're on, it switches to the next stop as before.
- A late service shows an orange "4 MIN LATE" tag, and a disruption on your route shows underneath ("Route 72: trams diverted"), on the lock screen and in the Dynamic Island.
- The new look needs the next iPhone beta build; the countdown data starts with this update.
- On "departures near you", a direction that uses more than one platform lists each train's platform.

### v1.103.523 · Tap a train near you to see your platform's next trains
<sub>10 December 2026</sub>

- On "departures near you", tapping a Metro train now opens that station's board with the train's direction first ("Platform 1 · To the city": the next few trains that way), then the next few the other way. Tap any train there to open that train. Jury 522 voted 6–0 for it.

### v1.103.522 · A notification when live tracking goes down, and when it's back
<sub>10 December 2026</sub>

- New "Live tracking outages" notification: when SmartTrack bus tracking, or Metro, Yarra Trams or V/Line live tracking, goes down, you get one note ("SmartTrack bus tracking is down · Down since 7:18am, timetable times still work"), and one more when it's back. Nothing in between, and Quiet hours are respected. On for new devices; turn it on under Notifications if you already have them set up.

### v1.103.521 · Buses say when SmartTrack is catching up
<sub>10 December 2026</sub>

- After today's SmartTrack outage, Transport Victoria's bus tracking came back with only a handful of buses while it clears a backlog, and the map called that "live" over an empty city. In the daytime, when the whole state's feed has under 100 buses, the map now says SmartTrack is catching up and only some buses are showing. Timetable times still work.

### v1.103.520 · Getting the new iPhone build out
<sub>10 December 2026</sub>

- Behind the scenes: the iPhone app's build settings are fixed, so the next TestFlight build (journey steps and tidy stop names on your lock screen) can go out.

### v1.103.519 · Waypoints along your train, and tidy tram stop names
<sub>10 December 2026</sub>

- Plan a trip: tap "Show waypoints" on the map to see the junctions, tunnel portals, viaducts, yards and signal boxes your train passes, with what each one is ("Caulfield junction · Frankston line splits from the Pakenham and Cranbourne lines"). Tap again for every crossover and level crossing too, and again to hide them. "Along the way" lists them in the order you pass them. From OpenStreetMap.
- On your lock screen and trip display, tram stops read "Dandenong Rd/Hawthorn Rd" instead of "48A-Dandenong Rd/Hawthorn Rd" or "Hawthorn Rd/Dandenong Rd #48", and your stop is recognised whichever way round PTV names it, so "stops left" counts properly.

### v1.103.518 · Your lock screen shows the rest of your journey
<sub>10 December 2026</sub>

- The iPhone lock screen and Dynamic Island only knew about the tram or train you were on. They now show what comes next too: "Then: Walk 900 m to Malvern → Train 2:31pm from Malvern (Pakenham line)". When you get off, it says what to do next. Comes with the next iPhone build; it also shows on an Apple Watch's Smart Stack.
- Trams and buses now say "Next stop" there instead of "Next station".

### v1.103.517 · The HCMT and EDi Comeng train screens are free
<sub>10 December 2026</sub>

- Fleet PIDS (the screens inside the trains) was Premium only, behind a sign-in wall. The HCMT and EDi Comeng screens are now free for everyone, live data included, no account needed. The other fleets show a small note instead of a whole-page wall.
- On iPhone, Fleet PIDS was missing from the menu altogether. It's back, with the two free fleets.

### v1.103.516 · Say what the Authorised Officers are doing, and if they were rough
<sub>10 December 2026</sub>

- On a train, tram or bus, "What's happening?" now also has "Authorised Officers writing fines" and "Authorised Officers being rude or rough".
- Picking or seeing "rude or rough" reminds you officers must show their ID card if you ask, and links to how to complain or challenge a fine.

### v1.103.515 · Ride safe on tram and bus trips too
<sub>10 December 2026</sub>

- The Ride safe reminders only showed on trips with a train in them, so a tram-only trip (where looking for cars before stepping off matters most) had none. They now show on every trip.

### v1.103.514 · Late trams stay on the board until they reach your stop
<sub>10 December 2026</sub>

- A late tram no longer vanishes from the stop's board once its timetable time passes. If its live GPS shows it hasn't reached your stop yet, it stays listed as "Running late · still on its way", with how far away it is, the same as late buses. Trams are matched by the fleet number PTV gives each run.
- Your trip on the iPhone lock screen named the tram's destination as "Destination updating". It now shows where the tram is going. ("Next stop" instead of "Next station" for trams and buses comes with the next iPhone build.)

### v1.103.513 · Locked trams show their stops; the filters match the buttons
<sub>10 December 2026</sub>

- Lock a tram on a trip and its stops now show. Before, every locked tram said "Live stops for this tram aren't available yet" and the iPhone Dynamic Island only said "Waiting…": the app never sent where the tram was, and sent its class ("B2") instead of its fleet number ("2022").
- Tram GPS is often poor, so once you're on board your phone's GPS counts the stops left. It only decides you're on board after your phone has stayed with the tram while you both moved, so a tram pulling in beside you at the stop doesn't count.
- Ride safe: every trip plan ends with a few short reminders. Hold on, because trams and buses can brake suddenly. Look for cars before getting off a tram in the road. Touch on and off. When your stop is next on a tram, the trip card says to check for cars before you step off.
- Turn Trains (or Trams, Buses, V/Line) off with the buttons at the top and the Filters panel now shows that network as off, instead of every line ticked and "Filters All". Ticking a line in it turns that network back on.

### v1.103.512 · EDI Comeng destination sign redrawn from real photos
<sub>10 December 2026</sub>

- The EDI Comeng front sign now looks like the real one: pale green LED dots in normal case ("City Loop", "Flinders Street"), not amber capitals. Drawn from 41 photos of the sign Lachlan sent in. Thanks Lachlan!
- Fleet PIDS has an EDI Comeng "Outside the train" preview with every sign from those photos, "Not In Service" and "Special" included.

### v1.103.511 · Outages shown when zoomed out; the dashed line explained
<sub>10 December 2026</sub>

- Zoomed out, the map doesn't load buses, so it said "Live" while SmartTrack was down. It now says SmartTrack is down at any zoom, if you have buses switched on.
- Tap a dashed line on the map (next to the Upfield line, for one) to see what it is: a second way some of that line's trains reach the city. Before, only a mouse hover said so. Lachlan asked.

### v1.103.510 · Interchanges on the HCMT line diagram
<sub>10 December 2026</sub>

- The HCMT onboard line diagram marks interchanges with a ring, as on the train: Caulfield, Town Hall, Footscray, Sunshine and the rest. Lachlan's idea.
- The website no longer calls Premium "invite-only". It says where to get it: a one-off A$2 in the Android app.

### v1.103.509 · Siemens destination sign redrawn from real photos
<sub>10 December 2026</sub>

- The Siemens front sign now looks like the real one: white mixed-case lettering with a soft glow ("Flinders Street", "Flemington Racecourse"), not amber capitals. Drawn from 35 photos of the sign Lachlan sent in.
- Fleet PIDS has a Siemens "Outside the train" preview with every destination from those photos.

### v1.103.508 · SmartTrack named when bus tracking is down
<sub>10 December 2026</sub>

- Bus tracking outages now name the system riders know: "SmartTrack bus tracking down since 7:20am" on the map, Disruptions and the Status page.

### v1.103.507 · Bus tracking down since 7:20am, said everywhere
<sub>10 December 2026</sub>

- Transport Victoria's live bus tracking has been out since about 7:20am: their feed still updates, but with one bus in it instead of about a thousand. The map, Disruptions and the Status page now say when the tracking went down ("Bus tracking down since 7:20am").
- The Status page counted the bus feed as up because its clock kept ticking. A feed that's on time but nearly empty now counts as down there too.

### v1.103.506 · Live buses down: caught with fewer trips listed too
<sub>10 December 2026</sub>

- 1.103.505's check waited for 100 running trips, but this morning's bus feed listed only 35 alongside its one bus. It now compares the two: far fewer vehicles than running trips means the tracking is down.

### v1.103.505 · Live buses down: said even when the feed keeps ticking
<sub>10 December 2026</sub>

- This morning's bus feed kept sending updates with just one bus in them, so 1.103.504's check (a feed that stops updating) didn't catch it. When a live feed lists far more running trips than vehicles, the app now says Transport Victoria's tracking is down.

### v1.103.504 · Says when live buses are down; coaches are coaches
<sub>10 December 2026</sub>

- This morning Transport Victoria's live bus feed stopped updating. The map just showed no buses, with nothing to say why. Now, when a live feed stops updating, the map and the Delays page say Transport Victoria's live tracking is down and timetables still work.
- V/Line notices where coaches replace trains are now headed "Coaches replace trains" on the map's alert card and on Disruptions, not "Buses replace trains".

### v1.103.503 · HCMT destination sign matches the real one
<sub>9 December 2026</sub>

- The HCMT's destination sign on the train card now looks like the one on the train, from Lachlan's recordings: soft green with a glow, the destination first and then "Via Metro Tunnel", each fading up and down in turn. Thanks Lachlan!

### v1.103.502 · One line for a Metro Tunnel closure in alert summaries
<sub>9 December 2026</sub>

- PTV posts one Metro Tunnel closure as a Sunbury notice and a separate Cranbourne & Pakenham one. Alert summaries now put them together: "Sunbury, Cranbourne & Pakenham — works", and the heading reads "Affected: Sunbury, Cranbourne, Pakenham" without the stray "line".

### v1.103.501 · Plan a trip shows where you are; plainer progress
<sub>9 December 2026</sub>

- Plan a trip's map shows you as a blue dot (when location is already allowed), with a Near me button that zooms to you and the nearest station, stop or bay you board at, and says how far it is.
- Between stops, the train card and your journey now say "just left", "a quarter of the way", "halfway", "most of the way" or "almost there", not "about 40% of the way".

### v1.103.500 · Faster live map and boards
<sub>9 December 2026</sub>

- Live buses, trains, trams and V/Line no longer wait on Transport Victoria's feed when it's slow. Some map refreshes were taking 5 to 18 seconds. The app now answers straight away with the copy from a few seconds ago while the newest one loads.
- Departure boards work the same way, so a board no longer stalls for several seconds every time its times are refreshed.
- Fixed an error on the station and stop screens on iPhone when the screen's keep-awake was released.

### v1.103.499 · Journeys end by themselves when you arrive
<sub>9 December 2026</sub>

- A journey that finishes with a walk now ends on its own when you reach the end of that walk, instead of waiting for you to tap End.
- The purple bus interchange screen keeps the station's trains on screen at the bottom, and only lettered bays (Bay A, Bay G) open in that look.

### v1.103.498 · "Change here for" only names lines going your way
<sub>9 December 2026</sub>

- On a city-bound Pakenham train, Caulfield now says "Change here for Frankston", not Cranbourne too: the Cranbourne line split off at Dandenong, behind you. Every interchange works this way, in both directions, and lines that only part ways inside the City Loop or the tunnel aren't counted.

### v1.103.497 · Trip card keeps up with your train: no more next stop behind you
<sub>9 December 2026</sub>

- A rider at Carnegie was told the next stop was Murrumbeena. The train's reported position can be minutes old, and the card trusted it. Now it only steps back on a fresh position, and once you're on board your own phone's GPS keeps it with you: at a platform it says "Now at Carnegie", and between stations it names the one ahead.

### v1.103.496 · A bus interchange screen like the purple one at Berwick
<sub>9 December 2026</sub>

- Stop screen has a new look for buses, Bus interchange (purple), modelled on the bay displays at stations like Berwick: route, destination, scheduled and departing times, the clock, and the station's next trains along the bottom.
- Opening the stop screen for a lettered bay from Near you goes straight to that look, titled with the bay.

### v1.103.495 · Earlier stops go back to where the train started; new iPhone widgets
<sub>9 December 2026</sub>

- "Show prior stops" goes all the way back to where the train started, through the Metro Tunnel too: a Sunbury-to-Pakenham train lists every stop from Sunbury, even when no timetable for it was found.
- iPhone beta: two new widgets, Stops grid (your saved stops as tiles, like the Android widget) and Platform screen (a saved station's next train, the way the platform display shows it). They come with the next TestFlight build.

### v1.103.494 · "Change here for Cranbourne and Frankston"; how late sits beside the time
<sub>9 December 2026</sub>

- A train's stop list names the lines you can change to at each interchange ("Change here for Cranbourne and Frankston" at Caulfield) instead of "Change for other lines".
- When a train is running late or early, the difference ("+3 min") sits on the left beside each stop's time.

### v1.103.493 · Sunbury, Cranbourne and Pakenham works on one card
<sub>9 December 2026</sub>

- The three lines run through the Metro Tunnel as one, so works notices covering the same hours now share one disruption card on the map instead of two or three.

### v1.103.492 · Tap a train to open that train; trip card no longer hides under the alert
<sub>9 December 2026</sub>

- On the departures near you, tapping a train opens that actual train on the map. If it hasn't set off yet, you're told where it's waiting and when it leaves, instead of a timetable popup.
- "Show live bus on map" opens the bus you locked onto, not whichever one on the route is closest.
- Arriving alerts name a train by where it's going ("Train to South Yarra in 3 min"), works turnbacks included, not by its line.
- With a disruption alert showing, the trip card stays below it and at most half the screen. Its header no longer lets the stop list show through while you scroll.

### v1.103.491 · Less flashing when you zoom the map
<sub>9 December 2026</sub>

- A rider said zooming made the map flash black. While the next zoom level loads, the gaps now show the map's own colour, and more of the old map stays on screen until the new one arrives.

### v1.103.490 · Walks follow the streets, with turns and the real time left
<sub>9 December 2026</sub>

- Walks on Plan a trip follow footpaths and streets instead of a straight line through people's houses.
- On the walk you're doing to your destination, the trip card shows the distance left along the streets, when you'll get there, and the next turns ("Turn left onto Gloucester Avenue · 510 m").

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
