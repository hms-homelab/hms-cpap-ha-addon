# Changelog

## 9.2.3

### Fixed
- **An AirSense 11 read over Bluetooth no longer teaches a wrong clock** (#269,
  thanks @grilledcheese71). HMS-CPAP writes that machine's folder itself, so its
  file times are this computer's, not the machine's. They are no longer read as
  the machine's clock, and a clock already learned from them is dropped at the
  next start. A clock you set yourself stays.
- **A learned clock needs two nights that each show it.** A night whose files
  did not show the time zone used to count as agreeing with the one before.
- **"Use this" is only offered for an offset a clock can have**, UTC-12:00 to
  UTC+14:00.
- **AirSense 11 gaps are filled when the machine stamps two signals a few
  milliseconds apart.** Such a stretch used to stay empty.

## 9.2.2

### Added
- **An O2 ring read through a Mule & Miner has its clock corrected too**, by the
  same rule as over direct Bluetooth: more than 60 s off the Ring clock, never
  while it is recording, and only up to 14 minutes unless the Ring clock names a
  time zone. A ring that was never set is set. It needs Mule & Miner firmware
  that reports the ring's clock; with older firmware nothing changes.
- **The ring's card on the Devices page shows the ring's own clock**: what it
  read, how far off, the last correction, and why one was not made. A ring read
  by an automatically chosen Mule & Miner gets a card once its clock is known,
  with the Ring clock setting on it.

## 9.2.1

### Fixed
- **O2Ring-S over direct Bluetooth: the ring's clock is only written to correct
  it** (#260, thanks @rccoleman). The opening exchange was meant to run once per connection but ran at
  every poll, and each time it wrote the ring's own clock back, already late by
  the round trip. The ring lost about 26 s over one night on a real ring. Now
  the clock is checked on connecting and after a recording is stored, and
  nothing is written unless it is more than 60 s off and the ring is not
  recording.

## 9.2.0

### Removed
- **Reading an encrypted DreamStation 2 card through OSCAR is gone**, on this
  computer and through the OSCAR helper on a home PC. A DreamStation 2 is read
  over Bluetooth, from the computer hms-cpap runs on or through a Mule & Miner.
  Nights already stored stay. A PC that was only an OSCAR helper has nothing
  left to do: hms-cpap can be uninstalled from it. An encrypted card uploaded
  here is refused, saying so; a DreamStation card whose files are not encrypted
  is read as before.

## 9.1.3

### Added
- **A connected Mule & Miner is the default O2 ring source.** With no ring
  source set, one connected Mule & Miner whose ring is on is read for the
  night's oximetry. Two of them with rings on give no default. Settings shows
  which source is read, and says so when this computer reads the ring over
  Bluetooth while a Mule & Miner's ring is on too.
- **Settings: "Read the O2 ring from"** (Automatic, Off, or Set below) replaces
  the ring's enable checkbox. Automatic keeps an address or Bluetooth ring you
  had set. **If you had unchecked the box and a Mule & Miner's ring is on, it is
  now read until you choose Off.**

### Changed
- **AirSense 11 over Bluetooth: the ring's own recording fills the night's SpO2
  and pulse.** When the ring's file for a night streamed by a Mule & Miner is
  stored, that night's SA2 is written again from it. Seconds the ring did not
  cover keep the streamed values.
- **AirSense 11 pairing: the log can tell one attempt from another (#245).** It
  now has the number of digits in the code, the sizes exchanged and a short
  fingerprint of the machine's public key, never the code or the keys. How
  pairing works is unchanged.

### Fixed
- **AirSense 11 over Bluetooth: hypopneas and unclassified apneas read back from
  the machine's stored events are kept (#257).** Only two of the four stored
  types were recognized, so a night filled from the stored events lost the rest.
- **AirSense 11 over Bluetooth: an old night named on the wrong clock offset is
  not imported again beside the card's copy (#255).** The import now also looks
  for the card's session on the machine's own clock. Duplicates already in the
  database are not removed.
- **Linux Bluetooth: no retries on a device BlueZ has dropped.** BlueZ forgets
  an unpaired device it has not seen for 30 s, and a connect that timed out
  (10 s) had often outlived it. The two retries after it went to the dropped
  path and failed at once ("Method Connect ... doesn't exist"), 6 s lost before
  the device was looked for by its advert. Now that search starts at once. A
  connect that fails while the device is still held (le-connection-abort-by-local)
  is retried as before. macOS and Windows are unchanged.
- **Settings: "Let devices on the home network read the card" can be turned
  on.** Only the setup wizard's save read the switch. A save on the Settings
  page left it out, answered as saved, and the switch was off again on reload.

## 9.1.2

### Fixed
- **Windows: no crash when the ez Share pair walk has no clock (#249).** With
  no burst clock set, the 9.1.1 pair walk worked out a folder's age from a time
  before 1970; Windows refuses such a time and the program stopped
  (0xC0000409). Without a clock only tonight's folder is walked now.

## 9.1.1

### Fixed
- **ez Share 4.4.0: every BRP inside one mask-on is found (#249).** A machine
  can restart its session several times inside one STR mask-on/off pair, often
  after one or two header-only starts (1 KB, no records). Only the first minutes
  after a pair's start were searched, so a recording that started later was
  never asked for, even after a restart (21 December: 16:34:49, 16:35:12 and the
  41-minute 16:35:37). From each BRP a pair holds, the time up to the next BRP
  or the mask-off is now searched, and searched again when a later STR moves the
  mask-off on. The log names each STR start's BRP, each restart found and after
  which BRP, and the BRPs each pair holds.

## 9.1.0

### Added
- **hms-cpap can serve its machine's card on the home network the way an ez
  Share does.** A new Settings switch, "Let devices on the home network read the
  card", off by default, answers `GET /dir`, `GET /download` (with ranges) and
  `GET /api/status` like an ez Share card, so a tool that reads an ez Share can
  read the card hms-cpap holds. Only the card's own files are served; nothing
  answers through a paired phone's relay, and an empty card serves nothing.
- **Disconnect from CpapDash.** Settings > CpapDash has a button that asks
  CpapDash to unlink this install, then stops it connecting with that token, so
  the cloud cannot link it back on its own. If CpapDash does not confirm,
  nothing changes. To link again later, paste a token. A paired phone cannot
  disconnect the install.
- **A day your machine's STR holds without session files is a night (#250).**
  A ResMed given a new card writes up to a year of its daily records to STR.edf,
  while the session files stay on the old card. Those days now show in the night
  list and on the night page with a "Summary only" badge and the machine's own
  AHI, and count in the weekly and monthly summaries.

### Fixed
- **ez Share 4.4.0: a new night and its restarts are found without a full scan
  (#249).** A night whose first folder alias was missing was never found, and a
  restart inside a night was found only on a full scan. The quiet-night STR
  check now runs at most every 11 minutes and only when the card gives no
  listing.
- **AirSense 11 Bluetooth: a recovered run in a short stream fragment's second
  is kept (#212).** The recovered data was skipped as already there when a
  fragment under a second held its file name. On the reporter's night of
  19-20 December this keeps 101 more BRP files (13,732 of 13,821 samples that
  9.0.4 left out); a second recovery adds nothing twice.
- **On a phone, a two-word status badge in the night list wraps as one box with
  its lines centered**, instead of splitting its box across two lines
  ("Summary only", and "EN VIVO" or "EN DIRECT" in Spanish and French).

## 9.0.5

### Fixed
- **A Sefam S.Box night counts the machine's own events (#247).** The parser
  moves to v12.16.0: a Sefam night now has its hypopneas (obstructive or
  central) and every apnea the machine marked, where it read only apneas of 10
  seconds or more. Checked against the machine's events as OSCAR 2.2.0 shows
  them on a 241-session card: 984 apneas and 2,714 hypopneas against 876 and
  2,708, AHI 6.35 against 6.15. The night's index is now an AHI. Apneas are not
  yet split into obstructive and central. A night already imported is read again
  with **Reparse** on the Sessions page.
- **A Sleep Bridge Lite on a small card (2 GB and under, as in a DreamStation 1)
  is read.** Such a card (SDSC) is addressed in bytes, not in 512-byte sectors,
  and hms-cpap read every address as a sector, so the rebuild never found the
  card's layout and held every night. A mount is now byte-addressed when its
  card statement says so (bridge firmware 1.1.1 states the card's OCR; a CSD of
  structure 0 says so too), or when the sector at address 0 gives the volume's
  size and a record arrives past it; its addresses are divided by 512 before the
  rebuild reads them, and one that is not a multiple of 512 is refused, never
  rounded. A mount found byte-addressed after some of its records were read is
  read again from the bank, divided from its start (kept in
  `batches/addressing.json`). The same rules as the CpapDash cloud
  (cpapdash-coyote SDD-019).

## 9.0.4

### Added
- **A Luna G3 card in the newer layout (G3X) is read.** The parser moves to
  v12.14.0: a G3X writes one continuous stream cut into numbered data files
  (`<serial>.000`, `.001`, ...) instead of one file per night, and hms-cpap
  now reads it like the older Luna layout.

### Fixed
- **An O2 ring that drops its link at night is found again (Linux).** hms-cpap's
  Bluetooth scan could end at the very moment BlueZ restarted its own. BlueZ
  then kept the scan registered and refused every later one, so the ring could
  be out of reach until the morning. A scan now ends in BlueZ's pause, about
  3 s earlier, and if one is still refused, the next can start. The same scan
  finds the other Bluetooth machines, so they gain from it too.
- **A night the O2 ring recorded out of reach is read in the morning.** The
  ring was asked for its files only when hms-cpap had seen it go off the
  finger. One that answers again after 30 minutes or more away is now asked
  too.
- **A night's AI summary quotes that night's oximetry.** A night's recording
  was looked for under its date and the day after, so one started after
  midnight was found, but the next evening's is filed under that day too, and
  the longer one won. Regenerating an older night's summary could quote the
  next night's SpO2, ODI and heart rate, and a night the ring was not worn got
  the next one's. The recording now has to start in the night, noon to noon,
  as the oximetry chart and the sessions list already read it.
- **The AI summary has the night's oximetry when the O2 ring is read after the
  CPAP.** The summary is written as soon as the machine says the night is over,
  and a ring often hands over its recording a minute later, so the summary said
  nothing of SpO2 or desaturations until it was regenerated by hand. When the
  ring's recording lands after the latest night's summary, the summary is now
  written again, once.

## 9.0.3

### Added
- **German (Deutsch) (#233).** Thanks to @jensmc. The web UI, the PDF
  clinician and compliance reports and the data-move page are available in
  German. The browser's language picks it, or the language switcher in the
  navigation bar.
- **A Sleep Bridge tells CpapDash when its capture overflows.** The bridge's
  overflow counters (overflows, those during a machine's write, and torn
  writes dropped) go to CpapDash with this install's health, only when one of
  them moved, so a machine that writes faster than the bridge keeps up is
  seen without a diagnostics file.
- **A ResMed night's Cheyne-Stokes stretches show on its chart.** The
  machine writes each stretch of Cheyne-Stokes breathing into the night's CSL
  file as a start and an end, and hms-cpap kept the file but never read it.
  With parser 12.12.0 each stretch becomes a Cheyne-Stokes event with its
  length, drawn as a shaded span on the night's chart like the other events.
  It counts toward no index and is not added to the longest event or the time
  in apnea. An AirSense 11 read over Bluetooth gets them too, since its CSL is
  written from the machine's own marks. Re-read a night to fill in its
  stretches.
- **A Löwenstein prisma through a Mule & Miner.** A Mule & Miner whose miner
  reads a prisma SMART max over Bluetooth (hms-mm 2.1.0 or newer) now shows
  it on its Devices card: a prisma choice under "Reads from", pairing with
  the four digits the machine shows, typed on the page, Read last night,
  and Forget this prisma. Its nights are
  recorded exactly as a prisma read over this computer's own Bluetooth: the
  live values while the blower runs (the machine's own messages, passed on
  byte for byte), the summary-only night when therapy stops, and the
  after-night read with the machine's statistics, in the same night list
  and the same files for OSCAR. The miner reads the night by itself when
  therapy stops and holds it; hms-cpap asks for it as soon as the unit says
  it holds one, and never while therapy runs. Reached on the unit's local
  socket as `prisma_bond`, `prisma_read`, binary kind 9 (the read) and kind
  10 (one live message), and `config {"ble_machine": "prisma"}`.

### Changed
- **One recorder for a prisma's messages.** The direct Bluetooth read and a
  Mule & Miner's frames go through the same code for the runs, the nights
  and the after-night answers, so a night lands the same whichever reads it.
- **A clearer Mule & Miner card.** "Reads from" is one choice (Card,
  AirSense 11, DreamStation 2, Löwenstein prisma) instead of a checkbox per
  machine, with the O2 ring as its own checkbox. The machine it reads gets
  one highlighted block, named after it, with a status chip, its live values,
  its facts and only its own actions; a machine not paired yet shows numbered
  steps with the code field inline (the AirSense 11 pairing moved there from
  More). The unit's own part follows: "Sends to" as two radios with Apply,
  Restart and Reset Wi-Fi on the left, Remove from hms-cpap on the right.
  Which board Restart restarts is under More. Every button sends the same
  command as before.

### Fixed
- **The last seconds of a Bluetooth gap recovered from the machine are kept
  (#212).** Thanks to @bigfeetneedbigboots. A BRP file holds its samples in
  records of a fixed length (4 s for flow read back from the AirSense 11's
  stored pages), and only whole records were written, so what came after the
  last one was dropped: a recovered gap with 273 flow and pressure samples
  kept 250 and lost its final 3.68 s. With parser 12.13.0 the last record is
  written too, the samples it lacks marked as no data, and read back as
  exactly the samples there were. The same goes for the last part of a
  second of a streamed night's BRP. An EDF reader that does not know the
  no-data marker may show the last fraction of a second of
  such a file as one out-of-range value.
- **An O2 ring with no Ring clock follows the Machine clock, not this
  computer's.** When the Machine clock was set to another zone than the
  computer's (a Docker install runs on UTC), every ring recording was moved
  by the difference: a CSV that printed 23:20 was stored, and sent to
  CpapDash, as 15:20 Los Angeles time. Now a ring with no Ring clock is read
  on the Machine clock and nothing is moved, and the O2Ring-S clock
  correction aims an unset ring at the Machine clock too (still only up to
  14 minutes unless the Ring clock is a time zone). On the Devices page the
  ring's default reads "Same as the Machine clock". Nights already stored are
  not read again: import the ring's files or CSVs again to correct them.
- **If your CPAP keeps a fixed offset and your ring follows daylight saving**
  (for example a machine on UTC+10 and a ring on Sydney time), set the Ring
  clock to the ring's time zone on the Devices page. Otherwise its
  recordings sit an hour off the CPAP during daylight saving.
- **The CpapDash index is centred in its ring.** Since 8.4.0 the Dashboard's
  7-night score and last night's sat a few pixels low in their circles.

## 9.0.2

### Fixed
- **Pairing an AirSense 11 through a Mule & Miner says how it went.** The
  Devices page showed only that the command was sent, never the unit's
  answer, so a pairing that worked looked the same as one that did not. It
  now says when the machine is waiting for its code, when it paired, when it
  was cancelled, and why it was refused. The AirSense 11 line names the
  paired machine by its serial when the unit does not report a name, and a
  pairing the machine dropped now reads as dropped ("pair it again") instead
  of "Paired", with any other error the unit reports shown under it.

### Changed
- **The 32-bit Raspberry Pi build runs on its own.** It has its own workflow,
  "Raspberry Pi (32-bit)", that can be started by hand from the Actions tab
  on any branch to get the Pi zip without the rest of the pipeline. Releases
  build the Pi zip through the same file, unchanged.

## 9.0.1

### Fixed
- **Apple Health: a German phone's sleep stages are read.** Health Auto
  Export names each stage in the phone's language, and only the English
  names were known, so on a German iPhone "Kern", "Tief" and "Wach" were
  skipped and the night showed REM alone. They now map to core, deep and
  awake, and "Im Bett" and "Schlafend" to in bed and asleep. Send the nights
  again from Health Auto Export to fill them in.

### Changed
- **Docs: the Resvent iBreeze on the Sleep Bridge Lite arrives after the
  night.** The machine writes nothing to the card during therapy and writes
  the session once it ends. Shown on a real iBreeze 20A.

## 9.0.0

### Added
- **Remote: read this hms-cpap from anywhere with the CpapDash app.** A new
  switch in Settings, "Let my paired phones reach this install from anywhere",
  off by default. Turned on, hms-cpap connects out to CpapDash's relay with the
  hms-cpap token it already uses and gets its own address
  (`<name>.hms.cpapdash.com`), shown on the card. Nothing at home listens for
  the outside: hms-cpap opens the only connection. (SDD-100)
- **Pairing a phone happens at home.** The CpapDash app on the same network
  asks to pair; the card shows the phone's name and a 6-digit code with Confirm
  and Decline. A request lasts 5 minutes. Paired phones are listed with Remove,
  which disconnects that phone at once. Pairing is refused when it comes
  through the relay.
- **Encrypted from the phone to hms-cpap.** The app and hms-cpap encrypt
  everything between them (Noise IK); the relay passes along what it cannot
  read, and nothing is kept in the cloud. Turning the switch off disconnects
  every phone. Collection and this dashboard carry on either way.
- **The card says how the connection is:** connected with the address,
  connecting, no token, the token refused, linked to another CpapDash account,
  replaced by another copy of this install, or the relay's own words when the
  account has no Remote plan.
- **"This feature is not available yet"** when the relay does not answer, or
  while Remote is not open for the account yet; the switch is not offered then.
  An install already switched on asks again every hour and connects by itself
  once Remote opens.
- **Up to 3 hms-cpaps per CpapDash account.** A fourth is told so on the card,
  in the relay's words, and connects by itself once one is removed in the
  CpapDash app.

### Fixed
- **The Garmin card no longer changes the CPAP's clock.** The Devices page
  showed a "Machine clock" on the Garmin card that was really the CPAP's
  setting, so choosing a time zone there moved every CPAP night read after it.
  Garmin's times already carry their time zone, so its card has no clock now.
  (#79)
- **A night that came in over Bluetooth and again from the card lands at the
  same time.** Bluetooth named the night on the machine's own clock, while the
  card's copy was stored on this computer's clock when no Machine clock was
  set, so a machine not on this computer's daylight saving moved by an hour
  when its card was imported. Both are now read on one clock: the Machine
  clock setting; else the offset the machine itself reports (the AirSense 11's
  Summary, or the card's own file times seen on two nights); else this
  computer's. (#79)
- **Garmin, Apple Health and the watch's night use the Machine clock
  setting**, as the CPAP's nights do, so the watch lines up with therapy.
  (#79)

### Nights already stored
- Nights read before this version keep the times they were stored with.
  To correct them, set the machine's clock on its card on the Devices page,
  then use "Re-read my nights" there: it backs up the machine's rows and reads
  every archived night again on that clock.

## 8.4.3

### Fixed
- **The Apple Watch card works on the Home Assistant add-on.** Opened through
  Home Assistant, the card built its QR code and address on Home Assistant's
  own page address, which an iPhone cannot open, and the code was too long to
  make, so no code showed. The card now asks Home Assistant which port the web
  UI (8893) is published on and builds the iPhone's address on it. When 8893
  is not published (the add-on's default), the card says how to publish it in
  the add-on's Network settings instead of showing a code that cannot work.
  (#225)
- **A QR code that cannot be made is said on the card**, never an empty space,
  and the QR code route takes addresses up to 213 characters.

## 8.4.2

### Fixed
- **SleepHQ uploads keep working after the source is changed while hms-cpap
  runs.** Choosing a Sleep Bridge on the Devices page, or a new folder in
  Settings, moved the collector to the new folder at once, but the SleepHQ
  export kept looking in the folder from when hms-cpap started, so every night
  failed with "no files to export" until a restart. The export now reads the
  current settings, and the new folder is also passed on to the reports.
- **The PDF report's Oximetry Summary counts nights, as its chart and table
  do.** "Nights with O2 Data" counted recordings, so a night a Garmin
  recorded in two pieces (before and after midnight) counted twice, and the
  summary picked nights by a different date than the chart. It now uses the
  same nights as the chart and the per-night table: Average SpO2 is their
  mean, and ODI, heart rate and time below 90% are taken per night. (#216)

### Changed
- **CpapDash knows whether hms-cpap sends your nights to SleepHQ itself.** The
  health this install reports to CpapDash says whether its own SleepHQ upload
  is on. When it is, CpapDash does not send the same nights again; when it is
  off, CpapDash can send them for you. Nothing else about the settings leaves
  this computer.

## 8.4.1

### Changed
- **A night ends when the machine says so, not after an hour of quiet.** A
  ResMed writes STR.edf when the mask comes off. As soon as the STR's last
  mask-off is the end of the night's stored data, the night is over: its
  outcome is published, it is marked completed and its summary is written, on
  the card read that sees it. That used to wait for an hour with no growth.
  This is one rule for every card path: the Sleep Bridge, a mule, ez Share,
  FlashAir and a local folder.
- **A night the machine never ends is partial, not completed.** When an hour
  passes with no growth and no STR mask-off at the end of its data, the night
  is partial: its Garmin SpO2 is asked for and SleepHQ still gets it, but it
  is not published as a completed night. An STR that ends it later completes
  it then.
- **SleepHQ keeps its own 15 minutes.** A night is sent once its files have
  been quiet for `sleephq.quiet_minutes` (15), completed or partial, and no
  longer right after the night is announced.
- **A Sleep Bridge stops showing "Recording" when the machine ends the
  night,** not 15 minutes after its last write. The next write makes it
  recording again.

### Fixed
- **A DreamStation 2's Bluetooth night is no longer replaced by its card.**
  hms-cpap cannot decrypt a DreamStation 2 card, so the night the machine
  sends over Bluetooth is the one it decodes and shows. A card session read
  through OSCAR, or from a card that is not encrypted, over the same stretch
  used to delete that night and take its place. Now the Bluetooth night stays
  the night, and the card's files stay beside it in the card folder, where
  OSCAR and the backups still read them.
- **The PDF report's SpO2 chart agrees with its per-night table.** The chart
  read the oximetry by the CPAP session's date and the table by the sleep day,
  so a night could be shifted by one: a night with no oximetry showed the
  night before's reading, and a night with some had no point. The chart now
  plots the table's own per-night figures. (#216)
- `scripts/ingestion-paths.sh` printed `xargs: unterminated quote` because of
  an apostrophe in a group's description.

## 8.4.0

### Changed
- **The dashboard and the night page look like the CpapDash app.**
  - The CpapDash index is a ring (the 7-night average) with a smaller ring
    for last night, in the app's band colours.
  - Key Metrics are gauges: AHI and mask leak on their bands, usage filling
    toward the target, and the night's OAI, CAI, HI, RERA (and UAI) as small
    arcs in their event colours. Session is now "Session Status".
  - Sleep Events Breakdown draws one dot per event in rows by type, with the
    total under them and the event lengths on a 0 to 30 s strip. Pointing at
    or tapping a dot (or a tick on the strip) lights that event in both and
    names it: its type, when it began and how long it lasted.
  - Time in apnea is laid out as in the app ("1 h 4 min"), and a night whose
    events carry no lengths still shows its stored total.
  - The AI summary card is as tall as Therapy Insights beside it and scrolls
    inside; with no summary it shows the robot and the Regenerate button.
  - The night page shows AHI, duration and events as gauges; the events
    gauge is split by type, with the night's time in apnea under it.
- **The red "Nothing is being imported" banner shows on one line**, with a
  button to see it in full.
- **A night's menu on the Sessions page is no longer cut off** when the list
  is short; it opens below its button, or above it near the bottom.

### Added
- **An Apple Watch's night, beside the CPAP night.** An app on the iPhone
  (Health Auto Export) sends the watch's sleep stages, blood oxygen, heart
  rate and breathing rate to hms-cpap; nothing is fetched. Set it up on the
  Devices page: the new Apple Watch card makes a token and shows the address,
  the header and the app's settings. Off until then. (#208)
  - The night's page shows the sleep stages as a chart in colour with the
    time and share of each stage, the sleep efficiency and the deep and REM
    share, and the watch's readings with a breathing rate chart.
  - The dashboard gains "Last night from your watch" (three gauges, the
    readings and the stages) and two night-by-night charts.
  - A watch reads blood oxygen a handful of times a night, so its readings
    are labelled as spot readings and no ODI, desaturation count or time
    below 90% is ever worked out of them. A night that has a ring, Garmin or
    uploaded recording shows that instead.
  - A night that fills in late or arrives twice is handled: readings are kept
    once, and the night is built again when more arrive.
  - What the watch sends stays in the install. It is not sent on to CpapDash
    or SleepHQ. `PRIVACY.md` says what is read and what is skipped.
- **AirCurve 11 ASV (product code 39478) writes its STR from a Bluetooth
  summary.** Its STR layout is built in, from a header-only copy of the card's
  STR.edf an owner supplied. (#217)

### Fixed
- **A Bluetooth stream that drops and comes back no longer ends the night.**
  The machine lets the link go for a few seconds during therapy; that used to
  publish the night as finished (partial off, final metrics, the AI summary)
  while therapy went on. A Bluetooth night is now partial, in progress, until
  the machine's own Summary says it is over: one read after therapy ends, with
  the machine out of therapy, that carries the night. The night is finished
  then, at once. A mask put back on later makes it in progress again. (#214)
- **A Bluetooth night that went on after its recovery pull is pulled again.**
  The stored pages were pulled once, and the night was marked done even if
  that was 26 minutes in. The mark now records how far the night reached, and
  a night that grew past it is pulled again on the next summary read. With
  "split waveform at stream gaps" on, holes of 2 seconds or more are filled
  from the stored pages too, not only holes of a minute or more. A night whose
  stored pages could not be read to the end stays Partial, and in Bluetooth
  mode its menu on the Sessions page offers "Recover from the machine": the
  night is read again now if the machine answers, or the next time it does.
  (#212)
- **No more all-zero records at the end of Bluetooth PLD files.** A 2-second
  slot the machine sent nothing for was written as zero pressure, zero
  ventilation and so on. Such slots at the end are left out, and one inside a
  file is written as a no-data record, which readers skip. (#213)
- **Too few therapy days for the ML models no longer retries every minute.**
  It waits until there are enough days and says "waiting (27 / 30)" in
  Settings; any other failed training waits for the schedule. The training
  window (max training days) now works on SQLite and MySQL too. (#215)
- **PDF reports name the oximetry by what recorded it** (a Garmin, a ring, an
  uploaded file) instead of "O2 Ring" for everything, fill the per-night SpO2
  from the night's oximetry when the machine records none, and use it for
  "Avg SpO2" in that case. (#216)
- **The report's AHI standard deviation is real on SQLite and the same on
  every database.** SQLite had none and printed 0.0; PostgreSQL and MySQL used
  different formulas. It is now the sample standard deviation on all three,
  the one the assistant's statistics tool uses, and "N/A" when there is no
  spread to state (fewer than two nights). (#218)
- `GET /api/sessions/{date}/sleep_stages` answered only on PostgreSQL; it now
  answers on SQLite and MySQL too.

## 8.3.3

### Fixed
- **A page from an older build loads again instead of showing only the
  header.** Each update renames the web UI's script files. A page still
  running the previous build asked for a file that was gone, and the server
  answered the missing file with status 200 and a JSON body, which the
  browser took as the script and refused: the header showed and nothing else
  worked until a reload. Any browser could hit this on a tab left open
  across an update; on an iPhone it was frequent, because iOS (Safari, and
  Chrome there too) reopens a tab it had put to sleep from its own cache.
  The page itself is no longer stored by the browser (`Cache-Control:
  no-store`), a missing file is a real 404, and a page whose script still
  fails to load is loaded again, once.

## 8.3.2

### Fixed
- **Nothing automatic re-derives the whole history any more.** After every
  read of the machine's summary file, each night's daily summary was
  recomputed from its sessions. On a small computer with a long history
  (a Pi Zero 2 W, 328 nights) that took about a minute per cycle, and while
  it ran nothing else was stored: a Sleep Bridge's session appeared late and
  its mask-off close took 83 seconds. Now only the nights whose day changed
  in the summary file are recomputed (on the first read after a start, its
  two newest days are checked), and the same step takes milliseconds.
- **Every import recomputes only the nights it stored.** Card upload, the
  AirSense 11 Bluetooth import, DreamStation 2, the OSCAR reader, backfill
  and the prisma reparse each recomputed every night. MySQL and PostgreSQL
  had no one-night form at all: asking for one night recomputed all of them.
- **The summary file's days are saved only when they change.** All days on
  the first read after a start, then only days that are new or differ.
  An AirSense 11's Bluetooth-built days are therefore no longer overwritten
  by the card's on every cycle, only when that day changes.
- **Regenerate summary works with no LLM configured.** It failed with
  "LLM not enabled". It now writes the night again with the model on this
  computer.

A full recompute of every night is still there when asked for in Settings.

## 8.3.1

8.3.0 was not released by itself: this release carries it.

### Added
- **A Sleep Bridge is asked for its own log when a record is lost.** The
  moment a session file is found with a minute that was not captured,
  hms-cpap asks the bridge for its last 1,000 log lines, once, while the
  bridge still holds that minute. The answer is kept in the bridge's
  `batches` folder as `bridge-log-<time>.txt` (the newest five) and is part
  of the diagnostics file. The bridge's command list says hms-cpap asked,
  and why.
- **The log names the files a Sleep Bridge's rebuild is holding.** It said
  only how many. It now says which files, how many sectors each is missing
  and their size, whenever that list changes.

### Fixed
- **A Sleep Bridge's session closes at its mask-off on a computer in another
  time zone than the machine.** The close was left to the next read of
  "tonight's" folder, which is worked out from the computer's clock. On a
  computer five hours ahead of the machine (a container on UTC, a machine in
  the US) that was the wrong folder from the machine's 7 AM to its noon, and
  a session ending in those hours stayed open. The mask-off now closes the
  session itself.
- **One badly captured minute no longer stops a Sleep Bridge's night.** When
  a sector of a session file (the flow, the pressure or the oximetry) was not
  captured, or did not agree with the machine's own checksum, the whole file
  was held and stayed as it was at that moment: the flow charts ended there
  while the rest of the night went on. The file is now kept as one file under
  its own name, with that minute written as "no data" and everything after
  it in place, so the charts show a short break and carry on to the end of
  the night. A night already held this way is put right at the next start.
  The minutes left out are listed in the bridge's `cut.json` (which file,
  which records, how many seconds in), and that file is part of the
  diagnostics file. The marked minute is every sample at the signal's lowest
  value; a program that does not know the marker draws it as such.
- **A session file cut in pieces keeps its first piece.** When a closed file
  had damaged records and its first piece kept the file's name, that piece
  was removed right after it was written.

## 8.3.0

### Added
- **A Sleep Bridge's night is on the page as it is breathed.** Each minute
  the machine writes, the bridge's files are rebuilt and the session they
  belong to is stored within a second, where it waited for the next
  five-minute cycle. The dashboard is told at each of them and at the close,
  so the live night, its charts and the banner follow without a refresh.
- **The STR is rebuilt for a Sleep Bridge (ResMed).** A machine never rewrites
  its whole `STR.edf`, only the records that changed, so a bridge alone never
  saw the file whole and the day's summary and its mask-off were missing. The
  sectors the bridge captures are now laid over a whole copy of the file, and
  the result is kept only when every record's checksum agrees. The whole copy
  comes from a card read (the `.cpapcard` export), from an ez Share archive of
  the same machine, or from `str-base.edf` placed in the bridge's `batches`
  folder. A copy of another machine, or of another card of the same machine,
  is refused and the file stays held.

### Changed
- **A Sleep Bridge's card is read when the bridge says something, never on
  the clock.** The five-minute cycle no longer walks a bridge's rebuilt card:
  a step, a mask-off and the bridge's stream ending are what start a read.
  "Next burst cycle" is no longer printed for a bridge.
- **A Sleep Bridge's session closes at its mask-off.** The machine's own
  mask-off, read from the STR it writes, ends the session at that moment. No
  timer closes it.

### Fixed
- **A Sleep Bridge's evening test is no longer joined to the night after
  it.** Where one session ends was read from each file's modification time.
  On a bridge's rebuilt card that is when hms-cpap last wrote the file, not
  when the machine did, so a rewrite hours later (a restart, a card read)
  made a two-minute test at 5:45 PM and the night from 9:51 PM one session,
  starting at 5:45 PM. A bridge's file now ends where its own records end.
- **The live banner clears by itself.** When nothing was live, the page was
  answered with nothing at all and kept showing the last live night until it
  was refreshed.
- **A Sleep Bridge's files are placed again after a restart.** The card's
  layout, worked out from the first few writes, was kept as first answered
  even when later writes proved another. After a restart every file was then
  "unplaced" and nothing was complete. What is kept now follows what the
  writes prove.

## 8.2.1

### Changed
- **One night's summary is written at a time (the local sleep model).** The
  service's own summary, a one-shot `--local-model-night` and a second
  service on the same data folder each started their own, all at once. On a
  Raspberry Pi Zero 2 W one summary takes a minute and two at once took
  twenty minutes each. Whoever writes a summary now takes a lock in the data
  folder (`local-model.lock`); the next one waits its turn.
- **On a 32-bit Raspberry Pi, a card's backlog and a summary take turns.**
  Both take every core. The older nights still on the card are not started
  while a summary is being written (they wait for the next cycle), and a
  summary waits for a cycle that is reading them. Tonight's night is read
  either way.

### Fixed
- **An import no longer re-derives every night after each file.** Reading a
  card's nights (a first read, a backlog after the card was away) re-derived
  the daily summary of every stored night after each file it saved. On a
  small computer with a few hundred nights that was most of a minute of
  database writing per file: the import crawled, and meanwhile the CpapDash
  stream's record of what it had sent and the local sleep model's summary
  gave up with "database is locked", the summary lost after it was written.
  Only the night that changed is re-derived now.
- **The service comes up at once on a large database (SQLite).** Every start
  re-derived every night's daily summary before the web pages were served,
  as one database write. On a Raspberry Pi Zero 2 W with a few hundred nights
  that took most of a minute or more, with nothing answering and nothing
  else able to write. It was an upgrade step for installs older than 5.2.4
  and has not been needed since: every night is worked out as it is read. It
  no longer runs at start.
- **A slow database write is waited for (SQLite).** Another part of the
  service waits up to a minute for a write in progress, where it gave up
  after five seconds.
- **A Reparse no longer freezes the web pages (SQLite, #205).** The Reparse
  shared the web layer's database connection, so every page waited for its
  writes (a page read took 55 s during a one-night Reparse). It has its own
  connection now. Reported by @nathanzm.
- **The session summary in the log shows the machine's start (#200).** The
  summary a burst prints before publishing read the start back outside the
  parser's label frame, so it was moved by the host's zone (19:37:53 the day
  before for a 00:37:53 start on a host at UTC-5). It is now printed in the
  label frame, as the night's other times are (cpapdash-parser 12.10.1).
  Thanks to @nathanzm.
- **SleepHQ export from a local source (a Sleep Bridge's card, a mounted
  card) finds its files.** With an archive folder set, the export looked
  only there, where a local source's files never are: every night logged
  "no files to export" and retried forever. It reads the card's own folder.

### Added
- **Settings, Database: "Recompute every night's summary".** The step that
  ran at every start, for whoever wants it (an install upgraded from before
  5.2.4 whose old nights still show the machine's figures). It runs in the
  background between two syncs, one night at a time on SQLite, so pages and
  other writes carry on.

## 8.2.0

### Added
- **The dashboard opens in a window of the app's own (macOS and Windows).**
  Open Dashboard no longer sends you to the browser: the page opens in the
  desktop app's own window, drawn by the system's web view (WKWebView on
  macOS, Edge WebView2 on Windows). Back, Forward, Reload and "Open in
  browser" are on a small bar, and the window keeps its size and place. The
  browser is still used when the window cannot show the page, for example on
  a Windows PC without the WebView2 runtime.
- **CpapDash support can ask for a Sleep Bridge's diagnostics file, under the
  same setting as the log.** With "Let CpapDash support read this install's
  logs" on, support can also ask for the file the Devices page downloads for
  a bridge (which files a rebuild holds, the card layout, the bridge's state
  history). It never carries the therapy data, the log inside it is masked of
  your tokens and passwords, CpapDash keeps no copy, and each request is
  written to your own log. With the setting off the request is refused and no
  file is made.

### Fixed
- **A card night read late ends where its data ends (#198).** The burst
  that sees a card session's files stop closed it at the clock. A night read
  days after it ended (the card away, or its history read at install) got the
  read time as its end, up to days after its data; its length was right. It
  now closes at its start plus its stored length, as a local folder's night
  and a night closed by hand (#185) do. A session with no stored length still
  closes on the clock. Thanks to @nathanzm.

### Changed
- Windows builds use Qt 6.12 (the system web view needs it).

## 8.1.3

### Added
- **CpapDash support can read this install's log, with your leave.** A new
  setting under Settings, CpapDash: "Let CpapDash support read this
  install's logs". It is off unless you turn it on. When on, support can read
  the end of the log the Logs page shows and follow it while they look into a
  problem, over the connection hms-cpap already holds to CpapDash. Tokens and
  passwords are masked before a line is sent, CpapDash keeps no copy, and
  each request is written to your own log. Turn it off and a request is
  refused; a read that is running stops.
- **Devices shows where a Sleep Bridge is on your network.** Its IP address,
  and its Wi-Fi MAC address written the way a router lists it
  (AA:BB:CC:DD:EE:FF), for an address reservation or a firewall rule. The
  line a bridge writes to the log when it connects says the address too:
  `[sleepbridge] <serial> connected from <address>`.

### Changed
- The row labelled "Chip" on a Sleep Bridge's card is now "Wi-Fi MAC
  address". It is the same value, with colons.

## 8.1.2

### Fixed
- **A failed or dropped CpapDash connection no longer leaves a descriptor
  open, or writes into another file (Linux).** The CpapDash uploader and the
  OSCAR helper made an event loop for each connection and ended it
  afterwards. On Linux, ending one left a descriptor open and wrote 8 bytes
  to a descriptor number it had just closed. With CpapDash unreachable for
  long enough the process could run out of open files, and the 8 bytes could
  land in a file opened in the same instant: seen once in a Bluetooth
  night's stream file, where the night then kept only its first seconds.
  One loop now serves every connection for the life of the process.
  macOS and Windows were not affected.
- **Sleep Bridge: Devices no longer says "Card format: not known yet" over a
  working ResMed card.** The nights were read as ResMed all along; the line
  did not look at the learned card's brand or at the folder's own files, as
  the card source does. It now does both.
- **Sleep Bridge: the Recording badge goes when the machine stops.** An open
  Devices page reloads when something changes, and a night going quiet
  changed nothing, so the badge stayed until something else happened. The
  quiet night is now said, 15 minutes after the machine's last write.

## 8.1.1

### Fixed
- **A night's EVE rewritten after its session stopped is fetched, and the
  night settles (#191).** Since 7.7.0 a folder is done only when each copy
  carries the stamp the card lists, but a stopped session was looked at by
  its BRP, PLD and oximetry files alone. An EVE or CSL the machine wrote again
  afterwards (the morning's block) was never fetched: its events never
  arrived and the night was found again on every burst. Such a file is now
  downloaded once per stamp, as a repair, so the night stays closed. A folder
  already stuck settles after the update.
- **A card session with no length no longer deletes a Bluetooth night
  (#188).** An AirSense 11 card session whose end is at its start (a block
  the machine opened and closed at once, or a file with only its header yet)
  replaced every Bluetooth session it touched, and its row then made the
  importer drop that stretch. It now replaces nothing. One second of data
  still wins: a night that is growing is the card's.
- **A stretch regrouped into another session is stored once (#188).** Where
  two stretches of a night split depends on the files' modification stamps.
  When a later pass grouped two stretches as one session, the second kept
  its own row and was stored twice. That row is now removed when the session
  holding its files is saved.

### Changed
- The arm64 half of the Docker image is built on an ARM runner, not emulated.

## 8.1.0

### Added
- **A Sleep Bridge's diagnostics, as one file (#180).** A bridge states its
  own counters with its hello and every 30 s: what its capture lost and why,
  the blocks it decoded per write command, its uplink, its uptime. hms-cpap
  held only the latest. It now keeps each one as a line, with every
  disconnect and every rebuild that wrote files, for 7 days, with nothing to
  switch on. "Download diagnostics" under the bridge's logs on the Devices
  page (`GET /api/sleepbridge/<bridge>/diagnostics`) hands them over as a zip,
  with every stored batch as the sector addresses it carried and when it
  arrived, the receiver's own notes and the end of the hms-cpap log. The file
  carries no therapy data: counters, addresses, the card's id and file names.
  `?sectors=1` adds the batches themselves, which are the therapy data
  (docs/SLEEP_BRIDGE_LOCAL_STREAM.md, "Diagnostics").

### Fixed
- **Done closes a night at its data end, not at the moment it was pressed.**
  Marking a night done by hand, from the web page or over MQTT, stamped the
  clock as its `session_end`, so a night marked done in the morning ended at
  that moment. It now closes on the stored span (start + duration), as a
  settled night already does; a session with no stored duration still closes
  on the clock. (#185, thanks @ytwytw)
- **AirSense 11 Bluetooth: an oximetry segment is never left without its
  file.** The writer removed a segment's older `_SAD.edf` before writing its
  `_SA2.edf` replacement, so a write that failed lost the SpO2 and pulse data.
  The old file now goes only once the new one is written. (#186, thanks
  @ytwytw)
- **A night's summary is filed under that night, whenever it is written.**
  A night's LLM summary was filed under "now minus 12 hours", which is the
  night only the morning after. A card read in the afternoon (the night is
  announced an hour after it last grew), a night marked done after noon, or a
  regenerate over MQTT filed it under the next day: that day's row held the
  wrong night, and the night kept its older summary. Every caller now names
  the night of the session it summarizes. (#187, thanks @ytwytw)

## 8.0.0

### Added
- **A Resvent iBreeze card is read.** A new format, "Resvent iBreeze", for a
  card in a folder and for an uploaded card (a zip of the card): flow and
  pressure at 25 Hz, the machine's own pressure, leak, respiratory rate,
  tidal volume, minute ventilation, Ti and I:E per minute, SpO2 and pulse
  with an oximeter, the obstructive apneas the machine marks, its name and
  serial, and its settings (CPAP or APAP, pressures, ramp, humidifier, heated
  tube). The machine writes a session only when it ends, so a night appears
  after the mask comes off and nothing is live; a day folder is read again
  only when a file in it changed. A Sleep Bridge's folder holding an iBreeze
  card is recognised by its files. Measured on one iBreeze 20A, on short
  sessions in CPAP and APAP: a full night and the bi-level modes have not been
  through it (docs/REFERENCE.md, "Resvent iBreeze").

### Fixed
- **A Sleep Bridge no longer writes a `therapy.pdat` made of two versions of
  the file (#180).** A Löwenstein prisma 20A writes a whole new `therapy.pdat`
  and renames it over the old one. Where the new copy landed on sectors a card
  read held for the old copy, and the bridge had not captured the new ones, the
  rebuild filled them with the old copy's bytes and wrote the file as
  complete: a zip with no index. A card read's sector now counts only for the
  file it belonged to when the card was read, so such a file is held, and
  listed as held, until its own sectors arrive (Sleep Bridge component 0.5.1).
  Still open: the bridge records only the start of each long write a prisma
  20A makes, so its `therapy.pdat` stays held and its nights come in from a
  card read (`.cpapcard`) taken after the night, not live.
- **A `therapy.pdat` that will not open no longer empties the nights already
  read (#180).** A Löwenstein container that arrived torn was extracted over
  the working copy, so one bad file left nothing to read, and the same line
  was logged on every burst. It is now extracted beside the working copy and
  swapped in only once it opened; a container that will not open leaves the
  last good one in use and is not tried again until it changes. The log gives
  the reason (`cannot open ZIP: ... (failed finding central directory)`), and
  an entry that fails its check is left out while the rest is read.
- **An old folder that listed empty is not imported again on every burst
  (#179).** A folder in the card's index with no files in it is never done
  and is not listed again, so every burst logged `importing N folder(s) from
  their stored listing` for it, forever. A stored listing with no files is no
  longer imported; the folder is still listed again when there is a reason to.

## 7.8.4

### Fixed
- **ML Training's models are kept in the data folder.** With no Model
  directory set they went to `$HOME/.hms-cpap/models` whatever
  `HMS_CPAP_DATA_DIR` said, so the Docker image (data in `/config`) trained
  into the container's own layer and lost every model on a recreate or an
  update. They now go to `models` in the data folder; a Model directory set in
  Settings still wins.
- **Changing ML Training in Settings asks for a restart.** The training
  service is built once, at start, so switching it on had no effect until
  then and Train answered "Failed to start training" with no reason. Saving
  any ML Training setting now raises Restart now, as the other start-only
  settings do.
- **A Sleep Bridge card read uploaded before 7.7.0 is used again.** 7.7.0
  started recording where a card read falls in the bridge's stream, and set
  aside any read kept without that ("not used, re-upload the card read"), so
  updating from 7.6 or older left the rebuild without the card it was using.
  Such a read now applies first, ahead of the whole stream, as it did before.
- **No MQTT publish is dropped with "No more messages can be buffered".**
  The MQTT client buffered at most 100 publishes not yet written to the
  broker, even while connected, and refused the rest (`MQTT error [-12]`).
  The connect burst (Home Assistant discovery, the cleared live figures and
  the rest) is more than that, on every reconnect and Home Assistant restart,
  so some entities never got their config or value. hms-shared 1.9.2 raises
  the buffer to 10,000.

## 7.8.3

### Changed
- **The web UI updates when something changes, not on a timer.** Pages hear
  changes on one Server-Sent Events stream, `GET /api/live` (a new night, a
  session, the mask on or off, a device), and fetch only what changed. The
  periodic polls are gone. It works through Home Assistant ingress and any
  proxy that passes `text/event-stream` unbuffered.
- **A ResMed AirSense 10's mask-off is read from its STR.** The machine
  rewrites STR.edf at mask-off, with the day's last MaskOff equal to the
  BRP's end, so that rewrite now calls the mask-off, at the machine's MaskOff
  time, instead of waiting for BRP files to go quiet:
  - Sleep Bridge: the STR the machine writes every ~10 minutes during
    therapy no longer calls a mask-off mid-therapy when it arrives on its
    own. If the mask came off in a checkpoint's minute, the mask-off is
    called 90 s after the last BRP write.
  - ez Share and a local card: the mask-off comes one listing sooner, and
    the STR is read at mask-off, so the night's summary and the archive's
    STR.edf are current right away instead of an hour later.
  - An AirSense 11 keeps the rules it had until one is checked on the bench.
    Other machines are unchanged.

## 7.8.2

### Fixed
- **A night folder holding only a CSL and an EVE now settles** (#172). With
  no BRP, PLD or oximetry file it gives no session, so nothing fetched its
  files and every burst imported it again from its stored listing ("importing
  N folder(s) from their stored listing" never went down). Once its night is
  over, its CSL and EVE are fetched with the folder's other files, the
  folder is archived and it leaves the import. Seen on an ez Share; a card
  read in place was not affected.

### Changed
- README: an "Add to Home Assistant" button for the add-on repository, and
  the CpapDash integration in the Home Assistant feature line.

## 7.8.1

### Fixed
- **Force done no longer stops a night's missing files from being fetched**
  (#167). A night marked done was skipped before anything was read, so a
  night forced while files were still on the card stayed short of them. A
  forced night is now skipped only when it is whole and unchanged; when its
  files grow, the new data is stored, and the night stays done.
- **Windows: a card file dated near 1970 had its changes noticed.** Its
  modification time read as 0 on Windows, so only its size was compared.
  It is now read from the file's own UTC time.
- **No more hang on connecting to an MQTT broker when built against Paho C
  1.3.13**, the version Ubuntu 24.04 ships (hms-shared 1.9.1). The Docker
  image uses Debian's 1.3.14 and was not affected.

### Changed
- hms-shared 1.9.1.

## 7.8.0

### Added
- **The CpapDash integration for Home Assistant** (SDD-090). With the new
  [CpapDash integration](https://github.com/hms-homelab/cpapdash-homeassistant)
  installed, hms-cpap pushes each machine's nights, the night in progress and
  its controls straight to Home Assistant, with or without an MQTT broker.
  - Same entities as MQTT discovery, by the same unique ids, so a machine moved
    from MQTT to the integration keeps its entity ids and its history.
  - While the integration owns a machine, hms-cpap stops announcing it over
    MQTT. Settings locks the MQTT fields and says so, and Devices shows which
    Home Assistant owns it, with **Send over MQTT again** to take it back.
    Removing the integration gives the machines back to MQTT.
  - Found automatically: hms-cpap advertises `_cpapdash._tcp` on its web port.
  - `/health/details` reports the integration: connected, away, or off.
- **A Sleep Bridge remembers every card it has seen** (Sleep Bridge component
  0.4.0). Each card keeps its own image and card read, so moving a bridge
  between machines no longer mixes their cards. Devices lists the cards a
  bridge knows, each with **Forget**.
- **The empty Dashboard points at the hardware** that reads a machine
  automatically, with a link to cpapdash.com/hardware. All five languages.

### Changed
- hms-shared 1.9.0.
- `docker-compose.yml` pulls the image from `ghcr.io/hms-homelab/hms-cpap`,
  where it is published (it still named an older location).

## 7.5.6

### Added
- **Time in apnea on the dashboard**, as a gauge of the minutes spent in
  apnea split by type (obstructive, central, unclassified, clear airway), with
  the share of the night as a plain number under it.

### Fixed
- **Unclassified apneas are counted on the dashboard.** A ResMed night's bare
  "Apnea" events (common on an AirCurve ASV) are in the AHI but had no card in
  the events breakdown, so the counts fell short of it. They have their own
  card now, and Total Events includes them.

## 7.5.5

### Fixed
- **A night no longer stays Live for good when a block has no records**
  (#163). Since 7.5.1 imports split folders (#158), a short mask-on whose
  BRP files hold only their header is stored as its own 0-length session,
  and the settled-night sweep skipped every 0-length session. Such a block
  now closes at its own start, and nights an earlier version left Live close
  on the first sync after the update.
- **A Löwenstein prisma Line card is recognised from config.pcfg alone**, so
  a Sleep Bridge on a prisma20A is known as a prisma before its therapy.pdat
  has arrived.
- **A prisma Line card's files are read again when they change** (size and
  time), each reader in its own folder instead of one shared cache.
- **A clearer message while a prisma Line card waits for therapy.pdat**,
  instead of "no events/signals found".

### Added
- **The Löwenstein prisma20A is on the supported machines list.**


### Added
- **A Löwenstein prisma night is read as it is written** (SDD-086 P8, P10).
  Each run file keeps where the last read stopped, in a new table on SQLite,
  MySQL and PostgreSQL, and a run is parsed again on its first sight, when a
  minute completes, when a named event lands, or when its file starts over.
  A run already stored is no longer done, so the night in progress is no
  longer frozen at the size it had at the first look. Through a Sleep Bridge,
  the run's growth is the mask on, its new events go to the live MQTT topics,
  and each parse publishes the night as it stands. Checked against files
  built from the format, not yet against a machine's live night.
- **A prisma night closes on the machine's own stop write** (SDD-086 P9). The
  night completes, and its local summary and listeners run, when the machine
  writes `statistic.psstat` after the run, never on a timer; a run that grows
  after that is open again and the next stop completes it again. A card with
  no `statistic.psstat` is read as a copy, as before.
- **`--reparse` on a prisma card** (SDD-086 P15). A dry run lists the runs of
  the nights in the range, each parsed again beside what is stored; with
  `--apply` the nights' rows are written to `<data_dir>/backups/` first and
  the nights are stored again.

### Fixed
- **An AirCurve or AirSense day keeps only its active therapy's pressures**
  (SDD-086 P3, P4). A ResMed STR lists every therapy profile's settings on
  every day, and an AirSense 11's STR the ASV ones too, so an AirSense 11
  AutoSet day could be read as ASV and keep bi-level pressures it never ran,
  and an AirCurve night read over Bluetooth in ASV, ASVAuto, S/T or Timed kept
  every profile's bi-level pressures beside its own. Each day's pressures now
  come from the therapy it ran: on a card, its Mode read in the family the
  machine's own identity names (an AutoSet or CPAP keeps none); through a
  Mule & Miner, the therapy the machine's settings history names for that
  day. The STR.edf itself is unchanged, so OSCAR reads it as before.
- **A Sleep Bridge in a prisma is read as a prisma** (SDD-086 P12). Its folder
  is known by the card's files, so "Use this bridge" sets the Löwenstein
  format instead of ResMed, and the bridge card says "Löwenstein Prisma".
- **A prisma SMART max has its serial** (SDD-086 P11). It writes no
  `device.xml`; the 10-digit folder holding its nights is its serial (leading
  zeros kept), and `config.pscfg` goes with each run to the parser.
- **A prisma event whose meaning is open is never said live** (SDD-086 P13).
- **build_and_deploy.sh installs what is missing** (#161). One requirements
  list, checked before building; a plain run installs what is missing and
  stops only on a conflict, `--validate-deps` (or `--check`) only checks.
  Drogon 1.9.11 or later is used when installed, else upstream 1.9.14 is
  built into `~/.local/opt/hms-cpap-deps` (never Ubuntu's 1.8.7), and CMake
  loads jsoncpp once when Drogon already did.

## 7.5.4

### Added
- **A Löwenstein prisma night is read as it is written** (SDD-086 P8, P10).
  Each run file keeps where the last read stopped, in a new table on SQLite,
  MySQL and PostgreSQL, and a run is parsed again on its first sight, when a
  minute completes, when a named event lands, or when its file starts over.
  A run already stored is no longer done, so the night in progress is no
  longer frozen at the size it had at the first look. Through a Sleep Bridge,
  the run's growth is the mask on, its new events go to the live MQTT topics,
  and each parse publishes the night as it stands. Checked against files
  built from the format, not yet against a machine's live night.
- **A prisma night closes on the machine's own stop write** (SDD-086 P9). The
  night completes, and its local summary and listeners run, when the machine
  writes `statistic.psstat` after the run, never on a timer; a run that grows
  after that is open again and the next stop completes it again. A card with
  no `statistic.psstat` is read as a copy, as before.
- **`--reparse` on a prisma card** (SDD-086 P15). A dry run lists the runs of
  the nights in the range, each parsed again beside what is stored; with
  `--apply` the nights' rows are written to `<data_dir>/backups/` first and
  the nights are stored again.

### Fixed
- **An AirCurve or AirSense day keeps only its active therapy's pressures**
  (SDD-086 P3, P4). A ResMed STR lists every therapy profile's settings on
  every day, and an AirSense 11's STR the ASV ones too, so an AirSense 11
  AutoSet day could be read as ASV and keep bi-level pressures it never ran,
  and an AirCurve night read over Bluetooth in ASV, ASVAuto, S/T or Timed kept
  every profile's bi-level pressures beside its own. Each day's pressures now
  come from the therapy it ran: on a card, its Mode read in the family the
  machine's own identity names (an AutoSet or CPAP keeps none); through a
  Mule & Miner, the therapy the machine's settings history names for that
  day. The STR.edf itself is unchanged, so OSCAR reads it as before.
- **A Sleep Bridge in a prisma is read as a prisma** (SDD-086 P12). Its folder
  is known by the card's files, so "Use this bridge" sets the Löwenstein
  format instead of ResMed, and the bridge card says "Löwenstein Prisma".
- **A prisma SMART max has its serial** (SDD-086 P11). It writes no
  `device.xml`; the 10-digit folder holding its nights is its serial (leading
  zeros kept), and `config.pscfg` goes with each run to the parser.
- **A prisma event whose meaning is open is never said live** (SDD-086 P13).
- **build_and_deploy.sh installs what is missing** (#161). One requirements
  list, checked before building; a plain run installs what is missing and
  stops only on a conflict, `--validate-deps` (or `--check`) only checks.
  Drogon 1.9.11 or later is used when installed, else upstream 1.9.14 is
  built into `~/.local/opt/hms-cpap-deps` (never Ubuntu's 1.8.7), and CMake
  loads jsoncpp once when Drogon already did.

## 7.5.3

### Fixed
- **An STR.edf built from an AirSense 11's Bluetooth carries Ti and I:E
  ratio** (SDD-086 P1). The parser is pinned to 12.7.0, which reads the
  Summary's Ti and I:E ratio, so a day hms-cpap writes into the STR.edf of a
  machine read over Bluetooth (directly or through a Mule & Miner) has
  `Ti.50/95/Max` and `IERatio.50/95/Max` where the machine's STR layout has
  those signals, instead of -1, and OSCAR and a SleepHQ export show them. Days
  already written stay as they are.
- **A Löwenstein prisma night keeps every event the machine wrote** (SDD-086
  P2). RespEventIDs 330, 1230, 1240 and 1241, whose meaning is not known, were
  dropped; they are now stored with the night as "Other", with the id in the
  event's details, and never count toward the AHI or any other index.

## 7.5.2

### Fixed
- **Large uploads work in the macOS app opened from Finder** (#144). Drogon
  kept any request body over 64 KB (a card zip, an oximetry CSV) under
  `./uploads/tmp/` in the working directory, which is `/` for an app opened
  from Finder and is read-only: the app logged "Error 30 creating path
  ./uploads/tmp/00/" 256 times at start, and a body over 64 KB arrived empty.
  The folder is now `uploads/` in the data folder (`~/.hms-cpap/uploads`) on
  every platform, or the OS temp folder when that cannot be written. The Linux
  unit no longer leaves an `uploads/` folder in the home folder, nor Windows
  in the install folder.
- **An AirSense 11 pairing refused because the code came too late says so**
  (#144). The machine stops waiting about 45 seconds after it shows its code
  and then refuses even the right code with the same VerificationFailure
  (-11005) as a wrong one. A refusal after that window now says "the code came
  too late" instead of "refused the code", and every refusal logs how many
  seconds after the code appeared it was typed. The hint under the code field
  says 45 seconds.
- **build_and_deploy.sh says why the web UI did not build** (#161). It checks
  the tools first, and that Node.js is 20.19, 22.12 or later (Ubuntu 24.04's
  own nodejs is 18, which the web UI's Angular refuses), and prints the end of
  the failing step's log instead of only "no index.html". A failed step stops
  the script; before, a failed cmake or make went on. The README lists the
  Ubuntu 24.04 packages and how to get Node.js 22.

## 7.5.1

### Fixed
- **A split folder read from an ez Share or a FlashAir stores each of its
  nights** (#158, found and fixed by [nathanzm](https://github.com/nathanzm)).
  When a date folder holds more than one block (an afternoon nap and the night,
  for example), each block is parsed from its own staged copy. That copy was
  made before the block's files were downloaded, so it was empty, every parse
  failed ("No BRP.edf files found") and the night was never stored; every
  restart downloaded it again. The copy is now made when the block is parsed,
  after the download. A local folder was not affected.
- **A night whose files are already on disk is stored when only its CSL or EVE
  is fetched again.** Fetching a sidecar beside checkpoints already held used
  to count as a download, so the night was never handed to the parser. With
  this, the nights a card lost to the defect above are stored on the next run
  after the upgrade, with no reparse asked for.

## 7.5.0

### Added
- **An AirCurve read over Bluetooth knows its mode and settings.** The
  settings the machine sends (and a card's CurrentSettings.json) now give an
  AirCurve 11's Mode (S 4, VAuto 8) and its S and VAuto pressures, times,
  trigger and cycle, and an ASV's or ASVAuto's EPAP and pressure support,
  under the STR's own labels. Before, an AirCurve read over Bluetooth had Mode
  -1 and none of its bi-level settings. Only values matched against a real
  card are written; ASV's and ASVAuto's Mode stays unset until a card shows
  its code.
- **A Mule & Miner's settings history is read.** The settings file a Mule
  sends was kept but never parsed; each day built from Bluetooth now carries
  the settings in force when it ended, whichever source the machine applied
  last.

### Changed
- **An AirCurve day's pressures are its active therapy's** (parser 12.5.0).
  An AirCurve writes every therapy's profile on every day, so an S night
  showed VAuto's limits and a VAuto night S's fixed IPAP/EPAP. A day whose
  Mode a card has shown (AirCurve 11: 4 S, 8 VAuto; AirCurve 10: 6 VAuto)
  now carries its own therapy's pressures only.

## 7.4.2

### Fixed
- **Equipment and cleaning tasks added on the CpapDash website come down to
  hms-cpap.** The cloud sync skipped every profile, item and cleaning task
  that came back without a client_uuid, which is how a row made on the
  website arrived, so it never showed here. Such a row is now matched by its CpapDash id, kept under a uuid
  this install gives it, and that uuid goes back to CpapDash with the id on the
  next push. When CpapDash sends its own uuid for a row bound to the same id,
  the local row takes it, without counting as an edit.

## 7.4.1

### Fixed
- **A Devices card's buttons line up at every width (#152).** The
  destructive buttons (Forget the pairing and the like) get their own line after
  the everyday ones instead of sitting alone at the right of a second line,
  every button is the same width, a phone-width card puts two to a line
  without wrapping a label, and the destructive buttons have the same border
  and weight as the rest, still in red. Thanks
  [rccoleman](https://github.com/rccoleman).
- **`./hms_cpap` runs straight out of `hms-cpap-macos-arm64.zip`.** The
  zip stored the binary without its executable bit, so the README's "unzip,
  run" met "permission denied" until a `chmod +x`. The Raspberry Pi zip's
  `apply-update.sh` gets its executable bit back too.

## 7.4.0

### Added
- **`/health/details` says how every part of the install is, and each device
  it reads.** It lists the database (and its engine), the data folder's
  storage (free space), memory (resident size, and the limit when a container
  sets one), MQTT, the CpapDash stream, the source (what feeds it: kind,
  transport, format, the Sleep Bridge, Mule & Miner or Bluetooth reader behind
  it, and the machine's model and serial), the newest night here, and each
  device (Sleep Bridge, Mule & Miner, ez Share or FlashAir card, O2 Ring,
  AirSense 11 or DreamStation 2 over Bluetooth, Garmin) with whether it is
  present, since when, and its firmware. Each part is `ok`, `degraded`,
  `fail`, `off` or `unknown`, with a reason from a fixed list when it is not
  ok. Only what stops a night being stored can fail: the database not
  answering, the data folder not writable, or under 200 MB free. Under 2 GB or
  5% free, memory over 85% of a known limit, MQTT not connected, a card not
  answering or an always-on device away are degraded. It answers 200 when all
  is ok and 503 otherwise, so a monitor such as Uptime Kuma can raise on it.
  Tokens, passwords, file paths, addresses, host names and names you typed
  never appear in it.
- **CpapDash sees the install's health.** With "Send my nights to CpapDash"
  on, the stream carries the same health (by status only, no free space or
  memory figures) when it connects and once on each change, never on a
  timer. With the switch off, nothing of it goes. The switch's hint says so,
  in all five languages.
- **An AirSense 11's live figures in Home Assistant while it streams therapy
  (#147).** With "Send live figures to Home Assistant during therapy" on (in
  the AirSense 11's Bluetooth settings, needs MQTT), the leak, mask pressure,
  therapy and expiratory pressure, respiratory rate, tidal volume, minute
  ventilation, snore, flow limitation, and SpO2 and heart rate when the
  machine's oximeter sends them, appear as 11 sensors of the hms-cpap device
  on `cpap/<device_id>/realtime/as11/<name>`. A figure goes out at most every
  10 seconds and only when it moved, and never retained, so a Home Assistant
  restart does not replay a stale value into automations. The sensors read
  unavailable when therapy ends or when hms-cpap stops (through the broker's
  will on `cpap/<device_id>/status`). They are announced under the device id,
  so a device id change clears them, and again whenever Home Assistant comes
  online, like every other hms-cpap entity. Switching the option off removes
  them. Thanks [rccoleman](https://github.com/rccoleman).
- **The Dashboard shows an AirSense 11's live figures while it streams
  (#151).** A card of the same figures, from a new `GET /api/as11/live`,
  asked for every 2 seconds while the machine streams therapy and every 15
  seconds while it waits. It shows whenever the AirSense 11 is set up over
  this computer's Bluetooth, with or without the Home Assistant option. A
  figure that has not moved for 10 seconds is greyed out and says how long.
  The card also turns stale while its requests fail, not only on a reply
  that says so, and a request that fails while the machine streamed is
  tried again in 2 seconds. Thanks [rccoleman](https://github.com/rccoleman).

### Changed
- **`/health` keeps its shape and is still 200 whenever hms-cpap answers.**
  Its `status` now comes from the same health (`ok`, `degraded` or `fail`),
  and it gains `components` (each part's status), `started_at` and
  `uptime_s`. The updaters, the tray, the Home Assistant add-on's watchdog and
  the Docker health check read it as before. Neither route asks the database:
  both answer from memory, so a slow or stopped database no longer holds them
  up.

### Fixed
- **The 32-bit Raspberry Pi build says it is `linux-armhf`**, where it said
  `linux-x64`.
- **`hms-cpap-macos-arm64.zip` starts on a Mac without Homebrew.** The zip
  held the bare build, which loads jsoncpp, OpenSSL, libpq, mysql-client and
  a dozen more from Homebrew, so "unzip, run" stopped with "Library not
  loaded" on a Mac without them. Those libraries now ride in `lib/` beside
  `hms_cpap`, and the build fails if anything still loads from outside the
  folder. `HmsCpap.dmg` is unchanged and is still the download for most
  people.
- **The setup wizard's welcome says "your CPAP machine"**, not "your ResMed
  device", in all five languages: hms-cpap reads more than ResMed.
- **The README's install steps match the app.** The setup wizard has five
  steps, not four, and an AirSense 11 is paired from the Devices page, not
  from Settings.

## 7.3.5

### Added
- **A Linux x86_64 release download.** `hms-cpap-linux-x86_64.tar.gz` runs
  CpapDash natively on a 64-bit PC or server with Debian 13 (trixie), without
  Docker. It holds the service built the way the Docker image is built (the
  same patched Drogon), the web UI, the narrator model, a sample systemd unit
  for `/opt/hms-cpap` and the list of Debian packages it needs; the
  `README.txt` inside has the install lines. Every build installs and starts
  it on a clean Debian 13 before it ships. No earlier release had one: a
  64-bit Linux computer had the Docker image or a build by hand.

### Fixed
- **The test suite never talks to a real home broker.** The agent's tests
  built their MQTT clients on `localhost:1883`, so a run on a computer that
  is also the house's MQTT broker left test topics retained there. They now
  use the throwaway test broker like every other test, and skip without one.
  A new guard test fails on any test that names a local broker.

## 7.3.4

### Added
- **The session page's detail chart zooms to a drag (#145).** A mouse drag
  across the chart zooms to that part, as OSCAR's charts do, with a blue box
  while dragging; Shift and drag pans. Touch is unchanged (one finger pans,
  two pinch). Thanks [rccoleman](https://github.com/rccoleman).
- **The detail chart lists the night's figures (#140).** One line with the
  night's min, median, 95% and 99.5% under the chart, and a second line for
  the part in view once zoomed. They are taken from the values the chart
  draws, so they will not match OSCAR's full-resolution figures exactly; the
  ⓘ note says so. Flow has no line. Thanks
  [rccoleman](https://github.com/rccoleman).

### Fixed
- **An O2Ring over a Mule: one request at a time, and a failed download no
  longer breaks every later one (#135).** In `http` mode the collect
  endpoint's download and the regular live poll shared one connection to the
  Mule; a poll during a long download broke it, and every later request
  failed with `Failed initialization` until a restart. Requests now take
  turns, a failed request starts over on a fresh connection, collects run
  one at a time, and `POST /api/oximetry/collect` answers `502` with
  `ring_unreachable` or `download_failed` instead of `no_new_files` when the
  ring cannot be read. Direct Bluetooth was not affected. Reported by
  [szabolcs-kun](https://github.com/szabolcs-kun), fixed with
  [rccoleman](https://github.com/rccoleman) (#139).
- **force_complete closes a night that started after midnight (#136).** The
  night was closed under the date the session started instead of the card
  folder it is stored in, so it stayed `live`; the MQTT `force_complete`
  command did not close the night at all. Both close it under its card
  folder now, and the close holds through a reparse and a restart. Reported
  by [szabolcs-kun](https://github.com/szabolcs-kun).
- **Stream stamps that run a little early no longer cost a sample (#138).**
  An AirSense 11 stamps each second a few ms short of its samples; over an
  hour the sample grid got ahead of the stamps and a real sample was taken
  for a repeat and dropped, one to four times a night. A block's samples are
  skipped only when it repeats time already covered. Thanks
  [rccoleman](https://github.com/rccoleman).
- **AirSense 11 pairing failures now include the machine's own error code
  (#144).** "machine refused the code" now says which refusal, for example
  `(-11005 VerificationFailure)`.

## 7.3.3

### Added
- **An O2Ring-S whose clock has drifted is set to the current time (#129).**
  When a session opens and the ring's clock is more than 60 s from the time
  now on the Ring clock setting (Devices page), the ring is set to the time
  now. With "Same as this computer" or a fixed offset, a difference over 14
  minutes is left alone, since it may be a ring on another time zone; it is
  logged and shown on the ring's card on the Devices page with the advice to
  set a time zone. The ring is not changed while it is recording. On by
  default, as "Correct the ring's clock" in Settings (`o2ring.set_clock`),
  for direct Bluetooth. Thanks [rccoleman](https://github.com/rccoleman).
- **A Luna or a Sefam card in a Toshiba FlashAir (#134).** A FlashAir with a
  BMC / React Health Luna or a Sefam S.Box card is now read through a copy of
  the card, as over an ez Share, instead of looking for a ResMed DATALOG that
  is not there. Settings and the setup wizard ask what machine wrote the
  card. A Luna's growing file is appended over a FlashAir instead of fetched
  whole every burst. On a Sleep Bridge Lite, a folder holding a Sefam card is
  read as Sefam. These paths are not tested on a real machine yet.

### Fixed
- **Strict stream gaps: the threshold follows the sample interval (#131,
  follow-up to #125).** The strict split is now three quarters of the
  block's own sample interval, the same slack the sample placement uses, so
  a block exactly that late stays in the same file. Delays that each stay
  within it but add up past it now split the segment instead of filling a
  zero, also after a restart. Thanks [rccoleman](https://github.com/rccoleman).
- **A segment under a second writes no empty BRP (#132).** A BRP holds whole
  one-second records, so a piece of stream under a second wrote a 0-byte
  `_BRP.edf` and told the CpapDash uploader about it. Nothing is written or
  noted for it now; its PLD is still written. Thanks
  [rccoleman](https://github.com/rccoleman).

## 7.3.2

### Fixed
- **Mask ON and OFF from a card, and one night's summary per saved session
  (#124, fixes #122 and #123).** On a card, only the `_BRP.edf` file counts
  toward mask off: the `.crc` file beside it no longer resets the unchanged
  count, so the mask goes off when the therapy ends. A new session's first
  burst now says the mask is on (for the current night only). A saved
  session re-derives its own night's daily summary instead of every night's,
  so a save no longer gets slower as the history grows on SQLite; MySQL and
  PostgreSQL keep the full pass, and so does a save that removed a replaced
  Bluetooth copy. Thanks [nathanzm](https://github.com/nathanzm).
- **Strict stream gaps split where a sample is missed (#125).** With the
  strict stream gaps option on, an AirSense 11 night streamed over Bluetooth
  was cut into a new BRP/PLD file pair whenever a block arrived 1 ms or more
  late, and the machine's seconds wander a few ms either way, so the night
  ended up in hundreds of one-minute files. A block now starts a new
  segment only when it begins 30 ms or more after the previous one ended,
  the same dead band the sample placement uses; a block a whole sample
  (40 ms) late still splits. The default 60-second joining is unchanged.
  Thanks [rccoleman](https://github.com/rccoleman).
- **A card's settled night is closed, and a done folder's night is not
  Partial (#128, fixes #127).** The sweep that closes settled open nights
  now also closes ez Share and FlashAir nights, at their own data's end, so
  they no longer stay Live. A folder with every EDF stored that closed once
  has its ledger row completed, so its night no longer reads Partial.
  Thanks [nathanzm](https://github.com/nathanzm).

### Thank you
hms-cpap 7.x was shaped by the people who use it. A special thank you to:
- **[rccoleman](https://github.com/rccoleman)**, for the O2 ring and Home Assistant work, the AirSense 11 stream timing fixes and much more across ten pull requests.
- **[nathanzm](https://github.com/nathanzm)**, for finding and fixing the card mask-off, the SQLite summary cost and the nights stuck Live or Partial.
- **[djbill99-hue](https://github.com/djbill99-hue)**, for the strict AirSense 11 stream gap option and the Home Assistant collector proposal.
- **[TLaren](https://github.com/TLaren)**, for the two-machine AirSense 11 Bluetooth report.

## 7.3.1

### Fixed
- **A reparse no longer deletes the night before, and a missing night is
  imported again (#126).** A night that starts after midnight is stored
  under the card folder its files are in (the card's folders run noon to
  noon), not under the date it started on. A reparse deletes only the
  sessions of the night it re-reads, so a night stored the old way is kept.
  A night missing from the database whose folder was already done is listed
  and fetched again on the next history catch-up, instead of yielding
  nothing. On start, paths stored the old way are put under the folder their
  files are in (paths only, nothing is moved or deleted), so the SleepHQ
  export finds those nights' files again. Thanks @nathanzm.

## 7.3.0

### Added
- **Forget this machine, for a Mule & Miner's AirSense 11 (#108).** On the
  Devices page, a Mule & Miner in local mode now shows which AirSense 11 it
  is paired with, and a "Forget this machine" action with the usual inline
  confirm. The unit lets go of the machine and the pairing's keys, so a
  different AirSense 11 can be paired (under More). It needs firmware 6.0.3
  on both the mule and the miner; an older unit is told to update first.
  The local socket takes it as `as11_forget` (`keys`, default true); see
  docs/MULE_LOCAL_STREAM.md.

## 7.2.1

### Fixed
- **An AirSense 11 night over Bluetooth fills the live sensors (#119, #115).**
  Live therapy, Live event count, Live AHI and Live last event now get their
  values on a Bluetooth night, as they do from a Mule & Miner, and the live
  AHI counts over the hours the night's blocks cover: one event no longer
  reads 12.0/h all night. The four sensors are announced on every install
  with MQTT on, and Live therapy starts off rather than unknown; a machine
  found already streaming after a restart is stated as on. Thanks @rccoleman.
- **The ring's night reaches Home Assistant when its file lands (#118).**
  The ring's average SpO2, heart rate, ODI and desaturation count were
  published only at the end of the nightly summary, under the summary's own
  day, which could be a day off the ring's night or run before the ring's
  file was stored, so Home Assistant kept the previous night's figures. The
  figures now go out as each ring file read over Bluetooth is stored, under
  the ring's own night. Thanks @rccoleman.
- **The sessions list reads only the ring's own recordings** for each night's
  SpO2 and heart rate, as every other oximetry reader does (#116 follow-up).

## 7.2.0

### Added
- **The O2 Ring's night ODI and desaturation count go to Home Assistant
  (#114).** The ring's summary now publishes `oximetry/odi` (one decimal) and
  `oximetry/desat_count`, discovered as O2Ring odi and O2Ring desat_count.
  The count is the night's stored count, not the ODI times the session's
  length: the ODI is per hour of valid samples, so with the finger off part
  of the night that product overstated it (7 desaturations published as 11).
  Thanks @rccoleman.
- **Home Assistant shows our sensors rounded (#113).** MQTT discovery
  suggests a display precision for each sensor (1 decimal for pressure, flow,
  % and breaths/min; 0 for SpO2, mL, bpm and counts; 2 for an AHI), and a
  unitless number gets a state class so Home Assistant formats it at all. The
  published states are unchanged, and a precision set on an entity in Home
  Assistant still wins. It applies when the entities are re-added (reload the
  MQTT integration). Thanks @rccoleman.
- **The sessions list carries each night's SpO2 and heart rate from the ring,
  for every night (#116).** The Sessions page showed them for only the newest
  seven nights. The list now reads the ring's figures for every night (the
  machine's own figure wins when it has one), on SQLite, MySQL and
  PostgreSQL, and shows "Loading..." instead of "Sessions (0)" until the list
  arrives. Thanks @rccoleman.

### Fixed
- **AirSense 11 stream: a few ms of timing wander no longer drops a sample
  and invents a zero (#112).** When a streamed block sat half a sample off
  its place, the writer dropped a sample from one block and inserted a zero
  in the next, for minutes at a time, so per-minute pressure minima read 0
  and OSCAR drew false drops. A block within three quarters of a sample of
  its place is now laid there; a real gap is handled as before. Thanks
  @rccoleman.

## 7.1.2

### Fixed
- **The CpapDash stream sends your machine's card and nothing else.** With
  the stream on, 7.1.1 walked the archive folder as a card root even when the
  source was a local folder, and sent every file at its root. An archive
  holding a 190 MB `Archive.zip` ran a 2 GB Home Assistant box out of memory
  (the add-on was killed twice), and a previous machine's files lying there
  (a Luna's) went to CpapDash as the current machine's. Now:
  - Only the configured source's card is read: the archive for ez Share and
    FlashAir, the local folder for a local source, never both. The Bluetooth,
    Sleep Bridge and oximetry folders are unchanged. A folder no longer
    configured (after a source switch) is not read either.
  - Only the files of that card's layout are sent: for ResMed `STR.edf`,
    `Identification.*`, `journal.jnl`, `SETTINGS/` and `DATALOG/<date>/`; for
    a DreamStation `P-SERIES/`; for a Luna its own `<serial>.NNN`, `.EVT`,
    `.IDX`, `.LOG` and `.USR`. A zip, a note or another machine's files beside
    the card are never read or sent.
  - Every file is sent in pieces of at most 64 KB, its md5 worked out as it
    goes, so a file of any size never sits in memory whole.

### Fixed
- **AirSense 11 over Bluetooth uses only your own machine.** With
  `airsense11_ble.address` blank (the default), the Bluetooth loop connected
  to any ResMed machine advertising. A neighbour's machine in range was
  connected to every 30 seconds, each time refusing the pairing, and the
  owner's nights were not streamed. Now:
  - After a pairing, the machine's address is saved in
    `airsense11_ble.address`, and its serial in the new
    `airsense11_ble.paired_serial` after its first session. Only that machine
    is connected to from then on. On an install paired before 7.1.1, the
    first machine that opens a session with the pairing is saved (said once
    in the log). An address set by hand is never replaced.
  - Another ResMed machine in range is named once in the log and never
    connected to. One that refuses the pairing is passed over for the rest of
    the run instead of being asked again every 30 seconds.
  - When the saved machine itself no longer knows the pairing, it is said
    once ("pair it again from the Devices page"), the status and Settings
    show it, and the machine is not asked again until it is paired again.
    Removing the pairing keeps the saved machine, so pairing again goes to
    it.
  - Settings, AirSense 11 over Bluetooth, shows the paired machine (serial
    and address), a lost pairing, and other ResMed machines seen nearby
    ("only yours is used"), with **Pair a different machine** (an inline
    confirm; `DELETE /api/airsense11/ble/machine`), in the five UI languages.
    `GET /api/airsense11/ble/status` carries `paired_machine`,
    `pairing_lost` and `others_nearby`.
  - Saving Settings no longer sends the address back, so a page opened
    before the machine was saved cannot blank it.
  Closes #108 (thanks @TLaren).

## 7.1.1

### Fixed
- **AirSense 11 over Bluetooth uses only your own machine.** With
  `airsense11_ble.address` blank (the default), the Bluetooth loop connected
  to any ResMed machine advertising. A neighbour's machine in range was
  connected to every 30 seconds, each time refusing the pairing, and the
  owner's nights were not streamed. Now:
  - After a pairing, the machine's address is saved in
    `airsense11_ble.address`, and its serial in the new
    `airsense11_ble.paired_serial` after its first session. Only that machine
    is connected to from then on. On an install paired before 7.1.1, the
    first machine that opens a session with the pairing is saved (said once
    in the log). An address set by hand is never replaced.
  - Another ResMed machine in range is named once in the log and never
    connected to. One that refuses the pairing is passed over for the rest of
    the run instead of being asked again every 30 seconds.
  - When the saved machine itself no longer knows the pairing, it is said
    once ("pair it again from the Devices page"), the status and Settings
    show it, and the machine is not asked again until it is paired again.
    Removing the pairing keeps the saved machine, so pairing again goes to
    it.
  - Settings, AirSense 11 over Bluetooth, shows the paired machine (serial
    and address), a lost pairing, and other ResMed machines seen nearby
    ("only yours is used"), with **Pair a different machine** (an inline
    confirm; `DELETE /api/airsense11/ble/machine`), in the five UI languages.
    `GET /api/airsense11/ble/status` carries `paired_machine`,
    `pairing_lost` and `others_nearby`.
  - Saving Settings no longer sends the address back, so a page opened
    before the machine was saved cannot blank it.
  Closes #108 (thanks @TLaren).

## 7.1.0

The full list is in [hms-cpap's CHANGELOG](https://github.com/hms-homelab/hms-cpap/blob/master/CHANGELOG.md#710---2026-11-22). The parts that matter in the add-on:

### Added
- **Compliance and Clinician reports**, as CpapDash's, from the add-on's own database: the compliance check against a rule you set (remembered between reports) and the clinician pages with the statistics, the monthly page and the settings changes.
- **A night with only myAir's daily figures, or only the card's daily summary, gets its summary**, written by the local sleep model's checked template or your configured AI, and marked as summary only.
- **An encrypted DreamStation 2 card can be uploaded** when the OSCAR helper on a home PC is paired: it is read through that OSCAR.
- **Settings: "Split the waveform at stream gaps"** for AirSense 11 Bluetooth streams (off by default; thanks @djbill99-hue).

### Changed
- "Regenerate AI summary" always writes a new text.

### Fixed
- A DreamStation 2 night read through OSCAR is dated on the machine's clock, and the central apnea index counts clear airway apneas.
- A refused upload leaves nothing behind.
- The session page's metric cards are one size (thanks @rccoleman).

## 7.0.2

### Fixed
- **Report charts are drawn in the add-on.** The image now carries gnuplot and the fonts the charts use, so a generated report has its charts with no manual install that a restart or update would remove. Thanks to Robert for the report.

### Changed
- Settings shows how many sleep models are loaded (thanks @rccoleman).

## 7.0.1

### Changed
- **The local sleep model comes with the add-on and is on by default.** Each night's summary is written inside Home Assistant with no network and no download. An install that switched it off in Settings stays off.
- **Every night gets its summary**, not only a bridge's: card uploads, re-reads, Bluetooth nights and nights read through a Mule & Miner. A night is summarized again only when its data changed.

## 7.0.0

The full list is in [hms-cpap's CHANGELOG](https://github.com/hms-homelab/hms-cpap/blob/master/CHANGELOG.md#700---2026-11-21). The parts that matter in the add-on:

### Added
- **Each machine is read on its own clock** (#79). Each machine's card on the Devices page has a Machine clock: same as this computer, a fixed offset, or a named time zone, and "Re-read my nights" reads the archived nights again on it. A night across a daylight saving change keeps every minute.
- **A DreamStation 2 card is read by an OSCAR helper on a home PC.** The add-on cannot run OSCAR itself; a Windows, macOS or Linux PC at home with OSCAR 2.1.1 reads the card for it, and the Devices page shows the helper.
- **The local sleep model**: each night's summary written inside Home Assistant, with no network, checked against the night's own numbers (off by default; Settings, Local Sleep Model).
- **Garmin SpO2 as an oximetry source**, next to the O2 Ring, and every recording says where it came from (#76).
- **An AirSense 11 night the stream missed is filled from the machine's stored pages** (#61, #62).
- **Usage target** in Settings (4 hours by default) for the dashboard's usage goal.

### Fixed
- **A Mule & Miner that reads a card can be switched back to the CpapDash cloud** from the Devices page (#100).
- **An SD card import no longer reopens finished nights** (#85).
- **A DreamStation 2 over Bluetooth reads its events** (#99; through a Mule & Miner, use miner firmware 6.0.2 or newer).
- **DreamStation 2 Bluetooth on Linux** finds the machine's one characteristic for both write and notify (#87).
- **An AirCurve ASV's target ventilation** is kept from Bluetooth. Reported and tested by Jason.

## 6.4.6

### Fixed
- **Pairing a DreamStation 2 over Bluetooth on Linux and the Home Assistant
  add-on no longer times out** (#83). hms-cpap asked BlueZ to pair with a call
  that held the same connection BlueZ uses to deliver the six-digit code, so
  the code reached the page only after the machine had given up. The pairing
  request now leaves that connection free: the code reaches the page within a
  couple of seconds, and the log says how long it took. Confirm on the
  DreamStation within about 30 seconds of the code appearing.

## 6.4.5

### Added
- **ez Share cards on firmware 4.4.0 are read without a directory listing**
  (#53, thanks to Darafei Praliaskouski). These cards answer a folder listing
  with their welcome page. After two such answers in a row, hms-cpap finds a
  ResMed card's nights from STR.edf and the files' FAT short names, checks
  each file by its EDF record count (bytes 236-243) or its `.crc`, and fetches
  in small ranges that resume after a stall. It tries the listing again every
  few refreshes and goes back to normal when the card lists. ResMed only, shown
  on an AirSense 11, not through a Mule & Miner. Known costs on this card are
  listed in SDD-076.

### Fixed
- **AI summaries use the prompt file set in Settings** (#77). The summary
  generator read only `LLM_PROMPT_FILE`, once at startup, so a path set in
  Settings, or a prompt saved in the Settings editor, was never used. The
  editor and the generator now use the same file (the Settings path, then
  `LLM_PROMPT_FILE`, then `llm_prompt.txt` in the data folder), read at every
  summary, so an edit takes effect with no restart. The log names the prompt
  each summary used, and the editor reports a failed save instead of "saved".
- **A Sleep Bridge install's first nights no longer close as partial.** An
  install reading a bridge's card folder told CpapDash its source was an ez
  Share card until the bridge's first rebuild, so CpapDash closed those first
  nights by the card rule and marked them incomplete. The bridge's folder now
  says bridge from the first connection.

## 6.4.4

### Added
- **Record an AirSense 11 night for support** (SDD-071). A new switch in
  Settings, under AirSense 11 over Bluetooth, saves everything the machine
  sends during each night to a file under
  `<data folder>/as11/<serial>/capture/`, one line per message, to send with
  that night's SD card folder. Off by default; nights are read the same with
  it on. The night's stream also asks for the ASV fields (target ventilation,
  I:E ratio, backup rate, intervals) and asks again without them if the
  machine refuses. Nothing is recorded during pairing, and a connection that
  never streamed leaves no file. Settings shows the last file and its size.
- **A fresh install's dashboard says what to do next.** With no night yet the
  dashboard was a heading and a disabled "Regenerate AI summary" button. It
  now shows the CpapDash robot, "No nights yet", and two buttons: Upload a
  card, and Open Settings to choose how hms-cpap reads the machine. In all
  five languages.

## 6.4.3

### Fixed
- **A restart from Settings no longer freezes hms-cpap** (Linux, macOS,
  Docker). After an in-place restart the new image wrote its log into a pipe
  nobody read, and stopped once the pipe filled. The log tee is stopped
  before the restart and opens nothing the new image inherits.
- **A restart from Settings on Windows leaves hms-cpap running.** The new
  process started while the old one still held the web port, refused to
  start, and left nothing running (every version since 5.2.0). It now waits
  for the old process to end before it checks or opens the port.
- **AI summaries name every apnea type and the counts add up** (#78). A night
  of 3 hypopneas and 3 unclassified apneas reached the model as "Total
  events: 6 (obstructive=0, central=0, hypopnea=3, RERA=0)" and came back as
  six hypopneas. The daily and the weekly/monthly summaries now list the
  events counted in the AHI by type (obstructive, central, clear airway,
  unclassified, hypopnea), then the other recorded events, which together
  make the total; and tell the model to report each type only under its own
  label. The weekly and monthly figures carry the unclassified apneas on
  every database.
- **A regenerated summary describes its own night.** It took the newest
  night's ResMed daily summary and today's O2 Ring figures; it now takes the
  night it is for.
- **A card with no identification file is still named.** The machine's
  serial is read from its EDF headers, so its files are no longer held back
  for want of a serial.

## 6.4.2

### Fixed
- **SleepHQ: the O2 Ring night goes up as an O2 Ring, and a refusal is a
  failure** (#66). SleepHQ refused every ring CSV ("We couldn't find any
  CPAP machine data in this upload") while the log said "exported". The
  ring's import now names SleepHQ's O2 Ring device (69184); the card's
  import names none, as before. The CSV goes up under its own name, not its
  temp file's, and is named after the team's own ring when SleepHQ already
  knows one (`O2Ring <serial>_<stamp>.csv`). After the upload, SleepHQ's
  verdict is read back for up to three minutes: a refused import is logged
  as a FAILED oximetry export with SleepHQ's reason.
- **An AirSense 11 that BlueZ holds a stale object for recovers without a
  host reboot** (#67). The machine was found ("already known") and every
  connect ended "services not resolved in time" until the host rebooted:
  another scanner on the adapter (Home Assistant) kept the cached object
  looking live, so it was reused forever. Now each failed link with the
  machine in sight is counted, and only failures move it on: after two in a
  row the cached object is forgotten (RemoveDevice) and the machine is found
  again by a fresh advert under its own name; if the next attempt fails too,
  the Bluetooth adapter is powered off and on once, and the machine is found
  again. Never while a night streams or an O2 Ring transfer runs in
  hms-cpap; other devices linked on the adapter are named in the log before
  the reset. A link that comes up ends the streak. Nothing here runs on a
  timer, and a machine out of range, a radio that is off or no adapter never
  escalate.
- **Forget the pairing also drops BlueZ's object for the machine**, not only
  the saved keys.

### Added
- **"Bluetooth adapter not recovering"** on the Devices page, distinct from
  "Not connected", when the forget and the adapter reset did not bring the
  link back (`bluetooth_stuck` in the AirSense 11 status).
- **Reset Bluetooth** on the Devices page (`POST /api/airsense11/ble/reset`):
  forgets the machine's BlueZ object and power-cycles the adapter now. It
  answers 409 while a night streams, a pairing is open, or an O2 Ring
  transfer is in progress, with a `reason` code (`streaming`,
  `pairing_open`, `o2ring_transfer`) that the page shows in its own
  language.

## 6.4.1

### Fixed
- **Send my nights to CpapDash: a burst that did not read a file to the end
  no longer ends a round.** When the ez Share stopped sending a file part way
  (or a file was set aside after failing), the burst still told CpapDash it
  had read the card, so CpapDash could judge a night from a copy shorter than
  the card's. Such a burst now ends no round, and the log says which session
  was not read to the end. The next burst that reads the file to the end ends
  its round as before.

## 6.4.0

### Added
- **Send my nights to CpapDash.** A new switch in Settings,
  CpapDash Cloud, off by default, that uses the same long-term token as the
  equipment sync. When it is on, hms-cpap sends every card file it holds to
  your CpapDash account over one WebSocket, `wss://api.cpapdash.com/socket/v1/hms`,
  and nowhere else. CpapDash lists the install as a device named "HMS-CPAP",
  which you can rename or make your default.
  - Every source sends: the ez Share card's bursts, a Sleep Bridge's rebuilt
    files and an AirSense 11 or AirCurve 11 read over Bluetooth. A file is
    sent after it is on disk; collecting never waits on CpapDash, so the local
    night carries on as before when CpapDash cannot be reached.
  - A growing BRP or PLD goes from where the last send stopped; EVE, CSL, STR
    and the other files go whole.
  - What CpapDash has acknowledged is kept in a new `cpapdash_sent` table on
    SQLite, MySQL and PostgreSQL, so a reconnect or a restart resumes where it
    stopped. Turning the switch off or on clears it, and the next switch-on
    sends every night again; CpapDash keeps one copy of each.
  - Settings shows the stream's state, what was acknowledged, and why it
    stopped: a revoked or regenerated token closes the connection, and the
    server's own reason is shown.
  - `GET /api/cpapdash/stream` reports the same state.

### Changed
- **Settings, CpapDash Cloud:** each checkbox sits before its label.

## 6.3.1

### Fixed
- **"Regenerate AI summary" says when no summary was written** (#74). The
  server answers `status: "failed"` when it will not write one, for example on
  a night that has only myAir data and no detailed session, but the dashboard
  said "Summary queued" anyway and nothing ever appeared. It now says no
  summary was written for that night, with the reason when the reply gives one.

### Changed
- **The dashboard leaves out a card it has no data for.** A card with nothing
  for the night or the source being viewed is no longer drawn as a frame of
  zeros, dashes or empty chart axes. On a myAir-only install that removes the
  key metrics that read "AHI 0.00 Excellent" for a night with no CPAP data,
  the "Not enough data" insight and the empty 30-day charts. A recorded zero,
  such as a night with no central apneas, still shows. The remaining cards
  close up so the layout has no gaps.

## Unreleased

### Fixed
- **myAir stays on when the password is cleared after signing in.** Once
  myAir is connected the add-on keeps a revocable token and tells you to clear
  `myair_password`, but the next start saw the empty password before reading
  that token and turned myAir off. It is now turned off only when there is
  neither a password nor a saved sign-in.

## 6.3.0

### Restored
- **Settings: the CpapDash Cloud section**, which 6.2.1 removed by mistake
  (SDD-066 withdrawn). Equipment, supplies and cleaning schedules sync with
  your CpapDash account again, through the same `cpapdash` block in
  `config.json` and `POST /api/equipment/cloud-sync`.

### Added
- **A token that does not expire** (platform SDD-057). Create it at
  cpapdash.com, Settings, hms-cpap, and paste it in Settings, CpapDash Cloud.
  It keeps syncing until you revoke or regenerate it there; the old 24-hour
  login token is no longer needed. The sync now calls
  `/equipment/v1/hms/sync` and `/equipment/v1/hms/cleaning/sync`, the routes
  that take this token.

## 6.2.3

### Added
- **`hms_cpap --as11-spool-probe <data_dir> <YYYY-MM-DD> [spool...]`**: a
  bench probe for an AirSense 11 over Bluetooth. It uses the data dir's
  pairing, pulls each named spool on its own link, saves it as
  `<data_dir>/spool-probe/<name>.bin` and prints one `### SPOOL` line per
  spool. It reads the first page of each spool only.

## 6.2.2

### Fixed
- **A card session ends at its BRP's end, never on a timer** (SDD-068). The
  live mask went off after 135 s without growth, so a slow card or a dropped
  ezShare link ended the session mid night. Now the mask goes off only when
  two bursts in a row list the BRP at its end with the same size and stamp.
  A BRP still being downloaded, or a card that cannot be reached, leaves the
  mask as it is. A BRP that is only a header does not turn it on. After a
  reconnect, the changes are published in the order they happened.

## 6.2.1

### Removed
- **Settings: the CpapDash Cloud section** (SDD-066). It only mirrored
  equipment and cleaning, never therapy nights, and its token could not be
  created. Your equipment and cleaning schedules keep working locally. Gone
  with it: the same group in the desktop configurator, the
  `/api/equipment/cloud-sync` route and the `cpapdash` block in
  `config.json`. An existing `config.json` that still has the block loads
  as before and drops it, token included, at the next save.


A BMC / React Health Luna charts its flow and pressure, live while the night
is written, and so does a Philips DreamStation card whose files are plain.
hms-cpap reads a Philips DreamStation 2 over Bluetooth after the
night, from this computer's own Bluetooth or through a Mule & Miner, and the
setup wizard opens on the Sleep Bridge.

### Added
- **Philips DreamStation 2 over this computer's Bluetooth.** Turn it on in
  Settings, DreamStation 2 over Bluetooth, then pair it from the Devices page.
  The machine shows a six-digit code and so does the page (macOS shows it in
  a window of its own): check they match and confirm on both, with the
  blower off. The DreamStation keeps one Bluetooth pairing, so pairing
  hms-cpap replaces DreamMapper on that machine. After each night the
  session's summary and events are read (Bluetooth carries no waveform) and
  imported like any other night. Linux, macOS and Windows; not in a build
  without Bluetooth.
- **When the DreamStation 2 is read is your choice**, in Settings: once a day
  at a time you pick (11:00 by default), or only when you press Read now. In
  both, a night's end reported by another source here (a Sleep Bridge, a Mule
  & Miner, the AirSense 11 over Bluetooth, the O2 ring) also starts a read.
  Nothing is read while a mask is on.
- **Nights from a day you pick.** The first read of a used machine imports
  only from the day of pairing, or a day you set on the Devices page; older
  sessions (a previous owner's) are skipped and never kept.
- **A DreamStation 2 through a Mule & Miner.** A Mule & Miner whose miner
  reads a DreamStation 2 over Bluetooth now shows it on its Devices card: a
  DreamStation 2 switch beside the AirSense 11 and O2 ring switches, pairing
  with the machine's code shown on the page, Read now, Forget the pairing,
  the last read and the import day. Its nights are imported the same way, on
  the same Settings choice. It needs Mule & Miner firmware with DreamStation
  2 support.
- **A card tree for OSCAR from a Mule & Miner's DreamStation 2.** Beside the
  nights, each read keeps the machine's files as the machine itself writes
  them to its card, in a card's layout, under the data folder's
  `ds2card/<serial>/P-SERIES/`. OSCAR 2.1.1 imports that folder like a card.
- **Sleep Bridge in the setup wizard.** The source step of the web wizard and
  of the desktop app's first-run wizard offers the CpapDash Sleep Bridge,
  first and selected. It needs nothing set up: the step says which address
  and port to point the bridge at.
- **A BMC / React Health Luna charts its flow and pressure.** Each minute of a
  Luna night now has its flow (your breathing, leak taken out, as for a
  ResMed), the pressure the machine measured, tidal volume, minute
  ventilation, Ti, Te and I:E. The scales were measured against the machine's
  own screen. The measured pressure is called Pressure, not the mask's: the
  card does not say where it is sensed.
- **A Philips DreamStation card with plain files, charted live.** Card
  format "Philips Respironics" in Settings reads a DreamStation card whose
  files are not encrypted, from a folder (a card reader, a card shared on the
  network, a folder a Mule & Miner fills) or through an ez Share or a Mule &
  Miner in proxy mode. While a session is being recorded the machine writes
  flow only, so the night shows live its flow, breathing rate, I:E, tidal
  volume and minute ventilation, and the pressure chart says "Pressure
  arrives when the session ends". When it ends, the session closes at once
  and the pressure the machine delivered (a 2-minute average) and its events
  appear.
- **A Luna night reads live while it is written.** A Luna session that grows
  while hms-cpap watches its folder (a Sleep Bridge Lite rebuilding the card)
  is shown as live, and the night page refreshes as for a ResMed. It closes
  on its own data five minutes after it stops growing.

### Fixed
- **A minute with no reading is stored empty, not as 0.** A Luna night drew
  flat lines at 0 for flow and pressure. A minute the machine did not
  measure is now empty on SQLite, MySQL and PostgreSQL, so the chart leaves
  a gap and the night's averages skip it.
- **No empty chart tiles.** A channel the machine does not record (a Luna has
  no flow limitation, snore index or mask pressure) no longer gets a tile.
- **A session saved again as it grows takes its new end.** A Luna session
  kept the end it had when first saved while its duration grew.
- **Every Luna night already stored is read again once.** After an update,
  each session on the card is read once more, not only the newest, so a
  night stored before this release gets its flow and pressure in place of
  the flat zeros, and its true end.
- **A minute saved again takes its new readings.** A growing session's last
  minute was stored as it stood when first saved, part of a minute, and kept
  that way. On PostgreSQL, a session that named one minute twice could not be
  saved at all.
- **A Bluetooth-only AirSense 11 no longer shows "Nothing is being
  imported"** (Fixes #59). With AirSense 11 over Bluetooth on and no local
  folder set, every page said no local folder was configured, while the
  nights were being imported. An empty folder with Bluetooth on is now a
  Bluetooth-only setup: no banner, nothing logged as an error. A folder that
  is set is still checked, and a folder changed in Settings is now seen by
  that check without a restart.

### Notes
- **A DreamStation 2 card is charted only when its files are plain.** A
  DreamStation 2 encrypts the files on its card, and hms-cpap does not
  decrypt them: a card read through a Sleep Bridge Lite, an ez Share or a
  Mule & Miner as the machine wrote it is reported as encrypted, and nothing
  is stored from it. Bluetooth gives a session only once it has ended, with
  its summary and events and no flow or pressure.
- The README's machine table now says a Luna G3 is live through a Sleep
  Bridge Lite, and after the night over an ez Share: both have carried real
  Luna nights into hms-cpap.
- A DreamStation card with plain files was tested on synthetic cards built
  from the format; no real card of that kind has been read yet, so the table
  says "Not tested yet" for it.
- DreamStation 2 nights read over Bluetooth are not sent to SleepHQ yet.
- Pairing a DreamStation 2 with this computer's Bluetooth has been tested
  against a simulated machine only, on all three systems; pairing with a real
  machine is not proven yet. The Mule & Miner path was checked against reads
  a real unit made from a real DreamStation 2.

## 6.2.0

A BMC / React Health Luna charts its flow and pressure, live while the night
is written, and so does a Philips DreamStation card whose files are plain.
hms-cpap reads a Philips DreamStation 2 over Bluetooth after the
night, from this computer's own Bluetooth or through a Mule & Miner, and the
setup wizard opens on the Sleep Bridge.

### Added
- **Philips DreamStation 2 over this computer's Bluetooth.** Turn it on in
  Settings, DreamStation 2 over Bluetooth, then pair it from the Devices page.
  The machine shows a six-digit code and so does the page (macOS shows it in
  a window of its own): check they match and confirm on both, with the
  blower off. The DreamStation keeps one Bluetooth pairing, so pairing
  hms-cpap replaces DreamMapper on that machine. After each night the
  session's summary and events are read (Bluetooth carries no waveform) and
  imported like any other night. Linux, macOS and Windows; not in a build
  without Bluetooth.
- **When the DreamStation 2 is read is your choice**, in Settings: once a day
  at a time you pick (11:00 by default), or only when you press Read now. In
  both, a night's end reported by another source here (a Sleep Bridge, a Mule
  & Miner, the AirSense 11 over Bluetooth, the O2 ring) also starts a read.
  Nothing is read while a mask is on.
- **Nights from a day you pick.** The first read of a used machine imports
  only from the day of pairing, or a day you set on the Devices page; older
  sessions (a previous owner's) are skipped and never kept.
- **A DreamStation 2 through a Mule & Miner.** A Mule & Miner whose miner
  reads a DreamStation 2 over Bluetooth now shows it on its Devices card: a
  DreamStation 2 switch beside the AirSense 11 and O2 ring switches, pairing
  with the machine's code shown on the page, Read now, Forget the pairing,
  the last read and the import day. Its nights are imported the same way, on
  the same Settings choice. It needs Mule & Miner firmware with DreamStation
  2 support.
- **A card tree for OSCAR from a Mule & Miner's DreamStation 2.** Beside the
  nights, each read keeps the machine's files as the machine itself writes
  them to its card, in a card's layout, under the data folder's
  `ds2card/<serial>/P-SERIES/`. OSCAR 2.1.1 imports that folder like a card.
- **Sleep Bridge in the setup wizard.** The source step of the web wizard and
  of the desktop app's first-run wizard offers the CpapDash Sleep Bridge,
  first and selected. It needs nothing set up: the step says which address
  and port to point the bridge at.
- **A BMC / React Health Luna charts its flow and pressure.** Each minute of a
  Luna night now has its flow (your breathing, leak taken out, as for a
  ResMed), the pressure the machine measured, tidal volume, minute
  ventilation, Ti, Te and I:E. The scales were measured against the machine's
  own screen. The measured pressure is called Pressure, not the mask's: the
  card does not say where it is sensed.
- **A Philips DreamStation card with plain files, charted live.** Card
  format "Philips Respironics" in Settings reads a DreamStation card whose
  files are not encrypted, from a folder (a card reader, a card shared on the
  network, a folder a Mule & Miner fills) or through an ez Share or a Mule &
  Miner in proxy mode. While a session is being recorded the machine writes
  flow only, so the night shows live its flow, breathing rate, I:E, tidal
  volume and minute ventilation, and the pressure chart says "Pressure
  arrives when the session ends". When it ends, the session closes at once
  and the pressure the machine delivered (a 2-minute average) and its events
  appear.
- **A Luna night reads live while it is written.** A Luna session that grows
  while hms-cpap watches its folder (a Sleep Bridge Lite rebuilding the card)
  is shown as live, and the night page refreshes as for a ResMed. It closes
  on its own data five minutes after it stops growing.

### Fixed
- **A minute with no reading is stored empty, not as 0.** A Luna night drew
  flat lines at 0 for flow and pressure. A minute the machine did not
  measure is now empty on SQLite, MySQL and PostgreSQL, so the chart leaves
  a gap and the night's averages skip it.
- **No empty chart tiles.** A channel the machine does not record (a Luna has
  no flow limitation, snore index or mask pressure) no longer gets a tile.
- **A session saved again as it grows takes its new end.** A Luna session
  kept the end it had when first saved while its duration grew.
- **Every Luna night already stored is read again once.** After an update,
  each session on the card is read once more, not only the newest, so a
  night stored before this release gets its flow and pressure in place of
  the flat zeros, and its true end.
- **A minute saved again takes its new readings.** A growing session's last
  minute was stored as it stood when first saved, part of a minute, and kept
  that way. On PostgreSQL, a session that named one minute twice could not be
  saved at all.
- **A Bluetooth-only AirSense 11 no longer shows "Nothing is being
  imported"** (Fixes #59). With AirSense 11 over Bluetooth on and no local
  folder set, every page said no local folder was configured, while the
  nights were being imported. An empty folder with Bluetooth on is now a
  Bluetooth-only setup: no banner, nothing logged as an error. A folder that
  is set is still checked, and a folder changed in Settings is now seen by
  that check without a restart.

### Notes
- **A DreamStation 2 card is charted only when its files are plain.** A
  DreamStation 2 encrypts the files on its card, and hms-cpap does not
  decrypt them: a card read through a Sleep Bridge Lite, an ez Share or a
  Mule & Miner as the machine wrote it is reported as encrypted, and nothing
  is stored from it. Bluetooth gives a session only once it has ended, with
  its summary and events and no flow or pressure.
- The README's machine table now says a Luna G3 is live through a Sleep
  Bridge Lite, and after the night over an ez Share: both have carried real
  Luna nights into hms-cpap.
- A DreamStation card with plain files was tested on synthetic cards built
  from the format; no real card of that kind has been read yet, so the table
  says "Not tested yet" for it.
- DreamStation 2 nights read over Bluetooth are not sent to SleepHQ yet.
- Pairing a DreamStation 2 with this computer's Bluetooth has been tested
  against a simulated machine only, on all three systems; pairing with a real
  machine is not proven yet. The Mule & Miner path was checked against reads
  a real unit made from a real DreamStation 2.

## 6.1.1

The end of a streamed night reaches Home Assistant in a minute or two instead
of an hour, the Mask sensor no longer flips off on a slow link, the session
page charts the pressure the machine delivered, and every data source has its
picture.

### Added
- **Pictures of the data sources.** Each card on the Devices page shows the
  device it is about (Mule & Miner, Sleep Bridge Lite, O2 ring, ez Share card,
  FlashAir card, AirSense 11) in place of the small icon, and the set-up
  wizard's source step and the Settings source picker show the device beside
  each choice. The pictures are on a transparent background with a soft
  violet glow, made for the dark theme.

### Fixed
- **Session end on MQTT for a streamed night** (Fixes #57).
  `session_active` and `session_status` only changed to `OFF` and `completed`
  when the whole night was announced, an hour after its files stopped
  growing, while the web page showed the session done right away. With a
  source that streams the night (Sleep Bridge Lite, Mule & Miner, AirSense 11
  over Bluetooth), they now change on the first check after the mask comes
  off and the files stop, usually within a minute or two. A night read from a
  card over WiFi or from a folder keeps the hour, which is how ResMed decides
  a night is over, so a mask back on within it is the same night.
- **AirSense 11 and AirCurve 11 over this computer's Bluetooth:
  `session_active` follows the night** (#50). The night was published only
  when its stream ended, with its start and its end at the same moment, so
  `session_active` read `OFF` all night. It now goes `ON` (`in_progress`)
  when the stream starts and `OFF` (`completed`) when it ends.
- **The Sleep Bridge's Mask sensor no longer goes off when the link stalls.**
  The "five minutes with no therapy" fallback fired when a weak WiFi link held
  back part of the night, and the mask came back on seconds later when the
  backlog arrived. The fallback now needs the bridge to be delivering data that
  has no therapy in it. A bridge gone completely silent is waited on for 15
  minutes. If the same session grows again after an off, the mask goes back on
  and the night's counts are kept.
- **Time zone in Docker.** The image now includes the time zone data, so
  `TZ` works. Without it a container ran on UTC: a night that started at 1 AM
  was stored and published as 1 AM UTC. Set `TZ` on the container (the compose
  file and the README show how). The startup log prints the zone in use and
  says so when it is UTC. The Home Assistant add-on needs nothing: it gets Home
  Assistant's own time zone.
- **The session page's pressure chart shows the pressure the machine
  delivered** (Fixes #56). 6.1.0 moved the dashboard and the trend to the
  delivered pressure; the session page still plotted the pressure measured at
  the mask, which with EPR drops on every breath out, so a minimum of 7 with
  EPR 3 sat around 5. The chart is now Therapy Pressure, with the mask's
  pressure as its own dashed line and a legend naming both. Compare Nights
  shows Therapy Pressure and Mask Pressure as two charts. A night imported
  before 5.2.8 has no delivered pressure and shows the mask's, titled Mask
  Pressure. Existing nights show the new chart on the first load after the
  update.
- **Windows: a summary request for a very long range returned no nights.**
  A request reaching back before 1970 (36500 days, for example) failed on
  Windows. The range now stops at 1970.

### Changed
- **The dashboard's "Refresh Summary" button is now "Regenerate AI
  summary"** (#50). It only writes the latest night's AI summary again, and
  its tooltip now says it does not fetch new data from the machine.

### Documentation
- **"Therapy active over MQTT"** in the README (#58): the Mask entity is the
  real-time signal for whether therapy is running, with its MQTT topics, a Home
  Assistant automation example, and how it differs from `session_active`.

## 6.1.0

Direct Bluetooth works on macOS and Windows, not only on Linux, every device
has its own card on a new Devices page, and the dashboard shows the pressure
the machine delivered.

### Added
- **Direct Bluetooth on macOS, Windows and Linux.** The AirSense 11 and the
  O2 ring are read over this computer's own Bluetooth on macOS and on
  Windows 10 and 11, not only on Linux. The macOS and Windows downloads are
  built with it. Every connect starts from a fresh scan that finds the device
  by its advert. `hms_cpap --ble-scan [seconds]` lists what is advertising and
  never connects. On Windows, use the Bluetooth adapter maker's own driver:
  with Windows' generic driver some adapters (a Realtek combo, for one) find
  the device but never connect to it.
- **The computer stays awake while a night streams over Bluetooth**, and only
  then: it may idle-sleep again once the night ends or the link drops.
- **Windows switches its Bluetooth radio on** when it is off, and Settings
  says why when Windows refuses. macOS gives an app no way to do this, so
  Settings still tells you to switch it on there.
- **AirSense 11 settings over Bluetooth.** The machine's settings are kept on
  the first connect, and each day read over Bluetooth carries that day's
  mode, EPR and pressures, the same as a card's day.
- **Mask on and off in Home Assistant.** A "Mask" binary sensor is announced
  for every source: a Sleep Bridge, a Mule & Miner, an AirSense 11 over
  Bluetooth, and an ez Share, FlashAir or local folder (there about two
  minutes late, since the card only shows it once the file stops growing).
  The change carries when it happened and when it was seen.
- **Devices page.** Every device this hms-cpap reads or talks to on one page,
  one card each (Mule & Miner, Sleep Bridge Lite, an O2 ring, an ez Share or
  FlashAir card, an AirSense 11 over Bluetooth), with when it was last seen,
  its firmware, its own commands and the progress of an update. A command or
  update that could cost tonight's recording asks first while the machine
  records. Devices can be renamed, forgotten, or switched back to the
  CpapDash cloud.

### Changed
- **Therapy pressure shows the pressure the machine delivered, not the
  mask's** (#56). With EPR the mask pressure drops on every breath out, so a
  minimum of 7 with EPR 3 showed about 5. The dashboard's Therapy Pressure
  panel, the 30-day trend, the PDF report, the insights and the AI summary
  now use the machine's delivered pressure. The mask median stays as its own
  card. An existing install fills its history on the first start after the
  upgrade.
- **Live MQTT topics for the Sleep Bridge**: `realtime/event`'s source is now
  `sleep_bridge` (was `sleepbridge`), and `realtime/live_events` counts since
  the mask went on (was since start). The live MQTT client's id ends in
  `_live`.
- The CpapDash parser is updated to 2026.8.6.

### Fixed
- **The Mule & Miner update check finds new firmware again.** The file it
  read was no longer published, so the Devices page never saw a new version
  and only an upload from a file could update a unit. It now asks CpapDash
  for that unit's latest released firmware, using the pairing code printed on
  the unit, and checks every image before sending it.
- **Home Assistant names an AirSense 11 read over Bluetooth** by its model,
  not "ResMed ?".
- **An O2 ring read directly does one thing at a time.** A file pull from the
  web page while the live reading ran could lose the file.
- **Bluetooth on Linux outside Docker** finds the adapter: it looked on the
  wrong bus whenever a desktop or SSH session was open.
- **Phone layout.** The top menu wraps onto more rows instead of hiding
  pages off the side, and the "Nothing is being imported" banner wraps, so no
  page scrolls sideways on a phone.
- **Löwenstein event times and durations were ten times too long** (#54).
  A prisma card's event file counts in tenths of a second; it was read as
  seconds, so every event on the Events page lasted ten times its length and
  sat ten times further into the night, often past its end. Counts and the
  AHI were right. The fix is in cpapdash-parser. A night already imported
  keeps its old times, because an upload skips nights it already has: Remove
  night on the Sessions page, then upload the card again.
- **The session page's AHI for a night of several sessions counted every
  event** (#54): flow limitation, snore, RERA and large leak included. It now
  counts apneas and hypopneas, as the sessions list and the dashboard do.
- **The Upload page says what became of the zip** (#55). Since the import
  moved to the background worker it said "Imported 0 night(s)" for every zip,
  good or bad, and a refusal only reached the log. It now waits for this
  upload's own result and shows the nights found, or the reason it was
  refused.
- **A zip made by Windows PowerShell's `Compress-Archive` is read** (#55). It
  writes `\` between folders, which Linux and macOS took as part of one long
  file name, so the card's folders never appeared. A zip entry that would land
  outside the upload folder (`..`, an absolute path or a drive) is now skipped.

### Build
- The Windows build pins vcpkg to one commit and keys its package cache on
  that commit and the compiler, so a new runner image no longer forces a full
  rebuild of every dependency.

## Unreleased

### Fixed
- **Choosing SQLite drops a database server saved before.** Since 6.0.4 only
  the server typed into the options was cleared; one already saved in the
  add-on's configuration stayed, and CpapDash opened that server instead of the
  SQLite file, refusing to start when it was gone.

## 6.0.6

A Sleep Bridge streams into hms-cpap on macOS and Windows, not only on Linux,
a card learned on a computer comes in one file, and Settings sends a Sleep
Bridge back to the CpapDash cloud.

### Fixed
- **The Sleep Bridge receiver is in the macOS and Windows builds.** Since
  6.0.0 only the Linux builds (Docker, the add-on, the Linux zips) carried the
  Sleep Bridge component, so the DMG, the Windows installer and the macOS and
  Windows zips refused every bridge ("not in this build"). The component is
  now built for macOS (arm64 and x86_64) and Windows x64 and linked into every
  release build. Its licence ships beside the binary on every platform.

### Added
- **A `.cpapcard` file carries a learned card into hms-cpap** (SDD-061): the
  card's layout and its nights in one upload, so a bridge on that card is
  understood from its first write. A layout that does not match its card is
  refused and the nights are still imported.
- **Settings: send a Sleep Bridge back to the CpapDash cloud.** One button
  per bridge streaming here; the bridge tests the cloud before it moves.

## 6.0.5

A BMC / React Health Luna card is read over an ez Share, or through a Mule and
Miner in local mode, not only from a folder (SDD-060).

### Fixed
- **A Luna's card is read over an ez Share.** A Luna runs an ez Share in its
  slot, which hms-cpap did not offer: BMC was a local folder only. Each burst
  now copies the card's root files into `<archive>/bmc` and reads that copy as
  it reads a local card. A raw file that grew is appended once its last 4 KB
  still match, otherwise taken whole. A session shows once the mask comes off:
  the ez Share does not see the card change while the Luna is recording.
- **A file is judged by its size and its card stamp.** The copy's manifest
  keeps both, since an ez Share lists sizes in whole KB and misses a change
  under a KB.
- **Settings offers BMC / React Health Luna under ez Share**, and the setup
  wizard asks which machine sits behind an ez Share or a Mule and Miner instead
  of assuming ResMed.

## 6.0.4

Bluetooth works in the add-on (hms-homelab/hms-cpap#50), and the log page
follows the end and loads the past as you scroll, with the idea from
@rccoleman (hms-homelab/hms-cpap#49).

### Added
- **Port 8894 is published for the Sleep Bridge stream.** A Sleep Bridge set
  to "My hms-cpap" streams its card to the add-on on 8894. Only the stream is
  served on that port, never the web UI or the API, and 8893 stays as it was.
  Clear the port in the Network panel if no Sleep Bridge points here.

### Changed
- **The Logs page opens at the latest line** and follows it while you are at
  the bottom; if you scroll up to read, it leaves you where you are
  (hms-homelab/hms-cpap#49, thanks @rccoleman). Auto-refresh stays off until
  you turn it on.
- **A refresh asks only for what is new.** `GET /api/logs` takes a byte cursor:
  `after` (with `file_id`) answers the lines written since an earlier answer's
  `end`, and `before` answers the page that ends at an earlier answer's
  `start`. Every answer now carries `start`, `end`, `file_id` and `at_start`.
  Neither form reads the log from its beginning, so a 10,000-line view no
  longer refetches 10,000 lines every five seconds. A rotated log is noticed
  (`rotated`) and the page starts over at its end. A line still being written
  is held back until it is complete. A call with `lines` alone answers as
  before.
- **Scrolling to the top loads the lines before**, keeping your place. The
  line count you pick is the size of the first load and of each older page.
  The page holds up to 20,000 lines and lets the far end go past that.

### Fixed
- **Bluetooth works in the add-on** (hms-homelab/hms-cpap#50, thanks
  @TLaren). The add-on now asks
  the Supervisor for the host's D-Bus (`host_dbus: true`), where Home
  Assistant OS runs BlueZ. Without it every Bluetooth call failed with
  "Failed to open bus", so an AirSense 11 or AirCurve 11 could not be paired
  and an O2 Ring could not be read directly, whatever adapter the host had.
  DOCS.md gains a Bluetooth section, with the note that pairing replaces the
  myAir app's link to the machine.
- **Switching the database option to SQLite now means SQLite.** The server
  fields a previous choice had saved stayed in the configuration beside the
  new type, and CpapDash, seeing a host, kept opening the server (with port
  0) and never the file. They are cleared when the option says sqlite.
- **What CpapDash keeps beside its config now survives a restart.** The
  service's data directory pointed at the image's /config, which in the
  add-on is a throwaway volume the Supervisor replaces whenever it recreates
  the container. Supply events, uploads and the Sleep Bridge stream's banked
  batches now live in the add-on's own /data with the configuration.

## 6.0.3

Three more steps toward an AirSense 11 night read over Bluetooth that OSCAR
reads like the card's, all from @rccoleman.

### Fixed
- **The Bluetooth STR.edf carries the machine's settings** (#47). The machine
  is asked for its settings with the Summary and they are kept as
  `SETTINGS/CurrentSettings.json` (a newer copy replaces an older one, never
  the other way round). Each day with usage from the day they were applied
  gets `Mode` and the `S.*` fields, where they were `-1`, so OSCAR knows the
  night's pressure mode and shows its pressure charts. Settings with no usable
  applied date are skipped rather than dated 1970.
- **The rebuilt night's files carry the card's checksums, model ids and header
  text** (#46). BRP, PLD and the oximetry file end each record with a `Crc16`,
  every file carries the card's header checksums, the recording field names
  the model (`MID`/`VID`), the oximetry file is `_SA2.edf` with `Pulse.1s` and
  `SpO2.1s` as the card's, and `Identification.crc` sits beside
  `Identification.json`.
- **An O2 Ring file pulled over Bluetooth is kept raw** (#48) in the archive's
  `DATALOG`, beside the readings stored from it, so the original file is there
  to import again.

## 6.0.2

### Fixed
- **An AirSense 11 night rebuilt from Bluetooth is scaled as the card's files
  are** (#45, thanks @rccoleman). The BRP, PLD and SAD files spread every
  channel over the whole int16 range, so a reader that takes `raw * gain` with
  no offset read each value half a range low: a respiratory rate of 16 bpm came
  out as -14 and OSCAR dropped it as out of range. Each channel now has the
  card's own range with physical zero at digital zero. Flow is written in L/s
  as on the card; it was in L/min, which the reader multiplies by 60, so a
  Bluetooth night's flow was stored 60 times too large. Nights already imported
  keep the old flow until they are imported again.

## 6.0.1

### Fixed
- **A chunk lost from a ranged ez Share read no longer lands in the file.** A
  reply can finish normally with a chunk missing from the middle, and the next
  read used to resume past the hole, leaving the wrong data behind it. A reply
  shorter than its `Content-Range` is now put back and asked for again. A
  transfer cut by the link is not, and keeps what landed. A range that starts
  anywhere but where it was asked is put back too, and a reply longer than its
  `Content-Range` (a file still being written) keeps the span it declared.
- **A checkpoint that didn't land is asked for again.** It used to get the
  listing's size in `checkpoint_files` when another file of the night landed,
  which read as unchanged from then on, so the night closed with it short.
- **One 200 to a range no longer turns ranges off on an ez Share.** It put the
  rest of the night on whole-file reads until the process restarted. It now
  takes three in a row with no 206 between, and falling back keeps the local
  copy until the full file lands.
- **Two AirSense 11 summaries saved within the same clock tick are read in
  date order.** They share a write time, so a day both carry could come from
  the older one, depending on how the folder listed them. The file name, which
  holds the summary's date, now breaks the tie.

## 6.0.0

The Sleep Bridge component ships in the published builds, and the devices that
stream a night here now take their firmware from here too.

### Added
- **The Sleep Bridge component is in the published builds.**
  `cmake/sleepbridge-pins.cmake` pins Sleep Bridge component 0.3.0, as a
  versioned asset on this repository's releases, for Linux amd64, Linux
  arm64 and the 32-bit Raspberry Pi. The published Docker image (and so the
  Home Assistant add-on) and the Raspberry Pi zip are built with
  `BUILD_WITH_SLEEPBRIDGE=ON`, so they accept a Sleep Bridge instead of
  refusing every bridge with "not in this build". A build from source stays
  without it unless asked (`-DBUILD_WITH_SLEEPBRIDGE=ON`, or
  `--build-arg SLEEPBRIDGE=ON` for a Docker build of your own).
- **The Sleep Bridge's night is live.** While a bridge streams, hms-cpap
  reads the rebuilt card as it grows and pushes what is happening to its
  MQTT broker beside the burst cycle's own `cpap/<device_id>/realtime/*`
  topics: `realtime/mask` (ON when a session's therapy files grow, OFF when
  the machine writes its STR after therapy or nothing was written for five
  minutes; retained), `realtime/event` (one message per new apnea, hypopnea
  or other event as the machine scores it) and `realtime/live_events` (the
  counts per type; retained). Every rebuild that writes card files wakes the
  sync, so the night is read seconds after the bridge streamed it instead of
  at the next interval. When MQTT is configured but not connected, each
  dropped live message is logged. The night's record still comes from the
  sync parsing the files; this is the live view. "The live night" in
  `docs/SLEEP_BRIDGE_LOCAL_STREAM.md`.
- **A Mule & Miner's firmware updates from here.** A unit streaming to this
  host never hears from the cloud, so Settings, "Mule & Miner", lists each
  unit with the mule and miner versions it runs, says when the published
  manifest has a newer one, and offers an Update button (the mule first, then
  the miner) and a file input for an image you have. The image goes to the
  unit over the local network and the job is followed through the unit's
  restart. Only in the unit's downtime: while a night is open on it
  (streaming, or streamed and not yet landed here) the request is refused,
  and the job checks again before each image goes. Nothing is queued.
  `GET /api/mule/{serial}/firmware`, `POST /api/mule/{serial}/update`,
  `GET /api/mule/{serial}/update`; "Updating the unit's firmware" in
  `docs/MULE_LOCAL_STREAM.md`.
- **A Sleep Bridge's firmware updates from here.**
  `POST /api/sleepbridge/{bridge}/update` takes an image you have (raw body
  or a multipart file), checks that it is a Sleep Bridge image, and sends it
  to the bridge over its own stream connection. The bridge writes it as it
  comes, answers, and restarts into it only on success; its next hello
  carries the version it runs. Refused while a night is open on the bridge
  (a write landed in the last 15 minutes), while the bridge is offline, or
  while an update already runs. Nothing is queued. `GET /api/sleepbridge`
  gains `fw_version`, `night_open` and `update` per bridge, and
  `GET /api/sleepbridge/{bridge}/update` follows the job. Settings gains a
  "Sleep Bridge" section with a card per bridge: its firmware, a file input
  and the update as it runs. "Updating the bridge" in
  `docs/SLEEP_BRIDGE_LOCAL_STREAM.md`.
- **A Mule & Miner's two Bluetooth switches, from Settings.** The `config`
  command over the local stream now takes `as11_enabled` (the machine's own
  Bluetooth mode) and `o2_enabled` (the O2 ring) beside `hms_url` and
  `hms_port`, one switch at a time. Settings shows both switches as the
  unit's last state reports them, posts the command on a click, and says
  queued, sent or refused (with the unit's reason) beside the switch until
  the next state agrees with what was asked.
- **The Raspberry Pi build carries Bluetooth.** The Pi zip can pair an
  AirSense 11 or an O2Ring directly, as the Docker image and the add-on
  already could.

### Changed
- **Sleep Bridge: the card's geometry is kept in `batches/geometry.json`.**
  The layout that decides where every streamed sector belongs (sectors per
  cluster, where the data and the FATs begin, the root cluster), the card it
  describes, where it came from and what confirmed it, as a small readable
  file written durably when the layout is first trusted and whenever it
  changes, read at start before any batch is fed. A restart neither forgets
  the layout nor holds the session until the bank proves it again; a later
  boot sector that says otherwise wins and rewrites it. It replaces the
  opaque `rebuild.state`, which is read once and removed. The status shows
  it under each bridge's `rebuild.geometry`. A card statement that carries
  the bridge's layout (a stream that began after the bridge read the boot
  sector) is now handed to the rebuild as a hypothesis, tested on the writes,
  instead of being dropped. The pinned component carries what this needs.
- **Bluetooth: the adapter is switched on, rf-kill is named, and every link
  call has a timeout.** Before any scan or connect, for the AirSense 11 and
  the O2 ring alike, hms-cpap reads the adapter's state and switches it on
  when it is off. When the adapter is soft-blocked by rf-kill it lifts the
  block where it can; where it cannot, one log line names rf-kill and the
  command that lifts it, and Settings says "Bluetooth is switched off on
  this computer (rf-kill)" instead of telling you the machine is out of
  range. Every call on the link (connect, disconnect, a write, a
  subscription, discovery) carries a timeout: a write the machine never
  acknowledged used to hold the first summary pull after a pairing for
  minutes with nothing in the log; it now fails the pull with a clear note.
  After a pairing ends the device record is forgotten, so the next scan
  finds the machine under its own name, never a cached one under a generic
  name.
- **Settings: the AirSense 11 section no longer asks for a Bluetooth
  address** (discovery is automatic), and the pairing's Confirm and Cancel
  buttons sit in a spaced row, Confirm primary and Cancel secondary.

### Fixed
- **A local folder night growing by less than a KB is a change.** A Local
  folder source now lists each file's exact size, and the collector compares
  exact bytes where the source gives them. Before, a night file that grew by
  a few hundred bytes between two syncs read as unchanged, and a night still
  being written (a Sleep Bridge's rebuilt card, for one) could be closed
  early. A source change costs one re-read of the open night.
- **A Bluetooth night is a session.** A night hms-cpap streamed from an
  AirSense 11 (its own Bluetooth, or a Mule & Miner sending to it) was written
  under `<data dir>/as11/<serial>/DATALOG/` and nothing read it: the burst
  cycle walks only the configured source, so the night had no session row and
  the dashboard showed only a card's copy, when there was one. The night now
  goes through the same grouping and parser as a card folder when it ends
  (and at start-up for nights on disk the database does not hold), under the
  install's `device_id`, with its files recorded as `as11/<serial>/...`, its
  metrics, and the night's summary and MQTT publish. A card source reading
  the same machine wins the stretches it carries: a card session overlapping
  a Bluetooth one in time replaces it; elsewhere the Bluetooth session stays.

## 5.8.0

Three new ways for a night to reach hms-cpap, none of them a WiFi SD card.

### Added
- **Sleep Bridge receiver.** A Sleep Bridge on the local network streams its
  card's sector writes to `ws://<host>:8894/sleepbridge/v1/device`
  (`sleep_bridge` in `config.json`, on by default, port 8894), and hms-cpap
  rebuilds the card's files under `<data dir>/sleepbridge/<bridge>/` in the
  machine's own layout, to be read as a Local folder. `GET /api/sleepbridge`
  lists every bridge with its folder, machine and card format;
  `POST /api/sleepbridge/command` sends `stream`, `reboot`, `logs`,
  `restate` or `config_reset`. The part that rebuilds files from the stream
  is a prebuilt component under its own licence, linked only with
  `-DBUILD_WITH_SLEEPBRIDGE=ON`; a build without it still listens and refuses
  every bridge, so a bridge's setup test fails rather than pointing at a
  receiver that cannot use its stream. Protocol in
  `docs/SLEEP_BRIDGE_LOCAL_STREAM.md`.
- **Mule & Miner local stream.** A Mule & Miner in AirSense 11 Bluetooth mode
  sends the machine's night to `ws://<host>:8894/mule/v1/device` instead of
  the cloud. The night is written live as a card under
  `<data dir>/as11/<machine serial>/`: BRP, PLD and SAD grow block by block,
  each a valid EDF at every moment, and the machine's own scored events go
  into EVE and CSL as they arrive. Every block and event wakes the sync at
  once; with MQTT on, each event and each therapy start and end is published
  live (`cpap/<device_id>/live/...`, discovered by Home Assistant). After the
  night the unit is asked for the machine's identification, summary and
  settings history. `GET /api/mule` lists the units, `POST /api/mule/command`
  sends `config` (`hms_url`, `hms_port`), `reboot`, `logs`, `restate`,
  `reset`, `as11_pair` or `as11_download`. Protocol in
  `docs/MULE_LOCAL_STREAM.md`.
- **AirSense 11 over the computer's own Bluetooth** (`airsense11_ble` in
  `config.json`; Linux with BlueZ, a build with `-DBUILD_WITH_BLE=ON`). Pair
  from Settings with the code on the machine's screen; the pairing is kept in
  `<data dir>/as11.json`. hms-cpap reads the machine's daily summary and its
  live night, into the same card folder as above. The O2Ring-S in direct
  Bluetooth mode shares the Bluetooth layer.
- **STR.edf and Identification.json for a Bluetooth night.** The machine's
  Summary days are laid into the STR layout of its model, with the recording
  field written for the machine, so the folder is a card root OSCAR and the
  parser open as one. The layouts of eight AirSense 11 and AirCurve 11
  models are built into the binary (`str-layouts/`, STR headers cut from a
  card of each model with the patient and recording fields blanked); a file
  of the same name under `<data dir>/str-layouts/` wins, which is how a new
  model gets one before the next release. The settings fields stay -1: the
  machine's settings history is kept but not read yet.
- **The Docker image is built with direct Bluetooth** (`BUILD_WITH_BLE=ON`);
  give the container the host's D-Bus (`-v /run/dbus:/run/dbus:ro`). Without
  it the feature reports no adapter and everything else runs.

### Changed
- **An existing STR.edf is appended to, never rewritten.** A folder that
  already holds an STR.edf, from a card copy or from earlier nights, keeps
  every record byte for byte: a new day is appended (an unreported day in
  between gets a day-off record, so the record index stays the date), the
  file's last day is revised in place on its own record when the Summary
  carries it, a day before the last is left as it is, and the record count is
  written after the records, so a reader never sees a count the file does not
  back. Nothing is appended into a file that names another machine or whose
  signals differ from the model's layout; that is said and the file is left
  alone.
- **The stream port is its own field** on a Sleep Bridge and a Mule & Miner,
  8894 unless changed. The `stream` command takes `port`, the mule `config`
  command takes `hms_port` (alone or with `hms_url`), and the start-up
  message for a port other than 8894 names the port the devices must be set
  to instead of saying no bridge will reach it.
- The image's Drogon (1.9.0, built from source) reads a fragmented WebSocket
  message to its end; the stock library stopped at the first fragment, so a
  bridge's hello was never answered.
- The web UI's page fallback answers on the web port only.
- The Pi package lists follow the Dockerfile.
- The parser pin moves to 8.9.2.

## 5.7.1

### Fixed
- **Direct Bluetooth mode reads a newer O2Ring-S.** Newer O2Ring-S firmware
  (1.13.x) answers the handshake with a session key and encrypts everything
  after it, and hms-cpap read that ciphertext as SpO2, heart rate and file
  names. It now takes the key and decrypts the session; an older ring that
  never sends one stays in plaintext as before. The handshake runs once per
  connection, in the order the ring's own app uses.
- **The O2Ring-S's live reading is read from the right bytes.** Heart rate is
  two bytes, not one, and the byte read as motion is the perfusion index;
  motion is read from its own byte. Only a finger on the sensor counts as a
  reading, not a probe-off or a fault.
- The ring's Bluetooth connect honours its own timeout instead of a fixed one.

### Changed
- **The O2Ring-S is no longer experimental** in direct Bluetooth mode.
- **The BMC / React Health Luna is no longer labelled beta**, in Setup,
  Settings, the upload page, the desktop app and the docs.

## 5.7.0

### Changed
- **A FlashAir night file is complete only at its exact size.** A FlashAir
  lists every file to the byte, where an ez Share lists whole KB. Held to the
  KB, a copy up to two KB short of a night's last write counted as complete
  and was never finished. Now, for a FlashAir, a night file is resumed until
  it is exactly the size the card lists, a copy longer than the card's file
  is fetched again from the start, and a whole file that arrives short is not
  kept. An ez Share and a local folder are unchanged.

## 5.6.4

### Added
- **A Toshiba FlashAir WiFi SD card as a source.** The card sits in the
  CPAP's SD slot and joins your home WiFi itself (`APPMODE=5` in its
  `SD_WLAN/CONFIG`), so no bridge is needed. Pick "Toshiba FlashAir" in the
  setup wizard, in Settings or in the desktop installer; it is found as
  `http://flashair.local`, or give its address (`flashair_url`,
  `FLASHAIR_BASE_URL`, `CPAP_SOURCE=flashair`). Nights are listed and read
  as they are recorded, with ranged downloads. ResMed cards. Tested on a
  FlashAir W-02 in an AirSense 10, reading a session while it recorded.

## 5.6.3

### Fixed
- **A ring file copied into a local folder is imported on the next burst**
  (#41, thanks @rccoleman). Since 5.6.0 the scan for an O2Ring's `.vld`
  files in a local card root ran at the SETTINGS pace, every 15 minutes
  during a night and every hour otherwise, so a file copied in by hand could
  wait up to an hour or a restart. It now runs every burst: it is a
  directory read, and it skips files already stored. ez Share cards are
  unchanged.

## 5.6.2

### Fixed
- **A night copied into a local folder is imported again without a
  restart** (#39, thanks @rccoleman for the diagnosis and the fix in #40).
  Since 5.6.0 a local card root read its list of night folders only at
  start and once a day at the machine's noon, the same plan that spares an
  ez Share card its slow listings. A night copied in by hand after tonight's
  folder rolled over was not looked at until the next noon or a restart. A
  local folder now notices on the next burst when its night folders change,
  which is a plain directory read. ez Share cards are unchanged.

## 5.6.1

The desktop app is now called HmsCpap Installer, so it is not confused with
other CpapDash software.

### Changed
- **New names.** Windows: `HmsCpapInstaller-Setup.exe` installs
  `HmsCpapInstaller.exe`, with a Start menu folder "HmsCpap Installer".
  macOS: `HmsCpap.dmg` holds `HmsCpap.app`. The tray, settings window and
  setup screens say HmsCpap.
- **Upgrading keeps working.** An install of 5.6.0 or earlier updates itself
  to 5.6.1 without any step from you:
  - on Windows the upgrade leaves a copy under the old name for the old
    updater to start, and the new tray deletes it on its first run; start at
    login is moved to the new program, and the old Start menu folder and
    desktop shortcut are removed;
  - on macOS the disk image also carries the old app name for the old
    updater, and the app keeps the folder it was installed in, so a Login
    Items entry stays valid.

### Fixed
- Uninstalling on Windows now also removes a start-at-login entry that was
  turned on from the tray rather than in the installer.

## 5.6.0

A card is listed for a reason, not on every burst, and it survives an ez Share
that drops out.

### Changed
- **Listings on a reason.** Every burst used to list the DATALOG index twice,
  every date folder from the second-newest stored night on, and after a burst
  that downloaded, the card root and every directory as well: about 275
  listings an hour on an idle card and 550 to 700 during a night. Now:
  - the DATALOG index once per start (until one succeeds), once a day at the
    machine's noon, and on a reason (a card back after failures, a folder
    gone, Sync now);
  - tonight's folder by name every burst; a growing folder every burst;
    after growth stops, checkpoints at 5, 35 and 65 minutes; an 8 hour
    ceiling for recent folders; settled folders are left alone;
  - the machine's clock (drift and zone) is learned from fresh listings and
    stored, with the host's zone until it is known;
  - SETTINGS at start, at the therapy start, at the checkpoints, on a reason,
    every 15 minutes during a night and hourly when idle; the whole card's
    residue with the daily index;
  - a local folder follows the same plan: STR.edf and the ring's .vld scan
    move off every burst.
- **Folder listings are stored** (`cpap_folder_listing`), with a done mark
  per file and per folder. A folder that is complete is never listed again
  and a done file never fetched again, so a restart over a card with 300
  nights lists a handful of folders instead of 300, and a walk back that
  drops part way resumes where it stopped.
- **SETTINGS works like a night folder.** A file there (or in the card root,
  or any directory but DATALOG) is fetched when its size or its card stamp
  changed. Size alone never saw DLL.log, Journal.dat or a .crc change: each
  is rewritten in place at the same size, so the archive kept its first copy.
- **A .crc waits for the next burst** when the file it belongs to was
  fetched on this one: from the same listing, without listing again. A
  night's .crc is taken on a burst where its EDF stood still.
- **The night's working copies survive a restart.** They are written to
  `CPAP_TEMP_DIR`, else `<data dir>/work`, instead of the system temp
  directory, which a service manager may hand out empty on every start; a
  night complete in the archive gives its working folder back.

### Added
- **The card's health in Home Assistant:** Card reachable, Card last
  answered and Card health (OK / Not answering / for 1 h / for 12 h),
  published on a change and every 15 minutes, retained.

### Fixed
- **An ez Share that drops out.** A listing answered with an HTTP error is
  retried three times, then counted against that folder only, instead of
  reading as an empty folder or stopping the burst; a folder that had files
  never lists empty; three failures in a row park a folder or a file for an
  hour; whole-file downloads stall out at 1 KB/s for 30 s like ranged ones.
- **A whole file cut short is not kept.** It lands beside the copy held and
  replaces it only when it holds what the listing shows, and the archive
  never takes a shorter copy of a night's EDF. A transfer cut short used to
  replace the copy held and then the archive's.
- **Card paths with spaces.** A directory like `System Volume Information `
  (spaces, one trailing) failed as a malformed URL on every walk; card paths
  are now percent-encoded.
- **SETTINGS is listed once after a fault**, not twice.
- An old night the walk back imports is not listed again; names that are
  not valid text (a damaged card's 0xFF entries) are dropped from every
  listing; an idle burst is no longer reported as an error.

## 5.5.4

STR.edf reaches the archive a minute after mask-off, not an hour.

### Fixed
- **The STR is read on the burst a session closes.** On an ez Share (or any
  card read over a transport), STR.edf was fetched only once the night had
  been quiet for an hour, so the archive's `STR.edf`, the dashboard's STR
  figures and the STR state on MQTT trailed mask-off by an hour. The machine
  writes STR.edf at mask-off, so the burst that sees a session close now reads
  it, once however many sessions closed. An OSCAR import from the archive no
  longer has to wait the hour for the night's settings. The hour of quiet
  still decides when the night is announced (outcome, SleepHQ export, range
  summaries) and reads the STR again first. A local folder is unchanged: it
  already reads its STR every burst.

## 5.5.3

An AirSense 11 whose card cannot be read is read over its own Bluetooth.

### Added
- **AirSense 11 over Bluetooth, through the bridge** (`airsense11` in
  `config.json`, off by default). Some AirSense 11 machines cannot power a
  WiFi SD card in their slot, so there is nothing to collect from the card.
  The bridge pairs with the machine over the machine's own Bluetooth (once,
  with the code on its screen, on the bridge's page) and answers the
  machine's daily summary at `GET /airsense11/summary?from=YYYY-MM-DD`: one
  record per therapy day, the figures the machine writes to `STR.edf`.
  hms-cpap pulls it every `pull_hours` (default 6) and stores the days with
  usage exactly as STR days (`saveSTRDailyRecords`, minus removed nights), so
  the dashboard, the trends and the reports show them. The first pull asks
  for everything the machine keeps; each later one from two days before the
  newest day it has. No waveforms and no event list come this way. Needs
  cpapdash-parser 8.7.0 (`AirSense11SummaryParser`).

## 5.5.2

Direct Bluetooth mode tells the two rings apart again.

### Fixed
- **Direct Bluetooth mode took an original O2Ring for an O2Ring-S** (since
  5.5.1). The O2Ring-S was also recognised by its manufacturer ID, which the
  original O2Ring advertises too, so an original ring went down the O2Ring-S
  path and was never read. The O2Ring-S is now recognised by its name or its
  service only.

## 5.5.1

Direct Bluetooth mode finds the O2Ring-S (experimental).

### Added
- **Direct Bluetooth mode talks to the O2Ring-S, EXPERIMENTAL.** With
  `WITH_BLE`, hms-cpap reaches the ring itself over BlueZ instead of through a
  bridge. Until now it only knew the original O2Ring family's protocol and
  never found an O2Ring-S. It now recognises the O2Ring-S by its `S8-AW` /
  `T8520_` name, its manufacturer ID or its service, and speaks its own
  protocol: live SpO2 and heart rate, the file list (as `<YYYYMMDDhhmmss>.o2s`)
  and downloads, resuming a download after a reconnect when the ring caps one
  connection's transfer. The ring's clock is left as its app set it. Not yet
  confirmed against a real O2Ring-S; the label comes off once it has been.

## 5.5.0

The O2Ring-S's recordings are read (experimental).

### Added
- **O2Ring-S (model T8520) recordings, EXPERIMENTAL.** Built from the ring's
  published protocol and synthetic recordings, not yet confirmed against a
  real O2Ring-S night; the label comes off once one has been. The O2Ring-S
  does not write `.vld` files: its recordings are one sample a second with the
  start time in the file name. hms-cpap now reads them wherever it reads a ring file: pulled
  from a bridge's `/o2ring/files`, found in a folder beside the card (named
  `.o2s`, or the ring's own bare `YYYYMMDDhhmmss` name, recognised by its
  header), and uploaded by hand. A recording the ring is still writing is
  left until it is finished, then read. Needs cpapdash-parser 8.6.0.

## 5.4.15

The Raspberry Pi zip is built the way 32-bit Raspberry Pi OS is.

### Fixed
- **On a Raspberry Pi, hms-cpap could crash parsing a night, and aborted on
  every stop.** 32-bit Raspberry Pi OS is built for ARMv6, and its C++ library
  counts shared pointers with a lock; the zip was built with Debian's ARMv7
  headers, which count them atomically. Where a shared pointer crossed between
  hms-cpap and the system's libraries it was counted two ways, and memory was
  freed twice: "corrupted double-linked list" in the log while a night was
  being read, and an abort (exit 6/ABRT) each time the service stopped. Every
  Pi zip since the first had it.

### Changed
- The Pi zip is now cross-compiled against Raspberry Pi OS's own libraries and
  C++ headers, and the release refuses to ship one built against any other
  headers. Before it ships, the binary runs its preflight and reads a night
  under emulation with memory checking on. The zip's contents and install
  steps are unchanged; an install through Settings > Update or `install.sh`
  replaces the binary as before.
- `cmake/arm-toolchain.cmake` (cross-builds for a Pi) uses the sysroot's C++
  headers too, and takes the sysroot from `RASPBIAN_SYSROOT`.

## 5.4.14

The shared library moves to hms-shared v1.6.18.

### Fixed
- **The MQTT client could hang for good on a subscribe.** It held its own lock
  across a subscribe while the incoming-message thread held the client
  library's lock to deliver into that same lock, so a subscribe made while
  retained messages were still arriving froze both: no more publishes, no more
  commands, until a restart. Home Assistant's retained `online` status is
  exactly such a message. Fixed in hms-shared v1.6.18.

### Changed
- The hms-shared pin moves from v1.6.10 to v1.6.18. Also in that range: the
  database pool reconnects missing connections on its own, and the Ollama
  agent sends tool-call arguments in the form Ollama expects on every round.

## 5.4.13

Every install its own device id (#33).

### Changed
- **A new install generates its own device id**, `cpapdash_` and eight hex
  characters, instead of a fixed default. Two installs on one broker kept the
  same default and published under the same topics, fighting over one Home
  Assistant device.
- **An install on an old fixed default is moved to a generated id, once.** If
  your id is `cpap_resmed_23243570851` (the default until 5.4.11) or `cpapdash`
  (5.4.12), the first start of this version moves every night to a new
  `cpapdash_...` id in one transaction and removes the old Home Assistant
  device. **Home Assistant then shows a new device with new entities:
  dashboards, automations and history graphs built on the old ones must be
  pointed at the new ones, and their history does not carry over.** To keep
  your id, add `"device_id_pinned": true` to `config.json` before upgrading.
  The Home Assistant add-on pins any id typed into its `device_id` option, and
  leaves `cpapdash_addon` as it is.

## 5.4.12

Home Assistant shows the machine you own (#33).

### Fixed
- **Every machine said it was an AirSense 10.** The Home Assistant device card
  carried a fixed model, firmware and manufacturer whatever wrote the card. They
  now come from the card: a ResMed's `Identification.json` (11 series) or
  `Identification.tgt`, and for a Prisma, an S.Box or a Luna what its parser
  read. So an AirCurve 11 VAuto shows as "AirCurve 11 VAuto", with its serial
  and software version. A field the card does not give is shown blank, never
  filled in, which also clears the "AirSense 10" an older release put on an
  existing device. A ResMed is corrected at startup; a Prisma, S.Box or Luna
  with its next session. Existing entity ids do not change.
- **A new install's default device id was a real machine's serial**, and its
  default name "ResMed AirSense 10". A new install now defaults to `cpapdash`
  and "CPAP". An existing install keeps its id and name, including one whose
  `config.json` never set them.

### Changed
- The cpapdash-parser pin moves to v8.5.4, which carries each machine's
  product name and firmware on the parsed session.

## 5.4.11

BMC / React Health Luna cards (beta).

### Added
- **A BMC / React Health Luna card**, from a local folder (format "BMC / React
  Health Luna (beta)" in Setup and Settings) or by uploading a zip of the card.
  Every session on the card not yet stored is imported; the newest is read
  again while the machine is still writing it. Sessions, the machine's own
  obstructive and clear-airway apneas, the AHI, leak, respiratory rate and I:E
  per minute. On a bi-level Luna, IPAP, EPAP and pressure support are
  published as on an AirCurve, and `avg_pressure` is not. Not over an ez Share.
  Beta: it is built on one card, and flow, tidal volume and several of the
  machine's record types are not read yet.
- The cpapdash-parser pin moves to v8.5.3, which brings the BMC parser and only
  that.

## 5.4.10

A re-parse now reaches Home Assistant (#33).

### Fixed
- **A re-parse changed the database and Home Assistant never heard of it.**
  A backfill (`POST /api/backfill`, the re-parse in Settings, or an uploaded
  card) re-read the nights and stored the new numbers, but published nothing,
  so every sensor kept its old value until the next new night. When a
  re-parse saves sessions, the newest night and the STR's daily sensors are
  now published again within one burst cycle. It does not regenerate the AI
  summary.
- **An AirCurve upgraded from before 5.2.8 showed IPAP, EPAP and pressure
  support as unknown.** The sensors were announced, but the nights stored
  before 5.2.8 hold no IPAP channel, and nothing re-reads a stored night on
  upgrade. **If your bi-level machine has been on hms-cpap since before
  5.2.8, run a re-parse once** (Settings, or `POST /api/backfill`): the three
  sensors fill as soon as it finishes.

### Changed
- **No `avg_pressure` on a bi-level.** On an AirCurve that sensor is the mean
  of a pressure waveform swinging between EPAP and IPAP (6.4 cmH2O on a
  5.3/9.3 night), a pressure the patient never receives. Use `hist_ipap` and
  `hist_epap` instead. The entity is removed when the machine is seen to be a
  bi-level and comes back if the machine changes. Every other machine still
  publishes it.

## 5.4.9

A failed download no longer damages the archive (since 5.4.4).

### Fixed
- **An error reply was saved into the file being downloaded.** Since 5.4.4 a
  transfer that stops part way keeps what landed and the next burst resumes
  from it. But when an hms-mm bridge could not fetch a file from its card, it
  answered 502 with a short error text, and that text was appended to the
  partial file and kept as if it were data. Every failed burst grew every
  file by the error text, and the next burst resumed past it: a night that
  began during the failure held nothing but error text, and a finished small
  file grew far past its real end, so later bursts asked the card for ranges
  past the end of the file, which an ezShare card does not survive well. An
  error reply now leaves the file exactly as it was.
- **Copies damaged that way repair themselves.** Before resuming a BRP, PLD
  or SAD file, a copy longer than the card lists the file, or one that does
  not open with an EDF header, is discarded and fetched again from the start.
  A night already stored from such a copy (it shows next to no usage while
  its STR row shows the real hours) counts as not archived, so it is fetched
  and parsed again on the next burst, with nothing to delete by hand.
- **The log says why a download failed.** `HTTP 502 for <file>` is now
  followed by the reply's own text, which on an hms-mm bridge is the reason
  its miner gave (from miner 1.0.3, the card's HTTP status or the network
  error).
- **MySQL: the weekly and monthly summaries found no nights since 5.4.8.**
  The query that reads a range of nights grouped by one expression and
  selected another, which MySQL 8's default `ONLY_FULL_GROUP_BY` refuses, and
  the refusal was not checked, so it came back as "no nights". It now groups
  by the selected night, and both night queries log MySQL's own error if they
  ever fail.

## 5.4.8

- **A night's events sit on the stretch they happened in, and a night has one
  AHI** everywhere it is shown (CpapDash 5.4.8). Past nights keep their old
  per-session events until they are parsed again.
- **The `fysetc` source is removed**, with CpapDash's own removal of it. Port
  9000, its inbound listener, is no longer published, and the add-on no longer
  writes a `fysetc` block into the configuration. `source` accepts `ezshare`
  and `local` only: an install that saved `fysetc` must choose one of them in
  the Configuration tab before it starts again.

## 5.4.7

### Fixed
- **Setup finds an hms-mm bridge.** The first-run scan only looked for
  CpapDash's own bridge, so a bridge built from the open-source hms-mm never
  showed up. It now finds both.
- **The ezShare Test button really tests.** It never contacted the address:
  any address came back as a failure reading "Connection failed: configured".
  It now asks a bridge for its status, so a bridge passes even when its card
  has no power, and otherwise asks the address for the card's listing. A
  failure shows the real reason.

## 5.4.6

### Fixed
- **PDF reports generate on PostgreSQL again.** Every report on a PostgreSQL
  install failed with "Failed to create report job" and logged nothing.

## 5.4.5

### Fixed
- **A night past the STR charts its own respiration, pressure and leak, not
  zero** (hms-homelab/hms-cpap#38). When a card's STR.edf stopped updating, the
  respiratory trend dropped to zero from that day on, while every session's own
  charts were complete. Respiratory rate, tidal volume, minute ventilation and
  mask pressure's 95th percentile and maximum are now taken from the night's
  own per-minute data, and the STR fills them only where those are missing.

## 5.4.4

### Changed
- **A transfer cut part way keeps what landed.** On a weak link a big file
  could drop part way and was downloaded again from the start on the next
  burst, so it might never finish. The next burst now resumes from where it
  stopped, and a stalled transfer gives up after 30 seconds instead of
  holding the burst for five minutes.

## 5.4.3

### Fixed
- **A night is over after an hour of quiet.** A night used to count as
  finished on the first burst that found its files unchanged, which can be a
  one-minute pause in the middle of the night, and that is when SleepHQ, the
  STR and the summaries were sent. A night is now over after 60 minutes with
  nothing new on the card, and its results are published then, whether or not
  the STR has the night yet.

## 5.4.2

No change you can see. Code nothing ran was removed, and the parser is pinned
to 2026.8.5.

## 5.4.1

### Fixed
- **The Download button on a PDF report failed for Home Assistant add-on
  users** (hms-homelab/hms-cpap#35). The report itself was fine; the link
  pointed at Home Assistant's own root rather than at CpapDash, so it answered
  404. It now points where the app is actually served from, and works the same
  as before for every other install.
- **A report's two timestamps disagreed by your time zone.** The time a report
  was requested was written in local time and the time it finished in UTC, so
  the same instant appeared twice, hours apart. Both are now the machine's own
  clock, on every database.

## 5.4.0

The app updates itself (SDD-041). It checks GitHub for a newer release once a
day, says so in one line on the dashboard, and installs it in one click. If the
new version does not come up, the old one is put back.

**This is the last version you install by hand.** Versions up to 5.3.0 have no
updater, so install this one the usual way; every release after it shows up in
the dashboard.

### Added
- **Update now, on the dashboard.** When a newer stable release exists, the
  dashboard says which one and offers to install it. Settings, Updates shows the
  version you run, the release notes, Check now, and the outcome of the last
  update.
- **Every download is checked before anything changes.** Each release now
  publishes a manifest with the size and SHA-256 of every file, and the file
  must match it. On macOS the new app must also carry CpapDash's own
  signature. On Windows the check is the checksum; the installer is not
  code-signed yet.
- **A failed update puts the old version back.** The whole install is replaced
  (the app on macOS, the installer on Windows), the new version must start and
  answer as itself within two minutes, and otherwise the previous one is
  restored and Settings says at which step it stopped.
- **Your database is copied before an update.** A SQLite database is backed up
  first. For PostgreSQL and MySQL, Settings says that rolling back any change to
  the data is yours.
- **Install updates automatically**, off by default. When on, an update waits
  until no night is being collected.
- **On a Raspberry Pi**, `install.sh` adds a small root service that applies an
  update from Settings. It downloads and checks the release itself rather than
  trusting a file from your home folder.
- Docker and the Home Assistant add-on update through their image, as before,
  and Settings says so.

### Fixed
- **Changing the Device ID in Settings emptied the sessions list** until a
  restart: nights were stored under the new ID while every page asked for the
  old one (CpapDash ticket 129). The Device ID now takes effect at the restart
  Settings offers, when every part of the app picks it up at once (SDD-042).
- **Some nights from a local folder stayed "live" for good.** A night first
  imported when it was two to five days old was never closed. Every cycle now
  closes a local night once it is five days old, at the end its own data gives
  (SDD-043, ticket 129).
- **"Restart now" under the desktop app stopped the service** instead of
  restarting it. The service now shuts down cleanly and the app brings it back.

## 5.3.0

One collection cycle for every source (SDD-040). A local folder used to have its
own copy of the collector, and every local defect this month came from the two
copies drifting apart: nights that never closed (5.2.18) and history that was
never read (5.2.19). There is now one.

### Changed
- **A local folder is collected by the same cycle as an ez Share card.** It is
  read through the same interface, so a fix to one is a fix to both. Anything
  that only makes sense across a network is skipped for a folder, because the
  folder is already the copy: nothing is downloaded, nothing is mirrored into
  the Archive Directory, and the card's other files are not walked.
- **A night is parsed as a whole night.** A folder that holds one night is read
  where it lies, with no temporary copy, where the local path used to copy every
  night's files on every cycle.

### Fixed
- **A night split across two blocks in one folder could be stored twice.** On
  an ez Share, each block was parsed from the whole folder, so both came back as
  the same merged night and were saved under two start times. Each block is now
  read on its own. It needed a rare shape to happen, but it would have doubled
  that night's events.
- **Switching the source to Local Directory in Settings could stop the app.**
  Found while testing this release in Docker and fixed before it shipped: after
  a switch made while running, the next collection cycle had nothing to read
  from and the process exited. It now picks up the new source straight away.

## 5.2.19

Two users, one card each, and the same sentence in both logs: "Scanning folders
from: …", followed by nothing (hms-homelab/hms-cpap#34, CpapDash ticket 129).

### Fixed
- **Nights older than the newest one already stored were never imported**
  (SDD-038). Collection asks for what is NEWER than the last session it has,
  which is right for a card that grows forward and blind to history that was
  already there: a rebuilt container kept its database and imported exactly one
  night, leaving thirteen on the card, on every cycle, for ever. Each cycle now
  also asks which nights on the card are missing from the database and imports
  them. A local folder catches up in one pass; an ez Share takes the three
  oldest per cycle, because there every folder is a request over the card's
  WiFi and tonight's data comes first. A night that has been removed on purpose
  stays removed, and a folder that holds nothing readable is tried once.
- **A failed query looked exactly like an empty history** (SDD-039). When a
  statement could not run, the page received the same empty answer it gets for
  an install with no nights: a 200 and an empty list. One user watched the
  sessions page go blank with 63 nights sitting in the database and nothing
  anywhere said why. A query that does not run now answers with the database's
  own message instead of silence.
- **Uploading a card could make the whole app stop answering** (SDD-039). The
  import ran on a web thread, so copying a card onto a slow or stalled network
  share held one of only two of them, and the dashboard never replied while a
  spinner turned. The upload is now handed to the worker that already does long
  imports and answers straight away; the page follows it through the progress it
  already polls. The server also takes its thread count from the machine (four
  to eight) rather than the two it had since the web UI was added.

## 5.2.18

Everything here is the Local Directory source, from one report of a first import
against a folder of nights (CpapDash ticket 129, SDD-037).

### Fixed
- **A local import left every night but the newest two reading LIVE, forever.**
  The local source stored a night open and closed it on a later cycle, once its
  files stopped changing, but only the newest night and the one before it are
  ever looked at again, so the rest could never be closed. A local session older
  than 5 days is now closed when it is stored, the way the backfill and the card
  upload already did; newer ones keep the old behaviour, because a local folder
  can be a card still being written.
- **`session_end` said when the import ran, not when the night ended.** It was
  the wall clock, so every night closed in one pass carried one timestamp. An
  imported night now takes the end its own data carries (the parser's, else
  start plus duration) on all three databases. A live ez Share night still uses
  the clock, which is the right answer there: that is when its files stopped.
- **The Data Source picker could not change the source.** Settings edits the
  transport and the format, and the save handler read neither, so the source
  stayed whatever it was and only editing config.json by hand worked. It now
  reads both, derives the source, and applies it on the next cycle without a
  restart.
- **Settings promised an archive a local source never writes.** The Archive
  Directory hint described nights being written there as a card layout, which
  only the ez Share and Fysetc sources do. With a local folder it now says the
  folder is already the card and OSCAR should read it directly. Five languages.

## 5.2.17

### Fixed
- **A removed night could not be brought back from the app** (SDD-036, CpapDash
  ticket 128). Remove night said "Reparse this date to bring it back", but
  Reparse lived on the night's row, which removing it deletes. The sessions
  page now lists removed nights below the table, each with a Restore button
  (the same reparse from the archive), backed by `GET /api/removed-nights`.
- **Uploading a card did nothing for a removed night it held** (SDD-036 D2).
  The ResMed zip copied the files and the backfill then skipped the folder
  without a word; a Sefam or Löwenstein zip counted it as removed. An uploaded
  card now restores the removed nights it holds, and only those, before the
  import, and the upload reply names them in `restored_nights`.

## 5.2.16

No change to CpapDash itself; 5.2.14, 5.2.15 and this one are the same
application. This release carries a working check on the add-on images.

### Fixed
- **The add-on image check failed against images that were correct** (SDD-035).
  It read the architecture through a Go template, and named the field wrongly
  twice: `.Manifest` on 5.2.14, which is only a descriptor, and `.Image.Os` on
  5.2.15, where the field is `OS`. It now dumps the image config as JSON and
  reads it with jq, verified against both published 5.2.15 images before this
  release rather than on the next one.

## 5.2.15

No change to CpapDash itself; 5.2.14's application code and this one's are the
same. The release exists to publish a correct pair of add-on images.

### Fixed
- **The add-on image job published only one architecture** (SDD-035). Its
  check read the architecture from the manifest DESCRIPTOR, which carries only
  a media type, a digest and a size, so it failed against an image that was
  correct; the matrix then cancelled the other architecture before it
  finished. The check now reads the image config, states the platform it
  expects, and additionally proves the published image runs the add-on
  entrypoint rather than the plain service, and one architecture failing no
  longer cancels the other.

## 5.2.14

### Fixed
- **A database whose sessions table has no unique key now repairs itself**
  (SDD-034). 5.2.13 only reported the gap; this release closes it. On the
  first start after updating, an install missing
  `UNIQUE (device_id, session_start)` on `cpap_sessions` keeps one row per
  night, adds the key, and logs what it did. The copy kept is the longest one,
  because a session row only ever grows, so that is the most complete record
  of the night; the shorter copies go, and the metrics, events, breaths,
  vitals and file rows hanging off them go with them. All of that is derived
  from card files still on disk, so a Reparse rebuilds any of it. Nothing runs
  on a database that already has the key, which is every install created by a
  recent build, and nothing runs twice.

## 5.2.13

### Added
- **A database whose sessions table has no unique key now says so** (SDD-034).
  Every backend declares `UNIQUE (device_id, session_start)` on
  `cpap_sessions`, and saving a session relies on it: without it a night that
  is still growing is stored again on every burst instead of being updated, so
  the night appears twice and its hours and events inflate. A table created
  before that declaration has no such key, and nothing added one. Startup now
  checks and logs one line naming how many nights are stored more than once.
  This release only reports it and changes nothing; the repair follows once
  the reports show who has the gap.

## 5.2.12

### Fixed
- **A night of more than one session read as the average of its sessions**
  (#33, SDD-033). A three-minute mask-fit counted as much as a five-hour
  night: on an AirCurve 11 card the published IPAP read 9.40 where the night's
  minutes give 9.31. Every minute-averaged figure of such a night is now the
  mean over its minutes: pressures, leak, breathing rate, tidal volume, minute
  ventilation, timing, flow limitation and snore. A night of one session,
  which is most nights, does not change at all.
- **Such a night's events were the busiest session's, not the night's.** The
  night counted the highest single session per event type, so Home Assistant
  showed an AHI of 1.14 where the dashboard showed 1.36 for the same night.
  They are summed now, and the two agree.
- **A night of more than one session takes the machine's own percentiles.** A
  session's leak percentile cannot be combined with another's: on that card
  the night's true leak 95th is 15.6 L/min, its sessions' are 8.4 and 16.8,
  and no averaging of those finds it. Where the card's STR has the day, its
  leak 50/95, mask pressure and SpO2 are the night's. Löwenstein and Sefam
  cards have no STR and keep ours.
- **On MySQL a Sefam night was published as an AHI** (SDD-024). `index_kind`
  was neither written nor read on that engine, so an apnea-only index went out
  under the name AHI since 2026-09-06. SQLite and PostgreSQL were unaffected.

### Added
- **The 11 series' `TCV` files belong to their session** (#33). An AirCurve 11
  writes `*_TCV.edf` beside each BRP; hms-cpap treated them as loose card
  files and re-downloaded every one of them in full on every burst, about 1 MB
  a night over the ez Share. They are now fetched and resumed like the other
  session files, and reach the archive for OSCAR and SleepHQ.
- **`SA2` and `TCV` join the EDF record-count repair** (parser 2026.8.4): the
  11 series writes them like BRP/PLD/SAD, so a copy pulled mid-recording
  carried the same stale count that 5.2.11 fixed for the others.

## 5.2.11

### Fixed
- **OSCAR showed only a minute or two of flow from the archive** (CpapDash
  support ticket 127, SDD-032). ResMed writes a signal file's EDF record count
  as `-1`, or too low, while it records, and the true count when it finalizes
  the file. hms-cpap resumes BRP/PLD/SAD with Range requests, so the header
  it held was always the mid-recording one, and a header-only change never
  reached the archive. The dashboard and SleepHQ compute the count from the
  file size; OSCAR trusts the field. The archive's BRP/PLD/SAD files now carry
  the real count: repaired as each night is archived and as a zip upload is
  copied, and once at startup for the archive already on disk. A repaired
  file is byte-identical to the card's finalized copy. Only ResMed signal
  files in hms-cpap's own archive are touched, never a card read in place.
  OSCAR keeps a night it already imported: purge it there to re-import it.
- Parser pinned to 2026.8.3 (the record-count repair).

## 5.2.10

### Fixed
- **Ring files kept in a folder per night were never imported** (#32,
  SDD-028 §7). The `.vld` scan read the card root and each folder beside
  DATALOG. A tool that files every night in its own folder
  (`OXYMETRY/20260913/`) was one level too deep, and the scan's line said
  "OXYMETRY/ holds 2 folder(s), which are not searched". It now also reads
  each folder inside those, always, and still skips DATALOG and SETTINGS.

### Added
- **A ring file without the `.vld` extension is recognised by its header**
  (#32). Not every export keeps the extension. A file with no extension in
  those folders is imported when its header is a Wellue ring file's: version
  3, a real date, and its own size at offset 9. Any other file is left alone
  and not read again until it changes. A ring file still being written is
  imported once it is complete.

## 5.2.9

### Added
- **A Sefam or Löwenstein card by upload** (#28, SDD-031). The upload page
  now works out what card it was given from its files, not the install's
  format. A Sefam S.Box/SleepBox or Löwenstein Prisma zip was refused with
  "No DATALOG date folders". Such a card is kept under
  `<data_dir>/uploads/<format>/`, and every session the database does not
  hold yet is imported, older nights included, then the daily summary is
  re-derived. Uploaded history is not published to MQTT and gets no AI
  summary. Checked on a real S.Box card zipped inside a wrapper folder (241
  sessions on 173 nights) and a real Prisma `therapy.pdat` (20 of 20,
  identical to the local-folder path).
- **A Sefam card through an ez Share** (#28, SDD-031). Settings offers the
  Sefam format for ez Share. The card is copied into the archive folder:
  all of it on the first burst, then only the card's last two nights, and a
  file is fetched only when it is new or has changed.

### Fixed
- **A Sefam night added after startup was never read.** The local-folder
  S.Box path scanned the folder once, at startup; it now rescans every burst.

## 5.2.8

### Added
- **A bi-level machine shows its pressures** (#33, SDD-030). On an AirCurve
  (VAuto or S), Home Assistant gets `ipap`, `epap` and `pressure_support` per
  night, and the STR day's prescribed `str_max_ipap`, `str_min_epap`,
  `str_pressure_support` with the daily targets `str_tgt_ipap_95` and
  `str_tgt_epap_95`. The machine's pressure channels were read all along; the
  delivered one (IPAP on a bi-level) was never stored. Nights stored before
  the upgrade gain it on their next reparse. An AirSense gets no new entities,
  and a machine that stops being a bi-level has them removed. Checked on a real
  AirCurve 11 VAuto and a real AirCurve 10 VAuto: IPAP and EPAP match the
  files, and their difference is the prescribed pressure support.

### Fixed
- **The therapy mode sensor read 0 on every machine.** It now follows the
  standing rule, the session's value first and the STR's when that is 0, so a
  ResMed shows the mode its card reports. On a bi-level, 6 (AirCurve 10) and
  8 (AirCurve 11) are named VAuto, not ASV.
- **No oximeter no longer reads 0 % SpO2.** `str_spo2_50` is published as
  unknown instead, replacing a stale retained 0.00.
- An AirCurve 10's daily targets were dropped by the parser (cpapdash-parser
  2026.8.2).

## 5.2.7

### Fixed
- **A `.vld` next to the card that changes is read again** (#32). 5.2.6 read
  each file once, by name. A file caught while the other tool was still
  writing it was stored short and never completed; it is now stored again
  whenever its size or modified time changes, as the collector does for the
  card's own files.
- **A `.vld` that would not read is retried when it changes**, instead of
  only after a restart.

### Changed
- **The folder scan says what it saw.** One log line with the card folder,
  how many `.vld` files it found, the folders it looked in, and any folder it
  does not search into, so "no files where it looked" no longer looks like
  "nothing new". Logged when it changes, not every burst.

## 5.2.6

### Added
- **Remove night** (#31, SDD-029). The sessions menu can remove a whole night
  from the database: its sessions, daily summary, O2 ring data and transfer
  record, in one step, after a confirmation. It stays removed: the collector,
  the STR, the ring's files, SleepHQ auto-export and backfills all skip it.
  Reparse of the same date brings it back from the archive. Files on disk are
  never touched. `DELETE /api/sessions/{date}`.
- **The O2 ring's `.vld` files next to the card** (#32, SDD-028). A `.vld` in
  the card's root or in any folder beside `DATALOG` (another tool's
  `Oxymetry/`, say) is imported on the next pass, and the O2 upload page takes
  `.vld` as well as CSV. The same file from the ring, the card or the upload is
  one night, not three.
- `architecture/db.md` and `architecture/layers.md`: every table on the three
  databases and the code's layers, linked from the README.

### Fixed
- **Reparse works on ezShare installs.** It answered "Reparse not available"
  whenever no local folder was configured; it now reparses from the archive
  the collector fills. The Backfill page and the CPAP zip upload use the same
  root.
- **A backfilled history shows our numbers.** The backfill kept the STR's
  hours and index on every night it imported when the card had an STR; it now
  re-derives each night from its sessions, as the collector does (5.2.5).
- MySQL: reparsing a night no longer leaves orphaned session-file rows.
- A manual model training request starts at once instead of after up to a
  minute.

## 5.2.5

### Fixed
- **A live night no longer freezes at its first mask-off.** 5.2.4 took the
  night's hours from the STR whenever one had been read, and the STR counts a
  mask-on period only once it ends. On a night with a break, the dashboard,
  the sessions list and the session cards stopped at the first mask-off (47
  minutes shown with 71 recorded and the mask on) and divided the night's
  events by those minutes, so the AHI read high as well. The night's hours
  are now the sum of our own sessions, they grow with the files, and every
  index divides by them. SDD-026 is amended accordingly.
- **Leak, mask pressure and SpO2 are ours.** The STR no longer overwrites
  the values our sessions measured. It fills one only where our sessions have
  none, and still supplies what we do not compute: mode, EPR level, mask pairs
  and the nights we have no session files for.
- The machine's own duration and index stay beside ours in the STR panel.
  Every night is recalculated on the first start after the upgrade.

## 5.2.4

### Changed
- **Our numbers win, the STR stays official (SDD-026).** The dashboard, the
  30-day trends, the week index, compliance, the sessions list and the
  session cards all read the same night the same way: our exact event count
  over the machine's own therapy hours, the STR's `Duration`, or over our
  recorded span until the STR has been read. The STR's own index and
  duration are kept in their own columns and shown in the STR panel as the
  machine's report, which reads differently because the STR floors its
  index to one decimal. Nights with no session files keep the STR's figures,
  so history stays on the charts. The machine's leak and pressure percentiles
  are never replaced by session means once an STR has written the night.
  This is the same arithmetic cpapdash.com uses, so the two agree on a night.
- **The headline leak is the 95th percentile**, as on cpapdash.com. It was
  the median under a field named p95.
- **The STR is read first on a fresh run**, before any session file, so the
  first rows on the dashboard already carry the machine's hours. It used to
  wait behind every download on the card.

## 5.2.3

### Fixed
- **Mask pressure, EPR and snore were missing from a night stored file by
  file.** 5.2.2 saves a session after every checkpoint file, so the first save
  of a minute can come from the BRP alone, before the PLD that carries those
  values has been downloaded. The per-minute insert ignored the later save and
  kept the half-empty row forever, and closing the session does not reparse.
  All three databases now complete the row on a later save and never erase
  what an earlier one knew.

### Added
- **A zip for the Raspberry Pi.** `hms-cpap-linux-armhf.zip` on the release
  page holds the service built for 32-bit Raspberry Pi OS (trixie), the web
  UI, a systemd unit and an install script. Unzip, `sudo ./install.sh`, open
  the address it prints. Running it again on a newer zip is the upgrade. See
  SDD-025.

## 5.2.2

### Fixed
- **A first run stored nothing until the whole card was in.** The burst
  collector downloaded every session the card listed, then every sidecar,
  then archived the folders, and only then parsed and saved. Against a card
  holding ten nights over an ez Share, which serves about one file per
  second, the dashboard stayed empty for close to forty minutes and every
  night sat at Live. A session is now parsed and saved after every checkpoint
  file it downloads, the way a later burst already re-parses a growing night,
  so the first rows appear within seconds of the service starting.

- **The newest night comes first.** Sessions are now fetched from the latest
  night backwards, so the night worth looking at is the first one on the
  dashboard instead of the last.

## 5.2.1

### Fixed
- **A Sefam S.Box card crashed the collector.** The card parsed correctly and
  the sessions were saved, then the worker thread dereferenced a null pointer
  looking for an `STR.edf` that Sefam machines do not write. The dashboard was
  empty for data the service had just read.

- **The sessions list was empty for everyone.** A column added to one half of
  the query and not the other made it fail when the statement was prepared.
  Nothing surfaced an error: the endpoint answered normally with an empty list
  while the dashboard beside it stayed full. Anyone on 5.2.0 was affected,
  whatever their machine.

- **A night's index no longer disagrees with itself.** The sessions list rebuilt
  it from the per-type event columns, which leaves out the apneas a machine
  reports without classifying. The same night read 0.00 in the list and 60.0 on
  the dashboard. ResMed nights carrying unclassified apneas were undercounted by
  the same route.

- **Reports named the wrong machine.** Every PDF cover said "ResMed AirSense 10"
  regardless of what recorded the data.

### Changed
- **An apnea index is no longer shown as an AHI.** The Sefam S.Box scores apneas
  and never marks hypopneas, so its events-per-hour is a different measurement
  on a different scale, and roughly a third of a real AHI is missing from it.
  Every surface that showed it now says which index it is, and none of them
  grade it against AHI severity bands: the dashboard, the sessions list, the
  session detail, the 30-day trend, and the PDF, in all five languages.

- **Counts a machine never measured are no longer shown as zero.** Obstructive,
  central, hypopnea and RERA are all zero on a machine that does not classify
  its events, and every one of these read that as a clean night. The hypopnea
  tile was even coloured green. Where there is no breakdown, there is now a
  sentence saying why, and the charts and panels that would have plotted flat
  lines along zero are gone. The event count itself is still shown.

- **The therapy score is withheld for a machine whose events cannot be graded**,
  rather than computed from the parts that remain. Scoring usage and leak alone
  rated a 17 apneas/hour night as good. Usage, leak and the apnea index are all
  still reported on their own.

## 5.2.0

### Added
- **You can now pick your machine in the interface.** Löwenstein Prisma and
  Sefam S.Box have both been supported for a while and neither could be selected
  anywhere: not in Settings, not in the first-run wizard, not in the desktop
  configurator. Owners of both had to hand-edit `config.json`. Philips
  Respironics is offered too, marked experimental.

- **The data source is now two questions instead of one.** Where the files come
  from, and what wrote them:

  ```
  transport   ezshare | local | fysetc
  format      resmed | lowenstein | sefam | philips
  ```

  `local`, `lowenstein` and `sefam` were never three sources. They are one
  source, a folder on disk, read by three different parsers. Splitting them is
  what lets a question about *where* be answered by asking about where: the
  check for "did this arrive over a network, so must we write it down first?"
  used to work by listing machine brands, and was right about Sefam only because
  nobody had got round to breaking it.

  **Your existing configuration is migrated automatically** and keeps working
  untouched. The old `source` setting is still written for one release, so
  downgrading is safe. `CPAP_SOURCE` still works everywhere it did.

### Fixed
- **The folder picker was unreachable for Prisma and S.Box owners** in the
  desktop configurator. It appeared only for ResMed, so users of the two
  machines that *only* read from a folder could not choose the folder.

## 5.1.6

Catches the add-on up with CpapDash. It was pinned to the 5.1.0 image and had
stayed there through five releases, so everything below has been shipping to
everyone else and not to add-on users.

- **Five languages** across the whole interface: English, Spanish, French,
  Portuguese and Hungarian.
- **Sefam S.Box cards can be read**, with apnea detection.
- **The card is no longer re-read from end to end on every beat.** CSL and EVE
  files are fetched only when the card's own timestamp shows they were
  rewritten. This is a correctness fix as much as a saving: an EVE grows by one
  small record per scored event, the card's directory listing rounds every size
  to a whole kilobyte, and 46% of nights never cross that first kilobyte at all.
  Size could not see an apnea being recorded. The timestamp can.
- **The dashboard says which night it is showing**, with the year, in your own
  language, and says how old it is once it is no longer current.
- **Angular patched** to 21.2.22, clearing every outstanding advisory.

From this release the add-on is bumped automatically whenever CpapDash is
released, so it cannot silently fall behind again.

## 5.1.1

The add-on no longer overwrites your CpapDash configuration on every start. It
writes only the settings it actually exposes and leaves the rest of the file
alone, so the LLM, SleepHQ, oximetry, ML training, sleep staging, logging and
agent settings you set in CpapDash's own Settings page now survive a restart. An
option you leave empty no longer blanks out a value that is already there.

This matters most when moving an existing install in: copy your old
`config.json` into the add-on's data directory and everything in it is kept.

Your MQTT settings are part of that. Home Assistant's broker is used when it
offers one, and when it does not, whatever broker you already point at is left
untouched instead of being switched off. Previously an install talking to a
broker elsewhere on the network lost every sensor on the first restart.

Filling in `device_id` now also skips the setup wizard, since only someone
migrating an existing install ever types one in.

## 5.1.0

Adds ResMed myAir, off by default. Connect it and CpapDash reads your own
nights back from ResMed and shows their score next to its own, per night and per
component. Read only: nothing is ever written back.

Your myAir password is used once to sign in and is then erased. ResMed issues a
revocable token that replaces it, which can only read this account's sleep data
and cannot sign in as you anywhere. The add-on keeps that token across restarts,
so once you are connected you can clear `myair_password` from the options.

`NA` covers Australia as well as North America. `EU` emails a verification code
the first time and then stops asking.

## 5.0.5

First release of CpapDash as a Home Assistant add-on.

5.0.5 rather than an earlier version because it is the first release whose web UI
survives being served underneath an Ingress prefix. On 5.0.4 the page loads and
then fails every asset and every API call, so there was nothing to package.

The add-on is a thin layer over that published image: an entrypoint that turns
add-on options into CpapDash configuration and asks the Supervisor for the MQTT
broker's credentials, so there is nothing to type and no second password. With no
broker configured it degrades to the web UI alone rather than refusing to start.

The entities were already there: CpapDash has published MQTT discovery for its
sensors, supplies, cleaning schedules and live session state for a long time, so
no custom integration is needed and none is offered.
