# TransitAlert changelog

Every TransitAlert update since the first commit on 13 April 2026: 798 entries, up to version 1.103.739. The same notes are in the app at [transit-alert.com/changelog](https://transit-alert.com/changelog).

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
| [15–21 December 2026](changelog/2026-12-15.md) | 97 |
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

## 15–21 December 2026

### v1.103.739 · Glance says Now
<sub>21 December 2026</sub>

- Glance shows Now for a train that's due or still at the platform, instead of "1 min ago".

### v1.103.738 · Cleaner, easier to read
<sub>21 December 2026</sub>

- One typeface across the app: times, set numbers and run numbers no longer switch to a typewriter font.
- Departure boards show a train's type once: "X'Trapolis 100 (6-car) · Set 891 + Set 969". A train that's about to arrive says Now, not "1 min ago".
- Disruptions say Planned works instead of "Works · 1" on every line, and delays show in whole minutes.
- Glance no longer lists the same tram twice when the live feed sends it twice.
- Fleet screens: the HCMT sign has an Any Metro station switch, so it can say Craigieburn or anywhere else, just for fun. Thanks to Joseph for the idea.

### v1.103.737 · Named trains
<sub>21 December 2026</sub>

- Tap a train that carries a name and it now says so: X'Trapolis sets like "Dale Attwell" and "Iramoo", and the V/Line Sprinters named after Victorian sportspeople, including the two running Stony Point.

### v1.103.736 · No dark flash on any map
<sub>21 December 2026</sub>

- Zooming the trip planner, boarding-spot, track and passport maps no longer flashes black while the streets load. The live map already had this fix.

### v1.103.735 · Tram and bus plans come back sooner
<sub>21 December 2026</sub>

- Planning a tram or bus trip to somewhere new does its look-ups at the same time instead of one after another, so the first answer arrives sooner.

### v1.103.734 · New to Melbourne? How to pay
<sub>21 December 2026</sub>

- The Start here page has a short guide for visitors: paying with your bank card or phone, tapping on and off, the Free Tram Zone and getting off a tram safely.
- Open it from transit-alert.com/visitors.

### v1.103.733 · Weekend works on your saved trips
<sub>21 December 2026</sub>

- From Thursday midday, the trip planner warns you if buses replace trains or there are works on a saved trip's line that weekend, and on which days.
- Train trips only for now. Long-running notices like car park closures are left out.

### v1.103.732 · Flemington Racecourse is on the map
<sub>21 December 2026</sub>

- Flemington Racecourse station is now on the live map past Showgrounds. Tap it for its trains on race days and event notices.
- It was missing because its trains only run on race days.
- Settings has a Show freight trains switch, to hide planned freight on station boards. It stays on unless you turn it off.

### v1.103.731 · Your trip, even with no signal
<sub>21 December 2026</sub>

- In the iPhone and Android apps, if your phone closes TransitAlert in a tunnel, the No connection screen now shows your trip first: where to get on and off, and the planned times.
- It's saved the moment you start or change a trip, so it's there even if you lose signal straight away. Times are from the plan, so they won't show delays.

### v1.103.730 · Freight at Tottenham says it runs through
<sub>21 December 2026</sub>

- Freight trains at Tottenham now say they run through and don't stop. Before, the label missed that because ARTC's plan splits their trip in two there.

### v1.103.729 · Missed your tram? And freight at every station it runs through
<sub>21 December 2026</sub>

- Trip planner: if you miss your first tram or bus, one tap moves your trip to the next one. If another route gets you to the same stop sooner, one tap switches to that instead.
- Tap Footscray, Werribee, Laverton, Craigieburn, Lara, Broadford and other stations freight runs past, and you'll now see the freight trains due. ARTC's plan has no exact time there, so we show the times either side.
- Each freight train says whether it runs through or waits there, with times like 2:42 pm. The Long Island steel and Apex quarry trains have no public times, so they're listed without any.
- Anzac station no longer lists freight trains. They belong to a freight loop near Laverton with the same name.

### v1.103.728 · Stops and door sides come first
<sub>21 December 2026</sub>

- Tap a train on a station board and its next stops, platforms and door sides now come before the run number and carriage codes.
- Opening "All stops" shows the door side for every stop where it's known, not only the next five.
- Saved stops, widgets and the Watch no longer show a notice about works at a different station, unless it affects the trains on your line.

### v1.103.727 · Boards tell you when the last one home is close
<sub>20 December 2026</sub>

- From 8 pm, train, tram, bus and V/Line boards show the last services leaving in the next 90 minutes, at the top. It only lists one if nothing later from that stop gets to the same place.
- The times come from tonight's timetable, so check the live board for cancellations.

### v1.103.726 · Getting the next iPhone update ready
<sub>20 December 2026</sub>

- In the next iPhone update, Apple's own rating pop-up can appear once you've used the app on a few different days. It never comes up during a trip.

### v1.103.725 · Quicker trip plans
<sub>20 December 2026</sub>

- Trams and buses show up sooner in the trip planner, most of all when you plan from a place someone has planned from recently.
- Walking directions no longer wait on the slowest of three route checks.
- Coming in the next iPhone update: if your iPhone closes the page to save memory, the app won't keep reloading over and over in the background.

### v1.103.724 · A short version of the terms
<sub>20 December 2026</sub>

- New here? You can now read a one-minute version of the terms of use before you start, or the full version. The terms themselves haven't changed, so if you've already accepted them you won't be asked again.

### v1.103.723 · Trains that go into the city and back say so
<sub>20 December 2026</sub>

- Tap a train on a station board that goes round the city and home again, and it now says Frankston → City Loop → Frankston, not Frankston → Frankston.

### v1.103.722 · Links you can read, and tidier country trips
<sub>20 December 2026</sub>

- Some links, like Call under a V/Line trip, were dark blue on black. Every link is now easy to see in every theme.
- On country trips, the walk at the end is now listed after the train. A walk of a few metres to the station you picked isn't listed at all.
- Settings: the name box under Your places no longer sticks out past its card on phones.

### v1.103.721 · Trip planner: your options come first
<sub>20 December 2026</sub>

- On phones, your trip options are now at the top of the planner, not under the form and the notices. Your trip is one line, with Edit to change it.
- Each option says when to leave and, once it's known, when you get there.
- Nothing is called Fastest until trams and buses have been checked too.
- Station boards on phones give the destination more room, so more trains fit on the screen.
- A notice about one delayed train goes away once that train is long gone, and car park notices sit below ones about your train.

### v1.103.720 · TransitAlert is on the App Store
<sub>20 December 2026</sub>

- TransitAlert is now on the App Store, free for iPhone, iPad and Apple Watch. The install page, shared links and the demo page take you straight there.
- Fixed the demo page's Google Play link, which didn't open.
- Coming in the next iPhone update: the side the doors open shows small on your lock screen for the whole ride, then bigger when your stop is next. It only shows at stops we've checked.

### v1.103.719 · Routes 12 and 109 on the right streets, and bus 0-192 found
<sub>20 December 2026</sub>

- The map drew tram routes 12 and 109 along La Trobe Street every day. That's only their New Year's Eve detour. The map now draws the tracks each route uses that day.
- Tap a tram that's away from its usual tracks and it says so, with the diversion notice if there is one.
- Search a bus by the number painted on it however you write it: 0-192, 0192, O192 or 192 all find the same bus.

### v1.103.718 · Long trams bend round corners
<sub>20 December 2026</sub>

- Zoom in and a long tram, like an E class, now bends round corners section by section.
- Track that several tram routes share, like St Kilda Road, is now one plain grey line. A route's own colour shows where it runs alone, or all the way along when you pick it.

### v1.103.717 · Trams run on their tracks
<sub>19 December 2026</sub>

- Zoom in on the live map and trams now sit on the real tram tracks, on the side they're travelling, and follow the bends like trains do.
- Tram routes show both tracks, one each way, with every curve.
- A tram that's off its route, like on a diversion, still shows where its GPS puts it.

### v1.103.716 · Stops and times for trams that had none
<sub>19 December 2026</sub>

- About a quarter of live trams showed no stops, so your trip couldn't count them down. They now use that tram's own timetable, with live times where there are any.
- Trams and buses show how far they are to the next stop, like trains do.
- A bus three stops away no longer says "Arriving".

### v1.103.715 · Says when your ride is being held up
<sub>19 December 2026</sub>

- If your train, tram or bus hasn't moved for 3 minutes, your trip says so: "Stopped near Windsor for 3 min". Only when its live GPS proves it.
- Lost signal on board? After 90 seconds the stop count goes by your phone's GPS instead of freezing on the old number.
- Waiting for a bus you haven't locked uses its live GPS when it has some, and says plainly when it's only going by its times.
- About says where freight times come from, and that they're always free.

### v1.103.714 · How many stops left, where your train is, and freight times are back
<sub>19 December 2026</sub>

- On board, your trip now says how many stops are left: "Get off in 6 min at Hawthorn Rd · 3 stops", then "The next stop is your stop", then "Now arriving · this is your stop". If the bus isn't on live GPS, your phone's GPS counts them.
- While you wait: where to get on and which platform, when it arrives, the two after it, how many stops away it is, the stop it just left and how far it is to the next one.
- It says your train, tram or bus "arrives" in a minute, not "leaves".
- Planned freight times are back, free for everyone. They come from ARTC's train plan; freight often runs early, late or not at all.
- Sightings is out of the menu. Quick reports about your own ride or stop stay.
- The Dynamic Island said "Due" next to a 7 minute countdown, because your stop was the next one. Now it only says Due within 2 minutes.
- The lock screen's "Arriving" and "Nearly here" while you wait follow the same rule.

### v1.103.713 · Planned freight times are off for now
<sub>19 December 2026</sub>

- Freight times from ARTC's train plan are off until we have ARTC's permission to show them. They were always free to see. Riders' freight sightings are still on.
- About & data sources now says plainly what's free.

### v1.103.712 · See how late your connection is
<sub>19 December 2026</sub>

- On the lock screen, the train, tram or bus you change to now shows how late it's running, like +4 min.
- Coming in the next iPhone and Android app updates: the same plus for the ride you're on, in the small Dynamic Island and the Android trip notification.

### v1.103.711 · No more waiting for tomorrow's bus
<sub>19 December 2026</sub>

- Plan a trip checks the last bus or tram against when your train really gets in. If it'll have gone, that way isn't shown, or it shows the walk instead when it's close.
- A wait of more than 90 minutes at a change no longer counts as a connection.
- On a trip you've started, you're told as soon as the last service will have gone, how long the walk is from there, and you can tap to find another way.
- Late at night, walking is offered when it gets you there at least 20 minutes sooner than anything running.

### v1.103.710 · Catch the earlier train when you're early
<sub>19 December 2026</sub>

- If you get on an earlier tram or bus than planned, your trip and lock screen now look for an earlier connection you can make, instead of leaving you waiting for the one in the plan.
- Your trip moves on to the next step after you get off a tram or bus, even if your phone was locked the whole way. It could still tell you to get on where you started.
- The lock screen no longer counts past your stop to the next one. When you get off, it keeps your next step up until that service leaves.
- Opening the app after your phone's been locked refreshes your stops straight away.
- An arrival on another day now says which day.

### v1.103.709 · More ways to get there, and how long you'll wait
<sub>19 December 2026</sub>

- Plan a trip shows up to four different ways at once, each marked fastest, medium or slowest with how many minutes longer it takes.
- It looks for a way with more tram, more bus and more train, including a tram or bus to the station where you'd change, and leaves out repeats of the same lines.
- Every way shows how long you wait at each change, with long waits and tight changes pointed out. The one with the shortest waits is marked, and you can sort by it.
- A bus that's running without GPS now opens from its stop, placed where its stop times put it and marked as an estimate. If you're on it, press "I'm on this" and your phone's location follows your stops.
- The trip you're on no longer squashes the planner's title on a phone.

### v1.103.708 · Steadier lock screen while you wait
<sub>19 December 2026</sub>

- If your train's GPS pauses while you're waiting, the lock screen keeps counting down to it instead of saying live updates are unavailable.

### v1.103.707 · Know what's coming while you wait
<sub>19 December 2026</sub>

- Your trip now says where to get on, which platform, how long to go and how late it's running.
- Once your train, tram or bus is on GPS, your trip also shows which one it is, how far away it is, and when it's nearly here or at your stop.
- The lock screen names the train you're waiting for, with its type and set number, even if you haven't locked onto it.
- Trips only say a train is at a station once it has been seen standing still. Before that it's "pulling into" or "now arriving".
- Door sides for your stop show on your trip without opening anything on the map, and now for trams too, where we've checked the side.
- A service running late on your trip stays the one you planned on the lock screen, with its delay counted from the timetable.

### v1.103.706 · Faster bus stops
<sub>19 December 2026</sub>

- Bus stops show their times first. Labels like "on the road" and "not started yet" can fill in a couple of seconds later, instead of holding up the board.
- Picking a route at a stop keeps that route's services on screen while the rest load, instead of blanking the board.

### v1.103.705 · Clearer trip plans, quicker Southern Cross boards
<sub>19 December 2026</sub>

- Trip planner: the same bus is no longer offered twice when PTV also lists it under a combined route, such as 207 and 200-207 combined.
- Trip planner: SkyBus is called SkyBus, not just Bus with no name.
- Southern Cross: the board no longer waits on V/Line's website for platforms. They're added once they load, and stay through one failed load.

### v1.103.704 · Safer walking directions, quicker alerts
<sub>19 December 2026</sub>

- Walking directions now check for busy road crossings on walks where the check used to fail, including some in the city and Footscray. A route that couldn't be checked is no longer picked as the safest.
- Disruptions open without waiting for PTV when the list was loaded in the last 2 minutes. The newest list loads in the background.
- Platform display: the station search fits on a phone screen.

### v1.103.703 · Fewer freezes
<sub>19 December 2026</sub>

- Fixed two ways the app could stop responding for several seconds while the server read or saved its vehicle trip history.

### v1.103.702 · Near me is quicker after an update
<sub>19 December 2026</sub>

- The first person to open Near me or a trip's accessibility details after an app update no longer waits 3 to 4 seconds.

### v1.103.701 · V/Line loads fast after an update
<sub>19 December 2026</sub>

- V/Line boards and trips no longer take 10 seconds or more to load just after we update the app.
- Lock screen trips on V/Line trains do far less work behind the scenes.

### v1.103.700 · V/Line trips finish properly
<sub>19 December 2026</sub>

- On a V/Line train, your lock screen trip now finishes after you arrive. It could sit on "Waiting for live stops" for over an hour.
- If a V/Line train drops out of the live feed partway, the trip shows its timetabled stops.
- Security updates to the tools that build the app.

### v1.103.699 · Ginifer stamps work
<sub>19 December 2026</sub>

- You can now collect the Ginifer station stamp. The station was missing from the check-in list, so the app thought you were at St Albans. Thanks to the rider who reported it.
- Fixed one cause of slow spells: some behind-the-scenes checks could freeze the server for a couple of seconds.

### v1.103.698 · Cleaner app pages, and work on slow spells
<sub>19 December 2026</sub>

- Once you have the app, it no longer tells you how to get the app.
- The map and boards sometimes stall for several seconds. We've given the server more room and it now records what it was waiting for, so we can track the cause down.

### v1.103.697 · A tidier iPhone app
<sub>19 December 2026</sub>

- The iPhone app no longer points you to extras it doesn't offer yet, such as on the sign-up, fleet and X'Trapolis 2.0 pages.
- Settings no longer says favourite fleet alerts are only for Premium. Free accounts can follow trains, trams and buses too, up to the free limit.

### v1.103.696 · Less waiting when the live feed is slow
<sub>19 December 2026</sub>

- When Transport Victoria's live feed is slow to answer, the map and departures now use the last update for up to a minute instead of making you wait for the new one.

### v1.103.695 · Trains first on your Watch and widgets
<sub>19 December 2026</sub>

- Car park and footpath closures no longer sit on top of the departures on your Apple Watch and home screen widgets. Delays, cancellations, replacement buses and lift outages still show.

### v1.103.694 · Locked out by the three-device limit? Not any more
<sub>19 December 2026</sub>

- Premium works on three devices at once. If you'd reinstalled the app, cleared a browser or lost a phone, the old ones still counted and you couldn't sign in. Now you can sign out the device you've used least recently, right from the sign-in page.
- Account now lists your devices: when each one signed in and was last used, with a Sign out button for each.

### v1.103.693 · Better on bad signal
<sub>19 December 2026</sub>

- If your signal drops while a screen is loading, you'll see that your connection dropped out, and the screen opens by itself once it's back. It used to say TransitAlert had stopped and wait for you to tap.
- Fixed a cause of the whole app pausing for a few seconds at a time: working out which V/Line trains are usually loco-hauled held everything else up.

### v1.103.692 · If we go down, we'll say so
<sub>18 December 2026</sub>

- If TransitAlert can't be reached, you'll see our own page saying so, instead of a "502 Bad gateway" error. It takes you back by itself when we're up.
- If it happens while the app is open, the last times stay on screen with a note saying how old they are and that they aren't updating.
- Our backup now also takes over when the main server is on but its internet link drops, not only when the server is off.
- Stamping a train and reporting what's happening on board: you're no longer turned away because the live dot is running behind the train you're on. Thanks to the two riders who reported it.

### v1.103.691 · A map that looks like a map
<sub>18 December 2026</sub>

- The bay and the Yarra are blue, parks are green, and main roads and freeways stand out from side streets.
- Suburb and street names are clearer, in all three looks: Original, Midnight and Daylight.
- The map credit is now a slim line at the bottom instead of a white bar.

### v1.103.690 · Streets back on the map
<sub>18 December 2026</sub>

- Fixed: the new map could show trains and trams with no streets behind them.
- If the streets don't load, the simpler map now takes over by itself.

### v1.103.689 · A new map underneath
<sub>18 December 2026</sub>

- Every map now uses OpenFreeMap, built from OpenStreetMap: streets and names stay sharp at every zoom.
- Original, Midnight and Daylight are still in Map appearance, redrawn on the new map.
- The Satellite look is gone: we couldn't find an aerial photo of Melbourne we're clearly allowed to use. If you had it on, you'll see Original.
- The City Loop track map now sits on the dark street map instead of the photo.
- If the new map can't load on your phone, a simpler one takes its place.

### v1.103.688 · Problems glow on the map, and where your bus is now
<sub>18 December 2026</sub>

- The live map lights up what's wrong: a vehicle running late glows amber, one that's very late or stuck glows red, and one riders have reported something on glows purple. Tap it to see what's happening.
- Current disruptions light up where they are: "an ill passenger at Westall" makes Westall glow, and buses replacing trains light up the whole stretch. Tap it to open the alert.
- The glow is steady, not flashing. Turn it off in Settings under Highlight problems on the map.
- Bus and tram boards say where the next few services are now: "4 stops away · near Smith St/Johnston St".
- What riders say at a stop or station is now above the departures, and you can report Authorised Officers at a stop.
- The planner remembers how you sort your trips (Fewest changes, Step-free and so on).
- Shopping centres read SC ("Chadstone SC"), like the bus signs.

### v1.103.687 · Recent searches, and Ballarat to Frankston in one change
<sub>18 December 2026</sub>

- Plan a trip: a place typed at one end of a V/Line trip ("Frankston") now uses the nearest station of any kind. Ballarat to Frankston is V/Line to Southern Cross, then the Frankston line, as a rider asked, not a detour via Dandenong.
- The change step at Southern Cross names the Metro train you're changing onto.
- Recent searches: tap an empty From or To box, or the map's search, to see your last stations, bus stops, tram stops and places. They stay on your phone; tap Clear to remove them.
- Tram and bus boards say when a service is set down only (it won't pick you up) or pick-up only.

### v1.103.686 · Rider reports you can undo, "Moving again", and what riders say on the board
<sub>18 December 2026</sub>

- On a service: a new "Moving again" report, shown beside an older "Stopped / held" with how long ago each was, the newer one first. "Undo mine" takes back a mistaken tap, and the on-board check counts down the seconds.
- Tram and bus departure boards show "Riders say: very crowded" on a coming service, from riders already on it.
- Stops and stations: report a broken myki reader, a lift out, crowding, antisocial behaviour or a medical emergency while you're there. Authorised Officer sightings stay on vehicles only.
- More riders on one packed train can report at once, even when their phones share a mobile network.
- My reports: telling us a fixed report is still broken puts it back in front of us, and you can turn on "My reports" in Notifications to hear when we reply, ask a question, or a report is about to close.
- Alstom Comeng trains show their destination sign as the real one looks: glowing orange letters ("Craigieburn", "Footscray"), from a rider's recordings.

### v1.103.685 · Clearer notifications that say what's actually happening, and bus replacements on your trip
<sub>18 December 2026</sub>

- Notification titles say what's actually happening: "Stop 12 closed", "Not stopping at Richmond", "Not running Carlton to South Melbourne", "Turning back at Dandenong", "Major delays up to 45 min". Tram and bus ones too: "Buses replace trams Melbourne Uni to West Preston", "Ends at Wattle Park".
- An updated notice says what changed ("now up to 30 min late", "getting worse", "easing", "new end time", "stations changed") instead of just "(updated)".
- On a trip, a PTV notice about one particular train shows first as "Your train: …" to the people on it, and isn't shown to people on other trains.
- Bus replacements: notices worded "buses are replacing trains between…", "will replace", "in both directions" or "Flinders Street/City Loop and…" now reroute the journey planner and show the replacement bus stops on the map.
- Bus replacement cards lead with the sentence that says where buses run ("Buses are replacing trains between Ringwood and Belgrave"), not the whole notice.
- Your own trains: while one turns round at the end of the line, its label and pop-up show the run it's about to start, not the one it just finished.
- Shared station and own-train links: a new visitor skips the welcome tour and sees what was shared, like other shared links.

### v1.103.684 · Your own trains get the real-train box, and shared links open straight to what was shared
<sub>17 December 2026</sub>

- Your own trains get the same box on the map as real trains: the route, which way it goes (via the City Loop or the Metro Tunnel), the train type and the times. Tap one for a panel like a real train's, with its sign, line and the stops still to come. Thanks Lachlan for the idea.
- Share a stop, station or trip and a friend who opens it sees it straight away, with a proper preview in Messenger and other apps, instead of the welcome tour first.
- Platform display at Southern Cross: Sandringham trains now show, on the Werribee, Williamstown & Sandringham card. Customise has a new Line groups option to switch back to the old cross-city groups (Frankston, Werribee & Williamstown).
- A train cancelled only between two stations shows as cut short, not cancelled. Disruptions past their end time say "Ended", and evening works name the day once.
- If the server is briefly down you see a plain "TransitAlert isn't answering right now" message instead of code errors, and screens wait for it to come back before reloading.
- Smaller fixes: dialogs fit on iPhone screens, a shared own-train link can't add the same train twice, the navy station screen keeps long V/Line destinations, and the Long Island steel train shows at every station it runs through.

### v1.103.683 · The backup server takes over properly when the main one goes down
<sub>17 December 2026</sub>

- Some people saw a bad gateway error tonight: the main server crashed, and while the backup took over, requests it passed to the crashed server hung instead of being answered by the backup. The backup now checks every 2 seconds that the main server is still there, and the moment it isn't, answers everything itself. Sorry to anyone who hit it.

### v1.103.682 · Your own trains on the platform display
<sub>17 December 2026</sub>

- Platform display: Customise, then Show my own trains from the live map. Your trains appear at the stations they stop at, in time order with the real ones, both ways if they run back and forth. Their pattern line says it's your own train, with its star and name. Off unless you turn it on, so a screen on a TV never shows them by surprise.
- Someone opening a shared train link for the first time now sees the terms first; the question about adding the train waits until after.

### v1.103.681 · Your own trains: train types, share links, and hide them
<sub>17 December 2026</sub>

- Your own trains can be a Comeng, Siemens Nexas, X'Trapolis 100 or 2.0, HCMT, or a heritage Hitachi, Harris or Tait. The type shows on the label unless the name already says it.
- Share: tap your train, then Share, and send the link. A friend who opens it is asked first, then the same train runs on their map in the same place as on yours, on their device only.
- A train that leaves later says so on its label (leaves in 8 min). Show them on the map turns them all off without deleting them, and Remove all clears them.

### v1.103.680 · Put your own trains on the live map
<sub>17 December 2026</sub>

- A rider's idea: Map layers, then Your own trains. Pick a line and one of its real stopping patterns, give it a name (say Comeng 586), and choose when it leaves. It runs along the real track at timetable speed, and can keep running back and forth with a few minutes at each end.
- Only you can see your trains, on this device. They're marked with a star and a dashed ring so they're never mistaken for real trains. Tap one to see where it's heading or remove it. Up to 8 at a time.

### v1.103.679 · An empty platform shows the trains leaving from other platforms
<sub>17 December 2026</sub>

- Platform display: when the platform you picked has nothing departing, the screen now lists the next four trains from the station's other platforms under the message, with their platform and minutes, as the station screens do.

### v1.103.678 · Stops all via City Loop, as the station screens say it
<sub>17 December 2026</sub>

- Platform display: trains that go round the City Loop and stop everywhere now read Stops all via City Loop, the station screens' own wording, so it fits beside the time.
- Stopping list (pre-2023): a station an express runs through still shows ---, and a screen reader now says its name and not stopping.

### v1.103.677 · Cropping hides part of the platform display and lays the rest out again, at normal size
<sub>17 December 2026</sub>

- Crop now hides what you trim and lays the rest of the display out again to fill the screen, at normal text size: nothing zooms, nothing gets squashed, nothing extra is cut off. Crop 40% off the bottom and the top 60% fills the screen as the display would draw it on a taller one.
- Pinch and drag is now Zoom in, and still zooms. Crop, zoom and shrink all stay in the display's link.

### v1.103.676 · Cropping the platform display fills the screen, with no black bars
<sub>17 December 2026</sub>

- Crop: what you trim is gone and the rest fills the whole screen. Cropping only the bottom or one side used to leave black bars, which looked like the crop hadn't worked. If the crop is a different shape from the screen, a little more comes off the other two sides, evenly, so text never gets squashed. Stretch to fit exactly is still there.

### v1.103.675 · Trains leaving Flinders Street round the Loop say via City Loop
<sub>17 December 2026</sub>

- At Flinders Street and Southern Cross, a train that goes round the City Loop on its way out (Glen Waverley via Flagstaff, Melbourne Central and Parliament; Upfield via Parliament first) now says Stops all via City Loop, as the station screens do. It only said so for trains heading into the city. Not said at Parliament, Melbourne Central or Flagstaff, where you're already in the Loop.

### v1.103.674 · The navy screen's next trains keep via Loop
<sub>17 December 2026</sub>

- Stopping list (pre-2023): a later train going round the Loop reads Stops All via Loop; it was cut off at Stop… beside the Next Train To box.

### v1.103.673 · The navy station screen shows the next train to the City Loop and Southern Cross
<sub>17 December 2026</sub>

- Stopping list (pre-2023): a Next Train To box beside the next trains, as on the real screen at Richmond, with the next two trains that reach the City Loop and Southern Cross, their platforms and minutes. Not shown in the Loop, at Southern Cross itself, or when the display is set to one platform.

### v1.103.672 · An empty platform looks like the real screen: large, centred, with the no-trains sign
<sub>17 December 2026</sub>

- Set to a platform with nothing due, the platform display shows No trains are departing from this platform large and centred under a crossed-out train, with the clock in the corner, like the station screens.
- Every look says No trains departing from this platform when it's set to a platform with nothing due (they all said No trains in the next while).

### v1.103.671 · Platform displays closer to the real thing: No trains departing from this platform, City Loop, and the navy screen's details
<sub>17 December 2026</sub>

- A platform with nothing due says No trains departing from this platform, as the station screens do.
- At Flinders Street a train going round the City Loop is signed City Loop again (it showed its last stop instead).
- Stopping list (pre-2023): stations an express runs through show as --- in their place, the platform's name runs across the top when one is picked, and Please Stand Behind The Yellow Line runs along the bottom with the clock, as on the real screens. The pattern line added under the destination in 1.103.670 is gone: those screens didn't have it.
- Make your own train: a pattern of Not taking passengers signs Do not board, with Not taking passengers, please don't board under it.
- The dashed line carrying the stopping pattern from one column to the next sits exactly on the line now; it was thinner and a little to one side.

### v1.103.670 · Crop or shrink the platform display to fit any screen, and every Loop train says via City Loop
<sub>17 December 2026</sub>

- Customise → Crop or fit the screen: trim the top, right, bottom or left and the rest fills the screen. Or Crop by hand: pinch to zoom and drag to move on a phone or tablet (mouse wheel and drag on a computer), and it shows live. Saved in the link, so a TV opened with it stays cropped.
- Shrink, and a My TV cuts off the edges button: the whole display drawn a little smaller, so a TV that cuts off its edges shows the clock and the bottom line again.
- Every train in the list that goes round the City Loop first now says via City Loop, not just the next one, and the Stopping list (pre-2023) look shows the pattern under the destination, like the real screens.

### v1.103.669 · Platform display offers every platform, even ones that only see a train now and then
<sub>17 December 2026</sub>

- The platform picker lists every platform the station has, from the official station list, not only the ones the next 20 trains use. Ormond's middle platform 2, used both ways now and then, never showed up before. If no train is due there, the screen says so.
- The first-time hint (tap, move the mouse or press C to customise) stays until you do one of those, or 45 seconds, and is bigger on a TV. It used to go after 7 seconds.

### v1.103.668 · Platform display looks are buttons now, under their section names
<sub>17 December 2026</sub>

- Customise shows every look as a button under its section (Station screens today, Older station screens, Easy to read, TransitAlert's own), with the one showing now highlighted, instead of a 32-line dropdown. The arrows above still step through them.

### v1.103.667 · Every platform display look in one menu, with arrows to flick through them
<sub>17 December 2026</sub>

- The Stopping list (pre-2023) look now starts at the station you're at, like the real navy screens did. At Richmond it started at the next stop.
- The Look menu lists all 32 looks in four sections (Station screens today, Older station screens, Easy to read, TransitAlert's own) instead of eight with More looks… hiding the rest. It's now at the top of Customise.
- Arrows beside the Look menu, and the left and right keys on a keyboard or TV remote, step through the looks so you can see each one live.

### v1.103.666 · Waiting for a train counts down to one going your way
<sub>17 December 2026</sub>

- At a station with the line both ways (Balaclava on the Sandringham line), waiting could count down to a train going the other way (to Southern Cross when you were heading to Sandringham). It now only counts a train that goes on to your stop, shows how many stops away it is and where it is now, and Miss it? Next is one going your way.

### v1.103.665 · Waiting for a bus: the right direction, how far off, and where it is
<sub>17 December 2026</sub>

- At a stop served both ways (like Gardenvale Station on route 630), waiting counted down to a bus going the other way. It now only counts a bus that goes on to where you get off, and Miss it? Next is one going your way too.
- A bus or tram that has already gone past your stop (by its own live times) is dropped, and the countdown moves to the next one.
- Waiting shows how many stops away your bus or tram is and where it is now.
- Your trip no longer locks onto a bus that left without you: leaving the stop only counts as boarding within a few minutes of it being due, and alongside it when it has GPS.
- iPhone (next app update): the Dynamic Island says 3 stops away and where your bus is while you wait, instead of Waiting.

### v1.103.664 · Trams tell you when to get off; stops left always on the lock screen
<sub>17 December 2026</sub>

- On a tram without GPS, the Live Activity now says Now arriving at your stop from its live time, so you know to get off.
- A waiting badge for a planned train shows its line (Sandringham line), not the whole leg name cut off.
- iPhone (next app update): the lock screen keeps the number of stops to go while you ride, and your stop and arrival time stay when a disruption line is showing. The Dynamic Island says 5 stops instead of a bare 5, and names your stop over the arrival time.
- iPhone (next app update): trams say Tram and Be at the stop by instead of Train and platform, and a train with no vehicle yet no longer shows Fleet not confirmed as its type.

### v1.103.663 · Trams without GPS follow the track on the map
<sub>17 December 2026</sub>

- A tram placed from TramTracker (no GPS) drew its path as straight lines between stops, cutting across every corner. It now follows its route’s real track line, like trams that send GPS.

### v1.103.662 · Tram Live Activities read like the tram's own stop signs
<sub>17 December 2026</sub>

- Tram and bus stops on the lock screen are named by the cross street (Grimshaw St, not Grimshaw St/Plenty Rd), so the next few stops fit instead of being cut off.
- Stops at a landmark read as the landmark (Southern Cross Station, Central Pier), and the destination reads as a place (Waterfront City) where its last stop names one.
- Long stop names are no longer cut mid-word before they're shortened.
- The tram's class shows (You're on E-class · Tram 6049) instead of the tram number twice, and W-class trams get their own drawing.
- Disruption notices with a heading that says nothing (Planned Disruption) show what's actually happening instead.

### v1.103.661 · V/Line boards say how each line usually runs too
<sub>17 December 2026</sub>

- V/Line station boards now show the same Usually at this time line as Metro boards, from TransitAlert’s own observations at this hour on similar days.

### v1.103.660 · How your line usually runs, on every train board
<sub>17 December 2026</sub>

- Train station boards now say how each Metro line usually runs at this hour, from TransitAlert’s own live observations on similar days: for example, Frankston on time 84%, avg 2 min late. Tram and bus stops already showed this; trains were recorded all along but never shown.

### v1.103.659 · Stopping list fits long station names
<sub>17 December 2026</sub>

- The Stopping list (pre-2023) look now lists stops in columns of eight like the real screens, and each column is as wide as its longest name, so stops like Williamstown Beach no longer get cut off.

### v1.103.658 · The old navy platform screen is back
<sub>17 December 2026</sub>

- New look for station screens: Stopping list (pre-2023), the navy screen Metro platforms showed before the current design. Destination, scheduled time and countdown across the top, every stop in columns of eight, and the next two trains along the bottom. Pick it under More looks.

### v1.103.657 · XPT at Southern Cross
<sub>16 December 2026</sub>

- New in Settings → Notifications: XPT at Southern Cross, off unless you turn it on. About 20 minutes before an XPT arrives from Sydney or leaves for Sydney you'll get a heads-up with the time and whether it's running late, plus a push if that run is cancelled.

### v1.103.656 · XPT alerts: delays, cancellations and coaches
<sub>16 December 2026</sub>

- New in Settings → Notifications: XPT (Melbourne–Sydney), off unless you turn it on. You'll hear when an XPT is cancelled, running 15 min or more late (again at an hour), with Transport for NSW's reason and when it's due, and about coach replacements or trackwork the day before.

### v1.103.655 · iPhone Live Activities update again
<sub>16 December 2026</sub>

- Live Activities on the lock screen had stopped updating since 15 December after a saved file was damaged. They work again, and a damaged file can no longer stop them.

### v1.103.654 · Ride stamps verify the GPS trace
<sub>16 December 2026</sub>

- Ride stamps now check that location readings are recent, in order and show real movement before recording a vehicle. This makes stamps more reliable while reducing false matches from stale or inconsistent GPS data.

### v1.103.653 · Vehicle ride stamps handle live GPS timing better
<sub>15 December 2026</sub>

- Ride stamps compare your location with the vehicle position from the same moment, so GPS readings collected while a bus or tram is moving are less likely to be mistaken for being off board.

### v1.103.652 · Metro Tunnel labels and stopping patterns corrected
<sub>15 December 2026</sub>

- South Kensington no longer gets mislabeled as part of the Metro Tunnel when it is only the start or end of a train's run.
- Train labels now show the Metro Tunnel route only when the train actually travels through the tunnel.

### v1.103.651 · Shared trips show where you're getting off, live
<sub>15 December 2026</sub>

- Share the train you're on during a trip and the link now carries your stop. Whoever opens it sees "Meeting at Caulfield · due 12:07 am (17 min) · 59 min late" at the top, updating as the train moves, so they don't have to keep asking for your ETA.
- The chat preview leads with it too: "Meet me at Caulfield · carriage 9038".

### v1.103.650 · Flinders Street tracks join up
<sub>15 December 2026</sub>

- The lines on the map broke in the middle of Flinders Street: each line stopped short and started again a few metres on, and the pink Sandringham line ended well before the grey Werribee and Williamstown lines picked up. They now run straight through the platforms.

### v1.103.649 · Tap a stop on your train to see its board
<sub>15 December 2026</sub>

- On the train you're riding, tap any stop in Your trip to open that station's live board. Across the top: when your train gets there, the platform, and how late it's running.
- Getting off early? "Get off here" on that board ends your trip there; stop alerts, the lock screen and your share message all follow. This replaces the "Getting off earlier?" list.

### v1.103.648 · Getting off earlier, and a share message that says it all
<sub>15 December 2026</sub>

- Getting picked up partway? On your train in Your trip, pick "Getting off earlier?" and choose the stop. Your trip, stop alerts and the lock screen all switch to it.
- Sharing the train you're on now says your stop and when you get there, and how late it's running: "I'm on a Pakenham line train, getting off at Caulfield about 12:07 am. It's running 59 min late. I'm in carriage 9038 (car 1 of 7)." Nothing to cut out before you send it.
- "Copy message" copies just those words with no link, for a quick running-late text. The message shows under the buttons so you can see it first.

### v1.103.647 · Map labels show the whole journey
<sub>15 December 2026</sub>

- Tap a train and its label shows the whole trip it's running, not just the current leg: "Sunbury → East Pakenham" for a Metro Tunnel train that changes number at Town Hall, with the route ("Via Metro Tunnel", "Via City Loop", "Via Altona Loop"), the train ("HCMT Set 46") and when it left and gets in. Late trains say how late; timetable-only times say so.
- Trams and buses: "96 · East Brunswick → St Kilda Beach" with the tram class and number, or the bus company and number.
- V/Line labels add the train ("VLocity Set 80").

### v1.103.646 · Lock screen disruptions about your trip
<sub>15 December 2026</sub>

- The disruption line on your lock screen is now about your trip: a problem at a stop still ahead of you comes first, then your connection ("Your change: Route 733 diverted"), then a lift or access problem at your stop ("At Clayton: Lift out of service"), then line-wide alerts. Major ones always come first.
- Works on a stretch you're not riding (the far end of the line) no longer take the line.
- While you're waiting for your train, tram or bus, the lock screen now shows its disruption too.

### v1.103.645 · Your places: Home, Work, School, friends
<sub>15 December 2026</sub>

- Save Home, Work, School and friends' places in Settings → Your places. They come first in the trip planner: tap the box and pick one, or type "home", "work", "uni" or a friend's name.
- Private to you: kept on your device and, signed in, your account, so they follow you to your other devices. Never on your public profile, and a trip you share doesn't include their exact spot. Addresses stay hidden in Settings until you tap Show.

### v1.103.644 · Plan from the train you're on
<sub>15 December 2026</sub>

- On a locked train, "Plan from <next stop>" opens the planner from the next station, leaving when your train gets there, so you can find a faster connection or another way home without getting off first.

### v1.103.643 · Shopping centres in search
<sub>15 December 2026</sub>

- Search for Chadstone, Southland, Northland, Eastland, Fountain Gate, Highpoint, Knox, The Glen, Monash, Deakin, Melbourne Uni and more: they come first, pinned at their bus stop or interchange, so the planner starts and ends there.
- HCMT trains now show all seven carriages on your trip card, so the app can say which car you're in from the front.
- Type a VLocity set number ("VL73") in search to find that train on the map.

Older updates: pick one above, or go straight to [8–14 December 2026](changelog/2026-12-08.md).
