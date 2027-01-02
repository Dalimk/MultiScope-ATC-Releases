# Changelog

Player-facing release notes for **MultiScope ATC**. Newest first.

This is the curated, plain-English changelog. It highlights what changes for you as a controller. Minor internal and tooling work between these versions is not listed.

---

## v0.47.1 Patch Notes

First of all, a Happy New Year! Thank you for playing, for all your reports and for your continuous support. Together we will create an awesome MultiScope year.

Fixes for holding stacks, runway changes, AUTO approach and voice, and a new points balance in multisector.

**Controls**
- New: the pilot asks "confirm right heading two seven zero" if a turn goes much the long way round.
- New: say "the long way round" with the turn and the pilot does not ask.
- New: the pilot asks "confirm climb" if you climb an arrival above FL100 while it is with approach.
- The voice bar is amber for both questions.
- New: the TID has a PRES key after you press HDG. It enters the heading the aircraft is flying.
- The heading list opens at the heading the aircraft is flying.
- The heading list always has a selected heading, shown to the degree.
- The Remote TID page says so when the firewall blocks port 8781.
- Fixed: the Remote TID refused a browser on the same PC.
- Fixed: a speed without the word "speed" was ignored, as in "heading two seventy, two twenty knots".
- Fixed: the pilot asked for the speed when "speed two hundred" was heard as "speed hundred".
- Fixed: "heading two hundred and ten" was read as 200, and "flight level one hundred and fifty" as FL100.
- Fixed: "direct ARTIP then heading two seventy" gave the direct and the heading at once.
- Fixed: "descend flight level one fifty then reduce speed" reduced the speed at once.
- Fixed: "turn right, I say again, right heading two seven zero" was read as a request to repeat.

**Area control (multisector)**
- Arrivals from two different stacks can swap landing slots on the same runway.
- After a runway change is approved, arrivals already in the air are planned on the new runway too.
- In a runway change, the old runway takes arrivals until the first slot on the new one.
- Fixed: every arrival behind a holding aircraft joined the stack, even with little delay.
- Fixed: arrivals descended to FL070 before joining a stack and had to climb through the aircraft in it.
- Fixed: an arrival joining a stack always went on top, even if it was closer to the fix.
- Fixed: expected approach times in a stack could move hours ahead.
- Fixed: an arrival could join a stack on a heading and fly away from the fix.
- Fixed: aircraft on their way to a stack did not move up into an earlier free landing slot.
- Fixed: area control turned an early arrival several times to lose one delay.
- Fixed: an arrival could stop its descent for slower traffic ahead to the same IAF and be handed over too high.
- Fixed: arrivals lost time they did not need to lose after one of two landing runways closed.
- Fixed: the landing runway in use could stand empty just before a second one opened.

**Approach**
- REDUCED INBOUND FLOW gives the time the runway closes, for example "REMOVE ARR RWY 18C AT 20:55".
- In Offline Real World, INBOUND FLOW OVERLOAD comes half an hour before a peak lands, with the time the runway opens.
- The requests to add or remove a departure runway also give a time.
- Fixed: COSYS did not ask for a transfer level when an arrival would be handed over above FL100.
- Fixed: an agreed transfer level overruled the level an aircraft got in a holding stack. It is cancelled when the aircraft joins the stack.
- Fixed: an arrival could land on a new landing runway before it was open.
- Fixed: when you play arrival, the AUTO feeder handed over aircraft on an S-turn while they were flying away from the field.
- Fixed: when you play arrival, the AUTO feeder sped up late arrivals to 250 knots.
- Fixed: when you play arrival, the AUTO feeder descended arrivals early and climbed them again for departures.
- Fixed: the AUTO feeder could hand over an arrival at FL060 instead of FL050.
- Fixed: the AUTO feeder kept arrivals above the departures when the QNH was below 1013.
- Fixed: AUTO approach held departures low under descending arrivals they could climb over.
- Fixed: AUTO approach could stop a departure at the level of other traffic.
- Fixed: an AUTO arrival could wait for another aircraft that had no room to move.
- Fixed: after TAKE OVER in a replay, AUTO approach could put an arrival in front of yours.
- Fixed: you could get a sector violation inside the purple line of the 36R Area.
- Fixed: Rotterdam traffic stopped above the 36R Area stayed at that level until the delegation ended.
- Fixed: a pilot too high for the glideslope said "unable to intercept the localizer".

**Traffic**
- Multisector: two medium aircraft get take-off slots 60 seconds apart instead of 90 if their SIDs split early.
- Multisector: departures held at the gate leave in an order that mixes their SIDs.

**Academy**
- The lesson tells you when a transfer is refused because of the aircraft's heading.
- Fixed: a lesson could refuse an instruction it had asked for earlier.
- Fixed: Basic training 4 sent SAS1543 back to its route before EZY3226 had turned away.

**Radar and screens**
- Text in search fields is shown in capitals.
- Fixed: the conflict lines could disappear up to 4 seconds before the loss of separation rings came on.
- Fixed: menus and panels were mirrored on computers set to Arabic, Hebrew or Persian.

**Career**
- Multisector: a landing gives 5 points for the feeder's part and 12 for the arrival part.
- Multisector: a departure or a transfer to Rotterdam always gives 5 points.
- Multisector: one feeder or one arrival position earns about the same in a busy hour, also for your rank and experience.
- Multisector: every extra position you hold earns more.
- Earlier sessions keep their score and experience.

**Multiplayer**
- Fixed: a pilot's voice changed when one player handed the aircraft to another.

**Crash reports**
- A crash report says why the game log is missing.

---

## v0.47.0 Patch Notes

New multiplayer lobby, LOAD GAME screen, career rank card and measure line settings.

**Controls**
- CONTROLS is split into MOUSE, MEASURE, AIRCRAFT, RADAR, WINDOWS and GAME.
- New: change the measure line shortcuts under MEASURE.
- New: DRAG and DOUBLE CLICK switches for measure lines. DOUBLE CLICK is off by default.
- Removed: holding the right mouse button to start a measure line.
- SETUP on the TID works while paused.
- After a go-around or a cancelled approach, a direct to an approach fix by voice needs a runway. If you leave it out, the pilot asks, for example "confirm vectors runway 27".
- Say "affirm" and the pilot flies to the fix for that runway.
- Fixed: a check-in interrupted by push-to-talk was lost with automatic UCO on.
- Fixed: a settings search always showed every EDIT ON RADAR button.

**Approach**
- AUTO approach ends the S-turns from ARTIP to runway 27 at the threshold when 36C is used for departures.
- Fixed: the game could freeze with AUTO approach.
- Fixed: AUTO approach kept departures low under arrivals far above them.
- Fixed: a departure release could be given for 1000 ft.

**Traffic**
- Removed: flights between Schiphol and Rotterdam in single sector.
- Fixed: an ILS clearance prevented sector violations in a neighbour's airspace and in transfer buffers.
- Fixed: the top of the buffer between Schiphol and Rotterdam was too low at a high QNH.

**Radar and screens**
- New LOAD GAME screen with a map, score and traffic figures for each save.
- New: a traffic heatmap on LOAD GAME, for games saved in v0.47.0 or later.
- Notifications share one style and appear at the top centre.
- All menu windows are the same size.
- The settings search is above the page buttons.

**Career**
- New rank card with the epaulettes of all ranks.
- XP is renamed to EXPERIENCE.

**Multiplayer**
- New start screen with online and local network sessions in one list.
- Select a session to see its airport, runways and positions.
- New lobby screen, also in the pause menu.
- Steam and local network players can join the same session.
- New sessions start as INVITE ONLY.
- Only the host can invite players to an INVITE ONLY session.
- If the host leaves the lobby, the next player becomes host. Everyone keeps their positions.
- Declined players cannot ask to join again unless they are invited.
- Players invited by the host join without a request.
- Removed: the lock button.
- Fixed: a player was sent to the menu when the host and the next host both left.

**Crash reports**
- Fixed: the game could close on Linux if speech recognition failed on the graphics card.

---

## v0.46.25 Patch Notes

Fixes for the AUTO approach controller, arrivals that never called in, and Rotterdam inbounds on a direct.

**Controls**
- "Landing runway 06" is now understood, the same as "expect runway 06".

**Approach**
- AUTO approach now checks for traffic before it turns an arrival in.
- Fixed: AUTO approach kept changing the landing order of two arrivals close to the final.
- Fixed: AUTO approach could turn an arrival in just in front of another one on final.
- Fixed: AUTO approach could send an aircraft around for an arrival that was still turning.
- Fixed: a coordinated direct for a Rotterdam inbound was ended right after it was agreed.
- Fixed: an inbound was never transferred to approach after its coordinated direct had ended.

**Traffic**
- Fixed: an arrival given an instruction from a panel before its first call never called in, and UCO stayed greyed out.
- Saved games with such an arrival are repaired when you load them.

---

## v0.46.24 Patch Notes

Speeds, levels, headings and transfers with a condition can now be given from the panels, as you could already do by voice.

**Controls**
- New UNTIL, WITH and AFTER choices on the LID, BID, TID and FID, next to THEN.
- A speed can end or start at a fix, at a level or once established. It can also end at a distance on final.
- A level can be given with expedite, a rate or a crossing restriction, or after a fix.
- A heading can be given after a fix or a level.
- REL can wait: press THEN (after a direct) or WITH (after a level) first, then REL and EXE.
- With APP staged, REL sends the aircraft to the tower once it is established.
- An X on the button removes only the condition.
- Handing an aircraft to the wrong unit by voice now shows who is next.
- Fixed: a hold staged together with a THEN chain was sent without the chain.
- Fixed: the route preview jumped to a direct right after picking a fix with THEN.
- Fixed: an expedite or rate given with a level could be lost before the climb or descent began.
- Fixed: an instruction waiting for an altitude might never be carried out after a QNH change.

**Approach**
- The runway heading is now in the heading list of a departure release.
- Fixed: an arrival given an instruction for a fix after SPL held at SPL and never reached that fix.
- Fixed: a waiting transfer to the tower stayed active after the approach was cancelled.

**Traffic**
- Fixed: an aircraft could go slightly through its cleared level and cause a sector violation.
- Fixed: a departure's take-off roll could cause a wake turbulence loss for an aircraft landing beside that runway.
- Fixed: a departure could skip the first fix of its SID right after take-off.

**Radar and screens**
- RTE now shows the route of a departure on a heading up to its exit fix.

**Career**
- Fixed: the video codec download for SHARE failed on Linux and SteamOS.

---

## v0.46.23 Patch Notes

Rodger and Wilko can read their Academy lines aloud, and voice instructions with a condition work better.

**Controls**
- "200 knots until 10 miles and 180 knots until 6 miles" is now flown as two speeds, one after the other.
- "After AM240 contact arrival" now transfers the aircraft once it has passed the fix.
- Fixed: an instruction was flown at once when its "after" or "when" condition was not understood. The pilot now asks for it again.
- Fixed: an aircraft could be told to hold at a fix without a published hold and never left it.

**Academy**
- Rodger and Wilko can read their lines aloud, each in their own voice: click the speaker icon next to the name.
- New settings under ACADEMY VOLUME: TYPING SOUND, INSTRUCTOR VOLUME and INSTRUCTOR SPEED.

---

## v0.46.22.1 Patch Notes

SHARE while looking back, private crash reports and a crash fix for Windows on ARM.

**Career**
- SHARE now also works while looking back, in a game and from the session report.
- The SHARE button sits next to the speed button on the replay bar.
- Fixed: an undocked TID, LID or BID was visible in a video shared from the sessions list.

**Crash reports**
- Crash reports now go to a private channel that only the developers can read.
- Fixed: the game could close by itself on Windows on ARM.

---

## v0.46.22 Patch Notes

The REAL WORLD hour jump with traffic in place, a time limit on the multiplayer pause, pilots calling in during more Academy lessons and voice fixes.

**Controls**
- "Turn left by five" and "turn right by five" are understood without "degrees".
- Fixed: the letter J in a callsign was often heard as "juil" and the call refused.

**Traffic**
- The REAL WORLD hour jump now starts the hour with its traffic already in place, as a new game does.
- The hour jump asks you to confirm it first and starts the hour paused.
- Fixed: the hour jump could play the same hour again.

**Academy**
- Pilots call you in Basic training 4, 5 and 6.
- New On the radio and Pending aircraft cards in Basic training 4.
- Advanced training 1's Joined too close and Not 1000 ft apart cards step back far enough to put the mistake right.
- Clearer cards in the COSYS Outbound transfer lesson.

**Career**
- The session report's summary lines are plainer.

**Multiplayer**
- The REAL WORLD hour jump works in multiplayer, with every player loading the new hour.
- A pause has a time limit once a player has pressed RESUME: after 5 minutes the players who have not are moved to spectators.
- Pressing the pause key again takes your RESUME back.
- An idle player's positions go to AUTO after 5 minutes.
- Fixed: a player who joined while the game was paused got no positions and held the pause.

---

## v0.46.21 Patch Notes

Rejoining after a go-around, new voice phrases, COSYS in the multiplayer pause, a double click measuring line and a safer start in full screen.

**Controls**
- A double click on the map starts a measuring line.
- A double click held and dragged draws a temporary measuring line.
- Fixed: the procedures sheet did not fit the screen at a larger interface scale.

**Approach**
- An arrival that went around and is given a landing runway rejoins its route at the clearance limit.
- "Vectors for runway 18R" is now understood without "ILS".
- A pilot given vectors or told to expect another runway may ask you to confirm it.
- A pilot always reads back a runway change with the runway.
- "18 track miles to touchdown" is understood and acknowledged.
- The ATIS letter can be said as "information", "ATIS" or "weather", also next to instructions.
- COSYS Departure Release: a departure from EHRD 24 turned left can be released no higher than FL050.
- The COSYS position switch works while the game is paused.

**Traffic**
- Fixed: in REAL WORLD traffic, departures that had flown stayed on the departure list after midnight.

**Career**
- Replays show the runway Rotterdam was using at the time.

**Multiplayer**
- A host who started alone now also pauses while the first player joins.
- COSYS requests and position changes now work while the game is paused.
- Fixed: the pause could keep waiting for a player who had given away their last position.

**Crash reports**
- The game opens in the saved window mode.
- A start in full screen that hangs restarts once in a window.
- The loading screen names the start-up step that is running.

---

## v0.46.20 Patch Notes

Trails and a heatmap in shared replay videos, full-screen pop-out windows, a separate STCA chime, a pause while a player joins, Academy reminders and many fixes to the AUTO controllers.

**Controls**
- The word COMMAND next to its switch is white while ON and grey while OFF.
- Fixed: a heading typed on the TID above 360 was sent as a different heading.

**Area control (multisector)**
- Fixed: an arrival already sent direct to its IAF was not turned to an agreed COSYS Inbound Procedure waypoint.
- The AMAN runway list now shows each arrival's estimated landing time, checked again as it passes its stack fix.
- The runway allocator in the label flashes when an arrival handed to approach is planned for a runway other than its stack's usual one.

**Approach**
- Fixed: the AUTO approach controller ignored a speed already given when predicting where an aircraft would be.
- Fixed: the AUTO approach controller took back its own expedite at the next sweep.
- Fixed: two arrivals kept at the same level over a departure climb-out could meet.
- Fixed: an arrival kept high over a departure climb-out was sometimes given no way down.
- Fixed: an approach clearance was lost after a COSYS Inbound Procedure waypoint.
- Fixed: a COSYS sector request between two players showed on every screen.
- COSYS requests between players are answered APPROVE, COUNTER or DENY.

**Traffic**
- Fixed: turning one of two diverging departures towards the other ended the wait for radar separation.

**Academy**
- Basic training 1 to 4 remind you once when an instruction is late, for 5 points.
- Steps you work on your own say "Now on your own." and carry a note about reminders.
- New cards for a forgotten approach clearance, an approach given too high, a cancelled approach and a go-around.
- An instruction that puts a slip right, or turns back to what the aircraft had before, no longer brings a card.
- The CONTROLS lesson has cards for the COMMAND switch and Auto Label Update, and marks the controls to press on each device.
- Flight levels are written as FL everywhere and instructions show in amber.
- Waits fast forward at 8x.
- Many lesson texts are clearer, including the wake turbulence card.

**Radar and screens**
- The popped-out AMAN, DMAN, COSYS and departure list can go full screen on another monitor.
- A locked pop-out window blinks its lock when you try to move it.
- The STCA warning now has its own calmer chime.
- The loss of separation alarm says "conflict" once instead of twice.
- An inbound to your airport still with area control has a full grey label.
- Arrivals are blue and departures amber in the schedule chart, the traffic bar and the AMAN and DMAN charts.
- The default SID line colour is amber and the STAR line blue.

**Career**
- SHARE can draw trails behind every aircraft, coloured by flow, or a heatmap of where the traffic flew.
- Shared videos are saved at full quality, with a smaller copy posted to Discord.
- SHARE has more display options, including white labels and label backgrounds.
- Measuring lines show in replays.
- A SHARE button in the sessions list.

**Multiplayer**
- The game pauses while a player joins, showing each joining player's loading progress.
- Fixed: a joining player's departure list could show different SIDs than the host's.
- Fixed: a GA runway's ILS could stay hidden for a joined player.
- Fixed: taking over a position left the previous player's transfers to be released again by hand.

**Crash reports**
- F8 reports tag your Discord account when it is connected.
- Reports include the session's score log.
- Fixed: a slow Windows microphone could freeze the game.

---

## v0.46.19.1 Patch Notes

Area control sequencing for arrivals that have already flown over their IAF.

**Area control (multisector)**
- Fixed: an arrival vectored after flying over its IAF was still sequenced as if it had to cross that IAF.
- Fixed: such an arrival could be given an AMAN slot for that IAF again.

---

## v0.46.19 Patch Notes

Approach spacing and landing estimates, area control holding and headings, AMAN slots on semi-active runways, separation scoring, career replays and smoother busy sessions.

**Area control (multisector)**
- Fixed: an arrival slowed for its expected approach time left its holding stack and joined it again every few seconds.
- Fixed: the AMAN showed a delay of 0 for an arrival still being slowed for its slot.
- Area control now uses headings from 5 to 90 degrees at any distance to absorb a delay.
- Area control now decides to hold an arrival just before handing it to approach.
- Fixed: an arrival far ahead of its slot was only slowed down instead of given a heading.

**Approach**
- Fixed: the AUTO approach controller predicted landing times on downwinds and base turns several seconds off.
- Fixed: arrivals on a downwind could be planned up to 25 seconds early.
- Fixed: the AUTO approach controller slowed arrivals on the final again and again for gaps of a second or less.
- Fixed: the AUTO approach controller slowed arrivals on a long final by more than they needed.
- Behind a wake gap, an arrival is now slowed only when it would land within 1 second of the wake minimum.
- A late arrival is now turned back onto a straight base when that saves at least 20 seconds.
- Fixed: two arrivals could each wait for the other to move and lose separation.
- Fixed: an arrival too low for the departures' climb-out level could be sent across the field and turned in far out.
- Fixed: arrivals to a semi-active runway had no AMAN slot.
- Fixed: an arrival behind a GA arrival to a semi-active runway was planned as if the GA arrival were not there.

**Radar and screens**
- Busy sessions run more smoothly: the AUTO approach controller's slowest moments take less than half as long.

**Career**
- Fixed: a loss of separation could be scored for an aircraft climbing or descending to its cleared level while still 1000 ft or more from the other.
- Fixed: sessions continued from a save had no replay.
- Fixed: sessions that ended in a crash lost their replay.
- Fixed: changing the interface colours started the session's replay again from that moment.

---

## v0.46.18 Patch Notes

Window groups and locks, report requests in a handover, faster voice recognition, voice in every Academy lesson, quicker pilot calls, and area control and go-around fixes.

**Controls**
- Voice instructions are now recognised about 11 times faster: 13 ms instead of 147 ms.
- By voice, "report heading to Amsterdam Radar 134.375" now hands the aircraft over with a report request.
- The pilot gives its heading on the first call to the next controller.
- Report requests work for heading, speed and level, and with "on first contact" after a handover.
- "contact next sector" now hands the aircraft to its next controller.
- Fixed: "after SUGOL descend FL50" was read back as a level to maintain until SUGOL.
- Fixed: an arrival cleared for the ILS by voice alone was not handed to the tower.
- Fixed: the phraseology book took seconds to open an instruction with thousands of wordings.
- Pilots now call after a shorter silence on the frequency.
- After a pilot's call that needs your answer, the other pilots wait 7 to 10 seconds.
- Fixed: selecting an aircraft held check-ins after you had used push-to-talk.
- An instruction from the side panel brings that hold back until you use push-to-talk again.
- Fixed: with COMMAND OFF, selecting an aircraft or setting a value held check-ins.
- Fixed: speech recognition on the graphics card was tried again after it had crashed the game.

**Area control (multisector)**
- An arrival held above crossing traffic now stays above it until that traffic has finished its descent.
- Fixed: an arrival descended through crossing traffic when handed to approach.
- Fixed: a held arrival that ended up a level below the other one stayed level to its IAF.
- The arrival above it now follows it down, one level higher.
- An arrival still held above other traffic at the handover asks approach in COSYS for its level.
- Fixed: a Rotterdam arrival over FLEVO was handed over at a held level with no level agreed in COSYS.
- Area control now looks only 60 seconds ahead at approach and tower traffic.
- Fixed: area control stopped an arrival at FL100 for an approach aircraft 2.5 minutes away.
- Fixed: several AMAN holding stack times were up to 110 seconds too long.
- Fixed: RIVER arrivals on DENUT 3A reached RIVER about 95 seconds before their AMAN time.
- In a hold released on request, each aircraft keeps its expected approach time.
- Fixed: in a hold released on request, an aircraft still on its way in could be put ahead of one much closer.
- Fixed: part of TMA 6 between 6000 and 13000 ft belonged to area control instead of approach.

**Approach**
- A go-around now crosses each missed approach fix at its published level.
- Fixed: an aircraft could descend after a go-around.
- Fixed: the AUTO approach controller planned an arrival on a heading as if it were still on its STAR.
- Fixed: the AUTO approach controller could send your arrival across both parallel finals to the other downwind.
- Fixed: the AUTO approach controller could stop working after a level change close to another aircraft's wake.

**Academy**
- Push-to-talk now works in every lesson.
- A SAY line under the tip shows the words to say, for example "KLM 1452, turn left heading 270, cleared ILS runway 36R".
- The first lesson of each track has a "Your voice" card.

**Radar and screens**
- New: a lock icon on each window's title bar keeps the window in place.
- Windows snap to the screen edges, the side panel and each other while you drag them.
- New: hold Alt and drag the AMAN, DMAN, COSYS or departure list against each other to join them into a group.
- A group moves, collapses, locks and pops out as one.
- The group icon on the title bar joins a window to the windows it touches, or takes it out.
- Holding Alt shows the outline of every group.
- A collapsed group has one tab, for example "AMAN +2".
- Dragging an edge between two grouped windows resizes both.
- Popped-out windows open again in the same places in the next game.
- Fixed: the COSYS pop-out window did not remember its place on the desktop.
- R now also puts the QUICK INFO box back at the top centre.
- Fixed: Rotterdam departures could appear in the Schiphol departure list.

---

## v0.46.17 Patch Notes

Climb-outs, the approach order, the flow overload warning and replay take-overs.

**Approach**
- The AUTO approach controller now coordinates a departure release with the tower when an arrival blocks a SID.
- Fixed: the AUTO approach controller kept an arrival low under a SID instead of climbing it to its requested level.
- Fixed: AUTO tower departures climbed through an arrival blocking their SID.
- Fixed: the AUTO approach controller sequenced arrivals still on their STAR ahead of an aircraft already cleared for the approach.
- Fixed: the AUTO approach controller refused a climb that met traffic even when staying level was the worse conflict.

**Traffic**
- Fixed: the INBOUND FLOW OVERLOAD warning in single sector appeared for a single delayed arrival.
- Fixed: with one landing runway, the warning appeared at half load and after lowering the load.

**Career**
- A replay take-over now keeps each aircraft's origin and requested level.
- Fixed: a Rotterdam flight taken over from a replay was treated as a Schiphol departure.
- Fixed: a Rotterdam flight taken over from a replay climbed above its requested level.

---

## v0.46.16 Patch Notes

Replay videos you can save or post on Discord, a new speech recognition model, holding and departure fixes, multiplayer reconnecting, and crash report fixes.

**Controls**
- New speech recognition model, better at the callsigns of every airline.
- Korean Air callsigns are now recognised far more often.
- By voice, "leave PAM heading two hundred" now turns after PAM.
- Fixed: a heading said as a round hundred after "leave" or "after" a fix made the aircraft turn at once.

**Area control (multisector)**
- An arrival at a holding stack's level is now taken down below it.
- A stack level that an earlier arrival will take is no longer given to an aircraft in the hold.
- The AMAN now swaps two arrivals only when the swap saves a hold or at least a minute.
- An aircraft cleared to within 1000 ft of a level now counts as taking that level.

**Approach**
- Departures are no longer climbed into the wake of an aircraft they follow, whichever runways the two use.
- Fixed: an expedited departure could be cleared higher, then climb at its normal rate.
- The expedite is given again with the new level when that level needs it.
- Fixed: an arrival held for traffic at the hand-over could become yours at the start of a game with the conflict still to solve.

**Traffic**
- A flow set to 0 an hour shows the slider at the left.
- Fixed: a flow cap was lost after loading a save.

**Radar and screens**
- Fixed: an AMAN pop-out window closed by a replay came back docked after BACK TO LIVE.

**Career**
- New: the share icon on the replay bar of a past session makes an MP4 video of the replay.
- Pick the stretch on a timeline that shows the traffic level, separation losses, incidents and go-arounds.
- Click a mark on the timeline to clip 30 seconds either side of it.
- Shapes: 16:9, 1:1 and 9:16.
- Every video plays at 128 times real time, so a 2-hour session is a 56-second video.
- SHOW: a caption with the airport, date and traffic per hour, measure tools, separation losses and STCA.
- Only the radar picture is filmed, with the MultiScope ATC logo at the top.
- Videos are saved in your Videos folder, in MultiScope ATC.
- POST TO #REPLAYS posts the video in the #replays channel of the MultiScope Discord, with a comment and your name.
- Videos of up to 3 minutes can be posted. Posted replays are public and deleted after at most 12 months.
- The video is made with your computer's or graphics card's own H.264 encoder.
- On Linux without a hardware encoder, you can download Cisco's OpenH264 from the SHARE window.

**Multiplayer**
- A client whose host goes silent for 5 seconds now reconnects to the same game.
- A player who reconnects gets their seat back.
- Fixed: a RESUME pressed for an earlier pause could end a later one.

**Crash reports**
- Fixed: a crash report could include system events from after the game had closed.
- Crash reports name the radar layers drawn last before a graphics crash.

---

## v0.46.15 Patch Notes

Radar and side panel colours, "then" after a speed by voice, a radio training fix, and an area control fix for outbound transfers.

**Controls**
- By voice, "then" after a speed now holds the next instruction until the aircraft reaches that speed, for example "reduce speed 220 then descend 3000".
- The pilot reads it back as "reduce two twenty, then descend three thousand".
- Fixed: a speed and the instruction after "then" were flown at the same time.
- Fixed: in radio training, "descend and maintain flight level nine zero, expedite descent" was marked wrong.
- Radio training now shows a tip with the standard phrase, expedite first.

**Area control (multisector)**
- Fixed: area control refused or countered an outbound transfer because of a departure behind it inside the approach airspace.

**Radar and screens**
- New: RADAR BACKGROUND (Settings, RADAR): black, dark grey, light grey, beige or white.
- On the light backgrounds, text and lines are drawn dark in their own colours.
- New: SIDE PANEL light, with dark text on a beige background.
- New: LABEL BACKGROUND, a coloured plate under each aircraft label.
- New: BLIP & STEM COLOURS, your own colours for the blip and the label stem.
- Blip, stem and label background colours can be set per flow with COLOUR BY FLOW, unselected and selected.
- New: an OPACITY slider in the colour picker for label, blip, stem, background, measure, NTZ and LOC colours.
- The colour settings show their colours and previews as they look on the chosen background.
- The range buttons, the docked departure list and the windows docked at the bottom sit 8 px off the bottom of the screen.
- The main menu radar always keeps its default look.

---

## v0.46.14 Patch Notes

Pop-out windows for COSYS and the departure list, freely overlapping scope windows, column headers on the AMAN and DMAN, COSYS coordination fixes, and approach and descent fixes.

**Approach**
- Fixed: the AUTO feeder could release arrivals at SPL straight into a tight turn across the 18R final.
- Arrivals released over SPL now stay on their track until their turn ends at least 5 NM from the final.
- Fixed: an arrival sent direct to its base turn point could descend too slowly and reach the base turn too high.
- Fixed: the distance to go for an arrival on its STAR to SPL was counted wrongly.
- Conditions agreed on an "Aircraft on frequency" request are checked again just before they are given.
- When agreed conditions are no longer safe, a new counter proposal is sent or the request is refused, and nothing is given.
- Fixed: conditions you agreed to late could be given after the traffic had changed.
- The AUTO Feeder now counters with a heading, a level or both.
- The AUTO Feeder judges your requests on approach separation (3 NM and 1000 ft) instead of area control separation.
- A refusal for traffic now names the aircraft in the way, for example TFC KLM123.
- When a landing runway is taken out, COSYS counts the arrivals still to land on it as they land, and names the last one.
- That count now also shows on a reduced inbound flow.
- When the last arrival on a runway taken out has landed, the tower sends ARR RWY REMOVED / LAST ARRIVAL LANDED.

**Radar and screens**
- New: COSYS can be popped out into a window of its own, with the icon at the right of its title bar or by dragging it off the game's window.
- New: the departure list can be popped out the same way.
- New: COSYS has a stretch grip, like the AMAN and DMAN.
- Popped-out windows can no longer be resized smaller than their content.
- Fixed: a popped-out window could change size when moved to a screen with a different scaling.
- Fixed: COSYS could dock back by itself right after being popped out.
- The AMAN, DMAN, COSYS and departure list can now overlap. The one you click comes to the top.
- These windows stay where you put them and no longer step aside for each other.
- New default places: COSYS top right, the departure list bottom right, the AMAN top left and the DMAN bottom left.
- The QUICK INFO box is drawn over the other windows and no longer moves them.
- Stretch grips are always at the bottom, and the edge under the mouse follows it.
- The AMAN and DMAN have a header row naming each column.
- The AMAN runway side shows each arrival's expected approach time (EAT).

---

## v0.46.13.1 Patch Notes

Area control fixes for holding stacks, arrivals spaced behind each other at the IAF and the IAF crossing levels, and an approach fix for late base turns.

**Area control (multisector)**
- Fixed: two arrivals to the same holding stack could stay in the wrong order after the AMAN swapped their slots.
- When area control cannot space an arrival behind the one ahead, it first asks the AMAN to swap them.
- Fixed: an arrival could be stepped down in a holding stack through another arrival still on its way in.
- Fixed: an arrival kept a level above the one ahead could lose that level too early.
- When no level above fits below FL100, the arrival behind holds at the IAF.
- Fixed: two arrivals to the same IAF could close inside 5 NM before area control reacted.
- An arrival leaving a holding stack too close behind another is slowed to 220 knots, told to descend now, or kept a level above it.
- Fixed: an arrival leaving a holding stack could descend through the one ahead.
- Arrivals that reach the IAF crossing levels early continue their descent to FL070.
- Fixed: an arrival could be climbed back up after descending below the IAF crossing levels.
- Fixed: an arrival could fly level at FL090 for minutes before the IAF.
- The AMAN and area control now expect each arrival over the IAF at the same time.

**Approach**
- Fixed: an arrival kept at a neighbouring airspace's level on its downwind could have its base turn held although it could still descend in time.

---

## v0.46.13 Patch Notes

Voice clearances, the area control transfer speed, approach patterns beside a closing runway, an idle pause, career and achievement fixes, and a Windows crash fix.

**Controls**
- Fixed: "cleared for the ILS approach" by voice was taken as "expect ILS".
- Fixed: the readback preview in the settings made no sound when the settings were opened from the pause menu.
- After 5 minutes without an instruction, the game pauses with LAST INSTRUCTION 5 MIN AGO.
- The idle pause does not apply in multiplayer, lessons, replays or the waypoint editor.

**Area control (multisector)**
- Arrivals are handed to approach with 250 knots assigned, or 220 knots when slowed for separation.
- Fixed: an arrival could be handed to approach on its own speed with no speed on its label.
- IAF crossing levels at SUGOL are FL090-100 again for 18R and 18C.

**Approach**
- Beside a runway being closed, AUTO arrivals fly their own side of the final once that runway has no arrival within 3 minutes of theirs.
- Fixed: with 18C closing, AUTO sent ARTIP arrivals for 18R across the 18R final to the west downwind.
- Fixed: AUTO could keep instructing an arrival for a few seconds after handing it to you.

**Career**
- Career time and hours count only while you hold a position, and stop during the idle pause.
- Fixed: a departure handed over below its transfer level, cleared only to a lower level, earned the continuous climb.
- Fixed: after a replay's TAKE OVER, the recorded controller's landings and streaks counted for you.
- Fixed: the Saturated tier of Traffic at once could unlock at the start of a game with high traffic rates.
- Fixed: a hold cancelled straight away counted for Stack Manager.

**Multiplayer**
- After 5 minutes without an instruction, a yellow line counts down 60 seconds.
- An instruction, a key press or a mouse click during the countdown keeps your positions.
- When the countdown ends, your positions go to AUTO.

**Crash reports**
- Fixed: on Windows, a crash after the game could not redraw its window did not always switch the game to Direct3D 12 at the next start.

---

## v0.46.12 Patch Notes

Holding stacks and arrival sequencing in area control, departure climbs and intervals, pilot voice, radar zoom and a simpler settings layout.

**Controls**
- The pilot now reads back the frequency when switching to another station.
- Voice: "reduce speed until" is accepted for a fix on the runway transition, such as TIDVO on TRANS27.
- Voice: "report final approach speed" is answered with the aircraft's final approach speed.
- Fixed: the pilot could stay on the frequency for good when the sound output stopped playing.
- If the chosen sound output does not play, pilot audio switches to the default output for the session and the voice bar says so.
- Fixed: a short freeze of the game could cut off a pilot readback on a slow PC.
- The mouse wheel and a pinch zoom on the cursor.
- The range buttons and F6 / F7 zoom on the radar centre.

**Area control (multisector)**
- Fixed: an arrival the AMAN had slotted first could be sequenced behind one slotted after it.
- The AMAN gives the earlier slot to an arrival that is clearly in front (2 NM nearer).
- The AMAN swaps two arrivals' slots when the two together hold less.
- Fixed: an arrival on its way to a holding stack was given its own speed back at 25 NM and then held longer.
- Fixed: an arrival that no longer needed to hold could stay in the stack.
- Fixed: an arrival turning back direct to its IAF could drop out of its AMAN stack.
- Fixed: aircraft in a holding stack descended in steps of 2000 ft instead of one level at a time.
- Fixed: an aircraft released from a stack above the bottom level was not stepped down further.
- Fixed: an aircraft in a stack could be kept high above an inbound that was well clear of it.
- Fixed: a new aircraft in a stack could be cleared down through one beside it.
- Fixed: an arrival could descend through a lower arrival behind it.
- Fixed: two arrivals could be cleared to the same level with their tracks crossing.
- Fixed: an arrival that could not be spaced even with the biggest vector crossed the IAF at the same level as the one ahead.
- Fixed: two arrivals to the same IAF closer than 5 NM could cross it at the same level.
- Fixed: an arrival near the handover could be given a different speed every few seconds.
- Near the handover an arrival is slowed below 250 knots only when needed for 5 NM spacing, and never below 220 knots.
- Fixed: an arrival near the airspace edge or a departure exit was refused all but the smallest turns.
- IAF crossing levels at SUGOL: FL070-075 for 18R and FL075-085 for 18C (was FL090-100).

**Approach**
- Departures climb over an arrival above them when their own climb, a steeper climb or an expedite gets them 1500 ft above it in time.
- A departure is held at FL060 below such an arrival only when none of those works.
- The spacing bars pick the aircraft that lands next, by its time along the path it is flying.
- Fixed: a follower could go around for wake turbulence behind an aircraft that was still turning onto the final.
- "Speed until N miles final" now measures along the localizer.
- An aircraft on a downwind or base closer than N miles keeps its speed until it is on the final N miles out.
- Arrival descents, speeds and timings use one shared estimate of each aircraft's path to the runway.

**Traffic**
- Departures accelerate from 500 ft above the field (was 1000 ft) and gain speed faster up to FL150.
- New departure intervals: 60 seconds when tracks diverge within 5 NM, 80 seconds within 8 NM, otherwise 90 seconds.

**Radar and screens**
- The AMAN window and the PTL info text keep their position between games.
- Fixed: an AMAN window placed at the left edge came back in the middle of the screen.
- A collapsed AMAN, DMAN, departure list or COSYS window stays where it is.
- Fixed: an "after a fix" instruction could disappear from the label when an aircraft was handed to you with auto label off.
- New setting: SYMBOL SIZE for the aircraft symbol, beside TEXT SIZE under LABEL SIZE.
- New settings: MEASURE TEXT SIZE and MEASURE COLOUR for the measure tool, with a preview.
- CURSOR is now under CONTROLS > MOUSE SETTINGS.
- Each settings card has one REVERT button, shown only when a setting in it differs from its default.
- Settings decided by the DIFFICULTY preset have no REVERT of their own.
- The difficulty returns to its preset once every setting matches it again.
- All settings rows have the same height and layout.
- Plainer descriptions of the game modes on the New Game screen.

---

## v0.46.11 Patch Notes

Multiplayer invites, parallel approaches, COSYS, voice, settings names and crash reports.

**Controls**
- Fixed: a speed said straight after the callsign ("one eighty until six") could be taken as part of the callsign.
- Voice: "one eight" heard before "until", "till" or "knots" is read as 180.
- Voice: MERMAID callsigns are understood when heard as "KLM eight".
- Fixed: an airline's alternative spoken name could match another flight's callsign.

**Approach**
- Fixed: an arrival for the lower of two parallel runways (18R beside 18C, 36R beside 36C) could fly its downwind and base at the other runway's join altitude.
- Fixed: an arrival kept below the parallel stream could climb back up once the other aircraft was established on the localizer.
- Fixed: the ACC accepted an Inbound Procedure for one aircraft with a runway other than its own.
- COSYS: the ACC refuses such an Inbound Procedure with the reason FOR RWY and the aircraft's runway.

**Radar and screens**
- The settings tab CAREER is now called PROFILE.
- The window modes are now called WINDOWED, FULLSCREEN and FULLSCREEN (EXCLUSIVE).

**Multiplayer**
- Invites only pop up from your Steam or Discord friends.
- New setting: SETTINGS > PROFILE > MULTIPLAYER INVITES, FRIENDS ONLY (default) or ANYONE.
- An invite shows whether it came through Steam or Discord.

**Crash reports**
- A crash report includes Discord's log from the session that crashed.
- On Windows, a crash report names the program file the crash happened in when it was not the game.

---

## v0.46.10 Speech graphics card test, COSYS counters and a long-session crash fix

A stability update for long sessions and speech recognition, with COSYS replies that explain a refusal and two more speed phrases.

**Controls**
- Voice: "reduce two one eighty" is understood as "reduce to one eighty". Before, the pilot asked you to say again.
- Voice: "one eighty till six" is understood as 180 knots until 6 miles, without "reduce" or "speed" in front.
- Voice: "miles" may be left out after "until" or "till" in a speed instruction.

**Approach**
- COSYS: when the Feeder cannot accept an "Aircraft on frequency" request because of traffic you do not control, it looks for a heading that keeps the aircraft clear: the heading you asked for, or else its downwind heading. If one works, the Feeder replies COUNTER with that heading. Before, it replied DENIED.
- COSYS: a DENIED reply shows the reason below it, for example TFC KLM1662 for the aircraft in the way, TOO FAR or NOT NO 1.

**Radar and screens**
- Measure lines are saved with the game. They come back after loading a save and when you take over from a replay.
- Fixed: a replay showed a loss of separation between two departures the tower had released, where the game itself did not count one.

**Crash reports**
- Fixed: a crash after 6 to 9 hours of play, caused by a bug in the game engine.
- On Windows and Linux, the graphics card is tested for speech recognition in a separate copy of the game before speech starts on it, at the first start and after a driver update. If the driver crashes or hangs, only the test ends and speech runs on the processor.
- While the game is paused, the radar is drawn 10 times a second instead of every frame.

---

## v0.46.9.1 Report passing a fix, say again and QNH 1000

A small voice update with one new instruction, and better information for multiplayer reports.

**Controls**
- Voice: new instruction "report passing <fix>" (or "report over <fix>"). The pilot answers "Wilco" and calls you when passing the fix, for example "KLC66B passing alfa mike one six two". A pilot not flying to that fix answers "unable".
- Voice: when the pilot asks you to say again, the voice bar turns red with NOT UNDERSTOOD. Before, it stayed green.
- Voice: "QNH one thousand" is understood as QNH 1000, and pilots now say it that way too. "QNH one zero zero zero" still works.

**Multiplayer**
- When Steam refuses to create a lobby or drops a connection, the reason is now written to the game log, so an F8 report shows us what went wrong.

---

## v0.46.9 Faster pilot voices, scoring per position, radar sizes and fixes

Pilots answer sooner, each position in multisector now scores its own part of a flight, and the radar has new size settings.

**Controls**
- Pilots start speaking sooner: a readback or call is made in parts, and the first part plays while the rest is still being made.
- The first voice instruction of a session is as fast as the later ones. Before, it could take about 3 seconds.
- After a voice instruction, the pilot you spoke to answers first. Other pilots hold their own calls (check-ins, reports, requests) for up to 3 seconds.
- A readback is only heard on the frequency the aircraft is on, not on the next controller's.
- Voice: "call <station> <frequency>" is understood as a frequency change, the same as "contact".
- Voice: "climb FL100 and expedite" now works. A plain "expedite" takes the direction of the level change it comes with.
- The AMAN zoom is set as a modifier key plus the mouse wheel (Alt by default).
- Remote TID: only devices on your local network can connect, five wrong codes in a minute block that device for a minute, and a paired device reconnects by itself after a restart.

**Approach**
- Two departures released by the tower are not counted as a loss of separation with each other until radar separation starts: once they are 3 NM apart on two radar sweeps with both more than 5 NM from the airport, or once approach turns one of them towards the other. A go-around from the tower counts as a departure here.
- Fixed: a go-around instructed by the arrival director was handed back to the feeder.
- Fixed: a departure with a COSYS Departure Release on a standard heading could climb out on runway heading instead.

**Traffic**
- Fixed: in Offline Real World, a flight listed twice in the schedule could sit READY at its runway for about 20 minutes with a new TOBT.

**Radar and screens**
- Waypoints: new SYMBOL and TEXT size sliders for each group, with REVERT SIZE.
- LVL RESTRICTIONS and Airspace Restriction Labels: a new LABEL SIZE setting.
- New LOCALIZER LENGTH setting (10 to 25 NM) for the landing runways. The localizer marks are now at 10 and 20 NM.
- An aircraft's label is full size when you are anywhere later in its chain of controllers, also when you are not the next one.
- Traffic of a neighbouring airport (Rotterdam) follows the NEIGHBOURS' LABELS setting, also when you control the whole sector.
- The NTZ outline is a single thin line again. Before, it could look doubled.
- COSYS: an accepted Request Sector shows the green ACTIVE background.

**Career**
- Multisector: an arrival gives 5 points to the feeder and 5 to the arrival director, 10 if you work both. Departures and transfers give 5 while you hold only a feeder position.
- Steam leaderboards have a points per aircraft board next to the total. The leaderboard window shows PER AIRCRAFT by default, with TOTAL as the other choice.
- Sessions played in multiplayer now show in the career's MULTIPLAYER view.

**Multiplayer**
- FINAL SPACING LINES (TBS), TRAFFIC PRELOAD and START PAUSED are set by the host for everyone in the session.
- Fixed: after a player sent an F8 report and pressed RESUME, the session could stay paused.
- A host without a position no longer holds up the pause.
- Fixed: a joined player's AMAN and DMAN slots could be slightly off the host's and were corrected every few seconds.

**Crash reports**
- Windows uses Vulkan again, with Direct3D 12 as the fallback. A PC that crashed on Vulkan's window error switches to Direct3D 12 at the next start.
- The radar skips lines and circles with invalid points, a guard against a crash seen on Linux.
- A freeze right after the speech model loads now leaves a crash report.
- Linux: the crash report says how the previous session ended, also when the game was killed.
- The autosave is written safely, so a crash while saving leaves the previous autosave intact.

---

## v0.46.8 Arrival positions by runway, runway 22 combinations and fixes

The arrival positions at Amsterdam now each work their own runways, and runway 22 can be combined with more runways.

**Controls**
- Voice: every flight level from the airport's transition level up is accepted.
- Fixed: your settings could all go back to their defaults when the game or the PC stopped while saving them. The game now keeps a backup copy.

**Area control (multisector)**
- AUTO: Arrivals faster than 250 knots are now also slowed to 250 knots before they are handed to approach.
- AUTO: The lowest aircraft in a holding stack leaves at its expected approach time, whatever its level.
- AUTO: An aircraft joining a holding stack is taken down to 1000 ft above the one below it, also while that one is still on its way in.
- Fixed: a COSYS Inbound Procedure direct was accepted but not flown.

**Approach**
- Multisector: each arrival position at Amsterdam works its own runways. ARR 1 works 18R, 06 and 36C. ARR 2 works 18C and 36R, and 27 and 22 when neither 18C nor 36R is landing. Otherwise 27 and 22 go to ARR 1.
- Multisector: when 27 and 22 both land, they are always on the same arrival position. The New Game screen shows the same split.
- Aircraft fly by an IAF like any other route point again, turning before it.
- AUTO: Approach counts an arrival as past its IAF only once it is abeam it, no longer up to 2 NM before it.

**Traffic**
- Runway 22 can now be combined with 18R, 18C and 36C.
- INBOUND and OUTBOUND FLOW OVERLOAD: ADD RWY now lists every runway you may pick, checked like a runway change (class and wind). The AUTO still only adds published combinations.
- A departure's protection against a fix away from its SID now ends once it is abeam that fix.
- Fixed: since v0.46.7, departures could line up without a COSYS Departure Release being asked.

**Radar and screens**
- COSYS Request Sector looks like the other coordinations: GENERAL in green and ACCEPTED on both screens.
- NEIGHBOURS' LABELS: only aircraft going to that position next are shown full size.

**Multiplayer**
- Fixed: when a position changed hands, your transfer and REL marks stayed on its aircraft.

---

## v0.46.7 Area control speeds, holding, departure timing and military areas

Area control now sequences arrivals by speed, holds only the aircraft that need it and uses the other runway when that saves delay; departures are timed by their routes.

**Controls**
- Voice: a pilot's old descent request is dropped once it no longer applies.
- Voice: after "correction", the new heading or direct replaces the one before it. The pilot used to read back and fly both.
- Voice: you can ask a pilot to report the rate of climb.
- Voice: an aircraft you have transferred answers "say again" only in the 15 seconds after the transfer.
- TRANSFERRED: TOO LATE TO TAKE BACK now also shows in single sector, more than 2 seconds after your REL.
- Fixed: a "direct" said again after a direct-after-a-fix instruction was read as a new direct.
- Fixed: on macOS, a Bluetooth headset microphone did not work.

**Area control (multisector)**
- AUTO: Arrivals are sequenced by speed first. Headings are only used for what speed cannot do.
- AUTO: Arrivals can be sped up to their type's maximum speed, to make room behind them or to make their slot.
- AUTO: Arrivals are handed to approach at 250 knots.
- AUTO: The time an arrival reaches its IAF now counts the wind at each level of its descent.
- AUTO: "Descend now" comes with a rate of descent when the pilot's own rate would not make the gap.
- AUTO: Whether an arrival holds is now checked again all the time, so one that can make its slot after all flies on.
- AUTO: Only an arrival that needs to hold opens a holding stack.
- AUTO: An arrival no longer joins a holding stack behind aircraft that are still on their way to it.
- Two arrivals from the same IAF to the same runway can swap landing slots when that saves holding.
- An arrival goes to the other runway when that saves more than 2 minutes of delay, however much longer its flight to that runway is.
- A direct through a Dutch Mill military area is checked with Dutch Mill first, which takes a little longer. When the area is in use, area control offers a direct around it.
- Fixed: area control countered a COSYS direct to SONEB, a FIR exit point, as if it left the FIR.

**Approach**
- AUTO: On the final, the aircraft behind is slowed and never put in front of the one ahead.
- AUTO: An aircraft on the final now goes before one that is held on its downwind because of it.
- AUTO: Landing times on the final are worked out at the speeds actually flown.
- A go-around flies the missed approach of the runway it went around from.
- Fixed: a Rotterdam go-around for the wind could be given an Amsterdam runway.
- An aircraft only counts as on final when it is flying the final, not just near the centreline.

**Traffic**
- Departure runways that depend on each other (04 with 09, 22 with 18L or 18C) share one plan of departure slots.
- A 22 departure is only timed against 24, 27 or 09 when its route is one the published SID division gives to that runway.
- Departures on the same track are 90 seconds apart.
- Custom traffic spreads departures more evenly: area control sectors 2 and 3 get half of them, not about 60 %.
- Amsterdam departures call approach on passing 2000 ft, as published.
- Rotterdam departures are transferred by the tower 60 to 120 seconds after take-off.
- The tower keeps a departure until that moment, with no sector violation while it stays at or below its cleared level.
- A departure without a taxi route waits at the holding point beside the runway.

**Academy**
- Fixed: in lesson 6, a heading or direct that was replaced before its step could still complete the step.

**Multiplayer**
- New: REQUEST JURISDICTION, to ask for a position held by another player.
- The host's REAL WORLD hour jump now reaches every player.
- Discord shows the number of players in the session.
- An area delegation in COSYS now informs the positions other players hold.
- Fixed: the departure queue could be in a different order on different players' games.
- Fixed: on macOS, Discord refused a multiplayer invite with Join.

**Crash reports**
- Fixed: a real crash could lose its crash dump.
- A game started outside Steam is no longer counted in the crash reports.
- macOS crash reports are sent with the report.

---

## v0.46.6 Multiplayer sync, join pause and COSYS notices

Fixes that keep every player's multiplayer game in step with the host, and a crash report fix.

**Multiplayer**
- Each player's game now stays in step with the host's on Windows, macOS and Linux alike. Tiny maths differences between the systems made the games drift apart.
- When a player joins or reloads, the game pauses for everyone until that player has loaded.
- A joining player starts in step with the host.
- Much less data is sent during a session.
- WAITING FOR THE HOST shows on the radar when nothing has come from the host for 2 seconds.
- A player who has just joined sees the radar during the pause, with the names of the players still loading. ESC opens the menu.
- A COSYS request from another player now shows under INBOX as INCOMING and blinks.
- A COSYS request from another player flashes the closed COSYS tab and plays the chime.
- APPROVE, COUNTER and REFUSE on another player's request are listed below each other.
- APP SPACING is hidden in the lobby while every position has a player.
- Fixed: players' games froze for seconds, or fell more than a minute behind the host.
- Fixed: a popup, such as the voice match warning or the phraseology card, paused one player's game on its own.
- Fixed: a player could stay paused after a lost connection.
- Fixed: changing the interface colour ended the session for everyone.
- Fixed: a player whose clock had turned to night before the host's flew different winds below 3000 ft.
- Fixed: automatic COSYS instructions could be carried out twice on a player's game.
- Fixed: LEFT THE GAME and YOU ARE NOW HOSTING showed over the session report.

**Crash reports**
- Fixed: a harmless fault during a session could use up the only crash dump, so a later crash was reported without its own.
- A report sent from a multiplayer session includes the session's network health.

---

## v0.46.5.1 Multiplayer scoring fixes

Fixes for multiplayer scores and the Steam leaderboards.

**Career**
- Each departure, landing and transfer counts once per session.
- A session credited with more movements than it had flights is not scored and is not sent to the Steam leaderboards.
- Fixed: opening the statistics screen could send a miscounted score to the Steam leaderboards.

**Multiplayer**
- Fixed: after joining a session, or catching up with the host again, a player's game counted the same departure again and again.
- Fixed: a joining player was credited with aircraft the host had worked.
- A spectator no longer scores.

---

## v0.46.5 Vulkan on Windows, sharper radar lines and multiplayer labels

Vulkan on Windows, sharper radar lines, a measuring line from any aircraft and multiplayer label fixes.

**Controls**
- New: drag from an aircraft's blip or label to draw a measuring line from it.
- The measuring line disappears when you let go. Hold Shift as you let go to keep it.
- The remote TID no longer shows the device count and code above the TID's keys.

**Approach**
- Rotterdam runway 24 arrivals can be sent direct to ATWIT.
- Fixed: the AUTO approach controller turned an arrival already lined up on final onto a downwind.

**Radar and screens**
- Windows now uses Vulkan instead of Direct3D 12.
- If the game hangs or crashes before the main menu on Vulkan, it switches to Direct3D 12 until the graphics driver is updated.
- The RENDERER setting is removed.
- Steam launch option to choose a renderer: `--rendering-driver vulkan` or `--rendering-driver d3d12`.
- All radar lines are drawn sharp on whole pixels.
- A border shared by two airspace boundaries is drawn once.
- The CTR border is 75 % opaque by default (was 50 %).
- Selecting an aircraft and drawing the radar are faster.
- The LID, BID and TID areas keep the same height when you switch between them.

**Multiplayer**
- Fixed: with VOICE AUTO LABEL UPDATE disabled, a joining player's labels showed old levels for pre-loaded traffic.
- Fixed: departures already handed to ACC looked like the joining player's own.
- Opening PROCEDURES in the lobby takes back your READY.

**Crash reports**
- Reports show whether the game ran on Vulkan or Direct3D 12.

---

## v0.46.4 Crosswind approaches, voice phrasings and crash dumps

Fixes from player reports, more voice phrasings understood, and crash dumps for more crashes on Windows.

**Controls**
- More phrasings are understood by voice: "fly level one three zero", "fly one four zero" for a heading, "for sequencing" before or after a heading, "speed yours", "maximum speed approved" and "leave 2000 feet on the glide path".
- A speed "until established on the localizer" now ends once the aircraft is established. Before, the "until" part was dropped and the speed kept.
- A speed with its limit said afterwards, such as "speed 160 knots, maintain until 4 DME", is understood as one instruction.
- Fixed: a QNH or frequency said after "correction" could be taken as another aircraft's callsign.
- A misspelt instruction word straight after the callsign is understood, for example "speeds" for "speed".
- A departure level above its XFL with nothing agreed in COSYS is refused by voice and in the TID, as in the level column. Before, voice could climb a departure out of the top of approach's airspace.

**Approach**
- Fixed: in a crosswind, the AUTO approach controller could cancel an arrival's approach clearance and turn it away just before it captured the localizer.
- A Rotterdam departure worked by Schiphol approach may climb in Rotterdam's airspace up to 5000 ft without a sector violation, for as long as its climb-out lasts.
- Fixed: an AUTO handover could climb a Rotterdam departure into Rotterdam's TMA above its limit.

**Traffic**
- Fixed: an arrival could take the callsign of a departure still waiting at its gate. That departure then could not leave, and held every departure behind it on its runway.

**Radar and screens**
- The main menu draws the airspace in the colours of a single-sector game, and its background traffic flies in calm wind.
- Fixed: dragging the end of a measure line made the AMAN, the departure list, COSYS and other windows disappear for a moment.

**Career**
- Aircraft count in your collection as soon as you first work them. Before, an aircraft still in the air when the session ended was missing from it.

**Crash reports**
- On Windows, the game now saves a crash dump for crashes outside its own code (the engine, a graphics driver or an overlay) and sends it with the next crash report.
- The crash report window and the privacy notice say that a report can include a crash dump, a snapshot of part of the game's memory.
- A report sent with F8 now has 2 minutes to upload, so reports with pictures get through on slow connections. A failed send says why.

---

## v0.46.3 Audio freeze, voice callsigns and departure transfers

Fixes from player reports.

**Controls**
- Fixed: the game could freeze on a black screen at start-up when the computer's audio service did not respond.
- The microphone now starts in the background. If you press push-to-talk before it is ready, the voice bar says MICROPHONE STILL STARTING: TRY AGAIN IN A MOMENT.
- The output and input device lists in Settings, Audio fill in once the computer's audio has answered.
- Fixed: confirming the ATIS with a short "Quebec correct" after the callsign made the game ignore the whole transmission.
- Fixed: a callsign was not recognised when speech recognition misspelt one of its letters, for example "sierrar" for sierra.

**Area control (multisector)**
- Fixed: a departure cleared direct to its SID exit point could not be transferred after passing that point.
- Fixed: after loading an older save, arrivals that had been lost far outside the airspace were handed to you.
- Arrivals lost far outside the airspace are removed when a save is loaded.

---

## v0.46.2 After-fix speeds, hold handovers, speech recognition and multiplayer

Fixes from player reports, a new voice instruction for a speed after a fix, and multiplayer games that stay in step with the host.

**Controls**
- New voice instruction: "after PEVOS speed 210". The aircraft takes the new speed once it passes the fix.
- If the game closes while speech recognition starts on your graphics card, speech recognition runs on your processor from then on.
- To use the graphics card again: Settings, Audio, Input device, Retry GPU.

**Area control (multisector)**
- Fixed: an arrival released from a hold with an Inbound Clearance was not handed to you.
- Fixed: area control could release an aircraft from a hold just past the IAF, causing a sector violation for you.

**Approach**
- A landing runway taken out of use keeps its Arrival position until its last arrival has landed.
- Fixed: the AUTO approach controller could clear a departure to the same level as a crossing arrival.

**Radar and screens**
- New Game, Replay opens a .frames file on its own: the file now holds the whole session.
- The wake turbulence standard reads RECAT (A-F) instead of RECAT-EU.

**Multiplayer**
- A player's game that drifts from the host's is now corrected instead of reloaded.
- Fixed: a reload from the host could freeze on BUILDING EHAM AIRSPACE.
- When the host quits, the other players see it straight away instead of waiting 20 seconds.
- TAKE UNDER CONTROL is each player's own setting.
- The host's start options include descent performance, wake turbulence standard and APP spacing, and every player can see them.
- Join requests and the joined, left and host messages are centred on the radar.

**Crash reports**
- A report says when the game closed while speech recognition was starting on the graphics card.

---

## v0.46.1 Microphone, Arrival readback, COSYS menus and go-arounds

Fixes from player reports, a few voice additions and changes to how go-arounds are handed over.

**Controls**
- A microphone that sends no sound at all is reconnected. The voice bar asks you to say it again, and says what to check if it stays silent.
- TOO QUIET is shown only when you spoke too softly, not when you pressed the key and said nothing.
- The microphone test in Settings tells you when the microphone gives no sound at all.
- Pilots handed to Arrival read back "Arrival" instead of "Approach" (multisector).
- "Reduce minimum clean" is understood without the word "speed".
- When a pilot asks "confirm two thousand feet", "affirm" or "correct" answers it, with or without the callsign.
- Phraseology practice accepts a flight number spoken in groups ("transavia fifty six twelve").

**Approach**
- The tower keeps a go-around until it is separated from the tower's other traffic, and only then hands it to approach.
- A go-around and a departure on diverging, opening tracks count as separated.
- More runway 09 departure pairs count as procedurally separated.
- Fixed: the AUTO approach controller sent an arrival vectored past SPL back across the field.

**Radar and screens**
- COSYS: moving the mouse into a sub-menu no longer closes it or opens another one on the way.
- Replays show the localizer of a runway used only by general aviation arrivals, such as 36R.
- Game font: a rounder U.

---

## v0.46.0 Pilot small talk, soft measure line, start paused and favourite settings

Pilot small talk and descent requests, a soft measure line, start paused, settings favourites, duplicate key warnings, PTL dividers, a shared multiplayer pause and AUTO approach controller improvements.

**Controls**
- Pilots reply to greetings and farewells according to the game time.
- Pilots occasionally thank the controller.
- A thank you or farewell on its own no longer gets "say again".
- Pilots request descent when kept level too long.
- Voice bar: the reason is shown first, then the transcript, on one line.
- A level above a departure's RFL is answered "unable" with the requested level.
- "Disregard" followed by an instruction type (level, heading, speed) cancels only that instruction.
- Flight numbers spoken in groups are recognised ("KLM sixteen twenty nine").
- Fixed: "bye bye" after a frequency was heard as "or above".
- New shortcut: Q toggles COMMAND mode.
- New DUPLICATE KEY warning when binding a key already in use (KEEP DUPLICATE or REVERT), and FIXED KEY warning for reserved keys.
- New FAVORITES page in Settings: star a setting to add it.

**Area control (multisector)**
- Holding stacks use measured stack-to-runway times per runway combination.
- The lowest aircraft in a hold leaves at its EAT from its crossing level.
- COSYS Inbound Procedure and inbound XFL apply per whole ACC sector.
- A coordination ends when the aircraft leaves the sending position.

**Approach**
- AUTO approach controller improved.
- Altimeter setting: standard passing the TA when climbing, QNH passing the TL when descending.
- QNH range 950 to 1050 hPa.

**Academy**
- Fixed: the Measure lesson hint now says Shift + click.

**Radar and screens**
- New soft measure: double-click a blip and hold to measure to the pointer. Releasing the button removes the line.
- Shift + left click starts a measure line.
- Chained measure lines show the time per leg.
- P pauses with the radar visible: PAUSED notice and a yellow screen border. ESC opens the pause menu.
- New setting Start Paused for loaded saves and preloaded new games, on by default.
- New PTL settings: time dividers, colour and opacity.
- A vectored aircraft's route line follows its track over the ground.
- Fixes already passed are no longer offered to a vectored aircraft.
- The DMAN is a separate window like the AMAN: Settings > Radar > DEPARTURE MANAGER, Z to collapse.
- COSYS and the DEP LIST keep their position under the voice transcript.
- Wake losses between AUTO aircraft are no longer shown.
- Radar font: square-cornered U.
- Fixed: replays showed the wrong altimeter setting and only part of the label.
- Fixed: the feedback window cut off SEND on small screens.
- Fixed: audio crackling on macOS.

**Multiplayer**
- P puts all players in the radar pause, ESC opens the pause menu for all. PAUSED shows which players have not resumed.
- Start Paused uses the host's setting.

**Crash reports**
- Bug reports include the whole session.
- Linux freeze reports name overlay programs on the main thread (Steam overlay, MangoHud, OBS).

---

## v0.45.8 Waypoint positions, inbound DCT and separation on final

Updated waypoint positions in the Netherlands, new COSYS inbound options, distance-based separation on final and label fixes.

**Controls**
- A pilot call that starts just before you transmit now waits until the readback of your instruction.

**Area control (multisector)**
- COSYS Inbound Procedure has a DCT option: an ACC sector's arrivals fly direct to a waypoint inside the TMA. Hovering a waypoint shows it on the radar.
- An arrival sent direct to a waypoint on a transition or to a final fix (DIBRU, ALINA, BOVCO, KAROF) continues along that route to the IF.
- New GENERAL transfer level rule FDR->ARR: on an Arrival position with an AUTO feeder, you set the level the feeder hands its arrivals over at, from A020 to FL070.
- An arrival released from a hold that turns back to its IAF through area control's airspace no longer counts as a sector violation.
- Arrivals from area control aim for a level inside the IAF crossing window and descend more gently towards it.
- A COUNTER you accept with ROGER is now carried out.
- The EHRD runway condition is always offered in the RWY list.

**Approach**
- With the TBS lines hidden, the final uses distance-based separation: 3 NM between arrivals on the same localizer down to the threshold, and wake separation along the leader's track.
- With the TBS lines hidden, a loss between two aircraft with the tower counts against you if you transferred one of them.
- Two arrivals established on a localizer are no longer exempt from separation at the tower's A015.
- Hidden TBS lines no longer blink.

**Traffic**
- Waypoint positions in the Netherlands have been updated. Most moved by a few metres.
- AM088 moved 1.1 NM to its real position, so 36L departures through AM088 fly the correct track.
- When a new game starts, departures are already taxiing and taking off.
- SID division for 18C with 04: 18C takes BERGI, IDRID, LOPIK and WOODY, 04 takes ANDIK, ARNEM and EDUPO.
- ANDIK departures off 18C fly TORGA 2X, or BETUS 6Y with 18L or 09. Off 24 they fly ANDIK 3S, or SPY 5K with 18L, 09 or 22.
- The tower's release heading takes the departure interval off its runway into account.
- Departures off parallel runways whose SIDs close in before they are 3 NM apart are now timed.
- Offline Real World: local flights between Schiphol and Rotterdam depart on runway heading at A030 instead of on a SID.

**Radar and screens**
- Departures that have not called you yet show a full grey label with a stem, in single sector and multisector.
- Arrivals coming to you show a full grey label with a stem in single sector too.
- Small labels sit at the same distance from the blip in all eight directions.
- Collapsing or expanding the AMAN or DMAN FLOW MANAGER keeps the window edge nearest the screen edge in place.
- The AMAN is no longer pushed below the voice transcript.
- The range buttons no longer move next to a collapsed DEP LIST tab that does not reach them.
- A replay starts on the runways the session started on.
- Fixed: with many departures held at the gate, the DMAN stopped COSYS, the quick info and other panels from drawing.
- Main menu traffic: departures climb to their area control level.

**Career**
- Side panel statistics: SEPARATION LOSS now includes the ACC separation losses, and the separate ACC SEPARATION LOSS row is gone. The session report and the career still show them separately.
- Side panel statistics: the TRANSFERS row only shows in multisector.

**Multiplayer**
- Windows players can join Mac and Linux players on the same version again. Since v0.45.5 the Windows build was marked as a different version.

---

## v0.45.7 Multiplayer sync, DMAN, quick reference panels and pilot voices

Multiplayer synchronisation fixes, a collapsible DMAN, a movable quick reference panel and clearer accented pilot voices.

**Controls**
- The voice bar shows why a transmission was not flown: callsign not recognised, callsign unclear, worked by another controller, or not on your frequency.
- Speed readbacks follow the aircraft's speed change: a lower speed is read back as "reducing", a higher speed as "increasing".
- "Decrease speed" is understood as a speed reduction.
- "Fox" is understood as foxtrot.
- Transmitting directly after a pilot has finished no longer counts as a blocked transmission.

**Area control (multisector)**
- Inbound flow requests and runway changes are sent to every approach position, including the feeders and the Arrival positions.

**Traffic**
- After a REAL WORLD time jump, the DMAN plans all departures again. Departures from before the jump no longer block the queue.

**Radar and screens**
- The DMAN can be collapsed to the side of the screen, like the AMAN. Its FLOW MANAGER can be collapsed separately.
- The quick reference panel can be moved anywhere and keeps its position. Double-click its title bar to return it to the corner.
- Replay speed goes up to 128X, and the replay slider responds faster.
- The Spanish, Icelandic, Norwegian and Swedish pilot voices pronounce letters and numbers more clearly.
- COORDINATION in the side panel statistics is shown in amber.

**Career**
- A wake turbulence loss is counted once per encounter.
- Loading a saved game keeps the DMAN's take-off slots.

**Multiplayer**
- The departure list, DMAN, AMAN and flow managers stay identical for all players.
- Neighbour runways, runway changes, traffic load and weather are taken from the host.
- The tower's outbound flow messages go to the player working the departures.
- The pause menu shows which players have pressed RESUME.
- An invite shows the game build of its session, and JOIN is disabled when it differs from yours.
- On macOS, Discord's "Join" starts the game when it is closed.

**Crash reports**
- Fixed: the main menu could freeze while drawing a dashed coastline.

---

## v0.45.6 Voice refusals, departure releases and pop-out windows

When a transmission is ignored, the game now tells you why, and pilots understand a free traffic remark. This update also fixes departures that stayed on the ground after a runway change, and a microphone problem that froze the game at start-up on some Windows PCs.

**Controls**
- When the game ignores a whole transmission, the status bar now says why: callsign not recognised, callsign unclear (with the two it could be), worked by another controller, or not on your frequency. What was heard shows in red in the voice bar.
- A level or speed the aircraft cannot fly, such as a level above its ceiling, is now queried with "say again the level" or "say again the speed" after the readback of the rest.
- "Descend flight level 50, after PAM descend flight level 40" now descends to FL050 straight away.
- A free traffic remark such as "caution, traffic above you" is understood, and the pilot answers "Roger".
- A callsign followed by a stray piece of another callsign (a letter or one or two digits) is no longer taken as that aircraft.
- If the push-to-talk key-up gets lost, the game no longer keeps transmitting.
- A pilot readback cut off by pausing the game is replayed in full when you continue.

**Approach**
- A departure released with a heading or level now still calls you, and states its released heading.
- Headings agreed in COSYS are rounded to the nearest 5 degrees.
- After a runway change that turns a departure runway's other end into a landing runway, departures waiting for it no longer stay at the holding point for good. They leave while the first arrival is at least 15 track miles out, and otherwise move to another departure runway.
- The AUTO approach controller keeps its landing order steadier and no longer swaps two arrivals back and forth.
- An arrival you hand to the AUTO approach controller on the other side of the final is no longer sent across the localizer.
- A straight-in arrival cleared for the ILS now stays above neighbouring airspace until it is established.

**Traffic**
- Single sector: area control climbs departures to their sector's ceiling (FL240 or FL250), as in multisector, instead of straight to their cruise level.

**Academy**
- Several lesson texts are corrected.

**Radar and screens**
- The popped-out AMAN and DMAN windows no longer slow the game down, and the DMAN's type column no longer flickers.
- The No Transgression Zone is drawn slightly further out, to 3 NM beyond where the higher arrival leaves its altitude.
- Typing digits in a text field, such as the F8 feedback form, no longer goes into an open value list.

**Crash reports**
- On Windows, a microphone that never sends any sound no longer freezes the game at start-up.
- Bug reports and Linux crash reports carry more detail.

---

## v0.45.5 Departure releases, ACC level requests and career backups

The tower now asks for a Departure Release when the departure is ready at the holding point, and area control asks you for a higher transfer level when it cannot space an arrival. Your career is also backed up outside Steam Cloud.

**Controls**
- F6 and F7 zoom the radar to the next range button in or out.
- An aircraft cleared for the localizer only shows LOC on the heading field of its label. Cleared LOC and then APP, it shows both.
- Pop-out devices open at the size you left them at.
- Voice: a misheard callsign only matches when its number is right word for word, so an instruction no longer goes to the wrong aircraft of the same airline.
- Voice: two different values of the same instruction in one transmission, such as two headings, are queried with "say again the heading" instead of guessed.
- "Right by two zero degrees" now works without "turn".
- A pilot who gets no answer calls again after 10 to 30 seconds instead of exactly 10.
- On macOS in full screen, the panels start below the menu bar.

**Area control (multisector)**
- When area control cannot space an arrival behind the one ahead, it keeps it 1000 ft higher over the IAF and asks you in COSYS to accept that level as the transfer level. You can approve it or counter with a higher level.
- Arrivals no longer descend by themselves on a procedure's altitude limit. They keep the level they were cleared to.
- EHRD inbounds can be cleared direct KAKKO at most for runway 06, and REWIK for runway 24. The TID shows matching fix keys.

**Approach**
- The tower asks for a Departure Release once the departure is first at its runway's holding point. It does not line up until you release it, and the departures behind it wait.
- On runways that depart as one stream (such as 22, 24 and 18L), a departure held because its climb-out would meet traffic already in the air keeps its turn. The other runways' departures wait for it instead of taking off past it.
- A departure's exit level (XFL) is never above its requested flight level. A short hop such as EHAM to Rotterdam used to keep FL130 as its exit level and could never be handed over.
- The AUTO approach controller moves the next arrivals up when one gives up its place in the sequence, for example after a go-around.
- Single sector: an arrival that would catch up with the one ahead before the IAF starts 1000 ft higher.

**Radar and screens**
- An aircraft cleared for the approach on its route shows that route together with the localizer.
- The career page FILTER no longer makes the page jump or stutter.
- The remote TID pairing panel no longer widens the side panel on a PC with many network adapters.

**Career**
- The game keeps local backups of your career outside Steam Cloud. If your career ever has fewer sessions than a backup, the game offers to restore it once at start-up.
- Aircraft from the traffic that is already flying when a session starts only count as yours once you instruct them.

**Crash reports**
- On Windows, the game no longer freezes on the loading screen when OBS game capture or the Discord overlay is running.
- Crash reports from Windows and Linux carry more detail.

---

## v0.45.4 Transitions and SIDs

The tower now checks every take-off against the departures already in the air, and asks you for a release when a fast departure would follow a slow one. You can also set your own aircraft colours, and pilots no longer answer a call they cannot fly.

**Controls**
- A transmission that clearly fits another aircraft of the same airline is ignored. This happens when the callsign was probably misheard, for example a direct to a fix that is only on the other aircraft's route. Headings, speeds and levels never count.
- When a pilot cannot fly any part of a transmission, they now say nothing and the voice transcript of what you said turns red. They used to answer "unable" or "negative". A pilot who was checking in calls again. "Confirm QNH", "confirm climb" and "blocked" are still said.
- "Once established" now holds every instruction after it, a speed and "contact tower" alike.
- "Via OSRON, cleared ILS runway 06" gives the direct to OSRON and the approach clearance together.
- "Descend via the glide path" and "descend along the glide path" work as the glide path clearance. "Continue own navigation" works as "resume own navigation".
- A flight level below the transition level is no longer understood as a level.
- A departure cannot be cleared above its requested flight level. Higher levels are greyed out in the level lists.
- On the TID, a level or speed entry stays open after a preset, so a second preset replaces it.
- Pilots say "KLM" as letters and "X-ray" as two words. The British pilot voice is faster (about 0.3 s a sentence instead of 1.1 s).

**Area control (multisector)**
- Your aircraft must keep 5 NM or 1000 ft from aircraft that area control is working. A loss counts as a separation loss and is listed apart as ACC SEPARATION LOSS.

**Approach**
- Every take-off waits until its climb-out stays 3.3 NM or 1000 ft clear of the departures from its airport already rolling or in the air, whatever the runway. A departure off 04 and one off 36C used to meet passing 1500 ft.
- When it saves the departures behind it at least 2 minutes, a held departure may leave at a lower level, between 2000 ft and FL060. In multisector the tower asks you for this with a Departure Release ("SID at A020").
- A fast departure (A or B) behind a slow one (E) off the same runway needs a Departure Release from you, unless their SIDs diverge by 45 degrees. In single sector the slow one is given a diverging heading instead.
- When the slow one goes first with a much faster one behind it, the tower asks for it on a diverging heading at 3000 ft. The fast one then follows on its SID and climbs over it.
- The tower's Departure Release requests propose the SID or a heading near it, whichever causes the least delay and stays clear of the go-arounds. A missed approach is only taken into account while an arrival could actually go around into the departure.
- Selecting a Departure Release for a departure still on the ground shows in purple the SID or heading the departure would leave on. The aircraft type is shown under the callsign.
- An aircraft on a heading now passes the SID and route fixes it flies by, as its FMS would. Those fixes leave the RNAV list and the route line.
- The "ILS route" is now called a transition everywhere in the game.

**Radar and screens**
- AIRCRAFT COLOURS (Settings, RADAR, AIRCRAFT & LABEL): choose the label and blip colour of your aircraft, selected and not. COLOUR BY FLOW gives inbound, outbound and other traffic their own colours.
- The AMAN, COSYS and departure list windows open where you last put them, docked or collapsed as you left them.
- The No Transgression Zone is always drawn. Its colour is still set under RADAR BORDERS.
- The SID and STAR VISIBILITY switches in the settings now follow the T shortcut straight away.
- The procedures briefing lists a transition's fixes one per line.
- Career page: FILTER works again.

**Career**
- A clean localizer intercept now allows a track of up to 40 degrees. A 30 degree heading could come out at 31 to 35 degrees over the ground with the variation and a crosswind.

**Crash reports**
- A crash report now says when the game's log was cut off, which can mean the computer itself stopped.

---

## v0.45.3 Voice-only leaderboards and split calls

Leaderboards now separate voice-only sessions from the rest, and the session report shows calls that could have been one transmission. Pilots tell you when a level crossing is out of reach, and the AUDIO settings page is tidied up.

**Controls**
- Pilots now say when they cannot make a level crossing even at their maximum rate: "unable altitude two thousand by PEVOS, we need more track miles". They keep the restriction and descend or climb as fast as they can.
- Shortcut keys work on any keyboard layout. Letters follow what your keyboard types (A opens the AMAN wherever your A is). Symbol keys follow their place on a US keyboard, so on a German keyboard [ and ] are the two keys right of P.
- A heading typed on the TID, or into a heading list of the Flyout Input Device or the label, now draws its turn preview.
- The microphone you chose under INPUT DEVICE is used every time. It sometimes fell back to Default at startup.
- When a pilot's check-in was dropped without being said, it no longer counts as a call you left unanswered.

**Academy**
- In the parallel runways lesson, pilots and voice recognition call the runways 36R and 18L, as the radar labels them.

**Radar and screens**
- Measure lines: a line between two aircraft starts as a plain distance line. Left click it to switch to the separation tool and back.
- The radar font has a dotted zero and a squarer G, so 0 and O, and 6 and G, are easier to tell apart at small sizes.
- Settings, AUDIO: VOLUME comes first, then OUTPUT DEVICE, then INPUT DEVICE with the microphone test and the voice recognition setup, then PILOT VOICES. The alert sound switches are gone. Set an alert's volume to 0% to turn it off.
- SPEECH MODEL shows AUTO (GPU) or AUTO (CPU), so you can see what it picked on your PC.
- Settings, RADAR: ROUTE SETTINGS is now ROUTES & LOCALIZERS, and FINAL SPACING LINES (TBS) has moved there, under LOCALIZER VISIBILITY.

**Career**
- Leaderboards: a session where every instruction was given by voice also goes to a voice-only board, and any other session to an input-only board. Pick them with the new BOARD and INPUT dropdowns. The new boards start empty.
- The statistics screen shows VOICE ONLY while every instruction so far has been by voice.
- Session report: SPLIT CALLS lists calls to one aircraft a few seconds apart that could have been one transmission. It is not scored. Transfers never count.
- A go-around you caused because the runway was not clear, or because of wake turbulence, now counts against safety instead of efficiency. Unstable approaches and missing landing clearances stay under efficiency.
- The session report lists the five rarest new collection cards and how many more there are.

**Crash reports**
- The game no longer offers a crash report when the previous run was simply closed for an update.
- On Linux, a game that freezes now saves more detail for the crash report.

---

## v0.45.2 Measure lines and the separation tool

Measure lines can now show where two aircraft will be closest. The value lists and the label quick edit work faster, Offline Real World saves keep the schedule, and a set of readback problems is fixed.

**Controls**
- With the Flyout Input Device (FID) enabled and an aircraft already selected, one click on its heading, level or speed in the label opens that list. A pick is sent at once, and several picks in a row get one readback.
- Digits typed while a label list is open go to that list and show in the label field as you type. The list stays beside the label as it moves.
- The value lists show 8 entries at a time. Typing digits jumps to the nearest matching value, and the speed row has its own - and + buttons.
- The Flyout Input Device is now on for everyone. If yours was still off from when the Professional and Expert presets switched it off, it is turned on once. If you switch it off again after that, it stays off.
- Values staged in the Flyout Input Device show on the status bar only, no longer in the LID or BID.
- With the side panel put away while you use the LID or BID, the Flyout Input Device turns on by itself.
- An altitude crossing below the transition level ("to reach 4000 ft by ARTIP") needs the QNH, and the pilot reads it back with the QNH.
- A pilot who asks for the QNH or a say again stays on your frequency. A transfer given in the same transmission follows once you have answered.
- Readbacks no longer repeat "expedite" after a correction. A station name that does not belong to the frequency is asked again.

**Area control (multisector)**
- Arrivals start their descent at the outer transfer and are no longer held at the hand-over level.
- Arrivals no longer spawn above their type's ceiling. GA arrivals spawn at their own requested level.
- Rotterdam's Offline Real World departures ask for their Departure Release 2 minutes before they can go, and stay on the ground until you release them.

**Approach**
- The tower asks for a Departure Release off a semi-active runway 2 minutes before the departure can go.
- A runway that is still opening shows its ILS, IF and NTZ for a GA arrival landing on it.

**Traffic**
- An Offline Real World save keeps every flight of the schedule as it was, Rotterdam's included. A load or a take-over gets the same flights at the same times.

**Academy**
- The forgotten-transfer card costs no points before the lesson has asked you to transfer that aircraft.

**Radar and screens**
- Measure lines: the middle mouse button draws a line and the right button removes one. Ends snap to aircraft, fixes and other lines' ends, and hints beside the cursor show what a right click will do.
- Separation tool: a line between two aircraft that are closing shows their closest point. Both tracks are drawn ahead, with the distance and the time to that point. It turns red under 3 NM with less than 800 ft between them. Aircraft that are not closing show NO X-ING.
- A line from an aircraft to a point shows the time to fly there at its ground speed.

**Career**
- A clean localizer intercept is judged on the track over the ground, with the wind included, no longer on the heading.

**Multiplayer**
- Runway changes reach every player at the same moment, and a runway's opening time is the same on every copy of the session.

**Crash reports**
- Starting the game after an editor run no longer sends a false crash report.

---

## v0.45.1 Crash fix for older processors

A fix for the game closing at every start on older processors.

**Crash reports**
- On a processor without AVX2 (for example an Intel Xeon X5670 from 2010) the game closed at every start, before the main menu showed. It now starts, and the AI speech recognition runs on a slower engine built for these processors. On Windows, voice falls back to Windows speech recognition where even that engine cannot run.
- Settings, Audio: the line under SPEECH MODEL says when the slower engine for processors without AVX2 is in use.
- SPEECH MODEL set to GPU now uses the lighter model when no graphics card can run the larger one, which took about 4 seconds per call on the processor.

---

## v0.45.0 No Transgression Zone and parallel departures

The TID gets preset values, a label value can be changed with a double-click, independent parallel approaches get a No Transgression Zone, departures off parallel runways are separated against each other, and a set of check-in and voice problems is fixed.

**Controls**
- TID presets: while LVL or SPD is selected, the three fix keys show values for the selected aircraft. Departures get levels 060, 090 and 130 and speeds 250, 270 and 290. Arrivals get levels 020, 030 and the transition level, and speeds 160, 180 and 220. Press one to fill in the value, then EXE.
- The TID's HOTKEY key is now SETUP. KEYS changes the keyboard shortcuts as before, and PRESETS changes the preset values.
- With the Flyout Input Device on, double-click the heading, level or speed in the selected aircraft's label to open that list right there. Pick a value, or type it and press Enter, and it is sent at once. The minus and plus buttons beside a speed send it as "or less" or "or greater".
- Pilots read back faster by default (1.50x). A speed you set yourself is kept.
- Pilots check in one after the other, in the order they called, also after a COSYS transfer. An aircraft that has left your frequency no longer calls afterwards.
- An arrival handed to you by area control always calls you. Calling an aircraft that is still on another frequency does nothing; it used to cancel that aircraft's later check-in.
- Saying only the callsign of an aircraft that has not called gets "go ahead".
- A pilot no longer says "blocked" after you have already repeated the instruction.
- "Descend FL040, then reduce speed 200": after a level instruction, "then" holds the next speed, heading, level or frequency change until the aircraft reaches that level. The pilot reads it back as "after reaching".
- "Reduce speed two two zero zero" (the "to" heard as "two") is 200 knots, no longer 220. "Clear" heard for "cleared" still counts as the approach clearance.
- COSYS drop-down lists close when you pick a value.
- A transfer level agreed between the tower and you no longer caps your level list once the aircraft is yours.
- A fix past the APP EXIT turns white in the BID, LID and TID as soon as COSYS agrees a direct to it.
- Linux: the microphone is no longer restarted over and over while the game is paused.

**Approach**
- No Transgression Zone: between two independent parallel approaches in use (18R and 18C, 36C and 36R) the radar draws the NTZ. An arrival inside it that heads towards the other final, or flies within 1000 ft above the other final's intercept level, counts as a sector violation (15 points). Settings, RADAR BORDERS hides the drawing or changes its colour; the rules apply either way.
- A loss of separation is no longer counted while an aircraft levels off within 200 ft of its cleared level, 1000 ft from the other aircraft.
- The AUTO approach controller only holds an arrival and a departure over a climb-out apart when they can actually meet. Departures get a continuous climb more often.
- An arrival the AUTO feeder routes over SPL to your Arrival position now flies over SPL, instead of cutting across the other parallel's final.
- Amsterdam: with runway 09 departing, ARTIP arrivals to 36C or 36R fly over SPL to the west downwind, clear of the 09 climb-out (not while 36C and 36R both land).

**Traffic**
- Departures off parallel runways (36L and 36C, 18L and 18C) are separated against each other. Diverging tracks count as separation, take-offs are timed behind the other runway's departure, and the DMAN spaces conflicting SIDs across both. Off a semi-active parallel runway the tower asks for a heading clear of the other departures and of the go-arounds.
- Amsterdam: with 27 landing, general aviation arrivals fly the 27 ILS and break off to 22. They only go to 22 directly when you land 22 yourself.
- A COSYS runway change can take a departure runway out, with the number of departures still to go.

**Academy**
- COSYS lessons: SEND only works when the step asks for it, and picking the requested item moves the lesson on.
- Area Delegation lesson: the borrowed area is the strip under area C inside your box, so you can descend to 2000 ft there.
- Academy aircraft no longer ask for a higher level.
- The parallel approach lesson explains the NTZ and its rules.
- Radio Training: callsigns no longer end in O or I, which looked like 0 and 1.

**Radar and screens**
- FINAL SPACING LINES (Settings, RADAR, AIRCRAFT & LABEL) hides the blue and red spacing lines on final. The following aircraft then blinks when it crosses one.
- While a predicted track line is drawn, a small readout shows its length. You can drag it to another place.
- REMOVE ALL MEASUREMENTS clears every measuring line at once.
- The arrival and departure managers are shown by default only on Expert.

---

## v0.44.6 SID and STAR display

The SIDs and STARs in use can now be drawn on the radar, radar settings are edited next to the radar itself, and the Academy lessons fit the new turns.

**Controls**
- The TID keypad shortcuts are set on the TID itself: EDIT ON RADAR opens its HOTKEY menu, where you pick the key for each button.
- Pilot accents are off by default, so pilots speak with native English voices. If you had them on, they are switched off once. Turn them back on in Settings and they stay on.
- Saying only the callsign answers an aircraft's call once you have heard that call. Before that, the pilot makes the call it was waiting to make.
- The instructors' typing sound in the Academy and the radio course has its own TUTORIAL VOLUME slider. At 0 % it is off.

**Area control (multisector)**
- The area controller never slows an arrival below 220 knots, so arrivals reach you at 220 to 250 knots.
- An arrival the area controller holds is slowed to its clean speed, and to no less than 220 knots within 20 NM of the fix.

**Approach**
- The AUTO approach controller now plans a go-around's new circuit along the path it will fly. It used to check it as if it flew straight ahead, and could turn it into another aircraft.
- A loss of separation is not charged to you when an AUTO aircraft is in a TCAS resolution advisory, or came out of one less than 60 seconds before.

**Traffic**
- Amsterdam: SUGOL arrivals to runway 27 are cleared to FL070 like every other arrival (they were cleared to FL080). The SUGOL crossing levels are unchanged.

**Academy**
- Lessons 1, 2, 3, 10 and 15 are refitted to the 25 degree bank turns from v0.44.5. Aircraft follow the yellow lines again, and a perfect run in lesson 1 no longer enters a closed block.
- Lessons 3 and 4: the downwinds are back at 4 NM from the localizer.
- Lesson 4 asks for speed 180 on KLM1186's intercept, and a 180 knot base is no longer called closing.
- The downwind turn preview in lessons 3 and 4 also shows when you set the heading on the TID.
- The TID guide shows a level as you type it: 5 0 for FL050.
- Parallel approaches: the intercept is judged on the heading you gave, not while the aircraft is still turning onto it.

**Radar and screens**
- SID VISIBILITY and STAR VISIBILITY (Settings, RADAR, ROUTE SETTINGS) draw the SIDs flown from the departure runways in use, and the STARs joined onto each landing runway's approach route. Each has its own colour and opacity, and the T key switches both on or off. Both are off by default.
- EDIT ON RADAR for routes, borders and waypoints opens those settings in a narrow panel beside the radar, so you see each change as you make it. The waypoint list is now part of that panel.
- The heading preview line now shows the turn as the aircraft flies it, rolling in before it turns.
- Settings are tidier: localizer divider options fold out under LOCALIZER VISIBILITY, the fixed keys fold out under OTHER KEYS, and the wake turbulence standard moved to GAMEPLAY.
- Discord: Settings has CONNECT and JOIN OUR DISCORD while you are not connected, and DISCONNECT when you are. The main menu's CONNECT DISCORD window has a DON'T SHOW AGAIN box.
- Replays show labels as they were: aircraft that had not called in, the ones you worked and transferred, and your label notes.

**Multiplayer**
- A small difference between your game and the host's is now corrected on the aircraft concerned. It used to reload the whole game, which could leave you half a minute behind the host. A reload now reads RESYNCING WITH THE HOST.
- Looking back during a session moves the aircraft as well as the clock and labels.
- COSYS Switch on a slow connection asks the host for a position once and shows WAITING FOR THE HOST, so repeated presses no longer give a position away.
- An instruction the host turns down is now shown on the status line: NOT YOURS ON THE HOST, AUTO WORKS IT.
- The pause menu opened after RESUME SESSION on the session report closes again.

**Crash reports**
- When the game freezes, it now notes this in the log and keeps a memory dump, sent with your next report.
- When the game crashes and Windows kept no crash dump, the game writes its own and sends it with your next report.
- Reports include the start of the log as well as the end, your graphics driver version, and the programs hooked into the game.

---

## v0.44.5 Labels, handovers and turns

Clearer label and handover rules with Voice Auto Label Update off, aircraft that turn as real ones do, a pause key that keeps the radar in view, and fixes from your reports.

**Controls**
- PAUSE key (P by default): pauses the game with the radar still in view. Press it again or ESC to resume. In multiplayer it is your vote in the shared pause.
- The V key now switches the PREDICTED TRACK LINES setting itself, so the settings always match the radar. It used to put a line on every aircraft while the setting still read RIGHT-CLICK ONLY.
- Voice Auto Label Update off: an aircraft you transfer keeps your normal white label until you press REL, wherever it goes. REL can always be pressed for it, also once the next controller has it.
- Voice Auto Label Update off: a "contact" by voice now waits for your REL before the next controller takes the aircraft. If you forget, the game presses REL for you after 10 seconds and the status line says REL AUTOMATICALLY. With the setting on, the contact hands the aircraft over straight away, as before.
- Hover to select no longer picks the aircraft under the label menu while that menu is open.
- Voice: "flight level zero five zero" is understood as FL050, as written on the cards of Basic radio lesson 1.
- Voice: a pilot who cannot fly a direct, after-fix or hold now says which fix ("unable, direct ARTIP"). Before, nothing was said.
- Voice: a misheard descent to a level above the aircraft gets "say again the level".
- Pilots wait 4 to 5 seconds after a readback before another aircraft calls you.

**Area control (multisector)**
- The area controller gives speeds in steps of 10 knots and never below 220 knots at or below FL150. Arrivals used to come in at odd speeds such as 182 or 221 knots.
- The arrival manager moves an inbound to another active runway when that lands it more than 2 minutes earlier. Two inbounds that would cross over the field to each other's runway swap.
- When you give a position back to AUTO in COSYS, its aircraft show as AUTO's at once.

**Approach**
- Aircraft bank 25 degrees and roll into and out of every turn, and the AUTO controllers plan their turns the same way. Turns are wider, and turn-ins onto the localizer are cleaner.
- The AUTO pattern speed is 220 knots for every type.
- The AUTO approach speeds an aircraft up only when the one behind would be more than 30 seconds late, and no longer swaps two aircraft when that costs minutes.
- Clearing an aircraft for the same ILS approach again no longer cancels an established approach.
- An aircraft that cannot intercept the localizer by 6 NM keeps its heading and asks for vectors.
- A departure told "climb FL130 after PAM" no longer asks for higher before PAM.

**Traffic**
- In the preload, a feeder position you are about to take keeps its arrivals until they are near their join, so you start with them.
- GA arrivals to a runway that is not in use are worked in the preload.
- In a calm wind, a go-around no longer gives crosswind or tailwind as its reason.

**Radar and screens**
- The departure list stretches from its bottom-right corner, as the AMAN does: wider gives every column more room, taller shows more departures per runway. LIST SIZE is gone.
- TEXT & INTERFACE SIZE in Accessibility: 100, 125 or 150 % for the menus, the side panel, COSYS, the departure list and the radar notices.
- STCA no longer warns for two aircraft cleared to levels 800 to 999 feet apart.
- In a replay, an aircraft's predicted track line follows the track it flies. It used to point along its heading.
- Remote TID: a page the browser zoomed in can be pinched back out, or reset with one tap.
- Score log: clearer lines for spacing that was not judged.

**Multiplayer**
- A player who loses the connection is shown as reconnecting, and their seat is kept for 30 seconds.
- A transfer to another player waits for the sender's REL, at most 10 seconds after their contact, before the receiver can press UCO.
- Your REL mark stays yours: another player's UCO no longer clears it, and one REL press is enough.

**Crash reports**
- A crash report now includes Windows' crash dump when Windows kept one. It helps us find crashes inside the game engine.
- COSYS no longer takes your typing while the feedback form is open.

---

## v0.44.4 Voice corrections and leaderboard privacy

Voice fixes for corrections and Korean Air, a choice to keep your scores off the Steam leaderboards, and multiplayer copies that now stay in step.

**Controls**
- Voice: "sorry" now works as a correction, so "descend to 2000 feet, sorry, 3000 feet" is one descent to 3000 feet.
- Voice: a correction can give only the new value. "Heading one five zero, correction two five zero" is heading 250.
- Voice: Korean Air said as two words is recognised. It was taken as a KLM flight.
- Voice: Air India, Egypt Air, Royal Air Maroc, Ice Air and Air China Freight are written and spoken as real words, which helps recognition.
- Voice: when the recogniser put the previous aircraft's callsign in front of the one you said, the instruction no longer goes to the wrong aircraft.
- Voice on Windows: microphones with more than two channels (the microphone arrays in many laptops) now work. The game reads the microphone through Windows itself.
- The HDG, LVL, SPD and DIRECT lists keep a scroll at their top or bottom to themselves. The radar zoomed or moved instead.

**Career**
- Settings, Career: SHARE SCORES ON STEAM turns off sending your scores and rank to the Steam leaderboards.
- REMOVE FROM LEADERBOARDS deletes your existing entries from every MultiScope ATC leaderboard on Steam, after a confirmation.

**Multiplayer**
- With more than about 22 aircraft the copies of the game were no longer checked against each other and could drift apart, with an aircraft in a different place or a go-around on one screen only. This is fixed, and go-arounds now happen on every screen together.
- A position you take over no longer shows the earlier AUTO transfers from it as yours.
- Looking back from the results closes the pause menu, and going back to live no longer asks every player to pause again.
- A player waiting to be let in is no longer shown the game starting, and can leave the waiting screen with ESC after 60 seconds.

**Crash reports**
- The feedback form says that reports are posted in a public channel on our Discord server.
- A new Send anonymously option sends a report without your Discord name. We cannot reply to an anonymous report.
- Reports are easier for us to read: repeated log lines are folded into one, and a load that freezes names the step it stopped at.

---

## v0.44.3 Crash fix

A fix for a crash when you select an aircraft and one for the tag after a transfer, plus two fixes from the v0.44.2 notes that were not yet in that build.

**Area control (multisector)**
- COSYS: the EDIT menu on an active Holding in force now stays open, so you can pick the new release.

**Academy**
- An aircraft still with Academy Control no longer costs you points or disappears when its hold takes it outside the box.

**Radar and screens**
- Voice Auto Label Update off: an aircraft you transferred keeps its normal white tag until you press REL, also when the next controller has already taken it. An ILS arrival handed to the tower used to turn grey at once.

**Crash reports**
- Selecting an aircraft could crash the game while the command panel rebuilt its buttons.

---

## v0.44.2 Community requests and fixes

Your requests and reports: conditional voice instructions, a turn side on every direct, a label size slider and your own mouse cursor.

**Controls**
- Voice: "when established, contact tower" and "when established, reduce speed 160" are read back and carried out once the aircraft is established on the localizer.
- Voice: "at 4 miles final, contact tower" and "at 4 DME, reduce speed 160" wait until the aircraft is that far from the runway. "After passing 3000 feet" can now hold a frequency change too.
- Voice: "when established, descend on the glide path" clears an aircraft that has the localizer only for the full approach.
- Voice: a turn side now goes with every direct, such as "turn left direct SUGOL" or "direct SPY, left turn", and "fly direct" counts as a direct.
- Voice: on some keyboards push-to-talk lost the recording while the key was held down. That is fixed.
- TID: one LVL digit is read as thousands of feet, as an altitude up to the transition altitude and as a flight level above it: LVL 3 is 3000 ft and LVL 5 is FL050.
- TID: RTE stays available while you fill in a COSYS message's conditions.
- With COMMAND OFF, EXE writes the exact level, heading and speed on the tag instead of the nearest row in the list.
- Remote TID: the QR code now holds the address your phone can actually reach.
- The label size shortcut is listed on the CONTROLS page of the settings.

**Area control (multisector)**
- COSYS: EDIT on an active Holding in force changes its release to the expected approach time, EAT plus 5 to 30 minutes, or on request.

**Approach**
- The AUTO approach no longer holds up an arrival's base turn for an aircraft behind it that you can still make room for.

**Academy**
- An aircraft the lesson has locked refuses instructions from every input, voice included. In ILS and LOC intercept, DLH82F stays locked until the lesson asks for it.
- COSYS course: a PENDING card follows every request, and the holding scenario waits until both aircraft are really in the hold.
- An aircraft still with Academy Control no longer costs you points or disappears when its hold takes it outside the box.

**Radar and screens**
- Settings: LABEL SIZE is a slider from 70 to 200 %.
- Settings: you can import your own Windows mouse cursor (.cur), and REVERT brings back the crosshair.
- A released aircraft keeps its PTL through the transfer.
- Voice Auto Label Update off: a voice "contact" no longer marks the tag REL by itself or makes it small, and an aircraft you released keeps your notepad until the next controller takes it.

**Multiplayer**
- F8 pauses the game for everyone while you write a report.
- After a transfer between players, the pilot calls the next player after 12 to 20 seconds.

**Crash reports**
- Fixed a crash in the side panel ("Handle is not initialized").
- When you are connected to Discord, the report form fills in your Discord user ID. You can change or clear it.

---

## v0.44.1 Release hotfixes

Fixes from your first reports since the Early Access build, safer holding by area control, and controller support for every shortcut.

**Controls**
- You can now put any shortcut on a button of a game controller, joystick, foot pedal or push-to-talk interface, or on a mouse side button.
- TID: the HOTKEY menu works in the Academy, each fix key keeps its own binding, and a key that cannot be used says so on the button.
- Remote TID: a touch is no longer lost when a browser add-on blocks the phone's vibration, and you can connect the remote TID in Academy lessons once every device is open.

**Area control (multisector)**
- Area control no longer stops an arrival's descent for traffic its route turns away from, so you get it at its normal IAF level.
- Holding stacks keep a level free for an aircraft still on its way to the hold, and for one just released that flies back over the fix. An aircraft joining a stack is never climbed through other traffic.
- Area control never stops an aircraft at a level that is already taken in its hold.

**Traffic**
- All SID departures from runway 22 are always spaced against departures from runway 24.
- After the traffic preload, departures call you once airborne instead of appearing already under control with FL130.
- Single sector: an arrival should no longer appear inside wake turbulence separation behind a slower aircraft.

**Academy**
- Skip my Sector: Academy Arrival lands KLM1186, descends only inside the box, and you no longer lose points for it.

**Radar and screens**
- The AMAN and DMAN windows fit the screen at every resolution, so the resize corner is always within reach.
- A fix name you switch off in the waypoint editor stays off, also for the Rotterdam feeder fixes such as HELHO.
- PROCEDURES: the 36R and 36C labels on the parallels page stay in place, the text in the header and side panel is white, and Esc closes the sheet instead of the pause menu.
- The career leaderboard shows your rank without the rank score.

**Crash reports**
- A crash report includes more detail to help find the cause.

---

## v0.44.0 Early Access build

This is the build for Early Access. We are waiting for Steam to approve the store page, and Early Access opens on Steam once it has. Every career starts fresh with this version.

**Getting started**
- An Early Access notice greets you on launch, with a button to our Discord. Tick "Don't show again" to skip it next time.
- New PROCEDURES sheet: the airport's standard operating procedures on one chart. Its pages cover the airspace, the runways, feeder and arrival work, transits to Rotterdam, COSYS and missed approaches. In single sector it shows the airspace and runway pages.
- You open the procedures sheet from New Game or from the pause menu. Before your first game at an airport it opens by itself, once for single sector and once for multisector, and in multiplayer it opens on your first READY.
- When you start a game, New Game suggests the training to do first, based on your difficulty and what you are about to play. You can always start anyway.

**Academy**
- A new CONTROLS lesson, next to the Introduction, takes you through every input device, the keyboard, voice and the label as a notepad in one guided session.
- Advanced training adds Parallel approaches and a COSYS course of short scenarios, played on a training copy of the COSYS box.
- Give an instruction the lesson did not ask for and the aircraft flies it for a few seconds. Rodger or Wilko then explain what goes wrong, and you put it right or step back.

**Career**
- Aircraft collection in CAREER > COLLECTION: a card for every aircraft type and airline you have handled, with rarity and sets to complete.
- An aircraft you had under control now counts as yours for scoring, also when you never had to give it an instruction.
- The career screens use one colour rule: good results in green, poor ones in amber, plain facts in white. Airport statistics show runway names such as 27.

**Traffic and coordination**
- When a runway in use has been out of its wind limits for 30 seconds, the tower asks you in COSYS for a runway change and proposes a combination (multisector).
- In multisector, an arrival the AUTO sends around because of the wind is given a better landing runway, and a departure held for the wind moves to another runway.
- A departure whose slot comes after its runway closes in an agreed runway change is moved to another runway.
- Single sector: while 36R and 36C both land, the 36R Area is in force by itself, so your approach traffic may use it at 3000 ft.
- AUTO approach: when a parallel runway is open but has no traffic, arrivals join on their own side instead of crossing the field over SPL.

**Holding**
- Holds are flown at the ICAO holding speed of 230 kt with ICAO turns.
- The entries follow ICAO too. A teardrop entry rolls out on the inbound track, and the entry path stays on the scope until the aircraft is established in the hold. Every hold shows arrows for its direction and keeps the same size.

**Radar and screens**
- The runway selection in the side panel now matches the New Game screen. While it is open you see what your choice would do before it takes effect: which runways stay open for the traffic still on them, the capacity, and which combinations can lead to conflicting traffic flows, with the runways named.
- New Game now shows every runway warning that applies.
- A right-click on an aircraft hides or shows its PTL, also when PTL: ALL AIRCRAFT is on.
- The logo on the loading screen is now animated.

**Multiplayer**
- When one player agrees a runway change, the other players get a COSYS message about it. The same goes for REDUCE FLOW.
- The flow requests from EHAM_SUP and the tower go to the host, and only the host can change the weather.
- The radar shows when a player joins or leaves, and the READY button shows how many players are ready.
- You can connect Discord without Steam.

**Voice**
- The speech model now recognises the newer phrases better, such as climb via SID, descend via STAR, expected approach time, delays, caution wake turbulence and remain this frequency. The Academy airspace is recognised better too.

**Also**
- The About / Legal screen now includes a photosensitive seizure warning and links to the privacy notice and terms.
- Fixes: in multiplayer, an arrival to a runway that was being closed skipped the Arrival position. A check-in that had to wait behind other calls was never heard with arcade under-control. A runway selected again in the picker kept its dashed frame. Training flights that take off and land at the same airport no longer appear.

---

## v0.43.0 Multiplayer

- Up to four players can now work one multisector session together. Each player takes any desired position(s), and the AUTO controllers work every position nobody holds. Players without a position watch as the spectator.
- Host a session from MULTIPLAYER on the main menu, as a new game or by continuing one of your multisector saves. Others join through Steam, a Discord invite or a lobby code, or on a local network.
- The host decides who can find the session (invite only, friends or public) and how players get in (open, ask the host or a password). The host can lock the session and remove a player. If the host leaves, another player takes over and the game carries on.
- Pausing in multiplayer is shared, and the game resumes once the players vote for it.
- COSYS works between players. A request to a position another player holds waits for their answer, and they can approve it, refuse it or send a counter. (If you are in a call, make sure to coordinate through the game what you discussed, so the game knows what you are doing.)
- Each player is scored only on the aircraft they handled. Multiplayer scores have their own leaderboard and stay off the single-player boards.
- You can connect Discord in the game.
- New DMAN (departure manager). It gives each departure a take-off slot and keeps it at the gate until it is time to taxi. When departures build up, the tower asks you to open a second departure runway, and asks to close it again when traffic drops.
- The AMAN now manages the arrival flow in single sector too, with short radar warnings in place of COSYS messages.
- Departure intervals now depend on the performance of both aircraft and on whether their routes diverge. Wake turbulence spacing applies when it needs more.
- COSYS: a GENERAL Departure Release covers every matching departure of a tower. Outbound Transfer lets you ask area control for a departure's level, a heading or a direct past your exit. Skip my Sector is new.
- AUTO approach: an arrival coordinated onto a fix on the final (for example ARTIP direct ALINA) flies that route and turns in there. Downwind joins go direct to the base point. Arrivals over SPL fly at least 5 NM past the final before they turn, and arrivals are kept clear of departures climbing out underneath them.
- Feeder spacing (TIGHT, NORMAL, COMFORT, RELAXED) adds 0.5 to 2.0 NM between the arrivals handed to you, taken from spare time only. When traffic becomes too busy, the feeder will let you know and start spacing tighter.
- The BID, LID and TID can be popped out. They float over the radar, see-through, or can be dragged onto another screen as a window of their own. The AMAN and DMAN pop out the same way.
- The TID can run on a different device on your network: scan the QR code on the TID tab and its keys and status bar appear in the device's browser.
- The game is now laid out at your window's own size, so it stays sharp at any resolution and a bigger window shows more of the scope. F11 switches between fullscreen and windowed.
- Trackpad pinch zoom follows your fingers, and two-finger scrolling works in the lists.
- Settings has a search field that covers every page.
- 86 achievements in four tiers (bronze, silver, gold and platinum) replace the old eight. The career screen shows your record in each family, and the rank score now starts at 0.
- When UCO or REL is refused, the status bar says why.
- REAL WORLD traffic: you pick the start time in 15-minute blocks on the day chart.
- Voice: frequencies are recognised more reliably, and "disregard" after a full instruction cancels the whole transmission.
- Fixes: many improvements to the AUTO approach and area controllers, and many bugs reported during the playtest are fixed. An arrival too high over the threshold now goes around instead of flying on at 2000 ft. The Mac build no longer crashes when you start a game, and the Linux build no longer lags on the BID, LID and TID.

---

## v0.42.0 MultiScope ATC on the Mac

- The playtest has a macOS build for both Apple Silicon and Intel Macs. Steam installs the right build for your system, next to the Windows and Linux ones.
- The Mac build includes voice recognition and the pilot voices. On Apple Silicon, speech recognition runs on the graphics chip.
- The first time you press push-to-talk, macOS asks for permission to use the microphone. Allow it, or voice commands hear nothing.
- Your saves and settings on a Mac are kept in ~/Library/Application Support/MultiScopeATC.
- This is the first Mac build. If something does not work, press F8 in the game and send feedback: the report includes your log.
- Gameplay is the same as in v0.41.1.

---

## v0.41.1 Linux and Steam Deck playtest build

- The playtest has a Linux build for Linux and SteamOS (Steam Deck), 64-bit. Steam picks the right build for your system, so Windows players keep the Windows one.
- The Linux build includes the pilot voices and voice recognition. Recognition uses the Enhanced AI recogniser, on the graphics card through Vulkan or on the processor.
- Your saves and settings on Linux are kept in ~/.local/share/MultiScopeATC.
- This is the first Linux build and nobody has played it on a Linux desktop yet. If something does not work, press F8 in the game and send feedback: the report includes your log.
- Gameplay is the same as in v0.41.0.

---

## v0.41.0 STCA on the finals, a steadier AUTO approach and 160 kt to 4 NM

- STCA no longer warns about two arrivals that are both inside the final approach area of their own runway (from the threshold to 15 NM out, 3 NM either side, below 4000 ft). Base turns towards parallel or close runways used to set it off again and again. A real loss of separation is still shown and counted.
- The AUTO approach controller no longer holds two arrivals at the same level next to each other. The one in front is given the level below, so it is clearly number one.
- An AUTO arrival that is already close to another aircraft may now descend away from it. It used to be stopped at the level it was passing.
- On parallel approaches the higher aircraft is cleared for the localizer first, on either runway, and for the full approach once the aircraft beside it is established.
- A departure is no longer kept at FL060 under an arrival flying ahead of it in the same direction. It climbs above it when there is room.
- With 36C and 36R both landing, a RIVER arrival for 36R is sent on a dogleg straight in when that makes its slot, otherwise over SPL onto the 36R downwind.
- An AUTO arrival that is too high for its base turn, or misses its join, is turned onto a new pattern.
- Area control keeps other traffic clear of its holding stacks, and puts a vectored arrival back on its route before handing it to approach.
- The PC-12, the ATR 72 and every other type that can fly it now hold 160 kt to 4 NM on the approach. A PC-12 used to come down the final at about 120 kt and slow everyone behind it.
- In single sector, an arrival is transferred to you 2 to 5 NM before its IAF and calls you there, not as soon as it appears.
- New game: the wind favours a headwind on the runways in use, the WEATHER panel warns when the wind is near or over a runway's crosswind or tailwind limit (START is blocked when it is over), and runways you picked yourself stay when you change the traffic load.
- COSYS: Release from hold can release a stack in sequence or all at once (SIMULTANEOUS), a Departure Release shows its SID on the radar while you hover it, and a Missed Approach counter can give a direct to a fix.
- With Voice Auto Label Update off, a warning appears when a command you execute repeats an instruction you have just given by voice.
- "KLM123, approach" now answers a pilot's call, and "disregard" gets no reply.
- The capacity warning shows the rate and the maximum, for example "68 /HR OF 68 MAX", for arrivals and departures.
- Scoring: an aircraft handed to you by an AUTO controller does not cost you points until you have had time to react.
- The 2 NM final rule only counts aircraft that are actually on the final. A cleared arrival still on a vector beside the runway used to count as a violation.
- TID: new shortcut keys, and on parallel runways the PAM and SPY keys follow the arrival's runway (ALINA or DIBRU on 18R and 18C, BOVCO or KAROF on 36C and 36R).
- An instruction you give by voice and on a device within a minute is read back once.
- The full phraseology list from the quick reference pauses the game while it is open.
- Switching Voice Auto Label Update off during a game keeps every label as it was, and the labels of aircraft worked by area control, an AUTO position or the tower keep following their live clearance.
- When area control sends an arrival direct to its IAF, the label shows the clearance limit (SPL) instead of the IAF.
- Taking over from a bug report replay now starts from a save in the replay file, so the traffic matches what was recorded.

---

## v0.40.0 New font, conditional descents by voice and COSYS holding

- The game has its own font, MSATC_MONO. It keeps the look and spacing of the old one, with cleaner B, U and 0, and labels stay sharp at small sizes.
- Label leader lines no longer show a gap or a one-pixel step, and the runway on the leader line is one size larger.
- You can say "after RIVER descend flight level 45". The pilot reads back both parts, keeps its present level until RIVER and descends from there.
- Quiet speech gets through more often. A call that is still too quiet to use now shows a red TOO QUIET message on the voice bar.
- A greeting on its own ("good morning") or "continue" answers a pilot's call, the same as "hello".
- Pilots leave "your" out of readbacks ("Expedite descent"). Once you have shortened a registration callsign, they use the short form too.
- A departure can no longer be cleared for the ILS by voice by mistake. A misheard "LOPIK" was taken as "LOC".
- With Voice Auto Label Update off, RTE turns red and shows the route on your label whenever the aircraft is flying something else.
- COSYS: Inbound Clearance is renamed Inbound Procedure, and every standard option for a landing runway is offered. A new message with nothing selected opens as a general coordination with the callsign list ready.
- When area control opens a holding stack at an IAF you feed, it asks you first. You choose whether it releases aircraft at their expected approach time (with up to 30 minutes added) or on your request.
- Aircraft released from a hold keep their inbound procedure. Area control sometimes gave them a heading seconds after the release.
- Your COSYS runway change can pick any acceptable combination, including landing pairs that are not standard.
- The AUTO feeder hands arrivals to you no earlier than 6 minutes before they join the final. Some came 11 minutes out.
- An aircraft cleared for the approach and sent direct to the IF turns onto the localizer there, without overshooting the centreline.
- Efficiency scoring starts at C. With no bonuses and no penalties, a session was graded F.
- Restarting a loaded game keeps its setup, so a multisector save no longer restarts as single sector.
- The runway picker applies your choice when you close it.

---

## v0.39.6 Voice recognition fix for surround sound

- Voice recognition now works on PCs whose sound output is set to 5.1 or 7.1 surround, as many gaming headsets and HDMI outputs are. On those PCs the voice test in the settings heard the callsign at best and then nothing, and push-to-talk in the game stopped working.
- If voice still fails for you, press F8 in the game and send feedback. The log it attaches now shows your microphone and speaker setup.

---

## v0.39.5 Voice before UCO, a pop-out TID and fairer scoring

- You can give a voice instruction to an aircraft transferred to you before it has called in or before you have pressed UCO. The pilot reads it back, flies it and does not call you afterwards. With Voice Auto Label Update on, the instruction also accepts the aircraft. With it off, the label stays offered until you press UCO.
- A pilot cleared for an approach to a runway other than the one it expects answers "Negative, we expect runway one eight right" and flies nothing from that call. Give it the new runway in the same transmission ("expect runway 06, cleared ILS 06") and it accepts.
- Corendon flights answer their first call. Every first call to a Corendon aircraft used to get "say again".
- On a Mac running the game through CrossOver or Wine, voice recognition runs on the processor. On the graphics card it turned clear speech into nonsense. Choosing CPU as the speech model in the settings now really keeps it there (restart the game after switching).
- The TID can be popped out into its own window with the icon in the corner of its tab.
- New TID key IF / EXIT (Page Down) sends an arrival direct to its IF or a departure direct to its SID exit. The third fix key moves to End, and saved key bindings are updated for you.
- The TID's RWY page lists the airport's runways by name. Only active landing runways can be picked, and the allocated one is yellow.
- With Voice Auto Label Update off, the label shows MAP while an aircraft flies the missed approach. A REL mark makes the label small at once, and it turns grey when the aircraft has actually been transferred. An aircraft you transfer by voice and leave unmarked is marked REL after 2 seconds.
- When you work an arrival position, the AUTO feeder also hands arrivals over on a straight base leg, leaves you more room to turn them onto the localizer and hands each one over at the latest 2 minutes before it joins the final.
- Pilot left waiting: the 60 seconds start when you have heard the check-in call and stop as soon as you answer with "hello" or an instruction, even before UCO.
- A departure handed to area control counts as a handoff into a conflict only when it is cleared to the same level as another aircraft and less than 5 NM from it at the moment of transfer.
- Conflicts between area control's own aircraft no longer sound your STCA or cost you points.
- The AMAN pop-out window scales to the screen it is on. On large or high-resolution screens it used to be tiny.
- Academy: once a lesson has taught transfers, forgetting to transfer an arrival to the tower or a departure to Academy Control stops the exercise. Voice Auto Label Update is always on in the Academy.
- The value column of the career list is no longer cut off.

---

## v0.39.4 Neighbours' labels, localizer settings and parallel approaches

- New Radar setting, Neighbours' labels: in multisector, aircraft worked by another position in your sector (an AUTO approach or arrival position, or the tower) show either a small grey label or the full label in grey.
- Hold Alt and click an aircraft that is not yours to switch its label between small and full. The key can be changed in the settings.
- New LOC/ILS section in the Radar settings: localizer colour, dots or dashes, their spacing and size, and the localizer length (10 to 25 NM). A localizer longer than 10 NM gets a mark at 10, 15 and 20 NM.
- Push-to-talk on Ctrl now works with the right Ctrl key as well as the left one.
- Testing the microphone in the settings no longer leaves push-to-talk dead in the game.
- Voice recognition now works on microphones that report the wrong sample rate. On those machines every transmission came back empty.
- Parallel approaches: the AUTO approach controller keeps 18R arrivals at 2000 ft and 36R arrivals at 3000 ft until they join the localizer, 1000 ft below the other runway's stream. With you working 18C, an AUTO 18R arrival sometimes joined at 3000 ft beside your traffic.
- AUTO hands arrivals to you once they have rolled out on the entry to the downwind, and places them behind the traffic it is already working unless they fit a gap.
- A go-around that was never transferred to the tower stays on your frequency and reports "going around" 5 to 20 seconds later. One the tower already had is handed back to approach once it climbs out of the tower's airspace.
- Holding RTE also shows the route an AUTO controller gave an aircraft. An area control route change shows the moment it is cleared.
- COSYS: a transfer level that is already in force is greyed out and cannot be sent again.
- The TID's APP key can now be bound separately from the LID and BID.
- Schiphol TMA: TMA 1 now starts at 2000 ft, and two new areas (TMA 7 and TMA 8) cover 1300 to 1500 ft.
- New runway combinations: arrivals on 18R or 18C with departures from 18C and 18L.
- Replays show the AUTO controllers' traffic as theirs, with the right labels.

---

## v0.39.0 Pre-release playtest

This is the build for the new playtest. The last one ran on v0.27.7, and everything below has been added since then.

### Multisector and coordination

- Multisector covers the whole Amsterdam FIR. You work the approach positions you pick, and AUTO area control works the rest. Traffic for Rotterdam The Hague and short local flights between the two airports fly through it.
- COSYS is the coordination system for multisector. Ask a neighbour to put an aircraft on your frequency early, agree transfer levels, delegate airspace, release departures, ask the tower for a runway change, ask the feeder for more spacing and run holding at the IAFs.
- When there is too much traffic for the runways, the supervisor sends you a COSYS message to choose between adding a landing runway and reducing the arrival flow.

### AUTO controllers

- Any approach position you do not work is run by an AUTO controller. It sequences arrivals, sizes downwinds, doglegs and S-patterns, and climbs departures, keeping 3 NM or 1000 ft between aircraft.
- When you work an arrival position, the AUTO feeder hands you arrivals on a clean leg at a safe level, clear of departures that are still climbing out.
- An aircraft the AUTO controller is working cannot be taken over by mistake with a UCO or a voice call.

### Arrival manager (AMAN)

- The AMAN gives every arrival a landing slot and a time to cross its IAF. Arrivals with a long delay hold at the IAF until their slot.
- The AMAN window shows the slots for each landing runway, side by side.
- In multisector, a flow manager keeps the number of new arrivals within the landing slots.

### Runways

- Runway combinations are rated, from preferred down to dangerous. Dangerous combinations cannot be picked, and the AUTO controllers never start one of the combinations best avoided.

### Routes and safety nets

- Every aircraft flies one continuous route, its STAR joined to the ILS route for its runway, and the RTE overlay shows it up to its clearance limit.
- Every aircraft has TCAS. Pilots follow a resolution advisory (RA), report it and return to their clearance afterwards. An RA costs 100 points.
- The STCA conflict alert has a spoken alarm that repeats every 10 seconds while the conflict lasts, and both aircraft's spacing rings flash red during a loss of separation.
- COSYS messages and sector violations have their own sounds. Each alert has its own volume under ALERTS VOLUME.

### Radio and voice

- Pilots speak English with the accent of their airline's home country, and answer on a modelled VHF frequency.
- Voice control runs on the game's own speech model, trained on its ATC phraseology and run on your own computer.
- Radio direction finding (RDF) shows where a call came from.

### Giving instructions

- The Touch Input Device (TID) is a third way to give instructions, next to the BID and LID. The game remembers the device you used last.
- Chain up to three steps in one instruction with THEN, for example direct to one fix, then another fix, then a heading. This works by voice as well.
- Trackpad support: two-finger scroll moves the map, pinch zooms, and a long press starts a measure line.

### Radar and panels

- The Quick Info panel shows the weather and the selected aircraft's details, including its exit level and, with transfer frequencies on, the next unit's frequency.
- The radar borders have five layers (CTR, your area of responsibility, level restrictions, neighbouring sectors and coastline), each with its own colour, line style and opacity.
- A waypoint editor.

### The Academy

- An introduction, Basic training 1 to 6 in the Approach Academy, and a radio course in the Phraseology Academy, all flown in a training airspace of its own.
- Two instructors, Rodger and Wilko, take you through the lessons in a dialogue box. The introduction is fully guided, with a yellow line showing the path to fly and keyboard tips with every instruction.
- When you start the game for the first time, it suggests where to begin based on how much you already know about ATC.

### Scoring and career

- Each session is graded from S to F for safety, coordination and efficiency, and has a report.
- Your career has a controller rating with nine ranks, from Candidate to Watch Manager.
- Steam leaderboards in your career, and your Steam rank on the session report.

### Replays

- Your newest 20 sessions are kept as replays in your career. Watch one, or click a moment on its timeline to start there.
- LOOK BACK opens the last 30 minutes of the session you are playing, from the statistics or the end-of-session report.
- TAKE OVER at any moment in a replay and play on from there. The score starts at that moment.

### Starting a game and settings

- A new game starts with traffic already in the air.
- New menu style, with a Classic option for the earlier colours under Accessibility.
- INTERFACE SCALE makes menus and panels larger, and HIGH CONTRAST brightens the radar's lines and labels.

### Feedback

- A bug report includes a recording of your session and the last five minutes of what your radar showed, so we can watch what happened.
- If the game closes unexpectedly, it offers to send a crash report the next time you start it.
- A report that cannot be sent is saved on your computer, and the game tells you where.

### Fixes

- Saved games bring back everything a session needs.
- Altitudes on QNH are exact: A030 is 3000 ft, never 2999.
- Realistic descents also work in a loaded game.

---

## v0.38.0 A rebuilt approach controller, the AMAN and a new side panel

### Approach AUTO controller

- The AUTO approach controller has been rebuilt from scratch. It plans 3.3 NM or 1000 ft between aircraft along each aircraft's predicted path.
- All arrival levels are now planned in one pass each radar sweep. Two parts of the controller no longer give the same aircraft different levels.
- 27 and 22 landing together share one landing order and one capacity, because their finals come within 3 NM of each other. Neither flies an S-pattern while the other lands.

### Arrival manager (AMAN)

- A new AMAN gives every arrival a landing slot and a time to cross its IAF.
- The AMAN window shows the slots for each landing runway and the arrivals still to cross their IAF. Turn it on under Settings, Radar, AMAN. The A key slides it away, and POP OUT moves it into a window of its own.
- In multisector, area control times each arrival to cross its IAF within 2 minutes of its slot. An arrival with more than 5 minutes of delay left holds at the IAF until its slot.
- When approach falls behind, the AMAN leaves landing slots empty so it can catch up, and more arrivals take their delay in the holds.
- The traffic sliders stop at what the active landing runways can take.
- In single sector the AMAN only watches. It warns you when your traffic rate is more than the runways can take.

### Side panel

- TRAFFIC / HOUR is now a bar that splits the hourly total into each airport's departures and arrivals. Click it to open the sliders: TOTAL, and DEP and ARR for each airport. Each airport can be collapsed.
- The runway picker and the weather panel now drop down from the side panel itself.
- WX INFO opens the weather settings with a click anywhere on the block: WIND, SPEED and QNH sliders that apply at once.
- In multisector, a click on the ARRIVAL runway card starts a COSYS request to add or remove a landing runway.

### COSYS

- Feeder spacing: working an arrival position, you can ask the AUTO feeder for more room between the aircraft it hands you: 0.5, 1 or 1.5 NM more than the minimum. The feeder agrees, or offers less when the runway is busy (and tells you up to which arrival rate your choice would fit), or refuses when there is no room. You can also pick it on the New Game screen.
- Runway change: ask the tower to add or remove an arrival or departure runway, as soon as possible or at a time you choose. The tower agrees, offers another runway or a later time, or refuses with the reason.
- Start holding, Release from hold and End holding let you run holding at the IAFs yourself, released on the expected approach times or on request.
- The supervisor tells you when you fall behind on the arrival flow (new arrivals may then be held back) and what helps: adding a landing runway, or a lower arrival rate.
- Messages waiting for your answer blink.

### Academy

- New Game → ACADEMY replaces the Tutorial. It opens on an INTRODUCTION with new sessions, Airspace layout, Speeds and winds, Headings and navigating & Levels and vertical limits.
- The approach lessons are now Basic training 1 to 6 in the Approach Academy, with reworked exercises.
- The phraseology trainer is now the Phraseology Academy: a course in two parts, Basic radio and Advanced radio, practised in the Academy Box airspace.
- Each radio lesson starts with cards that teach the phrases, then drills them in three stages: repeat, hint and recall.
- Mistakes are listed in the order of the phrase, each with an explanation. A second miss shows a hint and a third shows the whole phrase.
- A cheat sheet lists 22 airline radio names, the digits and the phonetic alphabet.

### New Game menu

- A new order: runways, traffic, positions, weather and start options.
- An airspace map beside the setup shows the runways in use, the finals, the arrival routes, the departure routes and which positions are yours. Hover a position to see its routes and finals on the map.
- The positions are cards with their frequency, level band, and the runways or IAFs they work.
- REAL WORLD traffic shows the schedule's movements per hour as a chart. Click an hour to start there.
- Traffic and weather values are set with sliders.

### Radar and labels

- Your radar only shows conflict alerts and separation losses that involve your own traffic.

### Scoring

- In multisector, handing a departure over on a heading more than 30 degrees off its route costs 5 coordination points. A heading agreed in COSYS does not count.
- Leaving a pilot waiting for 60 seconds, after a check-in or a request for a higher level, costs 2 efficiency points.
- You are only scored for traffic you instructed.

### Other changes

- A departure no longer takes off with an arrival on the runway or on short final.
- On a slow computer at fast-forward, the game now runs slower to catch up instead of freezing.

---

## v0.37.0 Scoring, grades and a controller career

### Scoring

- Every landing, departure and transfer earns 10 points. A transfer is a Rotterdam inbound you work through your airspace and hand to Rotterdam approach. A flight between Schiphol and Rotterdam counts once, as a departure or an arrival.
- A loss of separation costs 30, 40 or 60 points, depending on how much of the minimum was kept: at least two thirds, at least one third, or less. A wake turbulence loss costs 30 and a sector violation 20.
- Efficient work earns small bonuses:
  - Final spacing: when the aircraft ahead crosses the threshold, the one behind earns +5, +3 or +1 if it is within 0.2, 0.4 or 0.6 NM of the spacing line it had to stay behind.
  - +1 for a clean intercept of the localizer.
  - +2 for a departure sent direct when this saves at least 2 NM of track.
  - +1 for a departure that is handed over without levelling off at or below its transfer level.
  - A go-around you caused costs 5.
- An aircraft involved in an incident loses the bonuses it had earned.
- In multisector, a handoff into a predicted conflict costs 5. An on-time handoff scores nothing, and a late one lowers your coordination grade.
- A small +5 or -3 rises above the aircraft that scored. The reason is in the score log.
- In multisector you are credited only for traffic you worked yourself. An arrival you worked and then handed to an AUTO position still earns its landing.

### Grades and the session report

- Each session gets a grade from S to F for safety, coordination and efficiency, plus an overall grade. Safety counts incidents per 100 movements, so short and long sessions are judged alike. The overall grade is never better than the safety grade.
- Coordination is graded in multisector only. Coordination and efficiency get a grade once there is enough to judge, so one late handoff does not give you an F.
- The report opens from the pause menu and when you quit or restart. It starts with a summary: your grades, what held them back, movements, score, incidents and the change to your rank score. DETAILED REPORT adds every figure, a timeline of traffic and score, and the score log.

### Controller career

- Your career now has a controller rating, based on the Glicko-2 rating system. It rises when you do better than your current level and falls when you do worse, and busier traffic counts as a harder opponent.
- There are nine ranks: Candidate, Trainee, Student ATCO, Licensed ATCO, Experienced ATCO, OJT Instructor, Assessor, Supervisor and Watch Manager.
- A rank needs a rank score, which comes from your rating, and XP: one point for every landing, departure or transfer of an aircraft that was not in an incident. Licensed ATCO and every rank above it also need 100 clean movements in multisector.
- With one-hour sessions at 30 movements an hour, Licensed ATCO takes about 10 sessions. Watch Manager needs busy multisector traffic with very few losses, and about 100 sessions.
- A rank is only lost when your rank score drops 50 points below it. Your best rank stays on the career page, together with a hint for what the next rank needs.
- Your first sessions are placement, and the report shows PLACEMENT while the game works out your level. Sessions under 10 movements are not rated.
- Ten short sessions count the same as one long session with the same traffic and results.
- Every session counts towards your career: after a restart, a quit, closing the game, or the game stopping unexpectedly.
- The career page is one scrolling list, with a menu that follows where you are, and it can show single sector or multisector on its own. Past sessions open their full report. There is a personal best for each mode, and a best score per movement for sessions of 20 movements or more.
- Careers from earlier versions start again on the new scoring. Unlocked achievements are kept.

### Other changes

- Time played now counts simulated time, so it runs faster with fast-forward.
- The entertainment-only notice is now part of the first-launch screen. You can read it again under Settings, About / Legal.
- All COSYS text is shown in capitals.
- Voice control: the Legacy recogniser no longer freezes the game when you press push-to-talk. A change of recogniser or speech model now takes effect during a flight.
- The phraseology trainer keeps a separate best score for each recogniser setup.
- With a traffic schedule loaded, custom traffic uses only flights from that schedule.

---

## v0.36.0 Academy Box, S-pattern delays and radio direction finding

### Academy Box (new)

- New Game → Tutorial now opens the Academy Box: eight lessons in a fictional 40 x 40 NM training airspace. They run from "Headings and navigating" in lesson 1 to an inbound peak and an outbound peak in lessons 7 and 8.
- A lesson is a normal single-sector session with the game's radar, labels, panels and voice. The steps appear one at a time, and the label field you need to set next blinks amber. You start at 100 points and lose them for mistakes such as entering a closed block (15) or a loss of separation (15).
- Each lesson card in the menu shows a radar picture of the lesson, what it teaches and your best score.

### Approach AUTO controller

- When arrivals need delay, the AUTO approach controller can now send them round an S-pattern: a leg 4 NM beyond the downwind, flown at FL070, with a connector back into a gap on the downwind. It is used on runways 06, 18R, 27, 36C and 36R.
- An arrival stays on its STAR until it has 50 seconds of delay left or reaches the release point set for its runway and arrival route. Before this change it could be released early and sent out on a long base.
- Landing order:
  - An aircraft further back on the same downwind no longer overtakes the one ahead of it.
  - An aircraft that cannot absorb more delay may go ahead of one that can.
  - A go-around is placed in a gap it can reach, ahead of traffic that can take the extra delay.
- Speeds: 220 kt from 10 NM before the base turn, never below 180 kt on the downwind or base, and 180 kt by 8 NM. On the final an aircraft flies 180 kt like the one ahead and only speeds up as much as the gap needs.
- To fit an aircraft into a gap, the controller can slow the aircraft behind it early on the localizer: 160 kt from 20 NM and final approach speed from 10 NM. It only does this when no other way closes the gap.
- Independent parallel approaches (18R/18C and 36R/36C):
  - While both runways are landing, each joins its localizer at its own level and distance: 18R 2000 ft at 11 NM, 18C 3000 ft at 12 NM, 36R 3000 ft at 15 NM, 36C 4000 ft at 15 NM. The two streams are 1000 ft apart until established.
  - 18C and 36C traffic is cleared for the localizer first, then for the approach once the aircraft beside it is established.
  - If the other runway has no arrival due within 3 minutes, an aircraft gets the normal approach: 2000 ft, 8 NM, cleared for the approach.
- Separation is planned to 3.3 NM, so a small error in the prediction does not become a loss of separation. Behind a heavier aircraft the controller uses the wake turbulence distance.
- If separation is lost anyway, the controller moves one of the two aircraft vertically. It never descends an aircraft below 2000 ft to do so.
- Runway 22 now prefers the west downwind while 27 is landing, which keeps its circuit away from 27's final.
- Descents no longer take aircraft into another airport's airspace.

### Area control AUTO controller (multisector)

- Arrivals reach their IAF 7 NM apart, or further when the aircraft ahead is heavier and wake turbulence spacing needs more.
- Far out, the controller spaces them with small heading changes. It turns them to the side away from the departure flows and keeps them inside our own airspace. Speed is used closer in.
- The order at each IAF is kept, and the label shows each arrival's place in it.
- The separation manager now also solves conflicts between two arrivals, in the same stream or in two different streams.
- Area control clears an arrival down, and the pilot flies their own descent profile to the crossing level.
- Custom traffic in multisector is spaced at the FIR entry point, with at most 6 arrivals per IAF in any 10 minutes.

### COSYS

- Inbound Procedure Change is now called Inbound Clearance. It also covers Rotterdam inbounds via FLEVO, and it can use the 14 NM final fixes BOVCO (36C), KAROF (36R), DIBRU (18R) and ALINA (18C), from which the aircraft flies on to the localizer.
- An Inbound Clearance heading is only offered if it takes the aircraft into your airspace within 5 NM of the IAF and keeps it there for 25 NM.
- Departure Release requests for Rotterdam departures now come from Rotterdam tower. A request can be released IN SEQUENCE behind one you are already holding, and a release time can be typed as minutes and seconds, for example 1:20.
- Headings are now one scrolling list. Conditions you can click are framed like buttons, and the menu path to your selection is drawn in green.
- When you select a message, the jurisdictions involved light up in purple.
- The tower no longer sends an "Aircraft on frequency" request for an aircraft you have already handed off.

### Voice control

- The game ships a new speech model. It handles "one eighty" speeds, 2000 and 3000 ft, "double" and "triple" digits and shortened frequencies better than the previous one.
- The Enhanced AI recogniser now reads the transmission as a whole sentence. It uses the aircraft's level, speed, runways and route to choose between possible readings. Some of what it now understands:
  - one wrong word inside an instruction
  - "go down", "lower", "slow down", "seventy", "one eighty"
  - "correction" ("after SUGOL heading 265, correction heading 090")
  - "disregard" halfway through a message
  - "on present heading, cleared approach"
  - "after ARTIP direct PAM, thereafter heading 235"
  - "expect runway 22, direct" plus a fix in one call
  - frequencies without the leading "one" or without "decimal" ("two four decimal eight eight" for 124.880)
- When a pilot asks "say again the heading", you can answer with the heading alone. After a plain "say again", your next transmission goes to that aircraft even without the callsign.
- "Contact tower" by voice now transfers the aircraft in the same way as the REL button. Before, an arrival transferred by voice could go around for having no landing clearance.
- On macOS, push-to-talk now uses the Enhanced AI recogniser.

### Pilots and radio

- On first contact, arrivals mostly give their callsign and the ATIS letter. Departures mostly give the level they are passing.
- Pilots greet you by the time of day ("good afternoon") and call "radio check" when you do not answer.
- Readbacks usually repeat your own words. When you give several instructions in one call, the pilot joins them the way crews do. There are 96 new readback wordings across 46 instructions.
- "Free speed" and "speed free" cancel the speed restriction.

### Radar and interface

- RDF (radio direction finding): while a pilot transmits, a strobe cross, a circle or both mark where the call comes from. A pointer at the screen edge shows callers that are off screen. Switch it on under Settings → Radar → RDF Display, where you can also set the cross and circle sizes.
- With the side panel slid away, the new Compact Info Panel at the top centre shows the ATIS, wind, QNH and transition level. It also shows the selected aircraft's callsign, type, telephony and next frequency.
- Settings → Radar → WAYPOINTS sets which waypoints are drawn and which show their name. EDIT ON RADAR lets you do this over the scope, also from the main menu.
- The AoR Visibility setting draws the outer border of your area of responsibility as a solid green line.
- Departures that start their take-off roll while the departure list is slid away are listed next to its tab.
- In multisector, a departure can be cleared direct to its APP exit at most, and a Rotterdam inbound direct to KAKKO at most. The fixes beyond belong to the next controller and are greyed out.

### Weather and simulation

- Rotterdam has its own wind and ATIS letter, and its own METAR when live weather is on. Its runway in use follows its own wind. The QNH stays the same as Schiphol's.
- Fewer go-arounds for wind. For a medium jet at 20 to 25 kt crosswind the chance is now 2% (it was 30%). Gusts in a live METAR now count towards the go-around chance.
- A tailwind of 15 kt or more is out of limits. The runway picker blocks it and warns from 10 kt.
- The controller turns aircraft onto the localizer at 15 to 30 degrees. An aircraft captures the localizer when it can still roll out on the centreline, and one flying parallel to it or away from it does not capture.
- An arrival descends to its approach level before it reaches the glideslope, also after it is cleared for the ILS.

### Bug fixes

- After an approach clearance is cancelled with a new heading, the label shows the new heading instead of the old intercept heading.
- A GA aircraft breaking off for runway 04 no longer gets stuck in the side-step at high QNH.
- An aircraft cleared for the localizer only on a parallel approach is no longer broken off and re-cleared over and over.

---

## v0.35.0 — COSYS grows up, voice control improves and gameplay deepens

### COSYS (Coordination System)

- **Transfer levels.** Agree the level an aircraft is handed over at, for arrivals coming to you and for departures leaving you. Do it for one aircraft, or as a GENERAL coordination for all traffic that matches your rules.
- **The neighbours ask you too.** Area Control, the tower and Rotterdam approach now send you "Aircraft on frequency" requests when one of your aircraft is about to enter their airspace and you haven't transferred it yet.
- **Go-around inform.** The tower lets you know when an aircraft goes around, and keeps it until you've answered. Accept the standard missed approach, or change it.
- **Area delegation.** Borrow a piece of a neighbour's airspace for a long final: the 36R area from Rotterdam, or Lelystad's TMA 1 for runway 27.
- **Departure release.** Rotterdam departures heading for Schiphol's airspace need your release. Hold them, release them, set a release time, or change their heading or level first, straight from COSYS or the departure list.
- **Inbound procedure change.** Tell Area Control that inbounds via an IAF will be cleared on a different route after their STAR, for one aircraft or for all of them.

### Voice control

- **Enhanced AI voice now also runs without a graphics card:** a lighter speech model runs on your processor. A new SPEECH MODEL setting (AUTO / GPU / CPU) shows which one is in use.
- **Much more phraseology:**
  - "break break"
  - rates ("…with 2000 feet per minute or greater") and pilot's discretion descents
  - "expect climb in 3 minutes"
  - present heading and speed, relative turns ("turn left by 20 degrees")
  - "stop climb" / "stop descent"
  - report instructions and speed "until"
  - go-around with instructions
  - more ways of saying crossing restrictions
  - abbreviated registrations ("papa echo mike")
  - US (FAA) phrasing alongside ICAO
- **Smarter recognition:**
  - A waypoint name that's almost right is corrected to the fix on the aircraft's own route.
  - Dropped frequency digits are filled in.
  - An approach or runway that isn't in use is understood and refused in red.
- **Pilots talk back more naturally:**
  - If they hear their callsign but miss the instruction, they say "say again" and name the part they missed.
  - Say only a callsign and the pilot answers "go ahead"; "disregard" gets a "roger".
- **The phraseology trainer** in the tutorial uses the same recogniser as the game.

### Pilots and radio

- **Pilots now sound like a real VHF frequency:** the carrier opens just before they speak, and sometimes the start or end of a word gets clipped.
- **New pilot voices**, including Flemish and Italian accents and many more American voices. A few voices whose licence didn't allow use in the game were replaced, which unfortunately cost us some accents.
- **Faster pilot replies.**
- **Departures check in after passing 2000 ft.** "Ready for descent" and "request further clearance" come at more natural moments.

### Simulation

- **Aircraft climb and descend more realistically.** They build up to their rate, ease off as they approach the level, and use at most 1500 ft/min over the last 1000 ft.
- **A smarter approach controller.** When it needs more vertical room, it now asks for a firmer rate first and only uses "expedite" as a last resort.
- **Start with traffic already flying.** The pre-load was rebuilt: in a few seconds, behind a new loading screen, the AUTO controllers fly the first minutes for you, so you start with a live picture.
- **Better custom traffic:**
  - Arrivals come in evenly at the rate you set, also at high rates.
  - Single sector: aircraft spawn further out, for better planning.

### Radar and interface

- **The radar map now has a real coastline**, plus the shores of the IJsselmeer and Markermeer.
- **Sharper radar:** blips, labels and lines sit on whole pixels, so they keep their shape, are easier to read and no longer flicker.
- **FID (Flyout Input Device):** give instructions from menus that appear out of the aircraft label.
- **Hover to select (optional):** rest the mouse on a label to select the aircraft. Click it to keep it selected; otherwise it's let go after 10 seconds away from it.
- **Labels are easier to click:** the click area matches the text.
- **Squawk ident** makes the label blink green.
- **The side panel can slide away** with the SIDE PANEL tab or the S key.
- **COSYS and the departure list:**
  - Dock them to the side panel or to the range buttons, and they move with the panel when it slides away.
  - Collapse them with their tab or the C (COSYS) and D (departure list) keys.
  - Collapsed, the departure list notifies you which aircraft just took off, and COSYS shows each new coordination received. Click one to go straight to it.
- **A new main menu** with Schiphol traffic in the background, worked by the auto controllers.
- **Tidier menus:** all text in capitals, save slots show single sector or multisector, a restyled save menu, and a SCOPE SCALE setting. The game also loads a few seconds faster.

### Fixes

- Runway 18R's heading was 30 degrees off; it now matches its ILS again.
- Voice recognition no longer goes silent from the second game, or lags after fast-forwarding.
- Some pilot voices that stayed silent now speak.
- Clicking in between the LID/BID/TID columns no longer deselects the aircraft.

---

## v0.34.0 — Smarter voice control

- **New: Enhanced AI voice recognition option, now the default.** MultiScope ATC now has its own speech model, trained on the game's ATC phraseology. It understands callsigns, flight levels, QNH, ILS clearances and waypoint names far more reliably, copes with accents, and responds in about a fifth of a second.
  - It needs a graphics card. Without one, the game automatically switches to Windows speech recognition. You can also choose Windows speech yourself in Settings > Audio.
  - It runs entirely on your own PC: nothing you say leaves your computer.
  - **Talk naturally.** Extra words like "good morning" or "have a good day" around your instructions are fine.
  - **Say "correction"** to fix a mistake: repeat the callsign to start the whole transmission over, or just say the corrected part.
- **More phraseology, for both voice engines:** "when ready descend…", "stop descent at…", "continue descent", "continue left heading…", "expedite descent", "set course direct…" and "no speed restriction".
- **COSYS:** when the neighbouring controller can't accept one of your conditions, they now counter with the closest value they can accept, instead of only approving or denying.
- **The info panel shows RFL and XFL** (requested and exit flight level).
- **Smoother approaches:** the AUTO approach controller handles speed on final more precisely, lets straight-ins join further out, and flies go-arounds more cleanly.
- **Fixes:** a misheard frequency no longer sends an aircraft to the wrong frequency, aircraft turn onto the localizer more smoothly, and landings are only counted once the aircraft is over the runway.

---

## v0.33.0 — COSYS (Coordination System)

- **New: COSYS coordination window** in multisector. A new on-radar window lets you coordinate with the neighbouring sectors.
  - **Request an aircraft on your frequency early.** Pick an aircraft, send the request, and the neighbouring controller approves or denies it after a few seconds. Once approved, the aircraft is handed to you shortly after.
  - **Add conditions to your request**: a heading, level, speed or direct-to. The other controller issues them before handing the aircraft over.
  - Requests are approved only when it makes sense: the aircraft must be close to its entry point, next in line, and clear of other traffic.
- **Take or hand back approach sectors mid-game.** Take over any approach sector from the AUTO controller, or give it back, at any time. You can also preview a neighbouring sector's traffic, which highlights its labels in blue.
- **Smarter approach sequencing.** The AUTO approach controller keeps a steadier landing order, never squeezes an aircraft between two already on final without room, respects wake turbulence spacing strictly, and flies go-arounds back round a proper circuit.
- **Parallel approaches.** When both parallel runways are landing, the centre runway joins higher and further out (3000 ft at 11 NM), so the two streams no longer meet side by side at the same level.
- **Cleaner labels.** Aircraft labels now start on a sensible side for each arrival and departure route.
- **Spacing indicators** now react when the radar blip reaches the line, not slightly before.
- **Fixes:** LAMSO arrivals now spawn at the right levels, and GA aircraft going around are now given a runway again correctly.

---

## v0.32.0 A smarter approach controller

The approach auto controller now keeps every aircraft apart from every other, departures included, and only ever gives the kind of level clearance a real controller would. This release also fixes aircraft performance, which in v0.31.0 was quietly using generic values for every type.

### New

- **Watch the approach controller think.** With the auto controller's lines switched on, the radar now shows each conflict it is working around: where two aircraft would meet, how soon, and which level it gave instead.

### Changed

- **Every aircraft is watched.** The approach controller now keeps arrivals clear of departures as well as of each other, and also sees traffic it doesn't control, such as yours, the tower's and Area Control's, so it steers its own aircraft around it.
- **It knows where aircraft are really going.** Separation is now judged on the path each aircraft is actually flying (its downwind, a hold, a heading) instead of the published route it has already left.
- **Real clearances only.** Aircraft are held at proper round levels: altitudes up to 3000 ft, flight levels above the transition level, never something like 3,486 ft. No more "flight level 48".
- **Aircraft following each other to the same runway** are left to normal approach spacing instead of triggering needless warnings.
- **Arrivals keep descending.** After the feeder hands an arrival on, it now continues down to 2000 ft instead of sitting at FL050 until the glideslope.
- **Too high for the glideslope.** An aircraft that captures the localizer well above the glidepath may now go around as unstable, and one far too high says so and flies the localizer level.

### Fixed

- **Aircraft performance is back.** Every aircraft type flies with its own climb, descent and speed figures again.
- **Rotterdam arrivals stay on Rotterdam's runway.** Changing Schiphol's arrival runway no longer drags Rotterdam traffic onto it.
- **No false conflict alerts on parallel finals.** Aircraft established on the parallel 18R/18C or 36R/36C approaches are no longer flagged against each other.

---

## v0.31.0 Rotterdam joins the scope

Schiphol is no longer the only airport you can control. Rotterdam The Hague (EHRD) is now playable, short flights run between the two, and approach control gets smarter about keeping aircraft apart in the vertical.

### New

- **A second airport: Rotterdam The Hague (EHRD).** Pick it on the New Game screen and control its traffic on its single 06/24 runway — its own arrivals, departures and approach.
- **Flights between Schiphol and Rotterdam.** Short local hops now run between EHAM and EHRD, so the two airports feel like part of one busy region.
- **Set the neighbour's traffic level.** When you're working Schiphol in multi-sector, a separate control lets you dial how much Rotterdam feeder traffic joins the picture.
- **Touch controller shortcuts.** The Touch Input Device gains keyboard shortcuts for quicker heading, level and speed entry.

### Changed

- **Smarter vertical separation on approach.** The approach auto controller now stacks arrivals and steps departures up at different levels to keep them safely apart — holding a following arrival a little higher until the one ahead is clear, and lifting departures before handing them on.
- **Cleaner handovers between sectors.** Aircraft crossing between sectors, and up to Area Control, are handed off more smoothly, with fewer avoidable go-arounds.

---

## v0.30.1 Smoother approaches, and touch control

### New

- **Touch Input Device.** A new touch panel for issuing heading, level and speed — control an aircraft by tapping rather than typing.
- **Straight-in approaches that behave.** An arrival already lined up with the runway now joins the localizer directly, and buys any delay it needs by intercepting a little further out — the way a real controller would — instead of being sent round a full pattern it never needed.

### Changed

- **The AI controller spaces more like a human.** It pulls an aircraft back in when a gap it opened is no longer needed, instead of leaving it landing wide. It avoids stretching any single aircraft to the very edge of the airspace when spreading the delay would fly everyone comfortably. And when a lined-up arrival simply cannot be delayed, it lets that one land first and puts the delay on the traffic that has room to take it — so two arrivals converging from different directions no longer end up on top of each other on final.
- **Cleaner intercepts.** An aircraft is only committed to the ILS once it is genuinely close to the localizer, so it stays flexible until the last sensible moment and no longer gets flung out and turned back onto final.

### Coming next

- **Towards multi-sector.** Continued work under the hood on the en-route (ACC) sectors — the next step towards working more than one position at once.

---

## v0.29.0 The AI can work an approach

### New

- **An AI controller that can run an arrival stream.** Switch it on and it takes the arrivals: builds the landing order, vectors the pattern, spaces every pair to the runway occupancy and wake requirement you see on the scope, and hands over to the tower once established. Tested at 40 arrivals an hour into a single runway.
- **It decides by working out the cost, not by following rules.** Rather than a list of preferences applied one pair at a time, it prices every sensible landing order and flies the cheapest. Straight-ins keep their place, aircraft already in trail stay together, and a heavy is put where it costs the stream least, all because the arithmetic says so rather than because someone wrote a rule for each case.
- **The first step towards multi-sector.** Running several sectors at once means positions that nobody is sitting at, and this is the piece that makes that possible: a controller that can hold a position properly while you work another. Approach first, more to follow.

### Changed

- **Aircraft fly the published profile.** 180 knots to 6 miles, 160 to 4, then final approach speed. The AI slows earlier only when a pair is genuinely going to lose separation, and then only by as much as that pair needs.
- **Delay is paid where it is cheapest.** Speed first, while an aircraft is still well out and flying the track anyway, and track miles only when speed is not enough. Patterns are sized to hit the spacing exactly rather than overshoot it, and an aircraft given more room than it needs is brought back in.
- **Patterns stay inside controlled airspace.** However busy it gets, the AI will not vector an aircraft out of the TMA to build a gap.

### Fixed

- General aviation arrivals are sequenced properly on their own runway instead of being left to their own devices.
- An aircraft cleared to an altitude now flies that altitude at any QNH.
- Aircraft are handed to the tower only once they are established on the approach.

---

## v0.28.0 Pilots now have accents

### New

- **Pilots speak with their airline's accent.** A KLM crew sounds Dutch, Lufthansa German, Air France French, Delta and United American, Iberia Spanish, LOT Polish. Each airline is matched to its home country, so you can often tell who is calling before you read the callsign. 102 voices across 23 accent groups, up from 4 British voices.
- **Accents can be turned off.** A new PILOT ACCENTS setting in the AUDIO tab. Switch it off and every aircraft uses the clear British voices instead. The change applies immediately, including to aircraft already on frequency.
- **Every aircraft sounds like a different person.** Voices are drawn so the same one never repeats until the whole group has been used, and no accent group has fewer than three voices. Two aircraft on frequency at once will not sound identical.

### Improved

- **Pilots speak at a consistent pace.** Some voices used to rush and others drag, because each one has its own natural speaking rate. Every voice is now measured and matched to a common pace, so a Vietnamese crew no longer gabbles while a Persian crew plods.
- **Readback speed is safer at high settings.** Turning readback speed right up used to make some voices run words together until they were hard to follow. There is now a limit past which a voice will not be pushed, so raising the setting no longer costs you clarity.
- **Accents sound like accents, not like glitches.** Sounds that a language does not have, such as the "th" in three or the English "r", are now spoken the way a real non-native speaker would say them rather than coming out garbled.

### Notes

- A handful of airlines have no accent available and use the nearest match: Turkish, Chinese, Korean, Arabic and Israeli carriers fall back to a neighbouring accent or to English.

---

## v0.27.7 Approach clearance display, notepad mode, and voice fixes

### New

- **Approach clearance on the command bar.** The APP/LOC clearance now shows its full state in colour on the command bar: blue while you set it up, live once cleared, and red when it is interrupted or cancelled. Staging a heading over a cleared approach turns it red as a warning; executing the heading cancels the approach and the pilot reads back "cancel approach, heading two seven zero". Re-clear the approach in the same instruction as the heading and the pilot reads "heading two seven zero, still cleared ILS".
- **Notepad mode is complete.** With voice label updates and the command function both off, every instruction you set up (heading, level, speed, approach, direct-to, hold and runway) is now recorded as a note on the label without being sent to the aircraft, and the columns stop showing the aircraft's live values so they read as a clean notepad.
- **Amsterdam RWY24 departures to ANDIK** now pick the correct SID (ANDIK3S or SPY5K) automatically based on which runways are active, matching real procedure.
- **Amsterdam SUGOL inbounds to RWY27** are now cleared to FL80 instead of FL70 (they still cross SUGOL between FL95 and FL100), and the label shows 080.

### Fixed

- Approach clearances now work in the Phraseology Trainer.
- Give a descent with the wrong QNH and the pilot asks you to confirm it and holds the descent; passing the correct QNH on its own now starts the descent, with no need to repeat the whole clearance.
- A departure can no longer be sent direct to, or held at, an arrival-only fix, including through combined instructions.
- "Direct [fix] thereafter direct [fix]" is now understood.
- Speaking "contact [sector]" recognises every controller name for that sector.
- Custom traffic now fast-forwards the clock, the aircraft and the departure list with the speed controls, and the departure list shows take-off times.
- A heading turns the shortest way (or the way you specify), the wake category ("heavy" / "super") is spoken on first contact, and the intercept heading stays on the label after the aircraft locks onto the localizer.
- In notepad mode, descending a route-following aircraft no longer replaces its route fix on the label with a heading.
- Aircraft labels on the west side of the radar no longer drift sideways when a long direct-to name is shown.
- Several smaller display and voice fixes.

---

## v0.27.6 Runway operations, spacing, and picker polish

### New

- **Expedite until a level.** Say "expedite climb/descend until passing [flight level or altitude]" and the aircraft expedites, then goes back to its normal rate at that level.
- **Runway 27 is now available as a departure runway.**
- **Combined single-runway capacity.** A runway used for both arrivals and departures is now measured against one combined traffic rate instead of two separate ones.
- **Handoff rules.** An arrival can only be sent to Tower once it is cleared for the full ILS and established on the localizer; a departure can only be sent to ACC once cleared to FL130.
- **Runway picker.** Clearer warnings when a runway clashes only with a semi-active one, locks that update as a semi-active runway winds down, ESC to close the panels, and it now keeps you from starting without both an arrival and a departure runway selected.
- **Scoring.** The clean-handling percentage in the statistics panel is reworked to line up with your session rating.

### Fixed

- Changing the arrivals-per-hour no longer reshuffles your departure times.
- Single-runway operations: a departure now holds while an arrival is on, or on short final to, the same runway.
- Runway-occupancy-time and spacing arcs reworked for more realistic braking, with no more cases where a smaller jet showed a longer occupancy than a larger one, and steadier arcs.
- Smoother, more realistic descents when levelling off at intermediate altitudes.
- Voice: "level" is accepted for "flight level", some fixes and callsigns are recognised more reliably, departures only accept direct-to points on their own route, and "request higher" no longer talks over a climb you just gave.
- You can now vector a departure off its SID with the basic input device, and heading nudges start from the aircraft's current heading and turn the way you press.
- Go-arounds draw the correct missed-approach, plus assorted runway-picker and setup-screen fixes.
- Aircraft label stems stay a constant size when zooming; the "reducing speed" call no longer arrives late; on Windows, switching from fullscreen to windowed now works; tutorial-menu tidy-up.
- Runway 27 departure routes corrected.

---

## v0.27.5 Merged Amsterdam ATC data, general-aviation runways, and voice additions

### New

- **Amsterdam Approach frequency corrected** to 119.055.
- **General-aviation runway logic reworked** for both arrivals and departures, so GA traffic picks sensible runways and a case that could cause a loss of separation on a GA departure is fixed.
- **Held QNH clearances.** Descend an aircraft below the transition level without giving a QNH and the clearance is now held while the pilot asks for it, instead of the whole instruction being rejected. The level flies the moment you pass the QNH.
- **New voice instructions:** "report speed", speed "or less" / "or greater", and loose "cleared approach" / "cleared localizer" (clears the aircraft for its already-assigned runway). You can now also say "level" in place of "flight level".
- **Runways are more forgiving to say** by voice: grouped numbers ("eighteen right"), a dropped leading zero ("six" for 06), and "centre" as well as "center".
- **SIDs are spoken by name** (Spijkerboor rather than being spelled out), and departures flown on a heading check in with that heading.
- **Reworked radar range controls:** configurable range buttons, finer scroll-wheel zoom, and range out to 80 NM.
- **Settings overhaul:** collapsible sections, an on/off toggle for the conflict-prediction alert (STCA), and revert buttons for the range and airspace settings.
- **Arrival labels** now show the STAR terminal fix, the clearance limit from Area Control.

### Fixes

- Fixed a bug where an aircraft given an explicit left or right turn direct to a fix could keep turning past the fix, all the way around.
- Fixed a bug where the airspace warning falsely lit the Area Control sector when you steered an aircraft that was already descending out of it.
- Fixed a bug where a runway used only for departures did not draw its centreline on the scope.
- Fixed a bug where a pilot could read the QNH back twice.
- Fixed the readback-speed preview button in Settings doing nothing during a game.
- Fixed the phraseology trainer asking for altitudes it could not accept.

### Changed

- Separation, wake and sector-violation penalties are gentler now, so a single incident no longer wipes out a long session.

---

## v0.27.4 Keyboard shortcuts, scroll-wheel pickers, custom difficulty, and voice fixes

### New

- **Mappable keyboard shortcuts for the action buttons.** EXE, RTE, LOC and RWY can now be triggered from the keyboard and rebound in Settings > Controls (defaults: EXE = Enter, RTE = Space, LOC = /, RWY = '). With the runway popup open you can move through the runways with the up and down arrows, press Enter to select one, and Enter again to execute.
- **Scroll wheel on the pickers.** Hover the HDG, LVL or SPD picker and scroll to change the value: scroll up to increase, scroll down to decrease.
- **Peek at a route with a long press.** Hold left-click on an aircraft's blip or label to show its route while you hold, without pressing RTE.
- **Pan with an aircraft selected.** Right-drag now pans the scope even when an aircraft is selected, so you no longer have to deselect first. A quick right-click near the aircraft still moves its label.
- **Custom difficulty.** Change any of the difficulty-linked settings and the preset now shows CUSTOM. Your exact setup is saved and restored on restart, and the four named presets always start you on their settings.
- **Restart in the pause menu.** A new RESTART button (with a confirmation) starts a fresh run with the same settings and new traffic.
- **Smarter heading column for departures.** Selecting a departure that flies a published (RNAV) route now opens the heading column on its route instead of a full list of headings. The moment you start turning it, the heading list opens so you can pick a heading and execute.
- **Departure list tidy-up.** The list stays pinned to the bottom-right corner at any window size, the header row is restyled, and the runway is shown in white. Its heading column is now blank for departures that fly a fixed route, and shows a heading only for departures that depart on a heading.
- **Phraseology trainer.** A new practice mode under New Game > TUTORIAL that drills you on the radio calls by voice. You get a task ("Turn KLM123 left onto heading 210"), say it on push-to-talk, and it is graded by the same voice recognition the game itself uses, then scored at the end. Eight levels: Headings, Altitude and levels, Speed, Approach, Navigation, Handoff, Mixed practice, and an Endless mode that keeps going until you stop. Your best score is saved per level. (The per-sector tutorial tracks are still to come.)
- **Kuwait Airways (KAC)** added, read back as "Kuwaiti".
- The range and traffic readout in the bottom-left now shows only with the developer menu open, to keep the scope clean.

### Fixes

- Fixed a bug where transferring an aircraft by voice ("contact tower", "contact approach") did nothing at all.
- Fixed a bug where saying "radar contact" or "identified" to an aircraft that had just checked in didn't take it under control or stop its check-in call, forcing you to use the button or Tab.
- Fixed a bug where two aircraft a safe 1000 feet apart in altitude could still trigger a wake-turbulence separation loss.
- Fixed a bug where raising the render scale pushed the side command panel off the top and bottom of the screen and changed its width.

---

## v0.27.3 — Phraseology reference, approach fixes, and display options

### New

- **Phraseology reference card.** A **?** button on the main menu and pause menu opens a searchable list of the controller commands, grouped by type, with the parts you fill in highlighted and their valid ranges shown. Alternate ways of saying each command are tucked behind a toggle.
- **In-game quick-reference cheat-sheet.** A small, draggable panel that shows the relevant commands for whatever you have selected — arrival vs departure — so you always have the phraseology handy. It can be shown or hidden in Settings (and defaults to shown on the easier difficulties).
- **Simpler voice recognition confidence.** One setting (Strict / Normal / Relaxed / Lenient) now applies to every command consistently — lower it if your accent or setup is getting missed.
- Bug reports sent from the game now include more detail, so we can track down issues faster.

### Fixes

- Fixed a bug where an aircraft held its assigned speed all the way to touchdown instead of slowing down to land — it now reduces to its approach speed on short final (hold 180 to about 6 miles, or 160 to about 4).
- Fixed a bug where the instructed speed disappeared from an aircraft's label once it slowed for landing.
- Fixed a bug where the heading arrow keys couldn't wind an aircraft the long way around a full 360 — you can now keep tapping ‹ or › past the reciprocal, while normal nudges still keep the shortest turn.
- Fixed a bug where ultrawide (21:9) and super-ultrawide (32:9) window resolutions weren't available for windowed play (fullscreen already renders at your screen's native resolution on any monitor).
- Fixed a bug where an aircraft established on the localizer but held **above** the glideslope triggered a false wake-separation loss.
- Fixed a bug where a go-around kept drawing its missed-approach line back to a fix it had already flown over.
- Fixed a bug where showing an aircraft's route (RTE) while it was being vectored or holding hid the SPL VOR and other navaids.
- Fixed a bug where "contact tower" or "contact Amsterdam" read back the wrong frequency instead of the one the aircraft was actually handed to.
- Fixed a bug where giving a departing aircraft a landing runway didn't bring back its approach fix.
- Fixed a bug where, with Voice Auto Label Update off, you had to nudge a value away and back before pressing EXE would update the data tag — one press now syncs it.
- Fixed a bug where rebinding a game-speed key back to 1–5 reverted to F1–F5 after restarting.

---

## v0.27.2 — Administrative label mode, new settings, and a big batch of fixes

### New

- **Administrative label mode.** With **Voice Auto Label Update** turned off, the data tag, LID and BID now behave like your own notepad: they show only what *you* enter through the LID/BID — voice clearances no longer change them. You keep the label in sync yourself, the way a real controller does. Departures show FL60 / no heading / no speed on check-in until you enter your instructions.
- **New setting — Infringement Look-Ahead.** Choose how far ahead the airspace infringement warning projects an aircraft's staged track.
- **New setting — Heading Preview Length.** Choose how long the dashed heading-preview line is.
- **Voice: "and" and "stand by".** You can now use "and" as a filler ("…and reduce speed…"), and say "stand by" to an aircraft.
- **Game-speed shortcuts are now F1–F5** by default (still rebindable).
- **Better bug reports.** Reports now include the last 10 instructions you gave the selected aircraft, and suggestions/praise now go to their own feedback channel. The feedback form also asks you to pick a type before sending.
- **Departure list** now has a column header row (RWY · EOBT · CALLSIGN · TYPE · SID · HDG).
- The heading list now **centres on the aircraft's current heading** when you select it, so the heading you want is right there.
- Settings sliders redrawn so the bar is actually visible and clearer to read.

### Fixes

- Fixed a bug where two aircraft both established on the **same runway's ILS** could trigger a false separation-loss alert.
- Fixed a bug where a go-around aircraft **didn't tell you why** it was going around.
- Fixed a bug where a go-around aircraft **wouldn't climb** when instructed after a runway conflict.
- Fixed a bug where a go-around aircraft's label showed the **wrong cleared altitude** (now shows the missed-approach level).
- Fixed a bug where a go-around aircraft left an **endless dashed line** and hid the SPL VOR after you gave it a new heading.
- Fixed a bug where an aircraft **asked to climb again after you'd handed it off** to the next sector.
- Fixed a bug where a **departure was offered an arrival approach fix** it shouldn't have.
- Fixed a bug where **"Contact" was shown as "Kontact"** on screen.
- Fixed a bug where an aircraft landing on **36R was given the wrong tower frequency**.
- Fixed a bug where a spoken **"direct [fix]" was understood but not carried out**.
- Fixed a bug where **greyed-out (too-high) altitudes could still be selected** with the keyboard.
- Fixed a bug where the **per-aircraft runway dropdown could get stuck open** when switching aircraft.
- Fixed a bug where typing on an aircraft you **hadn't taken control of** would stage a heading.

---

## v0.27.1 — Playtest hotfix

Fixes from the first round of playtest reports — thank you for sending them in.

- Fixed a bug where achievements you had earned did not show as unlocked on the medals wall.
- Fixed a bug where aircraft would go around for no clear reason even when spacing was more than enough, sometimes going around repeatedly.
- Fixed a bug where departing aircraft often did not make their initial check-in call.
- Fixed a bug where an aircraft would sometimes check in a second time even after you had already given it an instruction.
- Fixed a bug where an aircraft that went around would not climb when instructed, got stuck, never called Approach back, and showed a flashing label.
- Fixed a bug where the Spijkerboor (SPY) departure was read aloud letter-by-letter instead of by name.
- Fixed a bug where an inactive runway's localizer line stayed on the scope when "active runways only" was turned on.
- Fixed a bug where the game did not fill ultrawide (21:9) monitors, leaving a black bar down the side.
- Fixed a bug where voice-recognition setup errors were confusing — they now explain the cause and how to fix it, with a new setup guide in Settings → Audio.

---

## v0.27.0 — Playtest is ready: join the community

The playtest now has its own Discord, and claiming your **Playtester** role takes one click.

### Community

- **Get your Playtester role in one click.** From the main menu, hit **PLAYTESTER DISCORD**, authorize in your browser, and you're in the server with the Playtester role — no codes to copy or paste. It's tied to your Steam playtest access, so it just works.
- **You're in control of your data.** Once you're in, the button becomes **Disconnect Discord** (also under Settings → About / Legal) — one click removes your role and deletes the link between your accounts, whenever you like.

### Feedback

- **Better bug reports.** The in-game feedback tool (press **F8**) now includes more technical detail with each report so we can fix things faster. You still choose what to send, and nothing leaves your machine until you press Send.

### Stability

- **Crash-safe saves.** A crash or power loss while saving can no longer corrupt your saved game.
- **More reliable startup.** The game now degrades gracefully instead of failing to launch if any bundled data is off.

Thanks for helping test — see you in the Discord!

---

## v0.26.13 — Voice, labels & smarter traffic

### Voice

- **Speed readbacks say the right thing.** Minimum-clean and final-approach-speed clearances now read back "reducing" or "increasing" to match the actual change.
- **"Speed 220 or less" just works.** You no longer have to say "maintain" first — "speed 220 or less" (and "or greater") is understood on its own.
- **Labels update the instant you're understood.** Heading, direct-to and approach clearances now update the aircraft tag as soon as the command is understood, the same way speed and level already did — no waiting for the readback.
- **Two label fixes.** The heading tag no longer shows a wrong value when auto label update is off, and an aircraft no longer makes its initial call after you've already instructed it.

### Traffic & radar

- **Shorter turns on re-direct.** Sending an aircraft direct to a fix and then direct to another fix mid-turn now takes the shorter way round.
- **Both departure runways at once.** With two departure runways in use, departures are now spread across both in parallel instead of one runway working through its queue before the other starts.
- **Better pre-loaded traffic.** Arrivals that are already in the air when you start now sit on the correct straight-in track and at a realistic, already-descending level instead of holding high.
- **Cleaner airspace labels.** Removed a duplicate altitude label sitting next to the control zone.

### Feedback

- **More useful bug reports.** In-game feedback now includes your hardware, display and recent log details — no personal data — to help pin down issues faster.

---

## v0.26.12 — Smoother arrivals, sharper voice & radar

### Traffic & simulation

- **Arrivals fly a proper speed profile.** Inbound aircraft now hold 250 kt on the way in and only start slowing once they are close to final, with a "reducing speed" call — instead of quietly bleeding speed off far out.
- **General-aviation departures fly SIDs.** GA departures now follow a real departure route like everyone else, and their departure runway shows in the aircraft info panel.

### Voice

- **Your GA runways are understood.** Saying a general-aviation landing runway — like "runway two two" or 36R — is now recognised.
- **Handoff without a frequency works.** "Contact Amsterdam" or "Contact Tower", with no frequency, now transfers the aircraft.
- **Red means "understood, but can't".** When the game understood your instruction but couldn't carry it out, the voice readout turns red — so it's clear it wasn't a mis-hear.

### Radar

- **No more phantom airspace warnings.** The infringement warning now only triggers on the altitude limits actually shown on the label, so an aircraft above a hidden ceiling no longer sets it off.
- **Traffic you don't own looks like it.** Aircraft that aren't on your frequency yet stay greyed out until they check in (in automatic under-control mode).

### Fixes

- You can now type number-row digits in the in-game feedback box.

---

## v0.26.11 — New difficulty tier & clearer settings

### Difficulty & settings

- **New Professional difficulty.** There are now four presets — **Beginner, Enthusiast, Professional, Expert** — with Professional sitting between Enthusiast and Expert. It's offered on first launch and can be changed any time in Settings. Every preset's mix of realistic and assisted options was re-tuned.
- **Clearer setting names.** Several gameplay options were renamed to say what they actually do: **Transfer Frequency**, **Under Control (UCO)**, **Auto Speed Change in Label**, **Airspace Restriction Labels**, **Airspace Infringement Warning**, and **Short Term Conflict Alert**. Your existing choices carry over.
- **Speed in the label: Live or Instructed.** Auto Speed Change now works across the whole flight. **Live** shows the aircraft's actual speed (rounded to 10 kt) as it speeds up or slows down; **Instructed** shows only the last speed you gave — "or greater" as +1, "or less" as −1 — with the real change happening quietly in the background.

### Airspace

- **Sharper airspace warnings.** The infringement warning now flags a staged vector that would drop an aircraft below a stepped TMA's floor (or above its ceiling), as well as one that would send it into a neighbouring sector — and it no longer false-flags a descent that levels exactly at a floor.
- **Restriction labels follow the pressure.** Airspace floors set to the transition level now track the current QNH.

### Aircraft & voice

- **"Speed X or greater" speeds back up.** An "or greater" instruction is now a floor, not a fixed target — the aircraft accelerates back to its normal speed instead of getting stuck at whatever it was doing when you said it.
- **Acknowledged aircraft stop re-calling.** Once you've dealt with an aircraft, it won't keep repeating its check-in; a fresh call after a go-around still comes through.
- **Voice speed qualifiers work.** Saying "two two zero or greater" is now understood as a floor instead of a fixed 220, and frequencies spoken without "decimal" (e.g. "one two one five") are recognised.

### Feedback

- **Optional Discord name.** The in-game feedback form now has a remembered Discord field — enter your user ID to be pinged when we reply. Reports also attach the full data of the aircraft you have selected.

### Traffic

- Added **Air Serbia** to the airline list.

---

## v0.26.10 — Manual label updates (INST/ADMIN)

### Voice & labels

- **New INST / ADMIN switch on the command panel**, shown when Voice Auto Label Update is off. After you instruct an aircraft by voice, flip to **ADMIN** and press EXE to bring its data tag in line with what you said — without re-sending the instruction or triggering a second readback. **INST** keeps the normal behaviour (issues the clearance and gets a readback). It sits beside the BID/LID/TID buttons, colour-coded amber for INST and blue for ADMIN.

### Holding

- **Correct holding leg timing down the stack.** A holding aircraft's inbound leg now shortens from 90 to 60 seconds as it descends through FL140, for both your holds and published holds.

---

## v0.26.9 — Landings, approach speeds & spacing

### Approach & landing

- **Aircraft land reliably again on high-pressure days.** ILS traffic no longer hangs a few hundred feet above the runway — it descends through the touchdown gate and lands.
- **Firmer, realistic approach speeds.** Arrivals hold their speed until they need to slow, then reduce cleanly, instead of drifting slow from far out.
- **"180 knots or greater" releases on final** so the aircraft can slow to final-approach speed for landing.

### Descent & spacing

- **Straight-in arrivals hold higher until they reach you.** Preloaded straight-in traffic stays at FL070 until it enters your airspace instead of descending too low in the neighbouring sector.
- **Published crossing restrictions stay put.** A restriction at or above the transition level is treated as a flight level, so it no longer drifts when the pressure changes.
- **Cleaner approach spacing.** The spacing arcs rank downwind traffic more honestly.

### Control & sectors

- **Strays count sooner.** An aircraft that wanders into a neighbouring sector counts as a violation even before you've accepted it.
- **"Contact tower" respects range.** A voice handoff of an arrival to Tower is only accepted once it's within localizer range, matching the REL button.

### Radio

- **QNH still read back.** With QNH not required, pilots still read back the pressure setting on their first descent through the transition altitude.

### Radar & weather

- **Uniform airspace borders.** Overlapping boundaries of the same type draw at a single opacity instead of stacking darker.
- **New default airspace opacities** on first launch (CTR, TMA, CTA, MILL, coastline).
- **Wind stays within limits.** The random-weather button keeps the wind clear of every active runway's crosswind and tailwind limits.

---

## v0.26.8 — Snappier readbacks & control polish

### Radio

- **Pilots reply the instant you instruct them.** Readbacks and responses to your commands — handovers ("contact …, good day"), "confirm climb/descend?", "unable / request QNH", "unable, maximum speed …" — now come straight back instead of waiting a couple of seconds behind other radio traffic.
- **Pausing silences the frequency.** No pilot call plays while the game is paused; the interrupted transmission picks up again when you resume.
- **Clearer direct-to phrasing.** Sending an aircraft direct to a fix now reads back as "direct {fix}". The "resume own navigation, proceed direct {fix}" phrasing is reserved for when an aircraft you'd vectored rejoins a point on its own route.

### Controls

- **One-tap FL130 climb on the advanced panel too.** The first level-up on a departure jumps straight to FL130 on the LID as well as the BID.
- **Direct-to shows its route on the BID.** Picking a fix in the BID DIRECT column now draws the track on the radar — straight to the fix, plus the rest of the SID when the fix is on the aircraft's route.
- **Steppers keep a steady speed when fast-forwarding.** The traffic-per-hour selector and the heading/level/speed steppers no longer race when you speed the sim up.

### Radar

- **Semi-active runway buttons no longer flicker.** They blink cleanly and at a steady rate regardless of sim speed.
- **Route (RTE) labels are readable.** Showing an aircraft's route no longer double-prints its waypoint names over the map labels.
- **Departure list shows the plan for aircraft on a heading.** A vectored departure now lists its heading plus its exit point as a short code (e.g. `H123 BRG`).

### Flying

- **Approach won't ask for QNH twice.** An aircraft already down on the local pressure setting (or already descending onto it) won't be asked for QNH again on the next low-altitude clearance.
- **Straighter preset arrivals.** The preset ARTIP-to-TIDVO arrival (runway 27) now tracks a clean straight line in.
- **Schiphol control-zone ceiling.** The approach sectors of the Schiphol CTR are now capped at 3000 ft (adjusting the change from the previous update).

---

## v0.26.7 — All-caps display & quicker departure climbs

### Look & feel

- **The whole interface is now in capitals** — a cleaner, more authentic ATC-display look across menus, the command panel, and every radar data tag.

### Controls

- **One-tap standard departure climb.** On the basic input panel (BID), the first time you raise a departure's level it jumps straight to **FL130** — the standard initial climb — instead of creeping up one step at a time. From there the arrows fine-tune to any other level as usual. (A departure already above FL130 just steps normally.)
- **The UCO/REL button tells you what it does** — **UCO** when you can take an aircraft under control (or take back one you handed off), **REL** once you're controlling it in realistic (hidden-frequency) mode, or the **handoff frequency** in arcade mode.

### Airspace

- **Approach can now use the full height of the Schiphol control zone** — the old 3000 ft cap in the approach sectors has been removed.

### Radio

- **Dutch pronunciation of "contact."** The voice command now also understands "kontakt" / "kontact" when you tell a pilot to contact another frequency.

---

## v0.26.6 — "Under Control" rename & input fixes

### Taking and handing off aircraft

- **"TOC" is now "UCO" (Under Control).** The transfer-of-control button and setting have been renamed throughout — same mechanic, clearer name. Your existing settings carry over automatically.
- **The UCO/REL button tells you what it does.** It shows **UCO** when you can take an aircraft under control, **REL** once you're controlling it in realistic (hidden-frequency) mode, or the **handoff frequency** in arcade mode — so the button always matches the action available.

### Controls

- **Direct-to now works from the basic input panel (BID).** You can send an aircraft direct to a waypoint from the BID, not just the advanced panel.
- **Cleaner BID speed selection.** Final approach speed is now the slowest option you can pick (no unrealistic sub-approach speeds), the top of the range is capped at the aircraft's maximum speed just like the advanced panel, and the selector wraps around from the slowest stop back to the fastest.

### Radio

- **Reduce to final approach or minimum clean speed by voice.** You can now say "reduce to final approach speed" or "reduce to minimum clean speed" and the pilot slows to that aircraft's correct speed.

---

## v0.26.5 — Correct handoff frequencies, natural readbacks & keyboard polish

### Radio & readbacks

- **Give the right frequency or nothing happens.** When you tell a pilot to contact another frequency, they only act on it if it's the frequency they'd actually be handed to next — the tower for their runway, or the area sector for their departure. Read the wrong one and the instruction is simply not understood, so you can't accidentally hand an aircraft to the wrong controller.
- **Pilots read fixes back more naturally.** Waypoints are read the way real crews say them — pronounceable names as words ("SUGOL"), three-letter beacons spelled out or occasionally by their spoken name ("sierra papa lima" / "schiphol"), and RNAV points as "alfa mike zero nine four".

### Flying & guidance

- **Published altitude restrictions respect the current QNH.** "At or above / at or below" limits on SIDs and STARs are now read against the actual pressure setting, so they hold aircraft at the correct height on high- or low-pressure days.
- **Turns you set stay the way you set them.** Nudging a heading with the keyboard keeps the turn going the direction you started — a small correction the other way no longer flips the aircraft into a full turn the wrong way round. The dashed preview line always shows the direction the aircraft will really fly.
- **Proximity warnings match the preview.** The warning for vectoring an aircraft toward a neighbouring sector now follows the exact same predicted path as the dashed heading line, so what you see is what's checked.

### Radar & controls

- **ILS approaches read APP on the tag.** A full ILS clearance now shows **APP** from the moment it's armed, instead of switching from "ILS" to "APP" only once established. Localizer-only approaches still read **LOC**.
- **Heading, level and speed lists follow the keyboard.** Stepping a value with the keyboard now scrolls its column to keep your selection in view, so you can always see what you're setting.
- **Wake category shows RECAT** on the aircraft tag when RECAT wake separation is turned on.

---

## v0.26.4 — Realistic approach speeds & smarter sector handoffs

### Approach speeds

- **Arrivals now fly a real deceleration profile on their own.** With no speed instruction given, an arrival smoothly slows toward 1.3× its final approach speed by 10 miles out, to 160 knots by 6 miles, then down to final approach speed inside 4 miles — instead of just holding whatever speed it last had.
- **Speed restrictions expire on their own.** Give an aircraft a hard speed restriction below FL100 and it won't fly it forever — the pilot will resume the normal approach speed once established close enough to the localizer, announcing "reducing speed" when they do.
- **New NORMAL button.** Clear a speed restriction and hand control back to the aircraft's own profile from either the button panel or the keyboard speed selector — previously only possible by voice.

### Sector handoffs

- **More accurate jurisdiction handoffs.** Which sector an aircraft belongs to is now worked out from its actual entry or exit fix, fixing edge cases where the wrong sector could be shown as receiving an aircraft.
- **Airspace proximity warnings are a little more forgiving** near a neighbouring sector's boundary, and now also catch aircraft cruising toward one without any altitude change staged.

### Accessibility & quality of life

- **Colourblind mode now covers the main menu too**, not just the live radar screen.
- **New microphone test** in the settings menu so you can check your input level before jumping into a session.
- **Fixed a voice-recognition bug** where a correctly spoken QNH readout could be silently ignored instead of accepted.

---

## v0.26.3 — Colourblind support, cleaner airspace warnings & fixes

### Accessibility

- **Colourblind display modes.** New deuteranopia / protanopia / tritanopia options recolour the airspace boundaries (TMA, CTR, CTA, FIR) with a colourblind-safe palette so the lines stay easy to tell apart from the background and each other. Off by default — pick your mode in **Settings → Radar**.

### Turns, speeds & the data tag

- **Aircraft turn the way you tell them.** Choosing left or right next to a heading now actually flies that direction for the turn onto the new heading, instead of always taking the shortest way round.
- **FAS and MCS in the BID.** The button-input speed selector now steps into final-approach speed and minimum-clean speed, sitting in the list at their real speed values.
- **Vectored departures keep their exit fix.** A departure flying a heading off a vector SID still shows its sector-exit point, so you can send it direct.
- **Voice labels update as you speak.** With auto label update on, the data tag shows your new clearance the moment the game understands it — the aircraft still complies after the pilot reads back. With it off, the tag now holds heading, level **and** speed until you set them yourself.

### Airspace warnings

- **No more false warnings over neighbouring airspace.** Legally overflying Rotterdam's TMA at 3,000 ft, or holding near SUGOL up at FL70, no longer flashes a warning — the game now checks the full 3D shape of each sector (floor and ceiling included) before flagging anything.

### Fixes

- **Arrivals land reliably at any QNH** — a low-pressure bug that could leave an aircraft hanging just above the runway is fixed.
- The 18C/36C centreline stays on **18C by default** and only flips to 36C when 36C is landing.
- Spacing crossbars and range read-outs now update in step with the radar sweep, so they no longer jitter.

---

## v0.26.1 — Frequency discipline & sharper separation

A radio-realism update: only one aircraft talks at a time, and separation now behaves the way the rulebook says it should.

### One frequency, one voice

The shared radio channel now behaves like a real party-line.

- **Pilots wait for a clear frequency.** An aircraft won't check in until the frequency has been silent for a couple of seconds, so calls no longer step on each other.
- **Key over someone and you'll hear it.** Transmit while a pilot is already talking and you get the classic **blocked heterodyne squeal** — the two transmissions garble, just like the real thing.
- **You have to answer them first.** An aircraft can't be given instructions until it has checked in with you — the transfer button, keyboard commands and voice all wait until it's on frequency. Selecting an aircraft also gives you a few seconds' grace before it re-calls.
- **Steadier re-calls.** An aircraft you haven't answered now re-calls on a consistent ten-second rhythm instead of drifting out to long, uneven gaps.

### Separation that matches the book

- **On the line is separated.** Two aircraft sitting *exactly* on the required distance now count as separated — you only lose separation once the gap drops **below** the minimum, not the instant you touch it.
- **Departures behave in the climb.** A departure following another now stays on its ground-based wake spacing until it climbs through **2,000 ft**, rather than switching the moment its wheels leave the ground.
- **Inbound spacing respects wake.** Traffic feeding in at ARTIP, SUGOL and RIVER is now spaced by whichever is greater — the standard gap or the wake requirement for that specific pairing — so a light aircraft behind a heavy is never fed in too tight.

### Voice recognition

- More reliable speech recognition on Windows, including a fix for **non-English Windows** installs where the command grammar could fail to load.

---

## v0.26.0 — General aviation, smarter runways & realistic descents

Schiphol gets general-aviation traffic with its own runway logic, a new "semi-active" runway state, and more natural descents. This release also rolls in everything since v0.25.0.

### New in this release

**General aviation comes to Schiphol**

Business jets and light aircraft — Gulfstreams, Citations, Learjets, the Pilatus PC-12 and PC-24, the Dornier 328 and more — now fly to their own runways and behave differently from the airliners.

- **Arrivals** ignore the usual entry-point logic and head for **RWY 22**. When 22 isn't available — because it's out on the wind, or another runway it conflicts with is in use — they're sent to **RWY 36R** instead.
- **The 36R break-off.** About **three in four** GA arrivals sent to 36R fly the ILS down to around 300 ft, then leave the glideslope, cross the 36R threshold at ~150 ft and make a **visual right turn to land on the short RWY 04**. Their label stays on 36R the whole way, and if one goes around it flies the correct missed approach for wherever it was — 36R before the break-off, 04 after.
- **Go-arounds re-plan.** If a GA arrival goes around, the game immediately works out its new landing runway and updates the label straight away — it might not be the runway it was on before.
- **Departures** have their own runway order: **RWY 04** by default (with a lower initial climb of 3,000 ft), falling back to 09, 22 or 18L depending on what's in use. A RWY 04 departure waits for GA break-off traffic on final and for a spell after a 06/36R go-around; a RWY 22 departure waits for arrivals on short final; and when RWY 24 is the departure runway, 22 and 24 are sequenced together so they don't go head-to-head.

**Semi-active runways**

Runways can now be in a half-way state instead of just on or off.

- Deselect a runway that still has aircraft committed to it and it becomes **semi-active**: it shows as a **dashed-green box** in the runway menu, its localizer and locator stay on the scope, and its traffic keeps landing — but nothing new is sent to it. Once the last aircraft is down it blinks three times and goes dark. A note in the runway menu tells you which runway is winding down.
- The same state powers GA traffic on runways you haven't selected: a GA arrival or departure lights its runway up (blinking in), and a GA **departure** runway appears about **ten minutes ahead** — the moment the flight shows in the departure list — then switches off once it has departed and climbed through 2,000 ft.

**More realistic descents**

With the Realistic descent setting, vectored arrivals below FL100 no longer use one fixed rate. Each aircraft picks a comfortable descent rate and plans **where to level off** on the way to 2,000 ft — gentler descents level off earlier, steeper ones carry on further out — so the flow down final looks a lot more natural. (Arcade descents are unchanged.)

**Start with traffic already flowing**

A fresh game can **pre-load the airspace** with a few minutes of traffic already in progress, so you drop straight into a live picture with aircraft on the arrival and departure flows instead of waiting for an empty scope to fill.

### Also since v0.25.0

- **Radio phraseology overhaul.** Pilots now read back with varied wording instead of one fixed phrase every time, and a "descend" instruction that would actually be a climb (or the other way round) gets a **"confirm climb/descend?"** query back instead of being flown the wrong way. Read-backs also match the aircraft's state and your QNH setting.
- **First-run welcome & help.** New players are greeted and pick **Arcade or Realistic** to start, which sets sensible defaults; you can change it later. Every setting now has a small **"?"** explaining what it does, including what each side of the Arcade/Realistic toggles changes.
- **Ground view (early).** A first look at an airport-surface (ground radar) view with taxiing aircraft, its own zoom and pan.
- **Levels of separation.** Aircraft that are procedurally separated — departures on diverging SIDs, parallel missed approaches, a missed approach against the parallel localizer, and similar — no longer trip **false separation losses**.
- **RWY 24 departure hold.** A RWY 24 departure now waits on the ground while an 18C arrival is on short final, and for two minutes after one goes around.
- **New commands.** Cancel a hold to rejoin the route, and resume normal (own) speed to hand speed back to the procedure.
- **Fixes.** Wake-separation alerts no longer fire for aircraft still on the ground; handed-off labels keep their side; approach-while-vectoring re-arms correctly; every landing counts even when the aircraft taxis clear; and the New Game setup steppers support press-and-hold.

---

## v0.25.0 — Fresh menus, your career, real-world traffic & tailwind go-arounds

A big one. As well as this release's new features, it brings together everything since v0.24.0 — a full menu redesign, a controller career with ranks and medals, and a real-world traffic mode.

### New in this release

- **Wind that works both ways.** Aircraft now watch the tailwind as well as the crosswind. A strong tailwind can push a landing aircraft into a go-around, and pilots will call up when they can't land in it. Departures wait on the ground while their runway has too much tailwind, and the runway picker turns red or orange when a runway is out of — or close to — its wind limits.
- **Go-arounds tell you why.** When an aircraft goes around it now says the reason — runway not clear, wake turbulence, too much crosswind or too much tailwind — and repeats it when it checks back in on the missed approach. Give one a heading and it drops the missed-approach procedure to become a normal arrival again; the missed-approach path shows in yellow the first time you select it.
- **See your departures coming.** A new departure list on the radar shows the upcoming departures for each active runway — when they'll appear, their callsign, type and SID — so you can plan the outbound flow before they even spawn.
- **Rebind your controls.** Every keyboard shortcut is now listed under Settings → Controls, and you can rebind the ones that matter — hold, approach, expedite, push-to-talk, the radar toggles, sim speed and more. Click a key, press a new one; if it clashes with another shortcut they simply swap.
- **Know what every setting does.** A small "?" next to each setting explains what it does — and for the arcade/realistic options, what each side changes.
- **Set your own track-line length.** A new slider sets how far ahead the predicted track lines project by default (still adjustable live with the [ and ] keys).
- **Name your saves.** Saving now lets you type a name for the slot and warns you before overwriting an existing save.
- **Sharper separation and scoring.** Departures climbing away on diverging routes are handled more realistically, a brief re-loss right after you've fixed a conflict isn't double-counted, and every landing now counts — even when the aircraft taxis clear of the runway.
- **Coming soon.** New Game now shows a **Live ADS-B** traffic mode as a preview of what's next.

### Also rolled in since v0.24.0

- **A fresh look across the menus.** Settings, New Game and Career have been rebuilt around a clean category sidebar with a consistent teal/green palette and restyled scrollbars throughout. Settings groups everything under Video, Radar, Gameplay, Audio, Accessibility, Controls and Career; New Game and Career now share the same tidy layout.
- **Your controller career.** Earn ranks from Trainee all the way up to Area Director as you handle more traffic, with an XP bar toward the next tier. A medals wall tracks your achievements (and keeps them even offline), a Recent Sessions log lists your last 20 sessions, and lifetime stats now include your longest clean streak and total miles controlled.
- **Real-world traffic.** A new Real World mode plays a real daily schedule at the airport — pick a start time and how busy you want it, and aircraft appear on their real schedule with real callsigns and tail numbers. Custom traffic now pulls real callsigns and registrations too, and you'll see an aircraft's registration in its info panel.
- **Clearer approach spacing.** The final-approach spacing markers now appear earlier — as soon as an aircraft is lining up on the ILS — and sit steadily on the localizer. The aircraft info panel also shows the arrival runway and the arrival's entry/exit fixes.

---

## v0.24.0 — Scores, stats & your controller career

Track how you're doing — in the moment, at the end of each session, and across your whole career.

- **A clearer score panel.** The in-game score now splits into Traffic (arrivals, departures, transits, total, and time played) and Performance (separation losses, wake losses, sector violations, and your total score), colour-coded so you can read it at a glance.
- **End-of-session report card.** Pause the game and open Statistics for a letter grade from S to F with a one-line verdict, your safety percentage, most common incident, and how this session stacks up against your personal best.
- **Your controller career.** A new Career screen on the main menu keeps lifetime stats — total aircraft handled, hours controlling, safety record, best and busiest sessions, favourite runways, and the aircraft types, airlines and destinations you see most. It fills in as you play.
- **Smoother go-arounds.** Aircraft that go around now do the right thing when you give them a new heading, route or approach: the heading shows on the tag, they re-intercept the localizer for another try, and the missed-approach line clears once you take over.
- **Pilots take a beat.** After you press EXE, aircraft now wait a second or two before starting the manoeuvre — like a real crew reading back, then acting. Your readback and the label update instantly.
- **More weather variety.** Starting a new game now rolls the QNH along with the wind, instead of always sitting at 1013.
- **Fixes & polish.** Better voice handling of altitudes above the transition level, the runways you pick in setup now show correctly in-game, paused games no longer nag you with "do you read?", and an all-round tidier control panel.

---

## v0.23.0 — Wake separation, expedite climb/descent & in-game feedback

Two new tools for managing your traffic, plus a quick way to tell us what you think — right from the radar.

- **Expedite climb and descent.** Tell an aircraft to climb or descend at its maximum rate when you need it to get a move on. Press **E** (or long-press the level on the control panel); the pilot reads back "expedite climb/descent." Re-selecting a level normally cancels the expedite.
- **Wake turbulence separation.** Aircraft now need wake spacing behind heavier traffic. A red trail and **WAKE** marker show when a follower is too close, final-approach spacing shows a marker for where the next arrival should sit, and an aircraft that catches wake on final will go around ("going around, due to wake"). Lined-up departures also wait the required time behind the one ahead. Losing wake separation costs points on the new score panel, and you can turn the whole system on or off in Settings (ICAO or RECAT rules).
- **Send feedback from inside the game.** Press **F8** (or use the pause menu) to send a bug report, suggestion or note without leaving the game. Pick a category, add a title and message, and optionally include a screenshot of your current radar — it goes straight to the team. Nothing personal is sent.
- **Consistent dropdown menus.** All the dropdown menus across the game now share the same clean look.

---

## v0.22.0 — Simplified control panel (BID)

A new, beginner-friendly way to direct aircraft, sitting right next to the detailed panel you already know.

- **New "Basic" input panel.** Switch between the full list panel and a cleaner, simpler one using the panel buttons above the command bar — handy when the detailed layout feels like a lot, especially while you're learning.
- **Direct-to a fix in one click.** A single DIRECT list shows the arrival's route fixes, navaids and approach fixes together; click one to send the aircraft straight there. Press and hold a holding fix to put it in the hold.
- **Simple heading, level and speed steppers.** Nudge heading, altitude and speed up or down with arrow buttons, or clear a setting with its red ✕. The aircraft's current target shows in amber and your pending change in blue, just like the detailed panel.
- **Nothing else changes.** Same EXE confirmation, same keyboard shortcuts, same flying — only the way you enter instructions is simpler. Switch back to the full panel any time.

---

## v0.21.0 — Ground movement & taxi control

Aircraft now live on the airport surface — watch them land, taxi in, and taxi them yourself.

- **New ground (airport) map.** Press **G** to switch to a top-down view of Schiphol's taxiways, aprons, stands and runways. Pan and zoom to follow the action on the surface.
- **See the whole arrival.** Aircraft appear on the ground map as they come down final approach — touchdown, rollout, and turning off the runway onto a taxiway are all shown.
- **Aircraft taxi in instead of vanishing.** After landing, an aircraft clears the runway, taxis past the holding point and waits for your instructions instead of disappearing.
- **Give taxi clearances.** Click an aircraft on the ground and clear it to a stand, choosing exactly which taxiways it should follow — including routes that double back over the same taxiway.
- **Runway crossings.** When a taxi route crosses a runway, the aircraft holds short and asks to cross; you issue the crossing clearance and it continues.

---

## v0.20.4 — Landings, crosswind and go-arounds

The biggest update yet to how arrivals behave at the runway.

- **Aircraft now land and roll out.** Arrivals no longer vanish at the threshold — they flare, touch down, brake, pick a runway exit and taxi clear. A landed aircraft shows as a grey blip until it leaves the runway.
- **Realistic spacing guidance.** A "do-not-cross" marker is drawn on final showing where the next arrival should sit so it lands only once the runway ahead has vacated.
- **Crosswind matters.** Strong crosswinds can block a runway in the picker, suppress departures, and make pilots call "unable to land due to crosswind." Out-of-limits approaches go around.
- **Go-arounds and missed approaches.** Arrivals can go around (crosswind or insufficient spacing) and fly the runway's published missed-approach procedure, then come back for another try.
- **Voice and pilot speech now work in the Windows build.** Push-to-talk voice control and neural pilot read-backs are correctly included in the packaged Windows version.

---

## v0.19.0 — New game setup overhaul

- **Pick a traffic intensity** — Quiet, Normal, Busy or Overload — with realistic arrival/departure rates.
- **Automatic runway combinations** matched to the traffic load, so a new game is realistic out of the box (you can still adjust runways yourself).
- **Weather tied to the runways in use**, with Calm / Normal / Gusty conditions rolled at start.
- **Pilots wait while you work an aircraft** — incoming check-ins hold off when you're busy with someone else, instead of talking over you.

---

## v0.18.0 — Updated navigation data & smarter traffic

- **Latest navigation cycle (AIRAC 2606)** — updated runway 24 departures and waypoints.
- **Smarter arrival runway allocation** that matches real published logic, including sensible behaviour when runways are at capacity.
- **Departures fly their full routes** in more runway combinations.
- **Shorter radio pauses** between transmissions for a snappier frequency.

---

## v0.17.0 — Audio mix, subtitles & achievements

- **Volume sliders** for Master, Voice and Effects so you can balance pilot speech against radio noise.
- **Pilot subtitles** — optional on-screen captions of every pilot transmission (Accessibility setting).
- **Steam achievements** — 8 to earn, from your first landing to 1000 cumulative landings.

---

## v0.16.0 — Autosave & Steam Cloud

- **Automatic saves** running alongside your three manual slots, so a crash or accidental exit won't lose your session. Load it from the Continue screen.
- **Steam Cloud support** — saves and settings sync across machines.
- Improved dev/staging tools for setting up scenarios.

---

## v0.15.0 — Setup presets & spoken handoffs

- **Traffic and weather presets** in the setup menu for quick configuration.
- **Spoken sector handoffs** — pilots read back the real sector name ("amsterdam", "tower") on a frequency change.
- Voice recognition cleanly reports as Windows-only on other platforms instead of failing silently.

---

## v0.14.0 — Rock-steady altitudes

- **Rebuilt altitude/pressure model** so an aircraft's flight level stays constant when you change the QNH, exactly like the real world — only the values that should move, move.
- **Readback speed slider** to set how fast pilots talk, with a live preview.
- **"Expect runway" voice command.**

---

## v0.13.0 — Direct-to by voice

- **"[Callsign] direct [waypoint]"** voice command to send an aircraft straight to any fix.
- **More reliable voice recognition** with per-command grammar, plus a Dutch-accent alias for "zero".
- Several command-panel and save/load fixes.

---

## v0.12.0 — Discord Rich Presence

- **Show your live session on Discord** — your profile displays "Controlling EHAM" with on-frequency, landed and departed counts and a session timer.
- **New radar-scope logo.**

---

## v0.11.0 — Frequencies & control handoffs

- **ATC frequency and jurisdiction system** — realistic handoffs to Tower (arrivals) and Area Control (departures), with named ACC sectors owning specific departure exits.
- **Rebuilt TOC/REL handoff button** showing the target frequency.

---

## v0.10.0 — Full QNH altitude model

- **Complete pressure/altitude rebuild** — aircraft hold their correct levels as you change the altimeter setting, and updates appear in step with the radar sweep rather than instantly jumping.

---

## v0.9.0 — Steam groundwork

- **Steam integration foundation.** The game continues to run normally outside of Steam.

---

## v0.8.0 — Approach & ILS polish

- **Live localizer preview** — pressing APP or LOC draws the blue centerline immediately, before you execute the clearance.
- **Direct-to an intermediate fix then intercept the ILS** in one go.
- Clearer labels for handed-off aircraft, including aircraft type.

---

## v0.7.0 — Pre-game setup screen

- **New Game configuration** — choose arrival/departure runways, traffic rates, wind and QNH before you start; remembered between sessions.
- **Aircraft respect their maximum speed** — instruct one too fast and the pilot replies "unable, maximum speed X knots."
- Cleaner first-contact behaviour.

---

## v0.6.0 — Heading turn preview

- **Turn preview** — staging a heading draws a dashed arc showing exactly where the aircraft will roll out (optional; off by default in realistic mode).
- **Reworked status bar** that shows only what you're actively clearing.

---

## v0.5.0 — Holds, turn directions & speed constraints

- **Stage a holding clearance** with a live preview of the racetrack and the correct ICAO entry (direct, teardrop or parallel).
- **Left / Right turn buttons** to force a turn direction on the first turn.
- **"Or less" / "or greater" speed constraints.**
- **Reciprocal runway protection** — selecting a runway blocks its opposite end in the picker so you can't activate a head-on pair by accident.

---

## v0.4.0 — Smarter conflict detection

- **Better separation logic** — aircraft established on different ILS approaches no longer trigger false alerts, and diverging departures are handled to the ICAO rule.
- **Smoother arrival deceleration** modelling flaps and speedbrakes.
- Radar and pilot-readback polish.

---

## v0.3.0 — Command panel staging

- **Consistent staging** — final-approach speed, minimum clean speed, runway assignment and approach cancellation all stage in blue and confirm on EXE, just like heading/level/speed.
- Major dev-menu refresh.

---

## v0.2.0 — Real traffic & systems update

A large update that turned the prototype into a proper simulation.

- **Schedule-driven traffic** — real callsigns, aircraft types and airport pairs from an offline database.
- **Full physics chain** — indicated → true → ground speed with an altitude-varying wind model (Normal / Strong / Jet upper winds), automatic night mode from the real time of day, and an automatic 250 kt speed cap below FL100.
- **Approach and direct-to clearances** staged alongside heading/level/speed and sent together on EXE.
- **Full keyboard navigation** for the command panel.
- **3-slot save/load** with autosave on exit.
- **Settings menu** and an animated main menu with a live radar background.
- **Windows voice recognition** — offline, grammar-based, no cloud required.

---

## v0.1.0 — First playable build

The first playable version of MultiScope ATC, controlling **EHAM (Amsterdam Schiphol)**.

- Full EHAM navigation database — runways, waypoints, airspace, SIDs, STARs and procedures.
- Realistic aircraft physics (heading, altitude, speed, wind).
- ATC command system — vectors, altitude, speed, ILS, holds, direct-to and hand-offs.
- ILS approaches with localizer capture and glideslope, and holding patterns with all three ICAO entry types.
- Conflict detection (STCA) with ICAO separation minima and predictive advisories.
- 49 aircraft types, each with its own performance.
- Offline Windows voice control with realistic pilot read-backs and a full radio audio chain (squelch clicks, static hiss).
- Plan-view radar scope with data tags, speed vectors, ILS lines, airspace boundaries and conflict symbology.
