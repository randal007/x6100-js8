# X6100 JS8

**JS8 on the Xiegu X6100, running on the radio itself.** No PC, phone or
tablet: the decoder, keyboard, waterfall, logbook and inbox all live in
the radio's firmware, next to the FT8 and RTTY apps.

> **JS8 is now in the official OpenX6100 firmware:**
> [OpenX6100 v1.2.0](https://github.com/OpenX6100/x6100_gui/releases/tag/v1.2.0)
> (1 November 2026) has it on APP page 3, with WeFax, SSTV and the
> Channel List beside it. That is the image to install for most people.
>
> **Release Candidate 1.1** is this fork's last release, the same JS8 as in
> OpenX6100 v1.2.0: **the transmit power now reaches
> your setting** in the first transmission, from 0.3 W into an amplifier
> to 5 W barefoot ([New in Release Candidate 1.1](#new-in-release-candidate-11)).
> Release Candidate 1 made **JS8 open and close without a pause**, its
> decoder setup kept on the SD card as desktop JS8Call does
> ([New in Release Candidate 1](#new-in-release-candidate-1)). Beta 5.2 brought no more freezes
> typing a long message, messages up to 20 frames as on desktop (and long ones from
> desktop stations no longer cut short), a name or comment typed in Log QSO
> during a QSO kept for the log at the end, and **Bluetooth locked down**:
> the radio stays hidden until you Scan, and CAT over Bluetooth only talks
> to paired devices ([New in beta 5.2](#new-in-beta-52)). Beta 5.1 brought
> the **Bluetooth window** to pair keyboards on the radio itself and a fix
> for stations with a "/" and a number in their call
> ([New in beta 5.1](#new-in-beta-51)). Beta 5 brought the **Ultra** speed
> (desktop's "JS8 60") decoded on its own processor core, a **USB GPS** for
> the clock and your grid, **Bluetooth keyboards**, *Anyone have
> messages?*, desktop's default STATUS, and fixes from a full review of the
> app's code ([New in beta 5](#new-in-beta-5)). In daily use on the air since
> beta 1: heartbeats acknowledged, queries answered, QSOs and messages
> with desktop JS8Call stations, all speeds decoding, two-way SMS through
> APRS. Beta 4.5 to 4.7 brought a **station History**, automatic time
> sync from every decode, saved messages with desktop's macros, high-SWR
> protection, a calmer waterfall and a transmit level that holds steady
> for an amplifier; beta 4.1 moved JS8 onto the latest R1CBU firmware
> (gdyuldin v1.0.2), and beta 4 added the map and decode marks. Nothing
> transmits by itself when the app opens; automatic replies and
> heartbeats are switches you turn on.

![JS8 on the X6100](docs/screenshots/01_main.png)

*On the radio (beta 3 colours): our heartbeats acknowledged by KK7RFI
(+07, to us), other stations' traffic, and a CQ sent at Turbo speed (`T`).*

## Contents

- [What it does](#what-it-does)
- [Installing](#installing)
- [First steps](#first-steps)
- [The screen](#the-screen)
- [The waterfall](#the-waterfall)
- [The map](#the-map)
- [The buttons](#the-buttons)
- [Transmitting](#transmitting)
- [Saved messages](#saved-messages)
- [History](#history)
- [Time](#time)
- [Using a GPS](#using-a-gps)
- [Using a Bluetooth keyboard](#using-a-bluetooth-keyboard)
- [Speeds](#speeds)
- [Messages and the Inbox](#messages-and-the-inbox)
- [Relays](#relays)
- [Settings](#settings)
- [Logging](#logging)
- [Alerts](#alerts)
- [APRS](#aprs)
- [Files on the SD card](#files-on-the-sd-card)
- [New in Release Candidate 1.1](#new-in-release-candidate-11)
- [New in Release Candidate 1](#new-in-release-candidate-1)
- [New in beta 5.2](#new-in-beta-52)
- [New in beta 5.1](#new-in-beta-51)
- [New in beta 5](#new-in-beta-5)
- [New in beta 4.7](#new-in-beta-47)
- [New in beta 4.6](#new-in-beta-46)
- [New in beta 4.5](#new-in-beta-45)
- [New in beta 4.1](#new-in-beta-41)
- [New in beta 4](#new-in-beta-4)
- [Known issues in Release Candidate 1.1](#known-issues-in-release-candidate-11)
- [Coming next](#coming-next)
- [Bug reports and feature requests](#bug-reports-and-feature-requests)
- [Credits](#credits)
- [For developers](#for-developers)

## What it does

- **Receive and send JS8** as desktop JS8Call does: the same decoder, frame
  building, timing, commands and replies, so desktop users see nothing
  unusual.
- **All four speeds** (Normal, Fast, Turbo, Slow) decoded at once; send at
  any of them.
- **One-press messages:** CQ, heartbeat, HW CPY?, SNR?, GRID?, INFO?,
  STATUS?, HEARING?, AGN?, RR, 73, and ten **saved messages** of your own
  with desktop JS8Call's macros (`<CALL>`, `<SNR>`, `<MYGRID4>` ...).
- **Automatic replies, heartbeats and heartbeat acks**, each an opt-in
  switch, as on desktop.
- **Inbox** for `MSG` messages, sending messages, and **holding messages
  for other stations** (store and forward).
- **ADIF log** in desktop JS8Call's format, with a prompt when a QSO ends,
  and POTA/SOTA activation fields.
- **Alerts:** a beep for messages, CQs or new stations, and alert words
  (calls or words you choose) highlighted in purple.
- **APRS through JS8 gateways:** grid and GPS position beacons (with an
  optional message, e.g. `MADE IT TO CAMP`), POTA and SOTA spots on any
  frequency and mode, SMS, email, Winlink, an echo test and information
  services (weather, repeaters, ISS passes ...).
- **JS8Call's, GhostNet's or your own frequencies** on the band keys.
- **Automatic time sync** from every station decoded, heartbeats included
  (desktop JS8Call's *Automatic Time Drift*), and a search for when the
  radio's clock is too far off for anything to decode.
- **A Stations view** of who is on and who heard you, sorted as you like
  (heard you, SNR, time, distance), with a **QRZ** line naming who called
  you while you weren't reading the messages, and `@` on stations that
  pass APRS messages back over JS8.
- **A station history:** everyone you've exchanged messages with, per band,
  kept for good, with their latest INFO and STATUS and the text of every
  QSO; an all-time list and map per band, and a History page for each
  station at a press of the MFK.
- **High-SWR protection** for an unattended station: over 3:1 while
  sending switches every automatic sender off, with three beeps.
- **A map** of the stations heard, in GridTracker's style: paths to who
  heard you, new stations popping up, a count where several share a
  square, your continent or the world.
- **A calm waterfall:** four levels of averaging (Settings), drawn straight
  onto the display's lower layer so it costs the radio very little.
- **Decode marks** on the waterfall (optional), as desktop's *Show decode
  attempts*: where the decoder is trying, even signals too weak to see.

## Installing

1. Open [Releases](https://github.com/randal007/x6100-js8/releases) and
   download `sdcard.js8-rc1.1.img.zip` from the Assets.
2. Write it to a microSD card with [balenaEtcher](https://etcher.balena.io/)
   or Rufus (they unzip it for you). Any card of 1 GB or more works; a
   name-brand 8–32 GB card (SanDisk, Samsung) from a trusted seller is best.
   Fake or worn cards fail on writes: if JS8 says *Can't write
   /mnt/js8_texts.txt* (or settings and logs don't stick), the card's DATA
   partition has gone read-only after a card error. Check the card on a PC
   (H2testw or `f3`) and try a new one.
3. Put the card in the radio and switch on. The first start creates the
   card's **DATA** partition, where your settings and logs live.

**Updating from an earlier build:** writing a new image replaces the whole
card, DATA included. Copy the DATA partition's files to your PC first
(at least `params.db`, `qso_log.db`, the `.adi` logs and the `js8_*.txt`
files), write the new image, start the radio once, then copy them back.

**This is a complete firmware** (R1CBU's X6100 GUI, gdyuldin v1.0.2,
with JS8 added), so everything else on the radio works as before. To go
back, write the image you used before **and put back the DATA files you
copied off**: R1CBU 1.0 converts the settings in `params.db` at its first
start (power, TX gain and the band offsets are stored differently), and an
older firmware would misread them.

## First steps

1. **Callsign and grid:** APP → Callsign, and APP → QTH (4 or 6
   characters). JS8 won't send without a callsign.
2. **Clock:** JS8's timing follows the stations it decodes by itself
   (**Time: Auto**, page 4, on to start; see [Time](#time)), so a clock
   a second or two out is fine. If it's further out than about 2.5 s,
   nothing decodes: **hold Time** to search for the band's timing, or set
   the clock in the radio's SETTINGS.
3. **Open JS8:** APP → page 3 → **JS8**. The radio tunes the nearest JS8
   frequency; the **band keys** step through JS8Call's standard frequencies
   (160 m to 6 m), or GhostNet's, or you can type your own (Settings >
   **Frequencies**). While JS8 is open the receive filter is 200–3000 Hz, the transmit
   filter 160–3000 Hz (the radio's default), noise reduction, the noise
   blanker and the notch filters are off (even if one is turned on, over
   CAT for example, while JS8 is open), and power is capped at 5 W; all
   go back when you leave.
4. **Answer someone:** turn the **MFK** to select their row, then **HW
   CPY?** (page 1) for the usual reply to a CQ, **Reply** (page 2) to type,
   or **Query >** (page 1) for the one-press messages.
5. **Stop sending:** **ESC** or press the **top knob**. The next ESC
   leaves the app.

## The screen

| Reply keyboard | Stations view |
|---|---|
| ![Replying](docs/screenshots/04_reply.png) | ![Stations](docs/screenshots/02_stations.png) |

**Waterfall** (top): the band, 200–3000 Hz. The **red band** is where you
transmit (turn the **main tuning knob** to move it; a fast turn moves 5 or
10 Hz a click). While a heartbeat or a heartbeat ACK waits or goes out, it
shows where that one goes: they pick a free spot at 500–999 Hz, as desktop
JS8Call does, and the band comes back to your offset after. The **green
band** marks the selected station, as wide as the speed it was last heard
at (Slow 25 Hz, Normal 50, Fast 80, Turbo 160). How it's drawn and how
calm it looks: [The waterfall](#the-waterfall).

**Decode marks** (Settings, off to start), as desktop JS8Call's *Show
decode attempts*: a bracket `|—|` as wide as the signal wherever the
decoder found a JS8 signal and tried it, drawn as it tries and scrolling
down with the waterfall. **Yellow** = decoded. **Cyan** or **white** =
found but not (yet) decoded: someone is there, often too weak to see on
the waterfall, e.g. an answer on your own offset. Dim cyan = a faint
maybe, mostly noise (desktop shows those too). With *Decode: All speeds*
the other speeds' decoders look as well, so a mark can be wider or
narrower than the signal it sits on.

![Decode marks](docs/screenshots/11_decode_marks.png)

**Selecting a station:** turn the **MFK** onto one of their rows. They
stay selected while new messages arrive: their rows get a green bar at
the left, the TX bar says `selected: CALL`, and the green line follows
them if they move. Only another MFK move (or **Clear**, or a change of band or frequency)
changes it. The list keeps showing the newest lines; if you scroll up to
read, it goes back to following them 30 s after you last turned the MFK.

**Rows without a callsign:** later lines of a QSO often don't carry the
sender's call. Their rows count as the selected station's when they're on
its frequency (they get the green bar too). With the MFK on such a row,
nobody new is selected (Reply still goes to the selected station), but
every row on that row's frequency gets the green bar, so you can read
that conversation.

**Locking a station:** hold the **MFK** (half a second) on their row. The
TX bar says `locked: CALL` in red, and turning the MFK then only scrolls:
the selection stays put while you read back. Press another station's row
to select it (that ends the lock), hold the locked one again, or open the
Stations view (the station stays selected there, unlocked).

**Status line** (top right): what's switched on (`AUTO`, `HB 10m next
00:14`, `ACK`, `MSG 1 NEW`), the band, UTC time, JS8's time drift if any
(`drift -1.2s`, see [Time](#time)) and how many messages have been
decoded.

**TX bar:** your offset and speed, then how far the message has got
("1/3 starts in 9 s", "sending 2/3") and its text; a long message is cut
short at the end, never the count. When nothing is queued it shows the
selected station and `auto CQ` when it's on. It turns red while you're on
the air.

**Typing** (Reply, Send…): the text box sits at the top of the screen and
the list stays in view, following the other station's message as it
grows, so you can type your answer while they're still sending. With the
on-screen keyboard the list moves up into the space above it. A USB
keyboard works too; lowercase is typed as capitals.

**The list** shows UTC time, SNR, audio offset, the speed if not Normal
(`F`, `T`, `S`) and the message:

| Row | Means |
|---|---|
| red | sent by you |
| blue | to you |
| green | a CQ |
| grey text | heartbeats |
| dark blue | to a group (`@ALLCALL`, `@HB`, ...) |
| purple | contains one of your [alert words](#alerts) |
| `[...]` | a low-confidence decode |
| ends in `...` | a long message still arriving; the row grows each decode cycle. On your own (red) rows: still going out |
| ends in `♢` | the message's last frame arrived (desktop's end-of-transmission mark). On your own rows: its last frame has gone out |
| `(stopped 2/5)` | your message was stopped during frame 2 of 5 (ESC, or JS8 closed while sending) |
| yellow words | the command (`SNR?`, `MSG`, `ACK`, `>`, `CQ CQ CQ` ...) |

**Stations view** (page 3, *Show Stations*; press again for [the map](#the-map)): one row per station, like
desktop's Call Activity. `*` and gold: they heard you (they replied or
acknowledged your heartbeat), with the report they gave you ("heard you
−13"). `@`: an **APRS gateway both ways**: they were heard passing an APRS
message back over JS8 (`@APRSIS MSG TO:...`, e.g. an SMS or the answer
from one of the [APRS services](#aprs)), so APRS can reach you through them; `@`
takes the place of `*` (the row stays gold if they heard you). Gateways
that only send to APRS are silent on JS8, so they can't be marked. Then time since heard, their SNR here, speed, grid, distance and
bearing (degrees from north). Calls you've logged are green. Stations
named in a relay that reached you show *via* the station that passed it
on, as on desktop. Stations drop off an hour after they were last heard
(*Stations kept* in [Settings](#settings)). **Sort** (page 3, the second
button, while the Stations view shows) steps through *Heard you* (who
heard you first, then the newest: the order to start), *SNR* (strongest
first), *Time* (newest first), *Distance* (farthest first; stations
without a grid last) and *QSO*: only the stations you've had a QSO with
(one in the [History](#history), heartbeat ACKs alone don't count, or
logged: the green calls), newest first; [the map](#the-map) then shows
only those too. The choice is remembered, and the selected station stays
selected. **QRZ** in yellow under the status line: who sent you a
message while you were in the Stations view (heartbeat replies don't
count), newest first, as on [the map](#the-map); a station drops off when
you select it or send to it, and the line clears when you go back to the
messages, which show what they sent.

**Grids** come from heartbeats, CQs and `GRID` replies (`GRID FN42AB`
anywhere in a message counts too), as on desktop; another grid-shaped word
in a message (`MY DAUGHTER LIVES IN EM12`) doesn't. Longer grids are kept
to 6 characters, the most precise one wins, and the `RR73` sign-off is
never mistaken for a grid.

## The waterfall

**What it shows:** the 200–3000 Hz the decoder listens to, newest at the
top, 15 rows a second, so a Normal JS8 frame (12.6 s) is a little under
190 rows tall. Brighter is stronger; the colours are the radio's own
waterfall palette. While you transmit it stands still (the receiver is
off), and for under a second around each [alert](#alerts) beep it pauses
(the radio loops the beep into its own receive audio, so JS8 hears
silence instead). Decoding is never affected by any of this: it works on
the audio, not the picture.

**Waterfall: Sharp / Light / Medium / Calm** ([Settings](#settings);
press to step through). Each new row is averaged with the ones before:

| Level | Each step changes the picture | Looks |
|---|---|---|
| Calm | about 4 times less than Sharp | least speckle, a darker background so signals stand out, least flicker |
| Medium | about 2.6 times less | in between |
| **Light** (the default) | about 2 times less | a little smoothing: the best balance on the air |
| Sharp | every row exactly as heard | most detail: short bursts and fading show best |

Calm makes a signal's start and end a touch softer (a row or two); the
decode marks and the bands aren't averaged.

**Why it could flicker, and what was done.** Every new row moves the
whole picture down a pixel, 15 times a second. The screen's pixels
darken faster than they brighten, so with a speckled picture the whole
waterfall dims for a moment at each step: a faint flicker that's there
only while it scrolls (a slow-motion video of the radio measured it: about
10 % darker, 15 times a second). Averaging the rows (Light, Medium,
Calm) means each step changes the picture far less, so the dips are far smaller. **Smooth
scrolling** (moving the picture a fraction of a pixel at every screen
refresh) was tried too and dropped: redrawing the whole waterfall 60
times a second needed more than a whole CPU core on the radio and made a
new, irregular flicker. Truly smooth scrolling would need the display
hardware to scroll the picture itself, a change to the radio's shared
display driver, not JS8's.

**Light on the radio's processor.** The waterfall is drawn straight onto
the display's lower layer, as the main screen's waterfall is, and the
display hardware lays the message list and buttons over it. A new row
only copies itself in: nothing else on the screen is redrawn. Before, each
row redrew the see-through message list on top of it, which took about
half of one CPU core (measured on the radio: the app's screen thread went
from about 79 % of a core to about 29 %). Moving through the list with the
MFK redraws only the two rows it moves between, so that doesn't make the
waterfall stutter either.

**[Decode marks](#the-screen)** (Settings) draw the decoder's attempts on
the waterfall, as desktop's *Show decode attempts*.

## The map

Page 3, **Show Stations** twice (*Show Map*): the stations of this
frequency on a world map in place of the waterfall and the list, in
GridTracker's *Dark Gray* look. The map fills the whole window, out to its
white border.

![The map](docs/screenshots/12_map.png)

- **Green squares:** stations heard, in the middle of their grid square. **Hollow
  boxes:** no grid heard yet, so placed by callsign — the middle of their
  province, state or call area where the call says (VE7 → British Columbia,
  W6 → US call area 6, VK2 → New South Wales, JA1 → Kanto), else their
  country (AD1C's country file).
- **Blue curved lines:** great-circle paths to the stations that heard
  you, ending in a dot. **Red** while a message to or from you is on the
  air: from a station's first frame to you until 30 s after its last (it
  also gets the flashing ring, "calling you", unless it's only a
  heartbeat reply), and to the station you're sending to (Reply, a query,
  HW CPY? ...), even if it hasn't heard you yet.
- **QRZ** (yellow, under the status line and the stats, GridTracker's "calling me";
  the same line shows over the Stations view):
  who sent something to your call — a message, a command, free text, not
  heartbeat replies — while the map or the Stations view was showing, e.g.
  `QRZ 2  K9DEF W7XYZ`, newest first. For when you've walked away: a
  station leaves it when you select it or send to it, and it clears when
  you go back to the message list.
- **Orange:** you (your grid, APP → QTH), **outlined in red while you
  transmit** (as the TX bar turns red: heartbeats, replies, anything). **Red:** the selected station,
  with its call, grid, SNR, how they hear you and the distance. Turn the
  **MFK** to step through the stations: it's the Stations view's selection,
  so Reply, Query, HW CPY? ... work as usual.
- **New stations** pop up for 8 seconds with a flashing ring and their
  details, then just their square stays. Never worked (the radio's QSO
  log, the one FT8 and JS8 log to): **NEW DXCC Japan** or **NEW GRID**
  in the pop-up, and a **white outline** on the square until you log a
  QSO with them.
- Squares are a little smaller than their grid square. **They fade** the longer a station goes unheard (to 30 % after 45
  minutes; the selected one and a QSO never fade), and are **a little
  bigger for a strong signal**, a little smaller for a weak one (a few
  pixels at most, so they don't take over).
- **CQ** tag: on a station's corner for 5 minutes after it called CQ (and
  its row in the Stations view is green for those 5 minutes, the green of
  CQ rows in the message list). Yours too: on your square while your CQ
  goes out and for 5 minutes after it.
- **Count** tag (white, bottom right): how many stations share that spot.
  Every station in a grid square sits at the square's centre, and those
  without a grid at their call area's, so on a busy band several hide
  under one square; `3` says there are three. It counts what the map
  shows (with *Heard me*, only those).

  ![On the radio, 40 m: paths to those who heard VE7NHW, count tags where several share a square, N3DNA selected](docs/screenshots/18_map_counts.png)

- **Grey lines:** other stations talking to each other (`W7XYZ: K9DEF
  HW CPY?`), a relay's hops too, fading out over 10 minutes; drawn when
  both ends are on the map.
- **Moving dots:** while you send to a station (Reply, HW CPY? ...), a
  white dot runs along the red path from you to them, frame by frame, as a
  progress bar; each frame to you sends a yellow dot from them to you.
- **The last two messages** (as the message list shows them, its Show
  filter too) above the legend; yours light red, to you yellow.
- **Follow:** hold the **Map:** button: the view frames you and the
  selected station, however far, and its label adds the long-path heading
  (`az 335  LP 155`); press Map: to go back.
- The legend, the message lines, the status line and the TX bar are
  see-through: the map shows around and under the text.
- **Stats** (top right, under the status line): `14 heard  5 hear you  DX JA1ABC 10833 km`, the
  whole Stations list whatever Show picks. The selected station's label
  also has the beam heading (`az 252`, short path).

  ![A new DXCC pops up in the World view; CQ tags and the stats](docs/screenshots/13_map_new.png)

- **Map: Auto** (page 3, second button; in the Stations view the same
  button is Sort) shows your continent close-in and
  switches to the world by itself when someone on another continent is
  heard, back again when they age off the Stations list. **Close-in** stays
  on your continent; **World** shows the whole world (it repeats at the
  sides, as a web map does, so there are no empty bars). Each view zooms to fit
  the stations shown. **Show** (page 2): *All heard* or only those who
  *Heard me*.
- The TX bar moves to the bottom of the map; decoding goes on as usual.
  (The TX bar is half see-through on every page now: the waterfall shows
  through it on the message and Stations pages.)

## The buttons

The first button on each row turns the page (`JS8 1:6` … `6:6`); hold it
to go back a page. In JS8 a hold is half a second.

| Page | Button | Does |
|---|---|---|
| 1 | **CQ** | `CQ CQ CQ <grid>`. Heartbeats carry on (a CQ doesn't pause them; see [Transmitting](#transmitting)). **Hold for auto CQ**: one now, and the main knob sets how many minutes after each CQ ends the next one goes (1–30, remembered; press CQ when done, or hold CQ later to change it; answers and heartbeats sent in between don't move it). The button then counts down, until someone answers you, you reply to someone, press CQ again, stop TX, change band or frequency, or leave it alone for an hour. |
| 1 | **Heartbeat** | Works as CQ does. Press: one heartbeat now, on your own offset if that is 1000 Hz or below, else at a free spot in the 500–1000 Hz heartbeat sub-band (clear of anything heard in the last 30 s), as desktop; the red band shows where while it waits and goes. **Hold for auto heartbeats**: one now, and the main knob sets the minutes between them (5–30, remembered; press Heartbeat when done, or hold it later to change it). The button then counts down to the next one, or shows *paused* (see [Transmitting](#transmitting)); holding it then carries on at once. Press it while auto is on to switch auto off. None in Turbo. |
| 1 | **Query >** | One-press messages to the selected station: SNR?, Send SNR, GRID?, My grid, INFO?, STATUS?, HEARING?, AGN?, RR, 73, Message…, Message via them…, Any messages?, Anyone have messages?, Fetch message #…, Relay via them…, Can they reach…?, Can anyone reach…? (with no station selected, only the two to everyone: *Anyone have messages?* and *Can anyone reach…?*), and **Saved messages >** just before Close ([Saved messages](#saved-messages)) |
| 1 | **HW CPY?** | Sends `CALL HW CPY?` ("how do you copy?") to the selected station. |
| 2 | **Show: No HB / Directed / All** | Filter the list. *No HB* (the default): everything except heartbeats and SNR reports (mostly answers to heartbeats), unless they are to you. *Directed*: messages to you or to groups, plus everything on the selected station's frequency (in a long QSO the other side often drops your call). In the Stations view, the first press goes back to the messages. On [the map](#the-map): **All heard / Heard me**. |
| 2 | **Reply** | Keyboard with the selected station's call filled in. If they asked you something with AUTO off, the answer is ready instead (each station its own, for 5 minutes). |
| 2 | **Send…** | Keyboard, empty: `@ALLCALL …`, a call and a message, or free text. Up to 20 frames, as on desktop (about 350–420 characters); the frames and seconds show when you pause typing. |
| 2 | **Clear** | Clear the list and this frequency's Stations list. |
| 3 | **Sort: Heard you / SNR / Time / Distance / QSO** | In the Stations view: the order of the stations, or *QSO*: only those you've had a QSO with ([The screen](#the-screen)). |
| 3 | **Map: Auto / Close-in / World** | The same button while [the map](#the-map) shows: which part of the world it shows. **Hold: Follow** the selected station (you and them framed, the long path too); press to stop. Over the messages it's blank. |
| 3 | **Show History / Heard: Recent / All time** | Over the messages: the Stations view listing every station in the [history](#history) on this band. In the Stations view and on the map: switch between the stations heard lately and all of them. |
| 3 | **Show Stations / Map / Messages** | Step through the message list, the Stations view and [the map](#the-map). Each frequency has its own Stations list: change band and back, and it's still there. The lists last while the radio is on, JS8 closed and reopened included; a station drops off when it hasn't been heard for *Stations kept* ([Settings](#settings); an hour to start). |
| 3 | **Inbox** | Your messages, and messages held for others. Shows *N new* and turns green while you have unread messages. |
| 4 | **AUTO: Off / On** | Answer questions sent to you automatically (see [Transmitting](#transmitting)). |
| 4 | **Time: Auto / Off** | Press: [automatic time sync](#time) on (the default) or off. **Hold: search** for the band's timing when the clock is too far off for anything to decode (*Searching* while it runs; hold again to stop). The second line shows the drift, e.g. `-1.2s`. |
| 4 | **HB ACK** | Acknowledge others' heartbeats (needs AUTO and auto heartbeats on, as on desktop). |
| 4 | **Settings…** | Reset time drift, INFO and STATUS (what AUTO sends for INFO? and STATUS?), Relay, your groups, how long stations and messages stay listed, km or miles, which speeds to decode, decode marks, the waterfall's look and an operator's call: see [Settings](#settings). |
| 5 | **APRS >** | [APRS](#aprs) spots and messages. |
| 5 | **Log QSO** | [Log](#logging) the QSO that just ended, or the selected station if you've selected someone else since. |
| 5 | **Activ.: Off / POTA / SOTA** | Activating a park or summit: added to every log entry. Hold to type it. |
| 5 | **Log prompt: On / Off** | Offer to log when a QSO ends with 73 or SK. |
| 6 | **Alerts >** | [Alerts](#alerts): beeps and alert words. |
| 6 | **Speed** | The [speed](#speeds) you send at. Press to cycle; hold to match the selected station. |
| 6 | **Hold: Off / On** | Off: Reply and Query move your offset to the station's first. On: stay on your own offset. |
| 6 | *(empty)* | Freq moved to Settings (*Frequencies*). |

While a list is open (Query, Settings…, APRS, the POTA/SOTA spot form, Log,
Inbox, Alerts, Frequencies), any other button just closes it; press again to do
the thing. ESC closes lists too, and the VOL knob works in all of them.

| Query list | Log popup |
|---|---|
| ![Query list](docs/screenshots/03_query.png) | ![Log popup](docs/screenshots/05_log.png) |

## Transmitting

- **Offset:** the main tuning knob moves your TX offset (the red band),
  500 Hz up to where the signal would pass 3000 Hz. The dial frequency
  stays locked. With **Hold: Off**, replying moves your offset to theirs.
- **Power** is capped at 5 W while JS8 is open, as in the FT8 app. The
  drive level is learned (and shared with FT8) from the radio's ALC and
  power readings, averaged over half a second: while the ALC reads zero
  the drive **ramps up smoothly** (1 dB a second while far short, then
  0.5 dB a second), and once the ALC starts to show (it then holds the
  power at your setting) or the power reads your setting it **stops and
  holds** for the rest of the
  transmission, coming down a little only if the ALC shows overdrive. The
  level found is kept, so the next transmission starts there, steady for
  an amplifier behind the radio.
- **Stop:** ESC or the top knob, at any moment.
- **Nothing sends by itself** unless you switch it on. AUTO, auto
  heartbeats, auto CQ and HB ACK are off every time the app opens, and the
  status line shows what's on:
  - **AUTO** answers SNR?, GRID?, INFO?, STATUS?, HEARING?, AGN?, message
    ACKs and message queries sent to your call, and passes
    [relays](#relays) on, as desktop JS8Call does. With AUTO off, each
    answer waits on **Reply** for you to send (desktop answers `QUERY
    MSGS`, `QUERY CALL` and anything to `@ALLCALL` only with AUTO on, so
    those don't wait). With AUTO on it also tells a station you hold a
    message for, when you hear them, with `W1ABC RETRIEVE MSG 3` (at most
    every 15 minutes, once per message every 8 hours).
  - Automatic answers take turns: several can wait while you're sending or
    typing (up to 2 minutes each), and go out one after another. Lists
    (Inbox, Log, Settings…) don't hold them up. As on desktop, a question
    asked again is answered again, a station's `@ALLCALL` or heartbeat is
    answered at most once every 55 minutes, and **nothing automatic
    answers while a message to you is still arriving** (you can't hear its
    next frames while you send); no HB ACK goes out while anyone's message
    is still arriving.
  - **Auto heartbeats** (hold Heartbeat): one at once, then every N
    minutes on desktop's fixed slot grid; one that had to wait doesn't
    move the ones after it. **HB ACK** acknowledges others' heartbeats.
  - Heartbeats and HB ACKs **pause** when a QSO starts, so they don't cut
    into it: when someone calls you (an answer to your CQ or any message
    to your call, not a heartbeat ACK), or when you send something
    yourself (Reply, Send…, a Query item, HW CPY? …). A CQ, auto CQ
    included, and a heartbeat don't pause them. The buttons show *paused*
    and the status line when they resume: 10 minutes after the last of
    those. They stay switched on; hold Heartbeat to carry on sooner. After
    an hour without touching the radio, automatic sending pauses until you
    press something.
- **High SWR** (for an unattended station): if the SWR stays over 3:1 for
  half a second while you transmit, AUTO, auto heartbeats, HB ACK and auto
  CQ switch off, the message line and the list say so, and three beeps
  sound once the transmission ends (whatever the Alerts list says). The
  message already on the air finishes; nothing else goes out until you
  switch them back on. With nothing automatic on, high SWR changes
  nothing. With an amplifier in line, the radio sees the amplifier's input
  SWR, not the antenna's.
- **Time: Auto** (page 4) never transmits: it only moves JS8's own timing
  to match the stations heard ([Time](#time)).

## Saved messages

Messages you send often, as desktop JS8Call's *Saved Messages*:
**Query >** (page 1), then **Saved messages >**, just before Close.

![Saved messages](docs/screenshots/14_saved.png)

- **Press** one (the MFK) and it goes out at once, its macros filled in,
  as desktop sends them from its menu. The message line shows what will be
  sent as you move through the list. ESC or the top knob stops it.
- **Hold the MFK** on one to change it: the keyboard opens with the
  message as you saved it. Enter saves it (empty clears it), ESC leaves it
  as it was; either way you're back in the list. Press an empty one to
  write it.
- There are ten. The first starts as desktop's, `TNX 73 GL`; the rest are
  empty. They're kept in `js8_saved.txt` on the SD card (one a line), so
  you can also write them on a PC.

**Macros**, desktop JS8Call's, are filled in when the message goes:

| Macro | Becomes |
|---|---|
| `<CALL>` | the selected station's call |
| `<SNR>` | how you hear the selected station, e.g. `-05` |
| `<TDELTA>` | the selected station's time offset, e.g. `150 MS` |
| `<MYCALL>` | your callsign |
| `<MYGRID4>`, `<MYGRID12>` | your grid, 4 characters or all of it |
| `<MYINFO>`, `<MYSTATUS>` | your INFO and STATUS ([Settings](#settings)) |
| `<MYIDLE>` | how long since you last touched the radio, e.g. `5M`, `2H` |
| `<MYVERSION>` | this program's version |
| `<MYCQ>`, `<MYHB>`, `<MYREPLY>` | desktop's CQ, heartbeat and reply texts: `CQ CQ CQ <grid>`, `HB <grid>`, `HW CPY?` |

For example, with W1ABC selected and heard at −5, `<CALL> UR <SNR> QTH
<MYGRID4>` goes out as `W1ABC UR -05 QTH CN89`. Desktop doesn't add the
selected station's call by itself, and neither does this: put `<CALL>`
where it belongs. A message with `<CALL>`, `<SNR>` or `<TDELTA>` needs a
station selected; one with nothing selected is refused (desktop would
send it with the call left out).

As on desktop, macros also work in messages you type (Reply, Send…; one
that doesn't apply is sent as typed) and in your INFO and STATUS answers
(e.g. STATUS `IDLE <MYIDLE> VERSION <MYVERSION>`, desktop's own).

## History

JS8 keeps a **history of every station you've exchanged messages with**,
heartbeat ACKs included, **per band**, for good (it survives switching off
and new builds; it lives in `js8_history.db` on the SD card). For each:

- when you first and last exchanged messages on that band, how you heard
  them and how they heard you;
- their latest **INFO** and **STATUS**, with how long ago: their answers to
  you, and to anyone else you decoded;
- the **text of every QSO**, each message with its time. A QSO is the
  messages between you and them until 30 minutes go by quietly (or you
  change band). In a long QSO the callsigns get dropped: text with no
  recipient (`W1ABC: GOOD COPY`), a message whose first frame was missed
  (heard on their offset), and your own free text to the station you have
  selected all join the QSO that's open. Exchanges of heartbeat ACKs alone
  are kept but not listed as QSOs.

Stations you never exchange a message with aren't kept.

| A station's History page | A QSO opened |
|---|---|
| ![History page](docs/screenshots/16_history.png) | ![A QSO](docs/screenshots/17_history_qso.png) |

**Opening it:**

- **Page 3, Show History** (over the messages): the Stations view, listing
  everyone in the history **on this band** (*Heard: All time*); press it
  again for *Heard: Recent*, the stations heard lately. **Show Map** then
  shows them all on the map (no fading by age): where you've reached on
  this band. Sort works as usual. Going back to the messages ends it;
  *Show Stations* always starts on Recent.
- **Press the MFK** on a station in the Stations view (Recent or All time)
  or on the map: its **History page**. Their grid, distance and bearing,
  first and last exchange on this band and the report they gave you,
  their INFO and STATUS, then their QSOs, newest first (date, band, how
  many messages, *logged* if you logged it). Press a QSO to read it, your
  messages in red; *< Back* returns to the page, ESC closes. Holding the
  MFK still locks a station, as before.
- A station from the history that isn't on the air now has no offset: with
  **Hold: Off**, replying to them leaves your offset where it is.

**Settings > Clear station history...** forgets everything, every band:
press it, then again within 5 seconds (the line shows how many stations).

## Time

JS8 stations transmit in fixed slots (every 15 s at Normal speed), so the
radio's clock has to agree with theirs: a station whose signal starts
more than about 2.5 s from where JS8 expects it doesn't decode at all.
The X6100 has no network time and its clock gains a few seconds a week.

JS8 keeps its own time: the radio's clock plus a **drift**, as desktop
JS8Call does. Receive windows and your transmissions go by it, the
radio's clock itself is never changed, and the drift lasts until the
radio is switched off. The top line shows it (`drift -1.2s`), and so does
the Time button.

**Time: Auto** (page 4, on to start) is desktop JS8Call's *Automatic Time
Drift* (the JS8Call-improved Android app's *Auto time sync*): every
station decoded at Normal or Slow speed, heartbeats and CQs included,
tells JS8 how far off it is; JS8 averages them (the last 60, as desktop)
and moves its timing after each decode cycle. One heartbeat is enough to
start; after that a station with a badly set clock moves it only a
sixtieth of the way. It never moves while you're sending, and small
changes (under 0.05 s) are left for later. Press **Time** to switch it
off (the drift then stays where it is).

**Hold Time to search**, when the clock is so far off that nothing
decodes (after the radio has been off for a week or two, say). For up to
5 minutes JS8 also decodes the last 15 s of audio every 4 s, wherever the
slots fall, so it finds a station even 7 s out. The first one sets the
drift (*Time search: K9DEF ... drift -6.0 s* in the list), the search
stops, and Auto carries on from there. Hold Time again to stop it. It
runs at a low priority on a spare core: about a tenth of one core while
it waits on a quiet band.

**Reset time drift** (Settings) puts JS8 back on the radio's clock.

If the radio's clock itself is set while JS8 is open (by a [GPS](#using-a-gps),
or by hand in the radio's Settings), JS8 keeps its own time where it was
and Time: Auto starts its average again, so decoding carries on.

## Using a GPS

A USB GPS dongle in the radio's **HOST** USB port (one that shows up as
`/dev/ttyACM0`, as u-blox ones do; tested with VE7NHW's) gives the radio the time and JS8 your grid:

- **The clock:** the radio's own software sets its clock from the GPS
  (ntpd, through gpsd) a few minutes after the first fix, to within about
  a millisecond. With the clock right, [Time: Auto](#time) has almost
  nothing to correct.
- **GPS and WiFi together:** the radio's clock program (ntpd) uses both
  the GPS and internet time servers when WiFi is connected, and follows
  whichever is best at the moment: the GPS while it has a fix (it's the
  most accurate), the internet servers when it doesn't (indoors, say).
  Without WiFi it's the GPS alone.
- **The battery clock:** once the clock is set from the GPS, JS8 saves
  it to the radio's battery-backed clock once (*Battery clock set from GPS
  time* in the list), so the time stays right after you unplug the GPS.
- **Your grid:** while the GPS has a fix, JS8 uses its grid (6
  characters; 10 for `<MYGRID12>`) for heartbeats, CQ, GRID answers,
  distances, the map and APRS spots, instead of the one saved in the
  radio (APP > QTH). Without a fix for 2 minutes it goes back to the saved
  one. The saved QTH isn't changed (the radio's GPS screen, APP > GPS,
  does that while it's open).
- **The top line** says `GPS` while there's a fix, `GPS no fix` while the
  GPS is plugged in and searching.
- **The first fix** after the GPS has been unpowered a long time (a cold
  start) needs open sky and can take several minutes; indoors it may never
  come. After that it's much quicker. APP > GPS shows the satellites.
- Plugging the GPS in while the radio is on works from beta 5; with beta
  4.7 and earlier, plug it in before switching the radio on.

## Using a Bluetooth keyboard

A Bluetooth keyboard types everywhere a USB one does: JS8, Callsign, QTH
and the other text boxes. If a USB keyboard is plugged in as well, the USB
one is used.

- **WiFi must be on** (APP > WiFi): one switch powers the radio's WiFi and
  Bluetooth chip. It doesn't need to join a network.
- **Pairing, once,** in the radio's **Bluetooth** window (APP, page 3; Kris
  SP2KMO's, from OpenX6100):
  1. Press the keyboard's pairing key, then **Scan** (either order). For
     the next 3 minutes the radio can be paired with; the rest of the time
     it's hidden.
  2. The keyboard shows up in the list marked `[kbd]`. Select it and press
     **Connect** (also fine while Scan is still running). If the keyboard
     wants a number typed, the window shows it: type it on the keyboard
     and press Enter.
  3. Many keyboards take a new address each time their pairing key is
     pressed. The window finds it anyway, and once it's paired the
     keyboard's old entry goes away by itself.
  4. To remove a pairing, select it and hold **Forget**.
- **After that** the keyboard connects by itself when you press a key,
  also after it has slept or the radio has been off (the first key press
  may only wake it).
- **Updates keep the pairing:** it's saved to the SD card's DATA partition
  (`bluetooth.tar`) when the radio is switched off normally, and put back
  after an update. Pulling the power instead of switching off skips that
  save.
- Tested with a Bluetooth LE keyboard (VE7NHW's F01). Classic Bluetooth
  keyboards should work the same way; reports welcome.
- The same window also connects Bluetooth headphones for listening and a
  phone's serial link; those are Kris's features, not tried with JS8 yet.
- **A phone for CAT over Bluetooth** (FT8CN, FT8TW) has to be paired once
  since beta 5.2: press **Scan** in the Bluetooth window, then pair from
  the phone within 3 minutes. Unpaired devices can't connect.

## Speeds

JS8 has four speeds, and a fifth, **Ultra**, that's experimental here
(desktop JS8Call's figures; desktop JS8Call-improved names Turbo and Ultra
"JS8 40" and "JS8 60"):

| Speed | Slot | Width | Decodes down to | Marked |
|---|---|---|---|---|
| Normal | 15 s | 50 Hz | −24 dB | |
| Fast | 10 s | 80 Hz | −22 dB | `F` |
| Turbo | 6 s | 160 Hz | −20 dB | `T` |
| Slow | 30 s | 25 Hz | −28 dB | `S` |
| Ultra (experimental) | 4 s | 250 Hz | −18 dB | `U` |

- **Receiving:** every speed at once, as desktop's multi-decoder does; the
  list and Stations view mark `F`, `T`, `S` and `U`. *Decode: My speed* ([Settings](#settings))
  decodes only your speed.
- **Ultra** is always decoded, as desktop does (it costs the radio about a
  tenth of one processor core, on its own decoder thread). To send at it,
  turn on *Ultra on Speed button* in [Settings](#settings): the **Speed**
  button then goes Normal, Fast, Turbo, **Ultra**, Slow. Or **hold Speed**
  on an Ultra station to match it, button or not. Its 4 s slots leave little
  room for a clock that's off: keep [Time: Auto](#time) on (it learns from
  Normal and Slow stations, as desktop's does).
- **Sending:** everything goes at the speed on page 6, automatic replies
  included. Replying to someone heard at another speed warns you; **hold
  Speed** to switch to theirs.
- **Heartbeats:** none in Turbo or Ultra, as on desktop.

## Messages and the Inbox

| Inbox | Reading a message |
|---|---|
| ![Inbox](docs/screenshots/06_inbox.png) | ![A message](docs/screenshots/07_inbox_message.png) |

**Receiving:** a `MSG` sent to you goes to the Inbox (page 3). The status
line shows `MSG 1 NEW` and the **Inbox** button turns green until you've
read it. The sender expects an `ACK`: AUTO sends it, or **Reply** has it
ready. A message that came through a [relay](#relays) shows the way it
came (*VE7ABC via W1ABC*) and is ACKed back the same way; a `MSG` to one
of your [groups](#settings) goes to the Inbox too. Messages an APRS
gateway passes on to you (`@APRSIS MSG TO:<your call> …`) arrive from
*APRS*, as on desktop, without an ACK.

**The Inbox** lists every message (up to 200), newest first, and opens on
the newest unread one (`*`). Open one to read
it all. **Reply** writes back the way it came. For a message someone held
for you (`… FROM N0XYZ`) there are desktop's other two choices as well:
**Reply to N0XYZ via** the station that held it (`MSG TO:N0XYZ`, held
there for them), or straight to N0XYZ. When it ends `NEXT MSG ID 4`,
**Fetch the next** asks for it. An APRS message's Reply is an APRS
message to its sender. **Delete** removes it. *New message to …* writes
to the selected station.

**Sending**, from the Query list with a station selected:

| Item | Sends | For |
|---|---|---|
| Message… | `N0XYZ MSG <text>` | their inbox |
| Message via them… | `N0XYZ MSG TO:W1ABC <text>` | N0XYZ holds it until W1ABC asks |
| Any messages? | `N0XYZ QUERY MSGS` | they answer `YES MSG ID 3` (`+2`: two more after it) or `NO` |
| Anyone have messages? | `@ALLCALL QUERY MSGS` | sent at once, to everyone: each station with AUTO on that holds a message for you answers `YES MSG ID 3` (stations with nothing for you stay quiet); in the list with no station selected too |
| Fetch message #… | `N0XYZ QUERY MSG 3` | the message they hold for you. When someone fetches one from you, the number counts with or without the brackets of desktop's `QUERY MSG [ID]` (`[3]`, `[ID 3]`) |
| Relay via them… | `N0XYZ>W1ABC <text>` | N0XYZ passes it on to W1ABC ([Relays](#relays)) |
| Can they reach…? | `N0XYZ QUERY CALL W1ABC?` | N0XYZ answers `YES -12 (5m)` if they've heard W1ABC. Type just the call: the `?` goes on by itself, as desktop sends it |
| Can anyone reach…? | `@ALLCALL QUERY CALL W1ABC?` | everyone with AUTO on who has heard W1ABC answers; in the list with no station selected too |

When a station says it holds a message for you (`YES MSG ID 3`, `MSG ID
3` on a heartbeat ack, or `RETRIEVE MSG 3`), **Reply** has `QUERY MSG 3`
ready to fetch it.

**Holding messages for others** (store and forward), as desktop JS8Call
does it:

- A `MSG TO:W1ABC` sent to you is kept for W1ABC (Inbox → *Held for
  others*) and ACKed.
- W1ABC finds out when they ask (`QUERY MSGS`, to you or to everyone with
  `@ALLCALL QUERY MSGS`), from your heartbeat ack (`MSG ID 3`, with HB ACK
  on), or from your `W1ABC RETRIEVE MSG 3` when you hear them (AUTO on).
  With more than one waiting the answer says so: `YES MSG ID 3 +2`.
- W1ABC fetches it with `QUERY MSG 3` and gets `W1ABC MSG <text> FROM
  <sender>`, with `NEXT MSG ID 4` when another is waiting. It's marked
  *(sent)* once it has gone out in full; if you stop it halfway, it stays
  held. If W1ABC asks again, it goes again straight away (they didn't get
  it).
- `MSG TO:@NET` holds a message for a group: anyone asking the group
  (`@NET QUERY MSGS`) gets it, for two days, if `@NET` is one of your
  [groups](#settings).
- As always, AUTO sends these answers, or they wait on Reply. Switching
  **Relay** off in Settings stops holding messages for others, as on
  desktop.

**HW CPY?** sent to you: **Reply** has your signal report ready.

## Relays

A relay reaches a station you can't hear through one you can, as in
desktop JS8Call. With W1ABC out of reach but N0XYZ hearing you both:

1. You send `N0XYZ>W1ABC HELLO` (Query → **Relay via them…**, or type it).
2. N0XYZ's station passes it on by itself as `W1ABC>HELLO *DE* <you>`.
3. W1ABC's station answers `N0XYZ><you> ACK`, which N0XYZ passes back to
   you. If the relay carried a question (`SNR?`, `INFO?`, `QUERY MSGS` …)
   or a `MSG`/`MSG TO:`, that's answered instead, the same way back.

Your radio does all of this for others: with **Relay** on (the default,
in Settings) and AUTO on, relays to you are passed on and relays ending
at you are answered; with AUTO off, **Reply** has them ready, as desktop's
outgoing box does. More hops work too: `N0XYZ>W1ABC>VE7ABC HI`. Relays
ending at you with plain text are ACKed but not kept (desktop doesn't
keep them either); a relayed `MSG` goes to the Inbox.

## Settings

Page 4 **Settings…**:

| Line | Does |
|---|---|
| **Reset time drift** | Back on the radio's clock (the line shows the drift). With [Time: Auto](#time) on, the next decode sets it again. Time Sync itself is page 4's **Time** button now. |
| **Frequencies: JS8Call's / GhostNet / kHz** | Press for the list: which frequencies the band keys step through, **JS8Call's** (7.078, 14.078 …) or **GhostNet's** (3.575, 7.107, 14.107 MHz), tuning the closest one; or **Custom kHz…**: type a dial frequency (e.g. `7107.5`; the last one is filled in). The band keys go from a custom frequency back to the list. (Page 6's *Freq* button before.) |
| **INFO: …** | What AUTO sends for INFO? ([macros](#saved-messages) work here) |
| **STATUS: …** | What AUTO sends for STATUS? (macros too). Starts as desktop's default, `IDLE <MYIDLE> VERSION <MYVERSION>` (answered e.g. `STATUS IDLE 12M VERSION X6100 JS8 BETA 5`); a STATUS you clear stays empty |
| **Relay: On / Off** | Press to switch. On (the default, as on desktop): relays are passed on and `MSG TO:` messages held for others. Off: both are ignored (desktop's *Disable message relay*). |
| **Groups: …** | The groups you're in, e.g. `@NET @CANADA` (desktop's *My groups*): messages and questions to them are answered as if to you, and `MSG TO:@NET` messages are held for their members. |
| **Stations kept: …** | Press to change: how long a station stays in the Stations view after it was last heard (15 min to 6 hours, or always; 1 hour to start). |
| **Messages kept: …** | Press to change: messages leave the list this long after they arrived (15 min to 2 hours), or *all* (the default: the list keeps the newest 150 to 200 messages; it's trimmed back to 150 when it reaches 200). |
| **Distance: km / miles** | Press to switch the Stations view's distances (km to start). |
| **Decode: All speeds / My speed** | Press to switch: decode every speed (the default), or only the one you send at. |
| **Ultra on Speed button: On / Off** | Press to switch whether the **Speed** button steps through [Ultra](#speeds), after Turbo (off to start; experimental). Ultra is decoded either way. Switched off while you're on Ultra, you stay on it until you press Speed. |
| **Decode marks: On / Off** | Press to switch the [decode marks](#the-screen) on the waterfall (off to start, as desktop). |
| **Waterfall: Sharp / Light / Medium / Calm** | Press to step through how much each waterfall row is averaged with the ones before. *Light* (the default) about 2 times less flicker as the waterfall moves; *Medium* about 2.6 times less; *Calm* averages most: least speckle, a darker background so signals stand out, about 4 times less flicker; *Sharp* shows every row as heard, as before. More in [The waterfall](#the-waterfall). |
| **Clear station history...** | Forget the whole [history](#history), every band: press, then again within 5 seconds. Can't be undone. |
| **Operator: …** | Someone else operating your station (desktop's *Operator Callsign*): their call goes in the log as `OPERATOR`; your station call is still what's sent on the air and logged as `STATION_CALLSIGN`. Empty: the station call. |

## Logging

The Log popup (page 5 **Log QSO**, or by itself when a QSO ends with 73 or
SK) is filled in for you: call, band, start and end, reports, frequency,
power, their grid and yours (from GPS if one is plugged in). Add a name or
comment, then **Save to log**. Nothing is logged without Save.

**Name, grid or comment during a QSO:** when they send their name
mid-QSO, open **Log QSO**, type it in, and press **Cancel**. It's kept
for that station ("Kept for ..."), and the Log at the end of the QSO opens
with it filled in: **Save** once, and the QSO is one entry with its whole
start-to-end time. Saving halfway would log the QSO there and start a new
one for the rest. What you typed is kept until you Save, or 30 minutes
after the QSO is forgotten; it's lost if JS8 is closed or the radio turned
off before then.

A QSO ends when 73, SK or RR73 comes among the last three words of a
message ("TNX QSO 73", "73 GL"), not anywhere ("73 DEGREES HERE" isn't an
end). ESC on the prompt means *not now*: **Log QSO** then logs whoever is
selected, and the ended QSO is still there when you select that station
(for 30 minutes). A grid you type must be a real one (`CN89`, `CN89KG`); it's
saved in capitals. A station's grid only comes from its heartbeats, CQs and
GRID replies, as on desktop, not from any grid-shaped word it sends.

- Saved to **`js8call_log.adi`** on the SD card's DATA partition, in desktop
  JS8Call's ADIF format (`MODE MFSK`, `SUBMODE JS8`), ready for your
  logger. FT8 keeps its own `ft_log.adi`.
- **Activating a park or summit:** page 5 *Activ.: POTA/SOTA* adds
  `MY_SIG`/`MY_SIG_INFO` or `MY_SOTA_REF` to every entry (hold the button
  to type the reference).
- Logged calls show green in the Stations view.

## Alerts

![Alerts](docs/screenshots/08_alerts.png)

Page 6 **Alerts >**: a short beep for a message to you, an Inbox message,
a CQ or a new station (one not heard on this band since the radio was
switched on and not in your log for the band; each a switch), and
**alert words**: calls or
words you type (e.g. `VE7ABC @POTA SOTA`). Decodes containing them beep
twice and show purple, in the list and the Stations view. **Test beep**
plays it. Beeps never sound while transmitting.

Beeps play through the speaker the way the radio's voice prompts do. The
radio also feeds them back into its receive audio, so for under a second
around each beep JS8 hears silence instead and the waterfall pauses;
decoding carries on.

## APRS

![APRS list](docs/screenshots/09_aprs.png)

JS8Call stations with "spot to APRS" on forward `@APRSIS` messages to
APRS-IS. Page 5 **APRS >** builds them (as desktop JS8Call and KF7MIX's
JS8Spotter do):

| Item | Sends | You type |
|---|---|---|
| Spot my grid | `@APRSIS GRID CN89LH`, or with a message `@APRSIS CMD =4916.25N/12305.00WGMADE IT TO CAMP` | a message, or just Enter |
| Spot GPS position | the same from your GPS fix: `@APRSIS GRID CN89KG12AB` or a position with the message | a message, or just Enter (needs a GPS on the radio) |
| POTA spot | `@APRSIS CMD :APSPOT   :! POTA CA-1234 7.078 DATA JS8` | nothing: a [spot form](#pota-and-sota-spots) |
| SOTA spot | `@APRSIS CMD :APRS2SOTA:VE7/LM-001 7.078 DATA CALL JS8` | nothing: a [spot form](#pota-and-sota-spots) |
| SMS text | `@APRSIS CMD :SMS      :@6045551234 message` | number and message ([NA7Q's gateway](https://na7q.com/sms-gateway/), opt-in needed) |
| Email | `@APRSIS CMD :EMAIL-2  :address message` | address and message |
| Winlink: start / text / send | `SP address subject`, a line of text, `/EX` | [APRSLink](https://winlink.org/APRSLink)'s three steps |
| More services > | a second list, below | just Enter |

**More services >** (just before Close) lists APRS information services,
each message filled in, so Enter sends it; **< Back** returns to the APRS
list. The answer comes to your Inbox from the service.

| Item | Sends to | Message |
|---|---|---|
| Weather today / tomorrow | [MPAD](https://github.com/joergschultzelutter/mpad) (worldwide) | `grid CN89LH today` / `tomorrow` |
| US forecast | WXBOT (US National Weather Service only) | `grid CN89LH brief` |
| Nearest wx station | WXNOW | `N 1` |
| Sunrise / sunset | MPAD | `riseset` |
| Nearest repeater | MPAD | `repeater 2m` (or 70cm, c4fm, dmr ...) |
| Next ISS pass | MPAD | `satpass iss` |
| Nearest hospital / fuel / drinking water | MPAD | `osm hospital` / `osm fuel` / `osm drinking_water` |
| Where am I | MPAD | `whereami` |
| Email my position | MPAD | `posmsg ` and the address you type: a map link of your position |
| Airport weather | MPAD | `metar` (the nearest airport) |
| Callsign lookup | WHO-IS | the callsign you type |
| Magic 8-ball | MPAD | `magic8ball` |
| Joke | JOKE | `joke` |

MPAD's commands other than weather use your last APRS position, so
**Spot my grid** first. Some services answer with several messages, each
its own JS8 transmission from the relay station.

Nothing reaches APRS unless a gateway station hears you. Replies (an SMS
answer, a gateway's confirmation) go to your call on APRS-IS (aprs.fi shows
them); they come back to the radio only if a JS8Call-improved station with
*relaying inbound APRS messages* switched on has heard you lately. Its
`@APRSIS MSG TO:<your call> <text> DE <sender>` then lands in your Inbox,
from *APRS*, and **Reply by APRS** answers it. Older desktop JS8Call never
passes APRS messages back. APRS text is limited to 67 characters; an
SMS or email message's number (`{04}`) comes on top. Winlink messages go
without one: WLNK-1 answers each with its own reply, and a number only
brought a second acknowledgement.

**Two-way SMS works** (confirmed on the air 2026-09-28 with the beta 4
test build, through NR4U's gateway on 40 m): texts from a phone arrive in
the Inbox as `@6045551234 <text> DE SMS`, and a reply goes back to the
phone: open the text in the Inbox and choose **Reply by SMS to
@6045551234**; the keyboard opens with the number filled in, so you only
type your text. The gateway's receipt for your reply (`ACK04}`) shows as
**SMS {04} to @6045551234 delivered** on the message line and in the list
(or *rejected by the gateway* for a `REJ04}`); it isn't an Inbox message.
The app remembers what you sent until the radio is switched off. Beta 3
and earlier drop the relayed texts (gateways send them without the
checksum beta 3 expected): use beta 4 or later.

**Position with a message:** Spot my grid and Spot GPS position open a
text box. Press Enter on it empty for the plain position beacon (2 frames),
or type a message first (up to 43 characters, e.g. `MADE IT TO CAMP`): it
goes as an APRS position report with your message as its comment, shown
with your position on aprs.fi. The position is rounded to about 185 m,
which keeps it short: one or two words (`MADE IT`, `ARRIVED SAFE`) take 4
frames, about 20 letters 5. The line above the keyboard shows the frame
count when you pause typing. (JS8's `GRID` command can't carry a message, so this
one goes as a raw APRS packet through `CMD`.) ESC sends nothing.

Confirmed on the air so far: the plain **Spot my grid**, **SMS** (both
ways) and **Winlink**. The other items, More services included, follow desktop JS8Call's, JS8Spotter's and the gateways' own
formats (and survive JS8 encoding in our tests) but still need testing
through the gateways.

### POTA and SOTA spots

**POTA spot** and **SOTA spot** open a small form: **Send spot**, your
**Park** or **Summit**, the **Frequency**, **Mode** and a **Comment**.
The top line shows exactly what will be sent. Everything is remembered
for next time.

- **Frequency:** the JS8 dial you're on, or one you type. Press it: the
  keyboard opens with your last one filled in. Enter a frequency (kHz like
  `7185`, or MHz like `144.2` for VHF) to spot that, or clear it and press
  Enter to spot the JS8 dial again. Use it to spot your SSB or CW run while
  JS8 carries the spot.
- **Mode:** press to step through DATA, SSB, CW, FM, AM and FT8 (POTA) or
  DV (SOTA). JS8 is DATA.
- **Comment:** optional. With none, a spot of the JS8 dial says `JS8`.

Where they go:

- **POTA → [APSPOT](https://apspot.radio/getting-started/)**, which posts
  the spot to **pota.app** if you have a pota.app account. Park numbers
  are `CA-1234` / `US-1234` now (not `VE-` / `K-`). A comment containing
  the word `TEST` is checked but not posted, handy for a first try.
- **SOTA → [APRS2SOTA](https://www.sotaspots.co.uk/Aprs2Sota_Info.php)**,
  which posts to SOTAwatch. You must register first: email its operator
  your name and callsign (see its page).

A JS8Call station with APRS spotting on has to hear you, and the
gateway's reply ("Spotted", or what went wrong) goes to your callsign on
APRS, not back over JS8. Check the spot on pota.app / SOTAwatch, or your
messages on [aprs.fi](https://aprs.fi) or findu.com. More in
[docs/SPOTS_PLAN.md](docs/SPOTS_PLAN.md).

## Files on the SD card

All on the **DATA** partition, readable on a PC:

| File | What |
|---|---|
| `js8call_log.adi` | your JS8 log (ADIF) |
| `js8_inbox.txt` | Inbox messages, one per line |
| `js8_held.txt` | messages held for other stations |
| `js8_texts.txt` | INFO, STATUS, last POTA/SOTA references, spot frequency/mode/comment, alert words, groups, operator's call |
| `js8_saved.txt` | your [saved messages](#saved-messages), one a line (an empty line = an empty one) |
| `js8_wisdom.dat` | the decoder's measured settings (FFTW wisdom, as desktop's `js8call_wisdom.dat`): made at the first open of a new build, which then shows *Setting up the decoder* for about 20 s. Deleting it is harmless: it is made again |
| `js8_history.db` | the station history: every station you've exchanged messages with, per band, their INFO and STATUS, and each QSO's text with times (SQLite: any SQLite viewer opens it on a PC) |
| `params.db`, `qso_log.db` | the radio's settings and QSO database |
| `incoming_log.adi` | put an ADIF log here to import it (worked-before marks) at the next start |

JS8 writes its files through a temporary `<name>.tmp` and renames it (the
history is a database, safe the same way), so a power cut leaves the old
version or the new one; a `.tmp` left behind is
picked up at the next start. A file JS8 couldn't read (an SD card error)
is kept as `<name>.unreadable-<date>` and a new one started: your old
messages or settings are in it, readable on a PC.

## New in Release Candidate 1.1

Released 2026-10-17 ([release notes](docs/releases/js8-rc1.1.md)).

- **The transmit power reaches your setting.** Set to 5 W without an
  amplifier, JS8 could stop at about 3.8 W with the ALC at 0. The drive
  now decides every half second whatever the radio's readings, and only
  stops ramping up once the ALC really shows (0.3, not 0.1). Tested on
  the radio: 5 W reached in the first transmission (2.3 W to 5.2 W in
  about 6 s), 0.3 W steady, and an overdriven start
  brought down in a few seconds.
- **The learned level can't drift too low:** it's kept no lower than
  -42 dB, so one bad transmission can't leave the next ones starting far
  too low.
- The same transmit-level code has gone to OpenX6100 for all the digital
  apps ([#306](https://github.com/OpenX6100/x6100_gui/pull/306)). The
  window-by-blocks idea, the 0.3 hold and the -42 dB floor came from
  Giovanni IU1WXY's copy of this code.

## New in Release Candidate 1

Released 2026-10-17 ([release notes](docs/releases/js8-rc1.md)). This is
the JS8 that is going into the OpenX6100 firmware.

- **JS8 opens and closes without a pause.** Each time JS8 opened, the
  decoder's first pass set up its maths from scratch (FFTW timing test
  runs), which took 12-13 s on the radio, and closing JS8 meanwhile hung
  until it was done. The setup is now kept on the SD card
  (`js8_wisdom.dat`, as desktop's `js8call_wisdom.dat`), so it runs only
  once: the first time JS8 opens after a new image, with a yellow
  **Setting up the decoder** notice over the waterfall for about 20 s.
  After that, JS8 decodes from the first slot and closes at once.
- **Licence notes:** the JS8 files that follow desktop JS8Call are
  marked GPL-3.0-or-later, as desktop's own are, and the engine's
  bundled libraries carry their licence files. Nothing changes in use.

## New in beta 5.2

Released 2026-10-14 ([release notes](docs/releases/js8-beta5.2.md)).

- **No more freezes typing a long message.** Every key re-counted the
  whole message's frames, and past about 8 frames the screen stalled (once
  for 23 s on the air). The count now waits until you pause typing, as
  desktop does, and runs on its own thread.
- **Messages up to 20 frames, as on desktop.** The box stopped at 160
  characters (about 10 frames); now only the 20-frame limit (5 minutes on
  the air) stops you. **Long messages from desktop stations** were cut at
  255 characters in the message list, History and Inbox; they now come
  through whole.
- **Log QSO keeps what you typed during the QSO.** A name, note or grid
  typed in the Log popup mid-QSO and then cancelled is kept for that
  station, and the Log at the end opens with it: one QSO, start to end.
  Forgotten on Save, or 30 minutes after the QSO.
- **Bluetooth locked down** (with OpenX6100: our x6100_gui#297 and
  AetherX6100Buildroot#6, Kris SP2KMO's #296):
  - the radio is **hidden at power-on** and can only be paired with during
    the 3 minutes after **Scan** in the Bluetooth window (before, it was
    visible to anyone nearby until the window had been opened once);
  - **CAT over Bluetooth only talks to paired devices.** A phone app
    (FT8CN, FT8TW) now needs pairing once: Scan in the Bluetooth window,
    then pair from the phone;
  - a Bluetooth headset's button only keys the radio from that headset.
- **Fixed: a message the encoder couldn't take ended the GUI program**
  instead of being refused. Never seen on the air; found in a code review.
- **Ultra decoded once a slot, as desktop does** (3.1 s into the slot, when
  the signal is complete). Betas 5 and 5.1 tried it early and then every
  second, which desktop doesn't; JS8Call-improved's developer spotted it.
- **From OpenX6100:** the low tuning limit is 100 kHz (was 500 kHz), and
  DNF's notch is drawn at the right place.

## New in beta 5.1

Released 2026-10-12 ([release notes](docs/releases/js8-beta5.1.md)).

- **Fixed: messages to and from stations with a "/" and a number in
  their call** (like KG4UHM/6). Ours went out with the wrong command (an
  SNR of -03 arrived as -31), and theirs were misread (a heartbeat ACK
  showed as "HW CPY?", "FB" or "RR", and the auto-reply could answer a
  question never asked). Both ways now match desktop JS8Call bit for bit.
  Calls like W1ABC/P were never affected.
- **The Bluetooth window** (APP, page 3): pair a keyboard on the radio
  itself, no console needed; see [Using a Bluetooth keyboard](#using-a-bluetooth-keyboard).
  From OpenX6100 (Kris SP2KMO). The console command `x6100-bt-pair` is gone.
- **Fixed: Bluetooth keyboards failing to pair at random.** The
  keyboard's security keys could reach the radio's Linux a fraction of a
  millisecond before the Bluetooth chip said encryption was on, and were
  thrown away (more often while WiFi was busy). A small change in the
  radio's Bluetooth driver keeps them in order. The window also finds
  keyboards reliably now (Scan listens for keyboards and headsets in
  turns), finds the keyboard again after its pairing key gives it a new
  address, removes its old pairing by itself, stops a Scan when you press
  Connect, keeps the highlight on the device you picked, and brings
  Bluetooth back by itself after WiFi is switched off and on. Sent to
  OpenX6100 as AetherX6100Buildroot#5 and x6100_gui#291.
- **From OpenX6100's latest firmware:** FT8/FT4 shows each station's country
  next to the distance, sends WSJT-X-style UDP for logging programs, and has
  a *Decoder text* Setting (Large or Compact) in Settings > Interface.
- **Fixed in the log export:** SSB contacts were written as AM (our fix,
  merged in OpenX6100 as #289).
- **JS8 is no longer a long-press action** (Settings > Interface > GEN /
  APP / KEY / ... long press): open it from the APP menu. A key that was set
  to JS8 does nothing now until you pick something else for it.
- **One country file** for FT8 and JS8's map (AD1C's Big CTY, September
  2026). A newer `cty.dat` put on the SD card's DATA partition is used by
  both.

## New in beta 5

Released 2026-10-11 ([release notes](docs/releases/js8-beta5.md)).

- **Ultra speed** (desktop JS8Call-improved's "JS8 60": 4 s slots, 250 Hz
  wide, `U` in the lists): always decoded, as desktop does, on its own
  decoder thread so it never holds up the other speeds; *Ultra on Speed
  button* in Settings puts it on the **Speed** button after Turbo, and
  **hold Speed** on an Ultra station matches it either way
  ([Speeds](#speeds)). Measured on the radio: about a tenth of one
  processor core.
- **The decoders stay off one processor core**, so the screen (and the
  waterfall) always has a core of its own.
- **Anyone have messages?** in the Query list sends `@ALLCALL QUERY MSGS`
  (with or without a station selected), right below *Any messages?*
  ([Messages](#messages-and-the-inbox)).
- **STATUS starts as desktop's default**, `IDLE <MYIDLE> VERSION
  <MYVERSION>`, once; a STATUS you clear stays empty ([Settings](#settings)).
- **Fetching a held message works with brackets**: `QUERY MSG [3]` or
  `[ID 3]`, as desktop's template leaves them, are answered like
  `QUERY MSG 3` (found with desktop JS8Call on the air).
- **The APRS Echo test is gone**: relay stations don't bring ECHO's answer
  back over JS8. The `@` badge still comes from any relayed APRS answer.
- **A USB GPS plugged in after the radio is on** is found (the image's
  gpsd had no control socket for its hotplug rule; a change to the Linux
  image, listed in [docs/upstream-patches.md](docs/upstream-patches.md)
  to offer upstream).
- **GPS in JS8** ([Using a GPS](#using-a-gps)): your grid from the GPS fix
  while there is one, `GPS` in the top line, GPS time saved to the radio's
  battery clock once, and JS8's time kept steady when the radio's clock is
  set (by the GPS or by hand) while JS8 is open.
- **Bluetooth keyboards** (tested with VE7NHW's LE keyboard): the image's kernel was missing
  the part LE keyboards need (uhid), so they paired and connected but no
  keys arrived; and the radio's GUI program only looked for USB keyboards.
  Now it also finds a Bluetooth keyboard, everywhere you type (JS8,
  Callsign, QTH ...), and picks it up again when it wakes from sleep; a
  USB keyboard plugged in still comes first. Pairing with one command
  (`x6100-bt-pair`), and pairings kept across updates
  ([Using a Bluetooth keyboard](#using-a-bluetooth-keyboard)). Changes to
  the Linux image and the GUI program, listed in
  [docs/upstream-patches.md](docs/upstream-patches.md) to offer upstream.
  WiFi must be on (APP > WiFi): one switch powers both.
- **Fixes from a code review of the whole app** (2026-10-10,
  [docs/review/ultrareview-2026-10-10.md](docs/review/ultrareview-2026-10-10.md)):
  a received message with a very long number after `SNR` (or in `NEXT MSG
  ID`) could close the app; noise reduction, the noise blanker and the
  notches stay off while JS8 is open even if one is turned on over CAT;
  the battery clock is tried again if its write couldn't start;
  `x6100-bt-pair` stops on Ctrl-C.

## New in beta 4.7

Released 2026-10-05, a quick follow-up to 4.6:

- **The transmit level ramps up live:** while the ALC reads zero the drive
  rises smoothly within the transmission and holds as soon as the ALC
  shows, so it's right within the first transmission or two instead of
  creeping up a little each time ([Transmitting](#transmitting)).
- **A custom frequency says "JS8 Custom"** on the status line, the message
  line and the info rows (a CB frequency used to show the nearest
  preset's band, "JS8 10m"); the Frequencies list still shows the kHz.

## New in beta 4.6

Released 2026-10-05, a quick fix to beta 4.5:

- **Steady transmit level at low power** (VE7NHW: 0.3 W into an XPA125B
  swung 18-35 W every couple of seconds). The radio reads power in 0.1 W
  steps, and the old level loop turned the drive up and down after every
  reading, about 23 times a second; it now averages the readings, only
  turns the drive down within a transmission, and turns it up between
  transmissions ([Transmitting](#transmitting)). JS8 only: FT8 has its own.

## New in beta 4.5

Released 2026-10-04. Most of it is in daily use on the air; what hasn't
been tried on the air yet is listed in
[Known issues](#known-issues-in-beta-52).

New:

- **[Time: Auto](#time)** (page 4's Time button, on to start): JS8's
  timing follows every station decoded, heartbeats included, as desktop
  JS8Call's *Automatic Time Drift* does; one heartbeat is enough. **Hold
  Time** to search when the clock is more than about 2.5 s off and nothing
  decodes. Beta 4.1's Time Sync, which needed three decodes in two minutes,
  is gone; *Reset time drift* is the first line in Settings.
- **[Saved messages](#saved-messages)** (Query > Saved messages >): ten of
  your own, sent with one press, edited by holding the MFK, with desktop
  JS8Call's macros (`<CALL>`, `<SNR>`, `<MYGRID4>` ...). Macros work in
  typed messages and in your INFO and STATUS too.
- **Sort** in the Stations view (page 3, second button): heard you, SNR,
  time or distance ([The screen](#the-screen)).
- **QRZ** in the Stations view too, as on the map: who called you while the
  messages weren't showing.
- **[High-SWR protection](#transmitting)**: over 3:1 while sending turns
  AUTO, heartbeats, HB ACK and auto CQ off, with three beeps.
- **APRS:** an **Echo test** first in the list (an answer in your Inbox
  proves both directions work; *removed after 4.7: relay stations don't
  bring ECHO's answer back over JS8*) and a **More services >** list: weather,
  sunrise, repeaters, ISS passes, nearest hospital / fuel / water, email
  your position, callsign lookup and more, each message filled in
  ([APRS](#aprs)).
- **Waterfall: Sharp / Light / Medium / Calm** (Settings): rows averaged
  over time, so the slight flicker as it scrolls is much reduced. *Light*,
  the default (the best balance on the air), changes the picture about 2
  times less at each step; *Calm* about 4 times less.
- **Count tag on the map:** a white number on a square's corner when
  several stations share that spot (the same grid square, or the same
  call area for those without a grid), in the CQ tag's shape
  ([The map](#the-map)).
- **`@` in the Stations view:** a station heard passing an APRS message
  back over JS8 (the answer to your Echo test, an SMS) is an APRS gateway
  both ways, and shows `@` in place of `*` ([The screen](#the-screen)).
- **[History](#history):** every station you've exchanged messages with,
  per band, kept for good: their INFO and STATUS and the text of every
  QSO. Page 3's **Show History** lists them all on this band (and on the
  map); an **MFK press** on a station opens its History page. Settings can
  clear it.
- **Sort: QSO** in the Stations view: only the stations you've had a QSO
  with (History or your log), on the map too.
- **Buttons moved:** *Decode: All speeds / My speed* and *Freq* are
  [Settings](#settings) lines now (*Decode*, *Frequencies*), and **Hold**
  took Decode's place on page 6, making room for page 3's *Show History*;
  page 6's last slot is free.
- **A lighter waterfall:** JS8's waterfall is drawn straight onto the
  display's lower layer, as the main screen's is, and the display puts the
  list on top. Measured on the radio, the app's screen thread fell from
  about 79 % of one CPU core to about 29 %; it looks the same.
- **Health lines in the app log** (`app_logs` on the SD card): once a
  minute how busy the decoder was, and a line when audio went missing, the
  screen stalled or JS8's time moved, so a bug report shows whether the
  radio kept up.

Fixes:

- **A USB keyboard plugged in while the radio is on** wasn't picked up
  (since beta 4.1's move to R1CBU 1.0: it looked for the keyboard once, a
  moment before the keyboard was ready); now it keeps looking for a few
  seconds after anything is plugged in or out, and a keyboard unplugged
  and plugged back works again. One that was in before switching on
  always worked. (The radio's shared keyboard code, so everywhere, not
  just JS8.)
- The Heartbeat button on the first open after switching the radio off
  with auto heartbeats on showed *HB auto: soon* (auto is off whenever JS8
  opens) until the page changed.
- The waterfall's faint stutter while the MFK steps through the list: each
  step now redraws only the rows it moves between.
- Winlink messages no longer get a second ACK (they went with an APRS
  message number, and WLNK-1 answers anyway).
- Distances of 10,000 km or more no longer wrap onto the next row in the
  Stations view.

**Updating from beta 4.1:** copy your DATA files off first as usual
([Installing](#installing)) and put them back: beta 4.5 reads them as they
are. The new settings start at their defaults (Time: Auto on, Waterfall:
Light, Sort: Heard you), the saved messages start as desktop's
(`TNX 73 GL`, nine empty), and the [History](#history) starts empty: it
fills from your first exchange with this build (a new file,
`js8_history.db`; copy it off with the rest when you update).

## New in beta 4.1

New:

- **The latest R1CBU firmware underneath** (gdyuldin's v1.0.2): a cleaner
  screen with the Simple, Black and Flat themes, and JS8's waterfall,
  list and map laid out for it with more room (788 × 337 instead of
  771 × 325).
- **Heartbeat works like CQ** (page 1): press for one heartbeat, **hold
  for auto heartbeats** (one now, then the main knob sets 5–30 minutes,
  press when done); press again to switch auto off. The button counts down
  to the next one. Page 4's old HB button is gone.
- **Heartbeats keep going while you call CQ** (by hand or auto CQ) and
  pause when someone calls you (an answer to your CQ, HW CPY?, SNR? ...)
  or when you send something yourself; they carry on 10 minutes later.
- **The red band shows where a heartbeat goes:** heartbeats and heartbeat
  ACKs pick a free spot at 500–999 Hz, and the band moves there while one
  waits and goes out, then back to your offset.
- **The green band is as wide as the selected station's speed** (Slow 25,
  Normal 50, Fast 80, Turbo 160 Hz).
- **Can anyone reach…?** in the Query list sends `@ALLCALL QUERY CALL`,
  also with no station selected.

Fixes:

- **Can they reach…? (QUERY CALL)** adds the `?` for you, as desktop
  JS8Call sends it (without it, desktop stations didn't answer).
- The main knob on R1CBU 1.0: a fast turn moves 5 or 10 Hz a click again,
  and turning it no longer makes the waterfall lag.

**Updating from beta 4:** copy your DATA files off first as usual
([Installing](#installing)) and put them back. R1CBU 1.0 converts the
settings in `params.db` at its first start (power, TX gain and the band
offsets are stored differently); to go back to beta 4 later, write its
image **and put back the DATA files you saved before updating**.

## New in beta 4

New:

- **[Show Map](#the-map)** (Show Stations twice): the stations of this
  frequency on a world map in GridTracker's style. Grid squares (or the
  callsign's province, state or country when no grid was heard), curved
  paths to who heard you, red while a message to or from you is on the
  air, new stations popping up (**NEW DXCC** / **NEW GRID** from your QSO
  log), CQ tags, **QRZ** (who called you while you were away), other
  stations' QSOs in grey, a dot running along the path as your message goes
  out, squares fading as stations go quiet. Your continent close-in, the
  world when DX is heard, or **Follow** the selected station with its
  short- and long-path headings
- **Decode marks** on the waterfall (Settings), as desktop's *Show decode
  attempts*: where the decoder is trying, even signals too weak to see, and
  in yellow what it decoded
- **Two-way SMS:** replies relayed back over JS8 (an SMS answer) reach the
  Inbox; **Reply by SMS to @number** fills in the phone number, so you only
  type the text; the gateway's receipt (`ACK04}`) shows as "SMS {04} to
  @6045551234 delivered" instead of arriving as an Inbox message; SMS,
  email and Winlink get their full 67 characters
- **Hold the MFK** on a station to lock it: the knob then only scrolls,
  `locked: CALL` in red in the TX bar; press another station, hold again or
  open the Stations view to unlock
- **Colours and marks as desktop's:** commands in yellow (`SNR?`, `MSG`,
  `>`, `CQ CQ CQ` ...), desktop's end-of-message mark `♢` on messages whose
  last frame arrived; your own messages red (as when transmitting) and
  messages to you blue (the other way round before); your own messages
  show ` ...` while going out, `♢` once sent, `(stopped 2/5)` if you
  stopped it
- Rows without a callsign: the green bar marks those on the selected
  station's frequency, and with the MFK on one, every row on its frequency
- **Stations view:** bearing, km or miles, and stations heard through a
  relay listed *via* it, as on desktop
- **Settings:** km or miles, how long stations and messages stay listed,
  decode marks, an operator callsign different from the station's (logged
  as `OPERATOR`), and **Time Sync now** / **Reset time drift**, moved here
  from page 3 (that button is the map's view button now)
- **Heartbeats pause** for 10 minutes after anything you send yourself
  (not a heartbeat), then carry on by themselves; press HB to resume
  sooner. Before, any message to you (even an automatic query or a garbled
  one) switched HB and HB ACK off until you turned them back on
- The TX bar is half see-through on every page

Fixes:

- **Messages go out exactly as desktop JS8Call sends them**, checked frame
  by frame against desktop's own code at all four speeds. Before, desktop
  read "RR 73" as "RR 31", a message starting with a number lost it, a
  relay or `MSG TO:` / `QUERY CALL` to a call starting with a digit
  (2E0ABC) named the wrong station, and messages naming a callsign
  sometimes took an extra frame at Normal speed
- **Closing JS8 while it transmits is safe:** GEN, APP or another app in
  the middle of a frame used to crash the app with the radio still keyed
  until it restarted; now the frame stops and PTT drops at once
- The band keys wait until you stop sending ("Not while sending"), as the
  Freq list does; they used to send the rest of the message on the new
  band. After a change of band or frequency, automatic answers still
  waiting are dropped instead of going out on the new one
- **Automatic replies as desktop sends them:** answers queue (before, a
  second question or heartbeat while one answer waited replaced it, so a
  message's ACK could be lost); nothing automatic keys over a message to
  you that is still arriving; the Log prompt or any other list no longer
  holds up an unattended station, and AUTO's answers don't count as a QSO
  for the Log prompt; each station's answer waits on Reply (AUTO off), not
  just the last one; several held messages can be on their way at once;
  HB ACKs at most every 55 minutes per station and a question asked again
  answered again (desktop's rules); heartbeats on desktop's fixed schedule
  and offset; auto CQ counts only from our CQs; AGN? repeats what actually
  went out; `QUERY CALL` about a station heard only through a relay is
  answered; an `@APRSIS MSG` without `TO:` is no longer kept or ACKed
- **Your messages and settings are safer on the SD card:** a full Inbox
  (200 messages) no longer stops saving and announcing new ones (they were
  ACKed but lost); the Inbox, held messages and `js8_texts.txt` are written
  so that a power cut leaves the old or the new version, never an empty
  file; a file that can't be read is kept aside as
  `<name>.unreadable-<date>` and you're told, instead of the next save
  writing over it; a message that couldn't be saved gets no ACK, so the
  sender's station knows it didn't arrive; room for ten groups
- **A smoother screen, lighter work:** idle, JS8 no longer redraws the TX
  bar and the waterfall frame four times a second (about a million pixels
  a second for nothing); decoded messages can't be lost when the screen
  falls behind (a ~50 s stall used to lose every message on the band);
  waterfall rows, the station lists and the Stations view's worked-before
  marks cost less; a regular who isn't in your log alerts as a new station
  once per band, not each time they come back after an hour
- **Screen and keyboard:** the VOL knob works in every list (Inbox,
  Settings, APRS, Alerts, Freq, Log); a custom frequency, alert words or
  log fields can be typed before you've set a callsign, and Send… no
  longer opens in the frequency editor afterwards; the keyboard takes every
  character JS8 sends (`` $ % < > [ ] ^ | ~ \ ` ``); a message that's too
  long says so as you type; the Inbox lists all 200 and opens on the
  newest unread; info rows ("Auto: ...", "Held message 3 delivered") no
  longer vanish when the list is rebuilt; a message cut off by a band
  change stops showing "..."; Hold Speed matches the selected (locked)
  station
- **Logging:** Log QSO takes the selected station, a QSO ends on 73, SK or
  RR73 among the last three words (not "73 DEGREES HERE"), ESC on the
  prompt means *not now*, and a typed grid must be a real one
  ([Logging](#logging))
- **As desktop:** a message to VE7NHW/P isn't to you as VE7NHW; "Reply to
  HOME" is no longer offered for "... AWAY FROM HOME"; a message to a CQ7
  call isn't a CQ; a station's grid only comes from its heartbeats, CQs
  and GRID replies; alert words match with punctuation around them
  ("SOTA,")
- **APRS and relays:** a message relayed through many stations keeps its
  whole path for Reply (desktop has no limit either); a "RETRIEVE MSG"
  notice that couldn't go out is tried again at the next chance

All eight packages of the code review's
[fix plan](docs/review/fix-plan.md) are in (from the full review in
[docs/review](docs/review/) and the first
[bug hunt](docs/bug-hunt-2026-09-28.md)), with tests that run on GitHub
with every change.

**Updating from beta 3:** copy your DATA files off first as usual
([Installing](#installing)) and put them back: beta 4 reads them as they
are, and its new settings start at their defaults.

## Known issues in Release Candidate 1.1

- **Bluetooth headphones while JS8 is open:** while you listen on
  headphones the radio's speaker is turned down, so JS8's alert beeps
  (played on the speaker) may not be heard. Not tried yet.
- **Connect on a keyboard's old entry** (after its pairing key gave it a
  new address) keeps the Bluetooth window busy for up to a minute, and
  Forget waits until it's done. Connect the new entry instead; the old one
  goes away by itself once that's paired.
- **The first open after a new image** shows *Setting up the decoder*
  for about 20 s, and messages in that first slot or two can be missed.
  Once only.
- **Spinning the main dial very fast** has twice restarted the GUI
  program (the radio comes back by itself in a few seconds). Seen on older
  builds too; it's in OpenX6100's shared code, not JS8, and being looked
  into.
- **Not tried on the air yet:** the high-SWR protection, the APRS
  More services list, POTA and SOTA spots, position messages and email
  through the gateways, Ultra on a busy band, and the GPS grid outside.
  Relays, store and forward, messaging, the grid spot, two-way SMS,
  Winlink and a Bluetooth keyboard (kept paired across an update) all
  work.
- **The [History](#history) starts empty** (QSOs from before beta 4.5
  aren't brought in), and its All-time list holds the stations you've
  exchanged messages with, not every station heard.
- Long messages have been seen arriving live, but not yet watched all the
  way to the end.

## Coming next

The work list is [docs/PLAN.md](docs/PLAN.md).

- [x] **JS8 in the OpenX6100 firmware** itself: all four parts are in
  ([#290](https://github.com/OpenX6100/x6100_gui/pull/290),
  [#301](https://github.com/OpenX6100/x6100_gui/pull/301),
  [#307](https://github.com/OpenX6100/x6100_gui/pull/307),
  [#308](https://github.com/OpenX6100/x6100_gui/pull/308)), with the
  transmit level shared by every digital app
  ([#306](https://github.com/OpenX6100/x6100_gui/pull/306)). **Released in
  [OpenX6100 v1.2.0](https://github.com/OpenX6100/x6100_gui/releases/tag/v1.2.0)**
  on 1 November 2026, together with Hany 1KO125's Channel List (with its
  own APP button), WeFax (with Denoise) and SSTV. It answers STATUS there
  as "OpenX6100 JS8 v1.2.0"; the JS8 in it is the same as Release
  Candidate 1.1.
- [ ] **This firmware brought up to OpenX6100 v1.2.0** (built, not yet released here):
  Kris SP2KMO's latest Bluetooth and FT8 work, the callsign suffix list
  (/P, /QRP), the Channel List, WeFax and SSTV.
- [ ] **More apps in OpenX6100 v1.3.0:** Kris's WSPR, PSK31, Olivia, RTTY
  transmit, FT2 and JTTY (WSJT-X 3.2's new keyboard mode), on APP pages 4
  and 5, and Hany's WeFax Post Proc. (a neural network that
  cleans each saved fax, and a full-screen fax view), all merged, and since
  then Hany's NavTex and DSC, the 3D spectrum, the shared map with PSK
  Reporter and the new TX meter. Agreed with Kris (22 November 2026): his
  Freq list for FT8/FT4 and the v1.3.0 version go in now, then a release
  candidate tried on the radio, then the tag. Kris is away for a few days,
  so Randal does the release: Georgy gave the go-ahead on 27 November, and
  on 28 November the Freq list, the version, the signal reports as WSJT-X
  makes them ([#351](https://github.com/OpenX6100/x6100_gui/pull/351)), JS8's
  own transmission on the waterfall ([#394](https://github.com/OpenX6100/x6100_gui/pull/394))
  and the web page's new digital modes (webserver v0.0.6) were merged.
  **The release candidate is built and on Randal's radio (29 November)**; the
  tag follows once every app has been tried. Also in 1.3: a fix for the **network CAT** (wfview):
  a wrong login is refused and only the computer that logged in controls
  the radio ([#455](https://github.com/OpenX6100/x6100_gui/pull/455), merged
  23 November).
  Waiting for a review, so in 1.3.1: answering a station you pick late
  in the slot ([#393](https://github.com/OpenX6100/x6100_gui/pull/393)) and
  FT8/FT4/FT2 transmitting on time, on a TX thread of their own
  ([#456](https://github.com/OpenX6100/x6100_gui/pull/456)). XARA stays on
  hold.
- [ ] **Fixes for the six new apps** from a code review of each: nine
  pull requests ([#335](https://github.com/OpenX6100/x6100_gui/pull/335)
  to [#343](https://github.com/OpenX6100/x6100_gui/pull/343)), among them
  FT2 transmitting silence in 3 of 4 slots, WSPR retuning while keyed and
  reading compound and hashed calls the way WSJT-X does, and RTTY's
  "599 TOO". **All merged by Kris on 6 November 2026.**
- [ ] **One map for every app** (FT8/FT4/FT2 and WSPR, from the JS8 map)
  and **WSPRnet** in the WSPR app (spots uploaded, who heard you on the
  map; on FT8's map a CQ station shows its signal in its CQ tag): tried
  on the radio and sent to OpenX6100 as
  [#354](https://github.com/OpenX6100/x6100_gui/pull/354) (the shared map),
  [#355](https://github.com/OpenX6100/x6100_gui/pull/355) (FT8/FT4/FT2) and
  [#356](https://github.com/OpenX6100/x6100_gui/pull/356) (WSPR), merged
  into OpenX6100 on 2026-11-08, for its next release.
- [ ] **3D spectrum** for the main screen (the last few seconds stacked
  into the distance, a 2D/3D switch in Settings), with a **band plan bar**
  under it for your ITU region (CW, digital and phone segments, the band
  edges) and the segment's name for a moment as you tune into it: sent to
  OpenX6100 as [#344](https://github.com/OpenX6100/x6100_gui/pull/344),
  merged on 2026-11-08, for its next release.
- [ ] **FT8/FT4/FT2 signal reports** the way WSJT-X makes them
  ([#351](https://github.com/OpenX6100/x6100_gui/pull/351)), approved by
  Kris, going in after 1.3.
- [ ] **XARA, a VARA HF compatible modem app** (experimental): Winlink
  with WoAD and APRS with APRSdroid from a phone over WiFi, using x0rro's
  xara modem, on its own APP page. Pull requests in OpenX6100
  ([#345](https://github.com/OpenX6100/x6100_gui/pull/345) and
  [AetherX6100Buildroot#10](https://github.com/OpenX6100/AetherX6100Buildroot/pull/10)),
  on hold: xara's developer discontinued it on 2026-11-08, and it stays out
  until we know why.
- [ ] **A better waterfall for FT8/FT4/FT2 and WSPR** (the JS8 one: smooth,
  steady colours, fine detail) that also shows your own transmission the
  way XARA does: [#362](https://github.com/OpenX6100/x6100_gui/pull/362),
  merged into OpenX6100 on 2026-11-09, for its next release.
- [ ] **FT8/FT4 decoding closer to WSJT-X:** contest and DXpedition
  messages shown (Field Day, RTTY Roundup, Fox/Hound, EU VHF), stations
  hidden under strong ones found by taking the strong ones out and looking
  again, and weak ones by retrying the way JS8 does. On a PC, two
  recordings where WSJT-X gets 21 each: from 10 and 8 decodes to 17 and 19.
  Also a fix for a decoder hang. Merged:
  [#369](https://github.com/OpenX6100/x6100_gui/pull/369),
  [#370](https://github.com/OpenX6100/x6100_gui/pull/370); the extra
  passes ([#371](https://github.com/OpenX6100/x6100_gui/pull/371)) tried on
  the radio on 2026-11-10: 28 % more decodes over 20 minutes on a busy 20 m
  while calling CQ, waiting for review.
- [ ] **For FT8/FT4/FT2 and WSPR:** noise reduction, noise blanker and
  notches off and a sensible receive filter while the app is open, your
  settings back on close
  ([#365](https://github.com/OpenX6100/x6100_gui/pull/365)); on FT8,
  **who hears you** on the map from PSK Reporter
  ([#363](https://github.com/OpenX6100/x6100_gui/pull/363),
  [#364](https://github.com/OpenX6100/x6100_gui/pull/364)) and a list that
  follows the newest messages
  ([#368](https://github.com/OpenX6100/x6100_gui/pull/368)). All merged into
  OpenX6100 on 2026-11-09, for its next release.
- [ ] **The RFG knob press stops a transmission without closing the app**,
  in every app, as JS8 does
  ([#366](https://github.com/OpenX6100/x6100_gui/pull/366) and, for RTTY,
  [#367](https://github.com/OpenX6100/x6100_gui/pull/367), both merged
  into OpenX6100, for its next release).
- [ ] **FT8/FT4: answer a station you pick mid-cycle**, starting late as
  WSJT-X does (seen working on the radio), and the map says when PSK
  Reporter isn't connected (not tried yet).
- [ ] **Your own transmission on JS8's waterfall** (with a red edge, as
  XARA's): tried on the radio on 2026-11-13, works, and decoding is not
  affected; a code review, then a pull request.
- [ ] **A bigger TX meter for every app:** while you transmit, the
  frequency dial steps aside and a wide meter takes the whole top bar: a
  thick PWR bar with a peak mark and the watts in big numbers, SWR and ALC
  below, in the stock meter's colours. It no longer hangs over an app's
  waterfall or the top of the spectrum, and in CW it stays up a second
  after you stop keying, so nothing blinks. Tried on the radio on
  2026-11-13 and sent to OpenX6100 as
  [#387](https://github.com/OpenX6100/x6100_gui/pull/387). And a
  **see-through FT8/FT4/FT2 list**, as see-through as JS8's: on the next
  test card.
- [ ] **Ultra on a busy band** (needs a second Ultra station)

## Bug reports and feature requests

This is a beta: reports from testing are very welcome.

- **Bugs and problems:** open an issue in
  [Issues](https://github.com/randal007/x6100-js8/issues). Please say which
  release you're running (e.g. `js8-beta4`), the band and speed, what you
  did, what you expected and what happened. A photo or screenshot of the
  radio's screen helps, and so does the `app_logs` folder from the SD card's
  DATA partition if the app closed or froze (from beta 4.5 on it also has a
  line a minute about how busy the decoder was, and notes screen stalls
  and time changes).
- **Radio problems on Windows** (no power out, settings you can't find):
  [tools/windows](tools/windows) has a read-only script that collects
  the firmware and BASE versions, the transmit settings and the logs over
  the USB cable into one file to attach to your issue. It changes nothing
  on the radio.
- **Feature requests and ideas:** start a thread in
  [Discussions](https://github.com/randal007/x6100-js8/discussions).

## Credits

| Layer | Project |
|---|---|
| Firmware GUI | [gdyuldin/x6100_gui](https://github.com/gdyuldin/x6100_gui) v1.0.2: R1CBU firmware by Oleg Belousov R1CBU, maintained by Georgy Dyuldin R2RFE |
| SWL additions | [TheMurusTeam/custom-r1cbu](https://github.com/TheMurusTeam/custom-r1cbu) by Hany El Imam 1KO125 (WeFax, NavTex, the channel list, SSTV): in betas 1–4 (their 0.34.2 beta 6); expected back through OpenX6100 |
| JS8 engine | `core/` of [JS8Call-improved/Android-port](https://github.com/JS8Call-improved/Android-port), a C++ port of [JS8Call](https://github.com/js8call/js8call) by Jordan Sherer KN4CRD and contributors |

JS8 app by VE7NHW.

## For developers

- **Design notes:** [docs/RESEARCH.md](docs/RESEARCH.md) (JS8 vs FT8, why
  this engine), [docs/TX_PLAN.md](docs/TX_PLAN.md) (transmitting),
  [docs/T6_PLAN.md](docs/T6_PLAN.md) (speeds),
  [docs/MAP_PLAN.md](docs/MAP_PLAN.md) (the map view).
- **Known bugs:** found by reading the code, in
  [docs/review/](docs/review/) (a feature-by-feature review: bugs,
  improvements, and the [fix plan](docs/review/fix-plan.md) in work
  packages) and the first [bug hunt](docs/bug-hunt-2026-09-28.md); bugs
  found in the js8core engine, reported upstream, in
  [docs/js8core-bug-reports.md](docs/js8core-bug-reports.md).
- **Code:** `src/js8/` (no LVGL, host-testable: receive, transmit, auto-reply,
  inbox, log, alerts, macros, time sync), `src/dialog_js8.c` (the app), `src/js8_wf.c` (its
  waterfall, drawn on the display's lower plane), vendored engine in
  `third-party/js8core` with local patches listed in
  [UPSTREAM.md](third-party/js8core/UPSTREAM.md).
- **Tests:** `tests/test_js8.cpp` (Catch2; `[slow]` runs real-time decodes),
  and [tools/js8_ui_harness](tools/js8_ui_harness), which runs the real app
  headless on stock LVGL under ASan/UBSan. GitHub runs the unit tests on
  every push (*Tests*); start *Tests* by hand with *harness* ticked for the
  harness scenarios too (real time, 1-3 hours).
- **Testers' tools:** [tools/windows](tools/windows) (read-only
  diagnostics over the radio's USB console, PowerShell).
- **How we work:** small fixes and docs go straight on `main`; anything
  bigger (a feature, a refactor, anything to try on the radio first) gets
  its own short-lived branch, a test image built from it, and goes into
  `main` by a pull request once it works on the radio, then the branch is
  deleted. One or two such branches at a time at most. Releases are tags
  on `main`. Changes for the shared firmware go to
  [OpenX6100](https://github.com/OpenX6100) as branches and pull requests
  reviewed by its other maintainers. The work list is
  [docs/PLAN.md](docs/PLAN.md).
- **Building:** GitHub Actions builds the SD image with
  [AetherX6100Buildroot](https://github.com/OpenX6100/AetherX6100Buildroot)
  (about an hour): run *Build image* on `main` or a branch for a test image (an
  artifact), *Build test image (other branches)* for anyone's
  x6100_gui / AetherX6100Buildroot branches (e.g. a pull request to try), or on a tag to publish a release with the image attached
  (pushing a tag doesn't start it); the steps for a release, the version
  string first, are in [docs/releases/CHECKLIST.md](docs/releases/CHECKLIST.md);
  upstream notes in
  [docs/UPSTREAM_README.md](docs/UPSTREAM_README.md); what we change on top
  of upstream (and must keep when updating) in
  [docs/upstream-patches.md](docs/upstream-patches.md).

## License

The GUI is LGPL-2.1-or-later (`LICENSE`). The vendored js8core is GPLv3
(`third-party/js8core/LICENSE`), so the firmware image is distributed under
GPLv3.

Each JS8 file says which licence it is under in its first lines
(`SPDX-License-Identifier`):

- **GPL-3.0-or-later**, the same as desktop JS8Call: the JS8 app
  (`src/dialog_js8.*`), its waterfall (`src/js8_wf.*`) and most of the JS8
  library in `src/js8/` (receive, transmit, commands, automatic replies,
  inbox, relays, time sync ...), which follow desktop JS8Call's code and run
  on js8core, and their tests (`tests/test_js8.cpp`, `tools/js8_wavgen`).
- **LGPL-2.1-or-later**, like the rest of the GUI: the parts with nothing
  from desktop JS8Call: the map and distances, callsign places, the GPS
  clock, JS8's settings database (`src/cfg/js8_db.*`) and its test.
