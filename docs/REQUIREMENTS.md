# House Requirements & Traceability

## How to read this document

This is the register of what Keith's smart home is **supposed to do**, why, and which
automations, scripts, and helpers make each behaviour happen. Each requirement has an
id like `REQ-LR-003` (room code + number; `HOUSE` means cross-room). Numbers are never
reused. Superseded or withdrawn requirements are kept with their status changed — the
history is the point — and carry the marker in the heading itself (e.g.
`— [SUPERSEDED → REQ-HOUSE-012]`) so a heading-skimmer never learns a dead fact. The
traceability table at the end maps every automation in `automations.yaml` (keyed on
its YAML `id:` — aliases and entity_ids drift; entity_ids are frozen legacy slugs and
must never be treated as identity) to the requirements it serves, followed by a
retired-automations subtable — deleted automations move there, never silently vanish.

**Glossary (house jargon in plain words):**

- **P2** — an Aqara motion sensor (PIR type: sees movement only, not a still person).
- **FP2** — an Aqara presence sensor (radar type: holds on a still person, unlike the
  P2). The house's FP2s live in the Aqara hub and are NOT in Home Assistant, so HA
  cannot read them directly — see "presence proxy".
- **presence proxy** — a light that an out-of-HA sensor switches by itself. Home
  Assistant cannot see the sensor, but it can see the light going on and off, so the
  light is used as the stand-in signal for "someone is in that room" (REQ-HOUSE-018).
- **G3** — an Aqara camera (its motion detection is used by some rooms' lighting).
- **S100** — the wall-mounted control panel (Keith's smart wall panel).
- **gang** — one button on a wall switch; a "power gang" feeds electricity to smart
  devices, so cutting it makes them vanish from the system. The house has **29** of them
  visible to Home Assistant (verified 2026-08-12): 11 that have been named after what they
  feed, and **18 still called "Aqara Wall Switch H1 Pro"/"D1" whose loads nobody has
  written down** — the 2026-07-26 renaming walkaround was never finished. Guessing what an
  unnamed gang feeds is forbidden (REQ-MT-003, REQ-HOUSE-028).
- **dumb light / dumb load** — a light (or motor) with no smart control of its own: the
  only way to switch it is the wall gang that feeds it. The opposite of a smart fixture,
  which HA can address directly. The distinction matters because cutting a gang is safe
  for a dumb load and destructive for a smart one — it makes the smart fixture
  `unavailable`, and it comes back **lit** when power returns (REQ-HOUSE-010,
  REQ-HOUSE-028). **A trap for the unwary: "Home Assistant sees no smart device behind
  this gang" does NOT mean the load is dumb.** The 13 living-room downlights are smart and
  Aqara-app-only, invisible to HA entirely (REQ-LR-005).
- **lux** — measured brightness; "below 50 lux" means the room reads dark.
- **unavailable** — a device that has stopped talking to Home Assistant: flat battery,
  radio dropout, or its wall gang switched off. It is NOT the same as "off" — the house
  knows nothing at all about it. This matters because a rule that waits for a sensor to
  say "no movement" waits forever on a sensor that says nothing (REQ-HOUSE-024). Since
  2026-08-09 both toilets count a silent motion sensor as an empty room. *(A note on
  scale: this was originally written up as hours of lit-but-empty toilet. Re-measured, the
  real exposure over the week was about twelve minutes — the change is worth having, but it
  is insurance, not a rescue. See REQ-HOUSE-024.)*
- **hold (of a motion sensor)** — the fixed time a P2 keeps reporting "movement" after the
  last movement it saw, before it flips to "no movement". Both toilet P2s measure a hard
  **60 seconds**. It matters because every "4-minute" toilet timeout is really 4 minutes
  *plus* that 60 seconds from your own last movement — five minutes in practice.
- **context-less change** — a light going on or off with no Home Assistant command
  behind it: a wall press, the Aqara hub, or the device doing it by itself. HA can
  tell these apart from its own actions (with two caveats — see REQ-HOUSE-012 and
  REQ-HOUSE-019 Revision R1).
- **sweep** — a rule that re-checks a room every five minutes instead of waiting for a
  sensor event, so a missed event can never strand lights on (REQ-HOUSE-011). Sweeps
  only touch lights that are actually on, which is why a sweep can look like a hand
  press when the room's other lights are already off (REQ-HOUSE-019 R1).
- **ownership test / solo test** — the two checks that let the house tell Keith's hand
  press apart from its own commands (REQ-HOUSE-019). The *ownership* test asks "did one
  of my own automations, scripts, or voice commands just do this?"; the *solo* test asks
  "did any other light in the room move at the same moment?". Both are needed — they
  fail in opposite directions.
- **latch** — a switch a person flips deliberately to tell the house something
  ("I am still in here"), rather than to control a light (REQ-HOUSE-019). Two safety
  nets go with it: a **hard cap** (the latch lets go after a fixed time no matter what,
  so a forgotten switch can't burn all day) and a **vacancy release** (the latch lets go
  early if the room has been quiet for long enough that nobody can plausibly be in it).
  Since 2026-08-07 each toilet's latch IS that room's **long-visit override** and the
  only override it has (REQ-HOUSE-023); its vacancy release was deleted and replaced by
  the 30-minute catch-all's warn-and-kill (REQ-HOUSE-020).
- **long visit / short visit** — Keith's own two scenarios for a toilet, and since
  2026-08-07 the whole of how both toilets work (REQ-HOUSE-023). A **short visit** is the
  baseline: the room reads dark, you move, the lights come on, and four minutes with no
  movement turns them off. A **long visit** is the exception you ask for by hand: press
  the dumb LED switch ON and the room lights up — even in broad daylight — and stays lit
  until half an hour of no movement (three warning flashes, half a minute of grace, then
  everything off) or until you press the LED off yourself.
- **arming (a long visit)** — the hand gesture that asks for the exception, and Keith
  stated it in full on 2026-08-11 (REQ-HOUSE-025). **If the LED is off, press it on: one
  press.** **If the house has already switched the LED on for you, press it off and then
  on again: two presses** — that is the intended action, not a workaround, and the first
  press does not darken the room (the release aborts if the LED is back on within 8
  seconds). Arming also **lights the rest of the room** at the brightness and warmth for
  the time of day. **Arming is a human act at the wall only** — no camera, no motion
  sensor, no script and **no voice command** can do it (asking Jarvis to cycle a toilet
  light must never hold the room lit for 45 minutes). Pressing the LED **off** is the opposite gesture: it ends the long
  visit and switches every light in the room off.
  **Two live caveats, honest as at 2026-08-11.** (1) Until that evening a **fast** arm was
  often thrown away — pressing within about five seconds of the house switching the LED on
  meant the house mistook your press for its own command. That was fixed the same day
  (`4c56e0b`) and **is waiting on the next real press to prove it**. (2) **Pressing the LED
  off in the first few seconds of a visit does not yet darken the room** — the lights stay
  on until the ordinary four-minute rule takes them. That one is a known open defect, not
  the intended behaviour (REQ-HOUSE-025).
- **override timer — DEAD MECHANISM, do not rebuild it.** Until 2026-08-07 each toilet
  ALSO had a second, opposite timer: a *latch* (LED pressed ON) said "do not switch my
  lights OFF", while an *override timer* (lights switched OFF by hand) said "do not switch
  my lights back ON". Keith asked on 2026-08-07 *"what is the difference between the
  shower hold and override? if there is no difference, just simply and consolidate"*, and
  the answer was that they were exact opposites — so rather than merge them, the
  anti-relight override timer was **deleted from both toilets** and the latch became each
  room's single override (REQ-HOUSE-023). `timer.mt_manual_override` and
  `timer.ct_manual_override` no longer exist. The word "override" in this document now
  means the latch, unless an entry is explicitly historical (REQ-HOUSE-001,
  REQ-HOUSE-012, REQ-CT-003).
  **Note for future readers: the two names had already been mixed up once, by Keith
  himself, and his words must not be "corrected" in the wrong direction.** On 2026-08-06
  he asked *"sorry, what does the 'hold' refer to? we should be just talking about when
  the override timer was triggered by the LED turning on"* — which described the **shower
  hold / latch** (armed by an LED turning ON, keeps lights on), not the override timer
  (armed by a manual OFF, only suppressed turn-ONs). The mechanism he was asking about,
  and the one the answer given to him described, is the latch. Recorded in full under
  REQ-HOUSE-021 and REQ-HOUSE-022; the ambiguity is now moot because only one mechanism
  is left.
- **status quo (of a room)** — the room's ordinary automatic behaviour: motion lights it
  when dark, the room's own timeout switches it off. "Return the room to status quo"
  means every hold and every suppression is cleared, not just the one the house happens
  to be thinking about (REQ-HOUSE-019 refinement R2).
- **catch-all (backstop)** — a last-resort rule that exists only for the cases every
  other rule missed: it does not replace a room's normal timeout, it sits underneath it
  and fires when the normal timeout was suppressed, blocked, or never got its chance
  (REQ-HOUSE-020). A sweep is *how* a rule re-checks; a catch-all is *why* it exists.
  Since 2026-08-07 each toilet's catch-all is ALSO the rule that ends a long visit — the
  same three flashes, half a minute of grace, then everything off, whether the room was
  held by a hand press or was simply left burning (REQ-HOUSE-023).
- **grace (after the flash)** — the half-minute between the warning flashes and the
  lights actually going off. Moving, or pressing the LED off and straight back on, calls
  the house off during it. Note the LED gesture is TWO presses, not one: during a long
  visit the LED is already on, so a single press-off is the "I am leaving" signal and
  darkens the room sooner, not later (REQ-HOUSE-023).
- **fan light kit** — the lamp built into a ceiling fan. Home Assistant sees it as a
  **separate light** from the fan itself, so switching the fan off does not switch the lamp
  off and vice versa. It matters because the leaving-home command's light list does not
  include any of them (REQ-HOUSE-027 open question 2).
- **wake (of the TV)** — the television turning itself **on** in response to a command
  meant to switch it **off**. A power command sent to a set that is already off behaves as a
  toggle; because Home Assistant's reading of this TV's power state is not trusted, it can
  send that command at the wrong moment (REQ-HOUSE-026).
- **ziptrack** — a motorised outdoor blind (LR and MBR balconies).
- **strip / downlight / spot** — the three kinds of lights: LED strips, recessed
  ceiling downlights, and ceiling spotlights.

**Room codes:** LR = Living Room (incl. pantry), KITCHEN = Kitchen, MBR = Master
Bedroom, MT = Master Toilet, BR2 = Bedroom 2 (kids), BR3 = Bedroom 3 (kids),
STUDY = Study, CT = Common Toilet, CORRIDOR = Corridor, PL = Private Lift Lobby,
HOUSE = cross-room (applies to more than one room).

Backfill note: this document was built 2026-08-04 from automation/script
`description:` fields, git history (`Z:\` repo, first commit 2026-07-25), automation
creation timestamps (the UI-created automation ids decode to dates in June 2026), and
a live read of the running system. Where a request date was never recorded, the
earliest evidence is used and marked *approximate*. Caveat on id-decoded dates:
round-number automation ids (e.g. `1786300000001`) are agent-assigned and do NOT
decode to creation dates — only UI-created ids carry a real timestamp.

---

## Requirements register

### REQ-LR-001 — Living-room strips light on motion when dark

- **Stated:** ~2026-06-17 (approximate — the UI-created automation id decodes to
  2026-06-17; predates the git repo).
- **Behaviour:** When the living-room motion sensor sees movement and the room is
  measurably dark (below 50 lux, read by the same P2 sensor —
  `binary_sensor.lr_p2_occupancy` / `sensor.lr_p2_illuminance`), the LR/pantry
  strips come on at a time-of-day brightness ladder (50% white mornings, 60%
  afternoons, 45% evenings, 25% 21:00–23:00, 10% single mid-strip overnight; the
  round strip drops out of the ladder from 18:00). Must NOT fire while Movie Mode or
  Guest Mode is on, or when any of the strips is already on. Since 2026-08-04 the LR
  has NO manual-override timer (REQ-HOUSE-012 — its timer gate was removed): a manual
  daytime off relights on the next motion; Movie Mode is the keep-dark tool.
- **Why / trade-offs:** Hands-free lighting in the main living space; the lux gate
  stops daytime firing; the strips-off gate stops the ladder stamping over manual
  dimming mid-visit.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781712894495` | LR - Strips on when dark + motion | the on-rule; also the single home of the conditions + ladder, fired by REQ-LR-003 and REQ-HOUSE-005 via `automation.trigger` |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-LR-002 — LR strips off when empty; camera may only HOLD lights on

- **Stated:** off-rule ~2026-06-18 (approximate, creation timestamp); the
  camera-as-keep-alive-only rule 2026-08-01 (commit `c42f55d` demoted the camera when
  the P2 arrived, after the pre-existing camera-motion feedback loop, first broken
  2026-07-26 commit `baf594e`); camera quiet window widened 1→5 min 2026-08-02
  (commit `b0a8dde`).
- **Behaviour:** The living-room strips turn off only once both sensors agree the
  room is empty — the motion sensor quiet 1 min AND the camera quiet 5 min — plus a
  5-second delay-and-recheck before the off lands. The camera covers the PIR's blindness to a stationary person
  (TV watcher): it can VETO a turn-off but must never cause a turn-on by this rule
  (the sanctioned turn-on exception is REQ-LR-003). Movie/Guest mode disable the
  off-rule. A 5-minute sweep also fires it so a missed edge (reload/restart) cannot
  strand lights on (REQ-HOUSE-011).
- **Why / trade-offs:** Two wrongful turn-offs on 2026-08-02 (21:29, 21:51) showed
  the camera goes quiet 1–2 min on a still viewer; the 5-min window fixes that at the
  cost of an empty LR keeping its strips ~5 min.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781712910632` | LR - Strips off after no motion 1 min | the sole LR off-rule; camera veto lives in its conditions |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-LR-003 — LR camera may ALSO switch strips ON (explicit exception)

- **Stated:** 2026-08-01, Keith's request — the G3 camera may switch the strips on,
  not just hold them (commit `fb4f8a4`). Holdoff cut 2 min→45 s on 2026-08-02;
  extended to guard strip changes in BOTH directions 2026-08-03 (Keith confirmed both
  on- and off-transitions false-trigger the G3).
- **Behaviour:** Motion seen by the living-room camera may also switch the strips on
  — the sanctioned exception to the camera-holds-only rule. It does so by firing the
  REQ-LR-001 automation (with its dark/mode/strips-off conditions intact, so gating
  and the ladder stay in one place). A
  45-second holdoff after ANY LR/pantry/console strip changes state (on or off)
  guards the optical feedback loop — the camera reads its own room's light
  transitions as motion, with the optical edge landing up to ~10 s after the change.
  If the strips start cycling at night, disable ONLY this replica automation; the P2
  path is independent.
- **Why / trade-offs:** Keith wanted the camera's wider view to light the room, at
  the known risk of reintroducing the pre-`c42f55d` optical loop; the 45 s holdoff
  (down from 2 min, which had kept Keith in the dark while the camera could already
  see him) is the accepted balance. Cost: no camera-triggered relight for 45 s after
  any strip change.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1785960000001` | LR - Strips on from camera motion (replica) | replica trigger path with 45 s optical holdoff |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-LR-004 — Movie Mode suppresses LR motion lighting

- **Stated:** date unknown; present since the earliest git evidence 2026-07-25
  (approximate).
- **Behaviour:** While Movie Mode is on, neither the living-room strip on-rule nor
  the off-rule runs — the room's lighting is fully manual for the film
  (`input_boolean.lr_movie_mode` is the flag).
  `script.leaving_home` and `script.good_night` clear the flag so it cannot outlive
  the evening and block the coming-home welcome. Movie Mode gates ONLY the two LR
  strip rules — no other room (audited 2026-08-04 and confirmed already compliant
  with the LR-only scope of REQ-HOUSE-014; the leaving_home/good_night resets are
  flag clears, not gates).
- **Why / trade-offs:** Motion lighting during a movie is unwanted; the flag is
  cleared by the departure/night scripts so it never sticks.
- **Delivered by:**

  | id / entity | alias | role |
  |---|---|---|
  | `input_boolean.lr_movie_mode` | LR Movie Mode | the mode flag |
  | `1781712894495`, `1781712910632` | LR on/off rules | both gate on the flag |
  | `script.leaving_home`, `script.good_night` | Leaving Home / Good Night | clear the flag |

- **Status:** Active (verified 2026-08-04).

### REQ-LR-005 — Bring the 13 Aqara-app-only LR downlights into HA

- **Stated:** recorded by 2026-08-03 (approximate — from project memory).
- **Behaviour:** 13 LR downlights currently exist only in the Aqara app and are
  invisible to every HA automation (they take no part in motion lighting, the away
  sweep, or ghost defence). They are to be bridged into HA via the Aqara M3's Matter
  bridge, then identified, renamed, and wired into the LR rules and house defences.
- **Why / trade-offs:** Until bridged, a third of the LR's lighting is outside every
  defence this document describes.
- **Delivered by:** partial — the first 2 of the 13 arrived 2026-08-04 ~19:56/19:57
  local: the feature-wall pair `light.living_room_lr_down_fw_1`/`_2`, now covered by
  their own integration requirement (REQ-LR-006 — agreed, but as of 2026-08-05 no
  wiring has been built, so both remain outside every automation). The other 11
  are still failing to bridge (Keith, 2026-08-04 ~21:15: "I'm having issues adding
  the rest of the lights").
- **Status:** Partially delivered (2026-08-04 — 2 of 13 bridged, see REQ-LR-006;
  the remaining 11 still Awaiting hardware/bridging by Keith).

### REQ-LR-006 — Feature-wall downlights: departure/night commands only, full LR integration deferred — [AGREED, NOT YET BUILT as of 2026-08-05]

- **Stated:** 2026-08-04 (~21:15), Keith: "I'm having issues adding the rest of the
  lights. since these 2 are added, get the master agent to orchestrate all agents
  to integrate these lights to all the automations that impacts the living room
  lights." Scope NARROWED by Keith the same night (~22:55, structured Q&A): "wait
  for the rest of the lights to be added. for now, just add it to the leaving
  home, good night automations."
- **Behaviour:** The agreed behaviour is that the two feature-wall downlights get
  switched off by the leaving-home and good-night commands, and nothing else about
  them changes until the remaining lights are connected. **None of it is built yet
  — as of 2026-08-05 22:40 the two lights are visible to Home Assistant but no
  automation, script, or command in the house touches them** (verified live and
  against `automations.yaml`/`scripts.yaml`; the pipeline recorded as "in flight"
  on 2026-08-04 never produced a commit). Concretely: `light.living_room_lr_down_fw_1`
  and `_2` ("LR_Down_FW_1/2", the living-room FEATURE WALL downlights) were bridged
  via the M3 Matter bridge at ~19:56/19:57 local on 2026-08-04 — the first 2 of the
  13 Aqara-app-only LR downlights (REQ-LR-005, which stays open for the other 11).
  Same Smart Dimmable LED Driver family as the toilet downs;
  `power_on_behaviour` `on` on both (re-verified live 2026-08-05 — compliant with
  REQ-HOUSE-010, leave it ON). Agreed scope: the pair joins the `script.leaving_home`
  and `script.good_night` off-lists, PLUS one deliberate defensive measure (not scope
  creep): both FW lights join the two optical-holdoff `max()` templates — the
  camera replica's 45 s holdoff (REQ-LR-003) and the coming-home welcome's
  (REQ-HOUSE-005) — so an FW light change (good_night's own off, a voice/app
  command, or a hub-side rule) cannot read as camera motion and false-trigger
  those rules; same class as the 2026-08-03 strips fix. DEFERRED until the
  remaining 11 bridge (tied to REQ-LR-005's completion): the motion on-rule/ladder
  (including the architect's accent-vs-ladder brightness question, T3 — closed as
  "deferred with the rest"), the LR off-rule, the away lights-off backstop, and
  the ghost-escalation watch. Movie Mode actively switching the pair off was to be
  recorded as its own requirement, REQ-LR-007 — that entry was never written (doc
  finding, 2026-08-05; the number stays reserved and unused). Standing constraints for the deferred design when
  it resumes: the camera may only HOLD lights on except via the sanctioned replica
  path (REQ-LR-002/003), and Movie/Guest mode gates stay LR-only (REQ-HOUSE-014).
  Known unknowns: the feeding wall gang(s) are UNIDENTIFIED (no LR `*_power`
  entities exist — possibly among the unrenamed `aqara_wall_switch_h1_pro_*`
  gangs), so any future ghost-escalation coverage is repeat-off only, no gang cut;
  which physical fixture is FW_1 vs FW_2 is unconfirmed (their `button.*_identify`
  entities can settle it); and hub-side control is still live — BOTH lights turned
  on together at 21:04 local with no HA-visible cause, so Aqara-app rules or a
  wall control still drive them outside HA's sight.
- **Why / trade-offs:** First slice of closing the REQ-LR-005 gap. Keith chose to
  defer full integration rather than design the LR lighting twice — the accepted
  cost is that until the rest bridge, the FW pair is OUTSIDE the away sweep and
  ghost defence (a hub-side or ghost turn-on while away stays on), outside the
  motion rules, and can be relit or cut by the hub/wall outside HA's view with no
  power-cut remediation possible. Until the agreed wiring is actually built, that
  cost is larger than intended: the pair is also outside the leaving-home and
  good-night cuts, so an FW light left on when the house departs or goes to bed
  stays on all night.
- **Delivered by:** NOTHING YET. Recorded 2026-08-04 as "implementation in flight";
  no implementing commit was ever made, and a live + config check on 2026-08-05
  22:40 found no reference to either light anywhere in HA. The table below is the
  AGREED touch points, not delivered ones.

  | id / entity | alias | role (agreed — NOT implemented as of 2026-08-05) |
  |---|---|---|
  | `script.leaving_home` | Leaving Home | FW pair to join the departure light cut |
  | `script.good_night` | Good Night | FW pair to join the night light cut |
  | `1785960000001` | LR - Strips on from camera motion (replica) | FW pair to join the 45 s optical-holdoff `max()` template (defensive only) |
  | `1786026600001` | House - Coming home welcome (LR camera) | FW pair to join the welcome's 45 s holdoff `max()` template (defensive only) |

- **Status:** Partially delivered (2026-08-04 — both entities bridged, live and
  visible to HA; scope narrowed by Keith ~22:55. As of 2026-08-05 the agreed
  narrowed wiring is NOT implemented — verified live and against
  `automations.yaml`/`scripts.yaml`. The full LR integration remains deferred
  pending REQ-LR-005.)
- **Open questions:**
  - Feed wall gang(s) unidentified — no LR `*_power` entities exist. Close-out: the
    resumed walkaround (or a natural single-gang event) identifies the feed(s);
    then extend the REQ-HOUSE-015 watchdog feed map and reconsider gang-cut
    eligibility in the ghost escalation.
  - Physical FW_1-vs-FW_2 mapping unconfirmed. Close-out: run the
    `button.*_identify` entities and record which fixture is which.
  - Hub-side rules still drive the pair (both on together 21:04 local, 2026-08-04,
    no HA-visible cause) — the house's real behaviour for these lights moved into
    HA only partially; HA rules and hub rules will overlap until the hub side is
    mapped or removed. Close-out: Keith inventories/removes the Aqara-app rules for
    the pair, or they are documented as deliberate hub-side behaviour.
  - Rename APPROVED but NOT APPLIED. Keith approved it 2026-08-04 ~22:55: entity_ids
    → `light.lr_down_fw_1`/`_2` (a deliberate, sanctioned registry rename while
    nothing yet references the old doubled-prefix ids), friendly names "Living Room
    Feature Wall Down 1/2", Living Room area assignment. A live check on 2026-08-05
    22:40 found the entity_ids still `light.living_room_lr_down_fw_1`/`_2` and the
    friendly names still the raw `LR_Down_FW_1`/`_2` — the rename never happened.
    (This question was marked CLOSED in the 2026-08-04 draft; reopened 2026-08-05.)
    Close-out: rename + area assignment applied and verified live.
  - Movie Mode switching the pair off was assigned requirement number REQ-LR-007 in
    the 2026-08-04 draft, but no REQ-LR-007 entry was ever written. Close-out: a
    Record pass captures Keith's wording as REQ-LR-007, or the reference is
    withdrawn. The number is reserved either way and must not be reused.
  - Deferred-integration tracker: the motion/off/sweep/ghost design resumes when
    REQ-LR-005 completes (all 13 bridged). Close-out: REQ-LR-005 delivered and the
    full-integration requirement recorded (new REQ or this one re-widened).
  - Implementation stalled: the agreed narrowed wiring has had no commit since it
    was agreed on 2026-08-04 ~22:55. Close-out: the wiring ships and this Sync pass
    is repeated, or Keith withdraws it.

### REQ-KITCHEN-001 — Kitchen downlights follow presence (warm-white evenings, off when empty)

- **Stated:** 2026-08-01, Keith (commits `ea93faa`, `33e473e` — the 500 ms/500 ms
  power-cycle timing "matches the manual flick that is known to work"). Guest-mode
  gate removed 2026-08-04 (commit `71f38e6`, REQ-HOUSE-014).
- **Behaviour:** The kitchen downlights follow whether anyone is in the kitchen,
  using the light strips as the presence signal — the actual presence sensor lives in
  the Aqara hub, outside Home Assistant, and switches the strips itself (the kitchen
  G3 exposes no motion sensor to HA — Matter-only pairing). This is the house's
  presence-proxy principle, generalised on 2026-08-05 as REQ-HOUSE-018. Between 19:00 and 21:30, a
  strip coming on flips the dumb dual-CCT downlights to warm white via a quick
  on-off-on power cycle (500 ms steps) — but only when both downlights are off, so it
  never blinks a light someone is already using. All day, both strips off means the
  presence sensor sees nobody, and the downlights are switched off however they were
  turned on — after 2 min if the kitchen emptied inside 19:00-21:30, after 5 min at
  any other time (see REQ-KITCHEN-002; it was a flat 3 min until 2026-08-05). Since
  2026-08-04 NEITHER rule gates on Guest Mode or Movie
  Mode — those modes are living-room-only (REQ-HOUSE-014); the kitchen stays fully
  automatic even with guests in the house. (Before 2026-08-04, Guest Mode disabled
  both rules — that gating was removed in commit `71f38e6`.)
- **Why / trade-offs:** Evening warm light plus no burning downlights in an empty
  kitchen, without any HA-visible presence sensor. No optical-loop risk expected —
  the hub-side sensor is believed radar (unverified — the sensor is not in HA, so its
  type comes from the Aqara app, not observation), and radar is blind to light
  changes. The presence proxy inherits
  whatever behaviour the hub-side rules have. Accepted consequence of the 2026-08-04
  scope change (put to Keith, flagged for his veto, no objection): during Guest Mode
  the evening on-off-on warm-white power-cycle can fire with guests present, and the
  downlights auto-off on the normal vacancy delay after hub-side presence drops
  (2 min inside 19:00–21:30, 5 min otherwise — REQ-KITCHEN-002; it was a flat 3 min
  when this trade-off was accepted on 2026-08-04).
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1785960000002` | Kitchen - Downlights warm white on presence (evening) | evening warm-white on-rule (power-cycle trick) |
  | `1785960000003` | Kitchen - Downlights off when kitchen empty | all-day off-rule; vacancy delay per REQ-KITCHEN-002, plus the `/5` reload sweep (REQ-HOUSE-011) |

- **Status:** Active (verified enabled 2026-08-04, including live read-back after
  the guest-gate removal). Off-delay superseded by REQ-KITCHEN-002 on 2026-08-05.

### REQ-KITCHEN-002 — Kitchen off-delay is shorter when the lights were motion-lit

- **Stated:** 2026-08-05 (~22:30), Keith: "for the timings between 7pm to 9.30pm,
  since they are triggered by motion, there is no need to keep them on for 4 minutes
  without motion, maybe 2 minutes without motion, we can proceed to turn off. As for
  the timing outside of motion triggered timing, we can keep it to 5 minutes, because
  during these times, usually people trigger the lights on, so we can leave it to 5
  minutes, no motion before you jump in to turn off the dumb kitchen downlights."
- **Behaviour:** How long the kitchen downlights wait after the room goes empty
  depends on WHY they are on. Inside 19:00-21:30 the evening presence rule
  (`1785960000002`) lit them automatically, so 2 minutes of vacancy is enough to turn
  them off. Outside that window nothing lights them automatically — a person switched
  them on deliberately — so they get 5 minutes. "The room went empty" means both
  kitchen strips are off; the strips are the kitchen's presence proxy for the
  out-of-HA FP2 (REQ-HOUSE-018). The window is judged from the moment
  the kitchen went empty (the later `last_changed` of the two strips), not from when
  the rule happens to evaluate, so a visit ending at 21:29 still gets the 2-min
  treatment rather than being bumped to 5 min by the boundary. 19:00 is inclusive and
  21:30 exclusive, matching the on-rule's window exactly. Both the 2-min and the
  5-min vacancy edges are triggers, plus the REQ-HOUSE-011 `/5` sweep.
- **Why / trade-offs:** Keith's stated aim — stop the dumb downlights burning in an
  empty kitchen for longer than they need to when nobody chose to switch them on.
  Two consequences were measured against 7 evenings of history (2026-07-29 to
  08-05) and are ACCEPTED:
  1. **The clock starts late.** It counts from the STRIPS going off, not from the
     person leaving; the hub-side FP2 adds its own hold of roughly 20-60 s first.
     So "2 min" is about 2.5-3 min in the room — which is why Keith perceived the
     old 3-min setting as 4 minutes.
  2. **More wrongful cuts.** In the 19:00-21:30 window, vacancy gaps that ended with
     someone coming straight back happened ~1.7 times per evening at 3 min and
     ~2.9 times per evening at 2 min. Each one is visible: the downlights go off,
     then the presence rule power-cycles them back on (on-off-on, 500 ms steps), so
     it reads as a flash rather than a silent relight. If that starts to grate, 2.5
     min (`150`) is the obvious middle setting — change the `req` value in the
     rule's condition template, not a `for:` duration.
  3. **The window is a presumption, not a check.** Nothing records WHY the downlights
     are on. "Inside 19:00–21:30" is used as a stand-in for "the evening rule lit
     them", so downlights a person switched on by hand at 20:00 also get the short
     2-min delay, and downlights the evening rule lit at 21:29 get the long 5-min
     delay if the room does not empty until 21:31. This matches Keith's own reasoning
     ("since they are triggered by motion") and is accepted as-is.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1785960000003` | Kitchen - Downlights off when kitchen empty | 2-min and 5-min vacancy edge triggers; window+duration decided in a condition template |

- **Status:** Active — shipped 2026-08-05 (commit `acbf8df`), `check_config` valid, automations
  reloaded, live read-back of the loaded triggers and condition template confirmed,
  condition template rendered against live entities, and the 19:00/21:29/21:30
  boundaries unit-checked (19:00→120 s, 21:29→120 s, 21:30→300 s).

### REQ-STUDY-001 — Study strips on motion when dark; off when empty or bright

- **Stated:** ~2026-06-17 (approximate — automation creation timestamps; predate the
  git repo).
- **Behaviour:** Motion in the study when the room is dark (below 50 lux, per the
  study P2) turns on the skylight and desk strips at a time-of-day brightness/colour
  ladder;
  only fires when both are off. Strips turn off after 1 min of no motion, and also
  when the room gets bright (above 200 lux for 30 s) with nobody detected. The
  off-rule carries the 5-min sweep (REQ-HOUSE-011).
- **Why / trade-offs:** Short 1-min timeout suits a walk-through room; the
  brightness-off rule stops the strips fighting daylight.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781705595272` | Study - Strips on when dark + motion | on-rule with ladder |
  | `1781705620945` | Study - Strips off after no motion 1 min | off-rule + sweep |
  | `1781705644338` | Study - Strips off when room gets bright | daylight off-rule |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-CT-001 — Common-toilet lights on motion when dark; LED off overnight

- **Stated:** on-rule ~2026-06-17 (approximate, creation timestamp); downlights added
  2026-08-01 (commits `e3472f6`, `54a4b57`); partial-on recovery 2026-08-02 (commit
  `faec0cb`); night LED rule 2026-08-02, Keith: "too bright at night" (commit
  `8350c51`).
- **Behaviour:** Motion turns on the common toilet's LED and both downlights when the
  room is dark — where "dark" is satisfied either by lux below 50 or by any of the room's own
  lights already being on (the LED's glow inflates the lux read past 50, which used
  to lock the rule out after a partial-on). The rule fires whenever at least one of
  the three lights is off. Downlight brightness/colour follows the time of day,
  warming into the evening, down to 12% 2702 K overnight. From 23:00–06:00 the LED
  (an on/off-only device that cannot dim) must stay OFF — the downlights' 12% tier is
  the whole night light — unless both downlights are unreachable (e.g. wall switch
  cut), in which case the LED fires anyway as the only light left.
- **Why / trade-offs:** A motion edge re-applies the ladder over manual per-light
  tweaks made mid-visit — accepted so a partial-on can always recover.
  **SHIPPED 2026-08-06** (commit `441ebf6`, verified in `automations.yaml` line 173 and
  live) — REQ-HOUSE-019: this rule now carries one extra term,
  `states('light.ct_led') != 'on'`, ANDed in front of its existing LED condition, so it
  never sends a redundant `turn_on` to an already-on LED (an 8% toggle-off risk on these
  gangs). Everything above survives verbatim — including the unavailable-downlights
  escape, which is what keeps this room lit when its downlights drop off the network.
  **Also SHIPPED 2026-08-06** (same commit) — REQ-CT-003: this rule now gates on the
  common toilet's own manual-override timer, the way the MT on-rule gates on
  `timer.mt_manual_override`. Its gate is a three-armed `or`: the timer not active
  (fail-open `!= 'active'`, so an unknown or unavailable timer never blocks relighting),
  OR night hours 23:00–06:00, OR `timer.ct_shower_hold` active — a live human assertion of
  presence outranks a stale manual-off suppression. Nothing above was removed. The night
  arm is 23:00, this room's own boundary, deliberately NOT a copy of the MT's 21:00; the
  06:00–23:00 LED boundary in this rule is the other half of that, and the MT-side
  21:00-vs-23:00 inconsistency is still a question for Keith (REQ-CT-003 open question 3).
  Related, and BUILT since 2026-08-06 (commit `812f582`): REQ-HOUSE-020's 30-minute
  catch-all darkens this room after half an hour of stillness, and it is THIS rule that
  decides what happens next — motion relights the room on the normal ladder.
  **CHANGED AGAIN 2026-08-07** (commit `a2c6152`, REQ-HOUSE-023, verified in
  `automations.yaml` and live). Two edits, in opposite directions:
  - **The whole manual-override gate at the top of this rule's conditions is GONE**,
    together with its 23:00–06:00 night bypass, because the anti-relight timer it gated on
    (`timer.ct_manual_override`) was deleted. Motion now relights this room at every hour,
    with nothing able to suppress it. That is the accepted regression of Keith's decision
    2 — see REQ-HOUSE-023 and REQ-CT-003.
  - **A fourth arm was added to the "is it dark?" test:** `timer.ct_shower_hold` active.
    An armed long visit outranks the lux gate outright, so a wave relights a daylit room
    mid-visit. The existing "one of my own lights is already on" arm covers this nearly
    always, but not after a group off or an LED radio drop — which is precisely the moment
    the occupant needs the wave to work.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781709066696` | CT - Lights on when dark + motion | on-rule, ladder, night LED gate, long-visit lux bypass (since `a2c6152`) |

- **Status:** Active (verified enabled live 2026-08-07).

### REQ-CT-002 — Common-toilet lights off after 4 minutes empty

- **Stated:** 2026-08-01, Keith chose 4 min with the trade-off restated (commit
  `50f100d`, replacing the 25-min copy of the MT rule from `609182d` the same day).
- **Behaviour:** All three common-toilet lights turn off after the motion sensor has
  been quiet 4 minutes.
  Sole off-rule for the room. The 5-min sweep (REQ-HOUSE-011) also fires it after an
  automation reload landed inside the 4-min countdown on 2026-08-03 and silently
  cancelled it, leaving the lights on 50+ min.
- **Why / trade-offs:** Keith accepted that the ceiling-mounted PIR cannot see a
  motionless seated person and that ~half of visits (per the prior 8 days of history)
  will go dark mid-visit at this timeout — a wave relights instantly, measured at
  2–12 s from the ceiling mount on 2026-08-05 (19:57:27 and 20:27:00).
  **RETIRED 2026-08-07:** this entry used to warn "The MT deliberately uses 15 min
  instead; do not copy this value there." Keith ruled the opposite on 2026-08-07 — the MT
  now runs this same 4 min (REQ-HOUSE-021). The two off-rules are deliberate twins and a
  change to one is a question about both.
  This 4-minute value is UNCHANGED by Keith's 2026-08-05 decision to put the
  human-asserted occupancy latch in this room too (REQ-HOUSE-019): the latch holds the
  off-rule back while it is held, it does not alter the timeout.
  **SHIPPED 2026-08-06** (commit `441ebf6`, condition verified in `automations.yaml` and
  the rule verified enabled live) — REQ-HOUSE-019 Revision R1.9, which was mandatory:
  this rule now carries the condition
  `{{ states('timer.ct_shower_hold') != 'active' }}` and stands down ENTIRELY, its `/5`
  sweep leg included, while the common toilet's shower hold is held. Without it, this
  rule's own `/5` sweep was the thing that cancelled the CT latch — measured doing exactly
  that on 2026-08-04 07:10:00, when both CT downlights were `unavailable` so the sweep's
  LED-off was indistinguishable from a hand press. The 4-minute timeout and everything
  else above survive verbatim. Note the scope change: this rule had been out of scope for
  config changes since Keith dropped its `continue_on_error` fix; it came back in scope
  for this different reason, and `continue_on_error` is still deliberately NOT set here.
  The 4 minutes are likewise UNCHANGED by REQ-CT-003 (Keith 2026-08-06, the common
  toilet's own manual-override timer, shipped the same day): an override suppresses
  turn-ONs, it does not lengthen a timeout. This rule's own `/5` sweep offs are, however,
  a source of context-less CT light-offs that the override starter must not mistake for a
  hand press — handled by the ownership guard `1786320000004` shipped with.
  **And UNCHANGED by REQ-HOUSE-020** (Keith 2026-08-06, the 30-minute catch-all, built and
  live since commit `812f582`): 4 minutes stays 4 minutes. The catch-all sits UNDER this
  rule, not in place of it — being 7.5× longer, it can only ever fire when this rule was
  suppressed by the long-visit override or blocked outright, which is the whole reason it
  was asked for.
  **AND UNCHANGED AGAIN by REQ-HOUSE-023** (Keith 2026-08-07, commits
  `a2c6152`/`bc17e2e`/`8a2ffe7`) — but the mechanism around it moved, so read this
  carefully. **This rule's own logic and its 4 minutes are byte-for-byte untouched;** it
  is now Keith's "SHORT VISIT" in full, and he restated it in those words. What changed
  around it: the room now has ONE override instead of two, so the only thing that can
  stand this rule down is an active `timer.ct_shower_hold` (the R1.9 condition, unchanged),
  and the anti-relight timer that used to suppress the ON-rule after this rule's `/5`
  sweep offs is gone — so the "look-alike manual offs" problem this entry describes no
  longer has anything to arm. See REQ-HOUSE-023.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1785902400001` | CT - Lights off after no motion 4 min | sole off-rule + sweep; stands down entirely while the room's long-visit override is active |

- **Status:** Active (verified enabled live 2026-08-07).

### REQ-CT-003 — The common toilet gets its own manual-off override timer — [DISMANTLED 2026-08-07 → REQ-HOUSE-023]

> **THE MECHANISM THIS ENTRY DESCRIBES NO LONGER EXISTS.** On 2026-08-07 Keith collapsed
> both toilets onto a single override (REQ-HOUSE-023, decision 2). `timer.ct_manual_override`
> was deleted, as were the two automations that armed and cancelled it
> (`1786320000004`, `1786320000005`), and the common toilet's on-rule no longer gates on
> anything. **Switching the common toilet's lights off by hand no longer suppresses
> anything — the next movement relights the room, at any hour.** That is a deliberate,
> stated regression and it is the exact behaviour this requirement was written to stop; the
> cost Keith accepted is recorded under REQ-HOUSE-023. The entry below is kept in full
> because the evidence in it is still the best account of why an anti-relight override was
> ever wanted, and it is the thing to re-read before anyone proposes rebuilding one.
> Read REQ-HOUSE-023 for what the common toilet actually does now.

- **Stated:** 2026-08-06 (~00:30), Keith, verbatim: *"please apply the similar treatment
  for `timer.mt_manual_override` on the CT, with it's own override."* Said immediately
  after his release-semantics statement (REQ-HOUSE-019 refinement R2) and in the same
  sitting.
- **Behaviour (as originally built — shipped 2026-08-06 in `441ebf6`, dismantled
  2026-08-07 in `a2c6152`):** Switching the
  common toilet's lights off by hand means "I meant that — leave them off", so the room's
  motion lighting stands down for **20 minutes** instead of relighting the moment somebody
  moves. It is the same mechanism the master toilet has, given to the common toilet with
  its own separate timer, so one room's manual off never affects the other. The agreed and
  shipped numbers, all derived for this room rather than inherited from the master
  toilet's: **20 minutes** (not the MT's hour — the CT's off-rule is 4 minutes against the
  MT's 15, so a stale suppression bites sooner and for a larger share of a visit; evidence
  7 saves to 3 hurts, 2.3:1, against the MT rule's live 1.5:1); a **06:00–23:00** gate (not
  the MT's 06:00–21:00 — 23:00 is this room's own night boundary, matching its LED tier
  switch, and a copied 21:00 would have left the 22:24:08 press that motivated the whole
  request outside the gate entirely); and an early cancel once the room's PIR has been
  clear **4 minutes**, matched to the CT off-rule's own vacancy definition. Night manual
  offs start no timer — Keith wants motion to always relight at night (2026-08-02). The
  common toilet therefore now has **two complementary timers**, mirroring the master
  toilet:
  - a **shower hold** (`timer.ct_shower_hold`, REQ-HOUSE-019) — "do not switch my lights
    OFF";
  - an **override** (this requirement, a CT counterpart of `timer.mt_manual_override`) —
    "do not switch my lights back ON".
  What must NOT happen, so a reader does not over-read the request — all four held in the
  shipped build:
  - It does **not** reopen the living room or bedroom 3 overrides. Those were
    deliberately deleted on 2026-08-04 and stay deleted (REQ-HOUSE-012). The scope of
    this request is **the common toilet only**.
  - It does **not** change the CT's 4-minute timeout (REQ-CT-002) or anything the CT
    on-rule does today, including its unavailable-downlights escape (REQ-CT-001).
  - It must **not** combine with the shower hold into a state where the room cannot light
    at all — the hold says "don't switch off", the override says "don't switch on"; both
    held at once with the lights already off would be a dark toilet that motion cannot
    rescue. **Resolved in the build:** the CT on-rule's override gate has a third bypass
    arm, `timer.ct_shower_hold` active — a live human assertion of presence outranks a
    stale manual-off suppression, so the forbidden combination is unreachable.
  - It must **not** ship on the pre-`4500cf6` "no parent context = a human did it" test.
    **It did not:** the ownership guard is in `1786320000004` from day one. Without it the
    rule would have armed spuriously 8 times in 10 days — 6 from Jarvis, 1 from the CT
    off-rule's own `/5` sweep, 1 from the away backstop.
  One deliberate divergence from the master toilet, recorded so nobody "harmonises" it by
  accident: the CT starter's ownership test **includes the `conversation` arm and the MT's
  omits it**, so a voice-driven off arms the MT override but NOT the CT's. The evidence is
  why — 6 of the 8 spurious CT arms were Jarvis. If Keith later wants "Jarvis, lights off"
  to suppress the CT relight, that one arm comes out.
- **Why / trade-offs:** ha-reviewer flagged the absence as a coverage gap **before Keith
  asked**, with a measured instance. On **2026-08-05 at 22:24:08** the common toilet's
  LED went off while the room's motion sensor still read occupied — necessarily a hand at
  the CT wall plate, because the off-rule cannot fire until four minutes clear. At
  **22:32:50** motion re-fired and the on-rule relit the LED and both downlights: **a
  deliberate off undone 8 m 42 s later**, which is exactly what the master toilet's
  override exists to prevent. Verified independently by the scribe against the live
  history API, 2026-08-06, with one detail added that the reviewer's summary compressed:
  the press switched off **only** the LED — `light.ct_down_1` and `_2` burned on until
  **22:29:07/08**, which is the 4-minute off-rule firing off the 22:25:07 vacancy edge.
  So the sequence was: hand press (LED only, room still occupied) → four more minutes of
  downlights → 3 m 42 s of darkness → motion relights all three.
  **This reverses part of REQ-HOUSE-012, and the reversal is evidence-led, not a whim.**
  REQ-HOUSE-012 scoped the override to the master toilet only, on Keith's own 2026-08-04
  decision, after a 10-day evidence pull found the timer helped 13 times and hurt 49
  (~4:1 against). The honest reconciliation:
  - **That pull was about the living room and bedroom 3.** Its 34 cross-room collateral
    hurts and 15 same-room re-entry blocks were measured there.
  - **The common toilet was never separately evaluated** — it had no override to measure,
    so it contributed no evidence either way.
  - **ha-reviewer's assessment is that the CT is the one room besides the MT where a
    deliberate mid-visit lights-off is most likely intentional** rather than incidental.
  So the LR/BR3 reasoning in REQ-HOUSE-012 still stands unaltered and those overrides
  stay deleted; only its **MT-only scope** is superseded, for the CT, as of 2026-08-06.
  Counter-evidence already on file that the design must weigh (from REQ-HOUSE-019's
  CT-scope debate, measured over 10 days): the whole household presses the CT LED
  **4–5 times a day**, and **44 of 48** parent-less CT LED-ons happened while the room
  read unoccupied — consistent with the switch plate being outside the door. A CT
  override will therefore be armed by people who do not know it exists, which is what
  makes its duration (open question 1) the decisive parameter rather than a detail.
- **Delivered by — DISMANTLED. Fate of each component** (built 2026-08-06 in `441ebf6`,
  taken apart 2026-08-07 in `a2c6152`; every fate below verified against
  `automations.yaml` / `configuration.yaml` and read back live on 2026-08-07):

  | id / entity | last alias | fate |
  |---|---|---|
  | `timer.ct_manual_override` | CT Manual Override | **DELETED** from `configuration.yaml`. Lived 2026-08-06 → 2026-08-07 |
  | `1786320000004` | CT - Start override timer on manual off (day only) | **DELETED** — nothing arms an anti-relight suppression any more |
  | `1786320000005` | CT - Cancel override and shower-hold timers on vacancy | **DELETED** — the override half had nothing left to cancel, and the long-visit half was removed on purpose (REQ-HOUSE-023: the catch-all's warn-and-kill replaces the silent vacancy release) |
  | `1781709066696` | CT - Lights on when dark + motion | **KEPT, gate removed.** The whole three-armed override `or` and its 23:00–06:00 night bypass are gone; it instead gained a fourth "dark" arm that lets an ACTIVE long visit bypass the lux gate |
  | `1785902400001` | CT - Lights off after no motion 4 min | **KEPT UNCHANGED.** It is now Keith's "short visit" in full (REQ-CT-002) |
  | `1786104000001` | House - Lights off backstop while away | **KEPT UNCHANGED.** Its `/5` away sweep offs were only ever a problem because they could arm this override; with the override gone, so is the problem |
  | `timer.mt_manual_override` | MT Manual Override | **DELETED** the same day, for the same reason (REQ-HOUSE-012) |
  | `script.leaving_home`, `script.coming_home` | Leaving Home / Coming Home | **KEPT, edited.** Both now cancel TWO timers, not four. This edit had to land FIRST: the `timer.cancel` step carried no `continue_on_error`, and in `leaving_home` it is step 2 of 6, so a stale reference to a deleted timer would have aborted the script before it switched off a single light or armed `input_boolean.house_away` |
  | `timer.ct_shower_hold` | CT Shower Hold → **CT Long Visit Override** | **KEPT, renamed in friendly name only.** The object id is deliberately FROZEN at `ct_shower_hold` — renaming it would mint a new entity_id and orphan the `restore: true` records for zero behavioural gain. It is now the room's ONLY override |

- **Status:** **Superseded by REQ-HOUSE-023, 2026-08-07** (commit `a2c6152`). It was
  Active and live from 2026-08-06 (`441ebf6`) to 2026-08-07 — roughly one day. Its
  reversal of REQ-HOUSE-012's MT-only scope is now moot: neither toilet has an
  anti-relight override, and neither do the LR or BR3.
- **Open questions:** the six design questions this entry carried are now answered by the
  build and are kept below with their answers, since the reasoning is the point. Two
  things remain genuinely open.
  1. ~~**Duration — to be derived, not inherited.**~~ **ANSWERED: 20 minutes**, on a
     7-saves-to-3-hurts (2.3:1) reading of the 10-day pull, chosen because the CT's
     off-rule is 4 minutes against the MT's 15 so a stale suppression bites sooner.
  2. ~~**Vacancy cancel.**~~ **ANSWERED: 4 minutes**, matched to the CT off-rule's own
     vacancy definition, in `1786320000005`. The worry recorded here — that a 4-minute
     cancel might make the override so short-lived as to be pointless — was accepted
     rather than resolved: **it remains the thing to watch in the first week.** Close-out:
     a week of history shows whether the override survives long enough to save anything,
     or whether it is cancelled before it acts.
  3. **Day gate — ANSWERED for the CT, still OPEN for Keith on the MT.** The CT shipped
     with **06:00–23:00**, this room's own night boundary, deliberately not a copy of the
     MT's 06:00–21:00: a copied 21:00 would have left the 22:24:08 press that motivated
     the whole request outside the gate, i.e. the requirement would have been delivered in
     name only. **What is still open is the MT's own inconsistency:** automation
     `1781711024405` treats **23:00–06:00** as night for its LED tier but **21:00–06:00**
     for the override bypass (both verified in the YAML, 2026-08-06). ha-architect reads
     that as a boundary that was probably meant to match. **That is a question for Keith,
     not something to fix silently.** Close-out: Keith states which boundary he means for
     the master toilet. (REQ-HOUSE-020 open question 6 puts the same question in the wider
     "should the two toilets be consistent?" frame.)
  4. ~~**It must ship with the context-ownership guard from day one.**~~ **ANSWERED: it
     did** — `1786320000004` carries it, plus the `conversation` arm the MT omits, because
     6 of the 8 spurious arms it would otherwise have suffered were Jarvis.
  5. ~~**Interaction between the CT's two timers.**~~ **ANSWERED: the hold outranks the
     override.** An active `timer.ct_shower_hold` is a third bypass arm on the on-rule's
     override gate and also swallows the starter's arm, so "both held, room dark, motion
     cannot rescue it" is unreachable. The related REQ-HOUSE-019 question — whether a
     hand-pressed LED-off should also ARM this override — was answered the same way: it
     does not; the press releases the room and darkens it, and the latch cancels this
     timer on both branches.
  6. ~~**Scope is the common toilet only.**~~ **ANSWERED: it shipped CT-only.** The LR and
     BR3 overrides stay retired.
  7. **Post-ship verification of `441ebf6` is not recorded here.** This entry's Status
     rests on the scribe's own config read and live read-back, not on an ha-reviewer or
     ha-tester pass. **MOOT 2026-08-07** — the mechanism was deleted before any such pass
     was recorded, so it never accumulated an independent verification and now never will.
  8. **All of questions 1–7 are now MOOT** (2026-08-07, REQ-HOUSE-023). Question 2 in
     particular — "does a 4-minute vacancy cancel make the override so short-lived as to be
     pointless?" — was to be answered by a week of history and never got its week. If
     anyone ever proposes an anti-relight override again, that question is still unanswered
     and should be answered first.

### REQ-MT-001 — Master-toilet lights on motion when dark; LED off overnight

- **Stated:** on-rule ~2026-06-17 (approximate, creation timestamp); partial-on
  recovery 2026-08-02 (commit `faec0cb` — manual S100 presses had left the room
  partially on and the old all-off gate plus the LED-inflated lux read blocked every
  recovery); night LED rule 2026-08-02, Keith: "too bright at night" (commit
  `8350c51`).
- **Behaviour:** Motion turns on the master toilet's LED and all three downlights
  (Down 1 — Aqara-app-only until it was bridged into HA 2026-08-04 — joined as a
  full sibling the same day, REQ-MT-003, commit `97b3932`) when
  the room is dark — same shape as REQ-CT-001: motion + dark (lux below 50 OR any own
  light on) lights the room on the time-of-day ladder whenever at least one light is
  off; 23:00–06:00 the un-dimmable LED stays
  off (downlights at 12% 2702 K are the night light) unless all three downlights are
  unreachable. **Until 2026-08-07** the rule additionally stood down during day hours
  (06:00–21:00, moved to 06:00–23:00 that morning) while `timer.mt_manual_override` was
  running (REQ-HOUSE-012 — a fail-open gate, so a broken timer never blocked relighting).
  **That gate is GONE** (REQ-HOUSE-023): nothing suppresses this rule any more, and motion
  relights the master toilet at every hour.
- **Why / trade-offs:** A motion edge re-applies the ladder over manual/S100
  per-light tweaks mid-visit — accepted for partial-on recovery. Keith confirmed the
  Aqara app has no MT rules; the "random" MT behaviour of 2026-08-02 was manual S100
  presses. **CONTRADICTED 2026-08-05 — that "no MT rules" statement no longer holds.**
  Evidence: on 2026-08-05 all three MT downlights went off together inside ~232 ms with
  no HA cause at 21:40:28, **while HA's own MT occupancy sensor still read `on`**, and
  the same all-three-inside-~300 ms shape recurs at 00:15:36, 01:01:25, 02:56:31 and
  05:33:30, each roughly 30 s from an HA occupancy edge with the sign of the offset
  flipping. That points to a second, independent PIR hold — believed an Aqara-app rule
  on the hub's own occupancy (unverified — not visible in HA; source is the timing and
  the absence of any HA context). Recorded in full under REQ-HOUSE-019, Finding 2.
  **SHIPPED 2026-08-06** (commit `441ebf6`, verified in `automations.yaml` line 337 and
  live) — REQ-HOUSE-019: this rule now carries one extra term,
  `states('light.mt_led') != 'on'`, ANDed in front of its existing LED condition, so it
  never sends a redundant `turn_on` to an already-on LED. Nothing else was removed — the
  LED keeps being switched on automatically — and the override gate gained a third bypass
  arm, `timer.mt_shower_hold` active, so a live human assertion of presence outranks a
  stale manual-off suppression.
  Related, and BUILT since 2026-08-06 (commit `812f582`): REQ-HOUSE-020's 30-minute
  catch-all darkens this room after half an hour of stillness, and it is THIS rule that
  relights it on the next movement.
  **CHANGED AGAIN 2026-08-07** (commit `a2c6152`, REQ-HOUSE-023, verified in
  `automations.yaml` and live) — the same two edits the common toilet got, in opposite
  directions:
  - **The manual-override gate is GONE**, together with its night bypass (which
    REQ-HOUSE-022 had moved from 21:00 to 23:00 only that morning), because
    `timer.mt_manual_override` was deleted. Motion now relights the master toilet at every
    hour with nothing able to suppress it — the accepted regression of Keith's decision 2.
    Note the consequence for this room specifically: the hub-side Aqara rule that does
    ~69% of its off-switching used to arm the override on every off it produced, and now
    arms nothing.
  - **A fourth arm was added to the "is it dark?" test:** `timer.mt_shower_hold` active,
    so an armed long visit bypasses the lux gate and a wave relights a daylit room.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781711024405` | MT - Lights on when dark + motion | on-rule, ladder, night LED gate, long-visit lux bypass (since `a2c6152`). The override gate it used to carry was deleted the same day |

- **Status:** Active (verified enabled live 2026-08-07).
- **Open questions:**
  - **Is there a hub-side Aqara rule on the master toilet after all?** The timing
    evidence above says yes and contradicts Keith's 2026-08-02 statement. Close-out:
    Keith looks in the Aqara app, and either deletes the rule (which is also the only
    real fix for the mid-shower blackouts, REQ-HOUSE-019) or reports that none exists,
    in which case the ~30 s all-three offs need another explanation.

### REQ-MT-002 — Master-toilet lights off after 4 minutes empty — [WAS 15 MIN; REOPENED AND RESCALED 2026-08-07 → REQ-HOUSE-021]

> **SUPERSEDED IN PART.** The value is now **4 minutes**, matched to the common toilet
> by Keith's consistency ruling of 2026-08-07 (REQ-HOUSE-021), which reopened the closure
> recorded below. Everything else in this entry — the rule's role, its sweep, its
> shower-hold stand-down, the context/ownership behaviour of its offs — still stands.
> **The "CLOSED at 15 minutes, do not re-open" text below is retained as history, not as
> current policy.** Read REQ-HOUSE-021 for the current number and the cost Keith accepted.

- **Stated:** 25 min on 2026-08-01 (commit `ad4b42d`, replacing a 2-min/10-min pair
  after eight days of history showed 80 wrongful turn-offs); cut to 15 min on
  2026-08-03 at Keith's request — "25 minutes seems really long" (commit `bf8fe74`);
  cut to **4 min on 2026-08-07** at Keith's request for consistency across both toilets
  (REQ-HOUSE-021).
- **Behaviour:** All four master-toilet lights (the LED and all three downlights —
  Down 1 since 2026-08-04, REQ-MT-003) turn off after the motion sensor has
  been quiet 15 minutes. Sole off-rule for the room. The off action carries
  `continue_on_error` (since 2026-08-04, reviewer fix D4, commit `ca3c6dd`) so one
  unavailable downlight cannot abort the rest of the sweep. Carries the 5-min sweep (REQ-HOUSE-011) — the
  2026-08-03 14:57 ghost (a downlight turning itself on in an empty room) burned 3
  hours because an edge-triggered rule never catches a light that comes on with
  nobody there. Offs fired by the P2 vacancy EDGE carry a parent context and so do not
  start the override timer; offs fired by this rule's `/5` sweep carry NO context and
  DO start it — corrected 2026-08-05, and fixed in config on 2026-08-06 by the ownership
  guard (commit `4500cf6`), see REQ-HOUSE-012.
  **SHIPPED 2026-08-06** (commit `441ebf6`, verified in `automations.yaml` and live): this
  rule now carries `{{ states('timer.mt_shower_hold') != 'active' }}` and stands down
  ENTIRELY — its `/5` sweep leg included, deliberately — while the master toilet's shower
  hold is held (REQ-HOUSE-019 R1.9). The substitute backstops while it is stood down are
  the hold's own 2-hour cap, which HA core enforces and a reload cannot lose, and the
  vacancy cancel at PIR-clear 30 minutes in `1786300000001`.
  **The 15 minutes are UNCHANGED by REQ-HOUSE-020** (Keith 2026-08-06, the 30-minute
  catch-all, built and live since commit `812f582`): the catch-all sits UNDER this rule, at
  double its length, so it can only fire in the cases where this rule was suppressed by the
  hold or blocked outright. It is not a shortening, a lengthening, or a reopening of the
  timeout question closed on 2026-08-05.
  **FURTHER AFFECTED 2026-08-07 by REQ-HOUSE-023** (commits
  `a2c6152`/`bc17e2e`/`8a2ffe7`), and the distinction matters: **this rule's own logic and
  its 4 minutes are byte-for-byte untouched — it is now Keith's "SHORT VISIT" in full, in
  his own words — but three things around it moved.** (1) The only thing that can stand it
  down is an active `timer.mt_shower_hold`, now called the long-visit override; the
  anti-relight timer that its `/5` sweep offs used to arm is deleted, so the whole
  "sweep offs look like hand presses" problem described above no longer has anything to
  arm. (2) The hold's cap is 45 min, not 2 h (REQ-HOUSE-021), and (3) **the vacancy cancel
  named above as a substitute backstop, `1786300000001`, is DELETED.** While the override
  is active the substitute backstops are now the 45-minute cap and the catch-all's
  warn-and-kill in `1786406400001` — both of which end with a three-flash warning rather
  than a silent release.
- **Why / trade-offs:** The PIR cannot see the shower or a seated person and went
  quiet up to 19.5 min during real visits; at 15 min occasional lights-off on a long
  shower is explicitly accepted (restated to Keith at the change).
  **[HISTORY — REOPENED 2026-08-07 BY REQ-HOUSE-021, WHICH SET 4 MIN.]
  The timeout question is CLOSED at 15 minutes as of 2026-08-05.** The tester's
  7-day counterfactual makes 15 min the KNEE — the shortest timeout with ZERO wrongful
  offs, with only ~3.7 min/day of lit time even removable by shortening it. 15 minutes
  of quiet is unreachable INSIDE an occupied block (2026-08-05's 74-min and 107-min
  burns had maximum internal gaps of 6.9 and 11.7 min) but plentiful between
  visits (108 gaps ≥15 min in 7 days); the rule fires 6.65×/day. The lever is the
  human-asserted occupancy latch (REQ-HOUSE-019), not the number.
  Superseded by that closure, and NOT to be reopened without new evidence: the earlier
  "if that grates, restore 25 min", the 25-minute proposal itself, the A1–A5 option set
  put to Keith, and the note "add a second presence signal (humidity or mmWave) before
  shortening again". Keith's LED latch (REQ-HOUSE-019) is the second presence signal,
  at no hardware cost.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1785902400002` | MT - Lights off after no motion 4 min | sole off-rule + sweep; stands down entirely while the room's long-visit override is active |

- **Status:** Active (verified enabled live 2026-08-07). **Value is 4 min since
  2026-08-07 (REQ-HOUSE-021).** The "fixed at 15 min, closed 2026-08-05" status it carried
  before is superseded. Logic further unchanged by REQ-HOUSE-023 the same day.
- **Open questions:**
  - ~~**The rule's own `description:` in `automations.yaml` is out of date**, still
    offering "restore 25 min or add a second presence signal before shortening again".~~
    **CLOSED 2026-08-06** — the description now states that 15 min is the measured knee,
    that the option set is superseded, and that the agreed direction is the LED latch
    (REQ-HOUSE-019), not a timeout change. Verified in `automations.yaml`.

### REQ-MT-003 — MT Down 1 (newly bridged) joins every master-toilet automation and defence

- **Stated:** 2026-08-04 (evening), Keith: "MT_Down_1 has just been added. Please add
  it to the master toilet automations, and do all the reviews, audit and
  documentation required."
- **Behaviour:** The master toilet's third downlight, connected to the smart-home
  system for the first time today, must behave exactly like the other two — every
  master-toilet rule and every house defence that covers Down 2 and Down 3 must
  cover Down 1 as well. Concretely: `light.mt_down_1` was bridged into HA on
  2026-08-04 via the Aqara M3 Matter bridge (until then it was Aqara-app-only and
  invisible to every automation — the stale "Down 1 not in HA" notes under
  REQ-MT-001 / REQ-HOUSE-003 / 009 / 010 / 015 were all amended today). It joins:
  the motion on-rule and its ladder (REQ-MT-001), the 15-min off-rule (REQ-MT-002),
  the leaving-home light cut (REQ-HOUSE-004), the away lights-off backstop
  (REQ-HOUSE-008), the away ghost escalation (REQ-HOUSE-009), the offline alert
  (REQ-HOUSE-003), and the at-home power-cycle remediation
  (`script.power_cycle_mt_downs`, REQ-HOUSE-009). What must NOT happen while
  Down 1's feed gang is unproven — nobody knows whether `light.mt_down_main_power`
  (the proven feed of down_2) or `light.mt_down_shower_power` (the walkaround-named
  feed of down_3) feeds it: the ghost escalation gives Down 1 REPEAT-OFF ONLY, never
  a gang cut (a wrong-gang cut blacks out a different fixture), and power-aware
  checks (the offline-alert gang suppression) must require BOTH MT gangs on before
  treating a Down 1 `unavailable` as a network event — the house's standing
  unproven-mapping treatment, same precedent as the CT pair (commit `389fe7a`).
  Its `power_on_behaviour` select stays ON per REQ-HOUSE-010 (verified `on`,
  power_on_level 255, at bridging — deliberate, Keith's dumb-way wall-gang
  directive).
- **Why / trade-offs:** Until today the ghost escalation and the MT off-backstop
  could never touch Down 1 — a device-side ghost on it would have burned
  unchallenged, and every "all MT lights off" behaviour silently missed a third of
  the room's downlights (same gap class as the 13 LR downlights, REQ-LR-005).
  Bridging closes that gap. The unproven-feed treatment trades precision for
  safety: Down 1's offline alerts are over-suppressed (silenced whenever EITHER MT
  gang is off), and a repeatedly ghosting Down 1 while away only gets repeat offs
  until the feed is proven. Live read 2026-08-04: same "Smart Dimmable LED Driver"
  capabilities as down_2/3 (colour temp 2702–6535 K).
- **Delivered by:** commits `97b3932` (wiring) + `ca3c6dd` (reviewer fixes), both
  2026-08-04, reviewer-audited and tester-verified the same evening (tester report:
  `Z:\.claude\tester\2026-08-04-mt-down-1-wiring.md`). The as-built set is wider
  than the touch points predicted at Record time — the reviewer caught three
  omissions (coming_home, restore_power, and the override-timer starter), included
  below:

  | id / entity | alias | role |
  |---|---|---|
  | `1781711024405` | MT - Lights on when dark + motion | Down 1 in the ladder targets, the any-light-on "dark" alternative, and the not-all-on gate; the LED night fallback now requires ALL THREE downs unreachable |
  | `1785902400002` | MT - Lights off after no motion 4 min | Down 1 in the off set; the `light.turn_off` gained `continue_on_error: true` (reviewer D4 — one unavailable down must not abort the rest of the sweep) |
  | `1785952800001` | House - Toilet downlight offline alert | watches Down 1 (fifth node); MT branch suppressed unless BOTH MT gangs on and stable 5+ min (feed unproven; reviewer D1 — see REQ-HOUSE-003) |
  | `1786104000001` | House - Lights off backstop while away | Down 1 in the sweep set |
  | `1786190000001` | House - Away ghost light escalation (power cut) | watches Down 1, repeat-off tier only — deliberately NOT in the gang map while the feed is unproven |
  | `1786025520001` | MT - Start override timer on manual off (day only) | **DELETED 2026-08-07** (REQ-HOUSE-023). Had watched Down 1 for context-less daytime offs (REQ-HOUSE-012 — omitted from the Record-time prediction) |
  | `1786320000001` | MT - Long visit override latch (manual LED) | Down 1 in the arm branch's `turn_on`, in the release branch's `turn_off`, and in the solo-press test's `max()` over all three downlights |
  | `1786320000002` | MT - Relight downlights while long visit override active | Down 1 among the watched and relit downlights |
  | `1786406400001` | MT - Long visit release and catch-all | Down 1 in the "is anything lit" test, in the flash set, and in the final `turn_off` |
  | `1786500000001` | MT - Cancel long visit override when the room goes dark | Down 1 is one of the four lights that must all be off before the override is cancelled |
  | `script.leaving_home` | Leaving Home | Down 1 in the departure light cut |
  | `script.coming_home` | Coming Home | pair-feeds-pair cleanup: Down 1 listed under BOTH MT gangs in `cut_downs`, so either cut gang's arrival cleanup also switches Down 1 off (omitted from the prediction) |
  | `script.power_cycle_mt_downs` | Power Cycle MT Downlights | cycling both gangs covers Down 1 whichever feeds it; the rejoin wait now requires all three downs back; end-dark cleanup includes Down 1 |
  | `script.restore_power` | Restore Power | no gang change needed (both MT gangs already listed); description records `select.mt_down_1_power_on_behaviour` verified `on` 2026-08-04 (omitted from the prediction) |

- **Status:** Active (delivered 2026-08-04, commits `97b3932` + `ca3c6dd`; live
  first-fire captured by the tester at 20:41:19 local — all four MT lights off in
  4.2 s including Down 1; the override-timer starter correctly did NOT start on
  those automation-context offs, and the vacancy-cancel fired the same instant.
  Note added 2026-08-05: that fire was the P2 vacancy EDGE, which does carry a
  context — it does NOT generalise. The same rule's `/5` sweep offs carry none and DID
  start the timer; see the correction under REQ-HOUSE-012. **All of that is moot since
  2026-08-07** — the override timer and its starter are deleted (REQ-HOUSE-023) — but the
  context lesson behind it is not, and still governs the latch's ownership tests.)
  **Re-verified 2026-08-07:** Down 1 is present in all six of the master toilet's rules
  under the REQ-HOUSE-023 build, and in the four rows added to the table above.
  Registry housekeeping the same day: friendly name renamed raw "MT_down_1" →
  "Master Toilet Down 1" (entity_id unchanged, device renamed too — verified live),
  and the device had NO area — assigned to `master_toilet` via the registry
  (tester MEDIUM defect, closed same session; `area_entities` now returns all
  three downs, so area-targeted calls can no longer miss Down 1).
- **Open questions:**
  - Which MT gang feeds Down 1 is still unknown. Close-out: the watchdog's PASSIVE
    feed-proof protocol (brief commits `ff700ff`/`3c359fa`) — the first natural
    single-gang event that takes exactly one proven down plus Down 1 unavailable
    proves the feed; then extend the REQ-HOUSE-015 feed map, admit Down 1 to the
    ghost escalation's gang-cut tier, and narrow the offline-alert suppression to
    the actual feed gang. No deliberate gang test while the mapping is unproven.
  - Down 1 spent weeks as an Aqara-app-only device and may carry leftover hub-side
    rules; a hub-side OFF arrives context-less and would start the REQ-HOUSE-012
    override timer in day hours, silently standing down MT motion lighting. The
    watchdog runs a first-week watch on Down 1 for device-side ONs AND context-less
    OFFs (reference fingerprint 2026-08-04 12:00:42Z, believed Keith's
    bridging-session testing — recorded as a shape to watch, not an incident).
    Close-out: the first week passes clean, or a hub-side rule is found and Keith
    removes it in the Aqara app.
  - Reviewer residual D3, accepted for now but Keith's call remains open: after a
    mixed gang cut, the arrival cleanup (pair-feeds-pair) may switch Down 1 off
    mid-visit if someone enters the MT within the ~90 s coming-home window — same
    accepted class as the CT pair. Close-out: Keith confirms the acceptance is
    final, or asks for a fix once the feed is proven (which removes the
    pair-feeds-pair over-reach entirely).
  - Not yet verified live (tester's pending-manual-checks list — close-out: each
    ticked off on its next natural occurrence, backed by the watchdog first-week
    watch): the on-rule ladder lighting Down 1 on the next walk-in; the away
    backstop and ghost escalation acting on Down 1; the offline alert end-to-end;
    `power_cycle_mt_downs` / `leaving_home` / `coming_home` end-to-end (including
    the REQ-HOUSE-016 TV step) on the next real departure; the LED night fallback.

### REQ-BR3-001 — BR3 spots on motion when dark

- **Stated:** ~2026-06-20 (approximate — automation creation timestamp; predates the
  git repo). Optical holdoff widened 10 s→90 s on 2026-08-03 (audit); holdoff widened
  from watching spot 1 only to BOTH spots on 2026-08-04 (cross-audit, commit
  `56d12a2`).
- **Behaviour:** Motion seen by the bedroom-3 camera turns on both ceiling spots at a
  time-of-day brightness/colour ladder. "Dark" is sun-based (sunset −30 min to
  sunrise +30 min) OR rain/fog per the NEA Bukit Merah / rainfall sensors — BR3 has
  no lux sensor. Since 2026-08-04 BR3 has NO manual-override timer (REQ-HOUSE-012 —
  its timer gate was removed): a manual daytime off relights on the next camera
  motion, after the 90 s holdoff below. Guards against the camera's optical feedback
  loop: fires only
  when both spots are off, only when NEITHER spot changed in the last 90 s (the
  holdoff maxes `last_changed` over both spots — since 2026-08-04; before that it
  watched only spot 1, so an event touching only spot 2 left the holdoff open), and
  only on a camera edge that was preceded by 2+ s of quiet.
- **Why / trade-offs:** History showed camera edges up to ~58 s after a spot off, so
  the old 10 s holdoff let the away backstop's own offs relight the room in a 5-min
  flash cycle; the cost of 90 s is no auto-relight for 90 s after any spot change
  (same trade as the LR replica's 45 s). The 2026-08-04 both-spots widening closed
  the residual gap where a spot-2-only change (a ghost, or an off-rule pass with
  spot 1 already off) could still resurrect the flash cycle.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781929421495` | BR3 - Spots on when motion + dark | on-rule with ladder and holdoff guards |

- **Status:** Active (verified enabled 2026-08-04).
- **Open questions:**
  - The house principle "in camera rooms the G3 may only HOLD lights on, never
    switch them on" (see REQ-LR-002/003) is contradicted here by design necessity:
    BR3 has no PIR, so its camera IS the on-trigger, wrapped in holdoff/debounce
    guards instead. Keith to confirm BR3 is a standing exception (like the LR
    replica) or whether a PIR should be added so the principle can hold.
  - Known trap: the BR3 spots report `unavailable` (not `off`) when their feeding
    Aqara wall switch is off, which silently blocks this automation. (Since
    2026-08-04 the watchdog classifies such windows — REQ-HOUSE-015 — but the feed
    gang is still unidentified and the automation still blocks silently.)

### REQ-BR3-002 — BR3 spots off after 5 minutes empty

- **Stated:** ~2026-06-20 (approximate, creation timestamp).
- **Behaviour:** Both spots turn off after the camera has seen no motion for 5
  minutes. Carries the 5-min sweep (REQ-HOUSE-011), with a matching camera-quiet
  5-min condition so the sweep can never fire while the camera still sees someone or
  just lost them.
- **Why / trade-offs:** The camera is also the only presence signal here; 5 min
  absorbs its normal quiet gaps.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781929450900` | BR3 - Spots off after no motion 5 min | off-rule + sweep |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-HOUSE-001 — Manual daytime off suppresses motion lighting for 1 h (house-wide timer) — [SUPERSEDED → REQ-HOUSE-012]

- **Stated:** ~2026-06-20 for LR and BR3 (approximate — automation creation
  timestamps); extended to the MT on 2026-08-02 at Keith's request, with S100 panel
  presses counting as manual (commit `4a52ad9`).
- **Behaviour (as originally built):** Switching a light off by hand in the living
  room, bedroom 3, or master toilet during the day paused motion lighting in ALL
  THREE rooms for one hour. Concretely: a manual light-off (no automation parent
  context — wall switch, app, S100) in any of those rooms during day hours
  (06:00–21:00) started `timer.house_manual_override` for 1 hour. While the timer
  runs, the motion on-rules in ALL THREE rooms stand down. Between 21:00 and 06:00
  the timer is bypassed entirely — a night manual off never starts it, and motion
  always relights (Keith 2026-08-02, same trade-off stated for all three rooms).
  `script.leaving_home` and `script.coming_home` cancel the timer so it can never
  block the welcome lights.
- **Why / trade-offs:** "I turned it off on purpose, stop relighting me" — without
  the exit-motion suppression, walking out after a manual off relit the room. The
  house-wide scope was an artefact of implementation reuse (one shared timer), NOT a
  deliberate design decision, and the accepted-sounding trade-off ("a bathroom off
  suppresses LR motion lighting for 1 h") was never actually accepted by Keith — see
  the 2026-08-04 incident under REQ-HOUSE-012, which supersedes this scope.
- **Delivered by (historical — dismantled 2026-08-04, commits `d4ea15a`/`b36365c`):**

  | id / entity | alias | fate |
  |---|---|---|
  | `timer.house_manual_override` | House Manual Override | DELETED (was the last `.storage` TIMER helper — `input_boolean.house_away`, `lr_movie_mode`, and `house_guest_mode` remain `.storage` helpers; replaced by `timer.mt_manual_override` in `configuration.yaml`) |
  | `1781929932408` | House - Start override timer on manual off (LR, day only) | DELETED |
  | `1781964706164` | House - Start override timer on manual off (BR3, day only) | DELETED |
  | `1786025520001` | House - Start override timer on manual off (MT, day only) | kept, re-aliased and repointed to the MT timer (see REQ-HOUSE-012) |
  | `1781712894495`, `1781929421495` | LR / BR3 on-rules | timer OR-blocks REMOVED — LR/BR3 no longer gate on any override timer |
  | `1781711024405` | MT on-rule | gate retargeted to `timer.mt_manual_override` (see REQ-HOUSE-012) |

- **Status:** Superseded by REQ-HOUSE-012 (2026-08-04). The house-wide implementation
  was fully dismantled the same day — nothing of this scope is running any more.

### REQ-HOUSE-002 — Restore Power brings back every gang feeding a smart device (BR2 excluded)

- **Stated:** 2026-08-01 (commits `c9d72f9`, `4b65f1f`).
- **Behaviour:** One command switches back on every wall-switch button confirmed to
  feed a smart device — because anything behind an off gang vanishes from the system
  (reports `unavailable`) and its automations fail silently. The command is
  `script.restore_power`, exposed to Assist. Only confirmed smart-load gangs
  are listed, so the script never switches on an actual dumb light. BR2 is
  deliberately EXCLUDED: it is the kids' bedroom and its T1 spots restore to
  `previous`/on (verified 2026-08-01 — the spots came back on within six seconds); do
  not re-add until the gangs are decoupled or that behaviour is changed. Because
  power-on behaviour is deliberately ON house-wide (REQ-HOUSE-010), running this
  relights downlights behind any gang that was off — `coming_home` cleans that up on
  arrival; anyone running it manually should expect it and switch them off after.
  Since 2026-08-04 (commit `389fe7a`) the two Common Toilet feed gangs are in the
  list: the 2026-08-03 07:51 CT blackout turned out to be a physical wall-plate
  press cutting mains to both CT downlights via two anonymous H1 Pro gangs on the
  same plate as the CT LED; they were renamed `light.ct_down_power_1`/`_2` (registry,
  Common Toilet area) and added, so a plate press or an away ghost-cut no longer
  strands the CT downs unavailable forever. The CT gang→down mapping is UNPROVEN
  (both were re-powered together) — pair feeds pair: `coming_home`'s arrival cleanup
  maps EITHER cut CT gang to BOTH CT downs (an extra off on an already-off down is
  harmless).
- **Why / trade-offs:** Family members cut gangs the dumb way; this is the one-shot
  recovery.
- **Delivered by:**

  | entity | alias | role |
  |---|---|---|
  | `script.restore_power` | Restore Power | the script |

- **Status:** Active (verified 2026-08-04).
- **Open questions:** the corridor power-on-behaviour selects are cross-labelled
  (`corridor_down_1_power_on_behaviour` belongs to the Corridor Down 2 device and
  vice versa) — pending the unfinished 2026-07-26 rename walkaround.

### REQ-HOUSE-003 — Alert when a toilet downlight drops off the network

- **Stated:** 2026-08-01 (commit `4ae3b9a`; drop-out clusters first confirmed
  2026-08-01).
- **Behaviour:** If any of the five toilet downlights drops off the network for more
  than five minutes while its power is known good, Keith's phone gets an alert. The
  watched devices are the five Smart Dimmable LED Driver Matter nodes — MT down
  1/2/3 (Down 1 since 2026-08-04, REQ-MT-003) and CT down 1/2 — siblings usually
  drop together. Since the evening of 2026-08-04 the alert is power-aware for BOTH
  toilets: an MT node alerts only when BOTH MT feeding gangs are on, and a CT node
  only when both CT gangs (`ct_down_power_1`/`_2`, identified that day — commit
  `389fe7a`) are on — so an alert now means a POWERED node dropped off Matter, and
  a plain wall-switch cut no longer pings for either toilet (a cut looks identical
  but never self-recovers — the 2026-08-02 21:00 CT "drop-out" was Keith killing
  the wall switch; re-powering is `restore_power`/`coming_home`'s job, not a page).
  Reviewer fix D1 (commit `ca3c6dd`, same evening): the gangs must have been on AND
  stable for 5+ minutes, not merely on now — a completed manual gang power-cycle
  (`script.power_cycle_mt_downs` cuts power for exactly the trigger's 5-min hold)
  was otherwise producing up to three phantom offline pings right after re-power;
  the CT branch had the same shape. Genuine powered drops still alert at 5 min.
  Soft failures (node up but ignoring commands) don't show as
  unavailable; the watchdog hunts those via system-log signatures instead, and its
  daily review independently classifies every `unavailable` window as powered
  drop-off vs power cut (REQ-HOUSE-015).
- **Why / trade-offs:** Builds a correlation record of drop-out windows for the
  Matter reliability investigation, without paging on wall-switch cuts or on the
  house's own remediation cycles. Accepted fail-quiet caveats, all documented in
  the automation's own `description:`/review notes: (1) `last_changed` resets on an
  HA restart, so the alert is quiet for the first 5 min after a restart; (2) a
  missing gang entity suppresses the branch (the template's expand drops it —
  fail-quiet, as before); (3) the alert has no periodic sweep, so a drop whose
  5-min trigger timer is eaten by a reload never alerts; (4) a watched entity
  missing from both branch lists would hit the fail-OPEN else-branch (empty gang
  list passes) — unreachable today, noted in case the lists ever drift.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1785952800001` | House - Toilet downlight offline alert | the alert rule — five nodes, per-toilet gang-stability suppression |

- **Status:** Active (verified enabled 2026-08-04; power-aware CT branch `389fe7a`,
  Down 1 + both-gangs MT branch `97b3932`, 5-min stability window `ca3c6dd` — all
  2026-08-04).

### REQ-HOUSE-004 — "Leaving home" command

- **Stated:** 2026-08-02, Keith (commit `418dd81`; LR zip added `941e359` the same
  evening).
- **Behaviour:** One "leaving home" command shuts the house down for departure:
  it clears Movie Mode and both toilets' long-visit overrides, switches off every named
  room light (and, since 2026-08-04, the TV — REQ-HOUSE-016), closes the
  living-room ziptrack, then marks the house away. Concretely:
  `script.leaving_home` cancels `timer.mt_shower_hold` and `timer.ct_shower_hold` (it
  cancelled four timers from 2026-08-06 until 2026-08-07, when the two `*_manual_override`
  timers were deleted — REQ-HOUSE-023) so nothing blocks the coming-home welcome, and arms
  `input_boolean.house_away` — which is what makes the LR G3 the
  coming-home trigger (REQ-HOUSE-005). **The self-defeating cancel recorded here until
  2026-08-07 is now MOOT:** the script's own MT light-offs used to re-start the override
  timer it had just cancelled (measured 2026-08-05, four starts at 08:20:53); there is no
  such timer to re-start. **A different hazard replaces it:** that `timer.cancel` is step 2
  of 6 and carries no `continue_on_error`, so a reference to a deleted timer would abort the
  departure before any light was switched off or `house_away` armed. It was corrected before
  the deletions, deliberately. Leave the flat within the
  welcome's dead window. Deliberately NOT touched: the `*_power` wall gangs (cutting
  them makes smart devices unavailable), every unrenamed `aqara_wall_switch_h1_pro_*`
  gang (loads unknown — 2026-07-26 walkaround unfinished), ALL fans (kids may be
  sleeping under one), the BR2 kids' spots, Guest Mode (a multi-day state that
  outlives one departure), and camera/voice hardware.
- **Why / trade-offs:** Away can be armed with kids asleep at home — the fan/BR2
  exclusions exist exactly for that; the away defences (REQ-HOUSE-008/009) carry the
  same exclusions.
- **AMENDED 2026-08-11 by Keith — two changes to this command, neither built yet. Everything
  above is left exactly as it was written; read it as the position up to 2026-08-10.**
  1. **The fan exclusion quoted above is OVERRULED.** Keith: *"the fans are not triggered to
     be off-ed"*, and on scope: *"all fans should turn off when the leaving home command is
     given."* **All seven fan entities, unconditionally — including the MBR and BR2 bedroom
     fans that the "kids may be sleeping under one" rationale was written to protect.** The
     rationale is not deleted; it is recorded as a named risk Keith accepted, under
     **REQ-HOUSE-027**, which owns this change. **The rest of the exclusion list above is
     untouched**: the `*_power` gangs, the unrenamed `aqara_wall_switch_h1_pro_*` gangs, the
     BR2 kids' spots, Guest Mode and the camera/voice hardware all stay excluded, for the
     reasons given above.
  2. **The TV step is on hold.** Keith reports the departure **switches the TV ON**, and rules
     that if HA cannot reliably tell whether the TV is on or off, the TV leaves this command
     entirely — **REQ-HOUSE-026**. Until that is settled, the sentence above ("and, since
     2026-08-04, the TV") describes what the script does, not what is agreed to be right.
- **AMENDED AGAIN 2026-08-12 by Keith — a third change, not built.**
  3. **The GANG exclusion quoted above is now challenged too.** Keith: *"can we also add the
     switches that powers the dumb lights, study fan to turn off during the leaving home
     protocol?"* He wants the wall gangs feeding **dumb** loads — and the **Study fan**, whose
     only control is the `light.study_fan_power` mains gang — switched off by the departure.
     **REQ-HOUSE-028** owns this. The exclusion text above is NOT deleted: its own wording
     already sanctioned exactly this request *"once [the rename walkaround] resumes"*, and it
     has not resumed, so most of the request is not buildable yet. Read REQ-HOUSE-028 before
     touching any gang here.
- **THE EXCLUSION LIST ABOVE IS BEING DISMANTLED PIECE BY PIECE — read this before assuming
  any remaining item is settled.** The list was written in one breath on 2026-08-02 and named
  six exclusions: the `*_power` gangs, the unrenamed `aqara_wall_switch_h1_pro_*` gangs, all
  fans, the BR2 kids' spots, Guest Mode, and camera/voice hardware. Within ten days Keith has
  overruled two of them:

  | Excluded 2026-08-02 | Status as at 2026-08-12 |
  |---|---|
  | All fans ("kids may be sleeping under one") | **REVERSED 2026-08-11** — REQ-HOUSE-027, all seven fans, no bedroom exemption |
  | The `*_power` wall gangs | **CHALLENGED 2026-08-12** — REQ-HOUSE-028, for confirmed dumb loads + the Study fan |
  | The unrenamed `aqara_wall_switch_h1_pro_*` gangs | **CHALLENGED 2026-08-12** — same entry; blocked on the unfinished rename walkaround |
  | The BR2 kids' spots | Still excluded — **but expect it to be questioned**; it rests on the same "kids are home" reasoning Keith has already overruled once |
  | Guest Mode | Still excluded — "a multi-day state that outlives one departure" is the only one of the six with a reason unrelated to hardware or sleeping children |
  | Camera / voice hardware | Still excluded — **expect it to be questioned**; nobody has asked Keith about it since 2026-08-02 |

  **The pattern, stated plainly so the next reader is not surprised:** these were not
  oversights, they were judgements, and Keith is working through them one at a time as he
  notices things left running. Anyone implementing a departure change should assume the
  remaining three are provisional, and should not cite "it was excluded on 2026-08-02" as if
  that settled anything — it settles what was decided then, not what Keith wants now.
- **Delivered by:**

  | entity | alias | role |
  |---|---|---|
  | `script.leaving_home` | Leaving Home | the command |
  | `input_boolean.house_away` | House Away | the away flag it arms |

- **Status:** Active — **with three amendments. Two of them SHIPPED on 2026-08-12 in commit
  `4aaaa4a` (00:21:59 +0800) and the sentences above have NOT yet been rewritten around them:
  REQ-HOUSE-027 (all seven fans plus the six fan light kits are now swept) and REQ-HOUSE-026
  (the TV step is now gated on a strict `is_state('media_player.tv', 'on')`). A full Sync pass
  over this entry is owed.** The third, **REQ-HOUSE-028 (dumb-light gangs + the Study fan), is
  stated 2026-08-12 and NOT built.**

### REQ-HOUSE-005 — Coming-home welcome: the LR camera is the arrival trigger

- **Stated:** 2026-08-02, Keith (commit `418dd81`). Dead window widened 3→5 min the
  same evening, per Keith (commit `714ee53`). Strip-change holdoff added by the
  2026-08-03 audit.
- **Behaviour:** Once the house has been marked away for five minutes, the
  living-room camera becomes the arrival trigger: motion there runs the welcome —
  a phone alert, then the coming-home routine. Concretely: while House Away has been
  on for 5+ minutes, motion on the LR G3 notifies Keith's phone, then runs
  `script.coming_home` — which disarms
  away, runs `script.restore_power` early (re-powering any gang the ghost escalation
  cut — REQ-HOUSE-009), cancels both toilets' long-visit overrides
  (`timer.mt_shower_hold` / `timer.ct_shower_hold`; it cancelled four timers until
  2026-08-07, REQ-HOUSE-023), fires the LR on-automation with
  its conditions intact (dark gate, ladder — nothing happens on a bright afternoon;
  a conditional cleanup step switches off downlights relit by a restored gang), and
  finally parks the LR ziptrack at 60% open (REQ-HOUSE-007). The 5-minute dead
  window exists so Keith's own exit through the LR after "leaving home" (and the
  optical blip when the lights cut) can't bounce the welcome; a 45 s holdoff after
  ANY LR strip change (on or off) also gates the trigger, because the away
  backstop's own light-offs read as camera motion and were self-disarming away
  (history: 8 of 82 strip offs produced a camera edge within 1 s). `coming_home` is
  safe to run by voice any time, armed or not.
- **Why / trade-offs:** Known residual risk, explicitly accepted for now: a camera
  false-positive in the empty flat runs the welcome and disarms away. If that shows
  up in the ledger, gate the welcome on a second signal before trusting it. A named
  candidate source since 2026-08-04 (reviewer note at the REQ-HOUSE-016 TV wiring):
  the TV is a persistent optical source in the camera's view, and a Samsung
  self-wake flicker in the empty flat could false-fire the welcome and disarm away
  — self-announcing via the welcome's phone ping, so accepted with no config
  change.
- **Delivered by:**

  | id / entity | alias | role |
  |---|---|---|
  | `1786026600001` | House - Coming home welcome (LR camera) | armed-while-away trigger with dead window + holdoff |
  | `script.coming_home` | Coming Home | disarm, restore power, lights, zip |
  | `input_boolean.house_away` | House Away | arming flag |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-HOUSE-006 — "Good night" command

- **Stated:** 2026-08-02, Keith (commit `88d6d66`).
- **Behaviour:** One "good night" command closes the living-room ziptrack fully,
  clears Movie Mode, and switches off the common-area lights and fans. Concretely:
  `script.good_night` covers the lights of LR + pantry, kitchen, study, BR3,
  corridor, and the fan light kits, and the fans of LR, living balcony, BR3, and
  yard.
  Bedroom fans and lights (MBR, BR2) are untouched — people are sleeping under them.
  The study fan has no controllable entity (dumb motor behind its power gang) and
  stays out. Motion in the LR or BR3 afterwards can still relight those rooms
  briefly — the night automations stay armed on purpose for safe walking.
- **Why / trade-offs:** Aircons are NOT included yet — no climate entities exist in
  HA (the Daikin at 192.168.0.13 is discovered but unreachable/never set up).
- **Delivered by:**

  | entity | alias | role |
  |---|---|---|
  | `script.good_night` | Good Night | the command |

- **Status:** Active (verified 2026-08-04).

### REQ-HOUSE-007 — Ziptrack control by scene wrappers; LR zip capped at 60% on arrival (child safety)

- **Stated:** scene-wrapper approach 2026-08-02 (diagnosis: the Tuya zip motors obey
  only the control DP and report nothing back — the `cover.*` entities are dead for
  commands AND feedback; commit `941e359`). Timed position engine + 60% cap
  2026-08-02 (commits `1011351`, `88d6d66`). The 60% gap limit is Keith's wife's
  child-safety requirement (2026-08-02).
- **Behaviour:** The ziptrack blinds are moved only through dedicated scripts,
  because the blinds' own Home Assistant controls are dead. All zip movement goes
  through scripts firing Smart Life tap-to-run scenes
  (`script.lr_zip_open/close/pause`, `script.mbr_zip_*`) — never the cover entities. `script.zip_set_position` reaches intermediate positions by timed travel
  from Keith's stopwatch calibration (LR 45.75 s close / 52.26 s open, MBR 40.65 /
  43.93), rebasing to an end-stop first because there is no position feedback. The
  coming-home sequence parks the LR zip at 60% open, NEVER fully open, and rebases
  on the CLOSED end so the blind never travels past 60% even mid-sequence. Don't
  queue two calls on the same zip — they fight.
- **Why / trade-offs:** Timed positioning drifts with cloud latency (a 0.45 s bias
  is compensated); end-stop calls are exact. The child-safety cap trades daylight
  for a gap a child cannot fit through.
- **Delivered by:**

  | entity | alias | role |
  |---|---|---|
  | `script.zip_set_position` | Zip Set Position | timed positional engine (rebase + travel) |
  | `script.lr_zip_open` / `lr_zip_close` / `lr_zip_pause` | LR Zip Open/Close/Pause | LR end-stop/pause commands |
  | `script.mbr_zip_open` / `mbr_zip_close` / `mbr_zip_pause` | MBR Zip Open/Close/Pause | MBR end-stop/pause commands |
  | `script.coming_home` | Coming Home | the 60%-with-closed-rebase caller |

- **Status:** Active (verified 2026-08-04).

### REQ-HOUSE-008 — Lights-off backstop while away

- **Stated:** 2026-08-03 (commit `bf8fe74`), after `mt_down_2` turned itself on at
  14:57 in an empty house and burned 3 hours.
- **Behaviour:** While the house is marked away, a sweep every five minutes switches
  off any room light found on — the same set of lights the leaving-home command
  switches off. Rooms with an HA-visible
  presence signal (LR, Study, MT, CT, BR3) are skipped while it reads motion —
  because away can be armed with kids asleep at home; the kitchen, the Private Lift
  Lobby, corridor, MBR, BR2 wardrobe strip and the misc drivers are swept
  unconditionally, on the grounds that they have no HA-visible presence sensor. Same
  deliberate exclusions as `leaving_home`: power gangs, fans, BR2 spots.
  **NOTE 2026-08-11: that sentence no longer describes `leaving_home`.** Keith has ruled that
  the departure must switch **all** fans off (REQ-HOUSE-027) — but he was asked about the
  departure only, and said nothing about this sweep. **This backstop is UNCHANGED and still
  excludes the fans**, so a fan started after departure is still not swept. Recorded as
  REQ-HOUSE-027 open question 3; do not "align" the two lists without asking him.
- **Why / trade-offs:** Edge-triggered off-rules never catch a light that comes on in
  an already-empty room. Keith chose lights-off house-wide over cutting power gangs.
  Known tension, recorded 2026-08-05 and NOT yet resolved: two of the
  unconditionally-swept rooms — kitchen and PL — do have a presence signal after all,
  the hub-driven presence-proxy lights of REQ-HOUSE-018, and the swept lights ARE
  those proxy lights (`light.kitchen_strip_1`/`_2` and `light.pl_strip`). So while
  away is armed with people at home, this sweep both ignores their presence and
  destroys the signal every five minutes. See the open question under REQ-HOUSE-018.
  **SHIPPED 2026-08-06** (commit `441ebf6`, verified in `automations.yaml` and live) —
  REQ-HOUSE-019 Revision R1.9, which was mandatory: this sweep's toilet branches now check
  their room's shower-hold timer, so an away sweep cannot switch a held toilet's lights
  off. It had produced a measured false release of the latch on 2026-08-05 08:26:01 — it
  switched `light.ct_led` off while both CT downlights were already not `on`, so nothing
  grouped and the off looked like a hand press. The same event is the evidence for R1's
  placement rule: this automation rewrote its own state with a fresh context **0.31 s**
  after issuing the off, which is why an ownership test must run in `conditions:` and
  never after a delay. Note the consequence: while a hold runs, this room is outside the
  away backstop too — bounded by the hold's own cap (REQ-HOUSE-011 carve-out).
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1786104000001` | House - Lights off backstop while away | the 5-min sweep |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-HOUSE-009 — Ghost-light escalation while away; at-home power-cycle remediation

- **Stated:** 2026-08-03 (commits `e9f5c33`, `135a21a`, `21f9bd9`, `28ec605`), after
  the ghost-downlight analysis found 60 solo device-side turn-ons in 11 days on the
  MT/MBR/corridor downlights. Post-wait activity re-check added 2026-08-04
  (cross-audit, commit `56d12a2`); two known limitations recorded 2026-08-04 at
  Keith's explicit request (adversarial review — see Why / trade-offs).
- **Behaviour:** While the house is away, any watched light that turns itself on with
  nobody and no automation behind it (a "ghost") is switched straight back off.
  Concretely: a context-less turn-on (no automation parent, no user — the definition
  of a ghost, per Keith + audit 2026-08-03) of a watched downlight gets an immediate
  off. If the SAME light ghosts on again within
  30 min, its feeding wall gang is cut so the ghost source cannot relight it;
  `restore_power` (run by `coming_home`) re-powers it on arrival, and the arrival
  cleanup switches the relit downlights off (power-on behaviour is deliberately ON —
  REQ-HOUSE-010). The gang cut is self-verifying: if the ghost still reads on 10 min
  after the cut, the gang is restored, the light switched off again, and Keith is
  told the wiring map is wrong. `mbr_down_1` and both corridor downlights have no
  identified gang (2026-07-26 walkaround unfinished) and only get repeat off
  commands. `mt_down_1` (bridged into HA 2026-08-04, previously Aqara-app-only and
  untouchable by this defence — REQ-MT-003, wired the same day, commit `97b3932`)
  joined that repeat-off-only
  tier: it is fed by ONE of the two MT gangs but which one is unproven, so it is
  deliberately NOT in the gang map and gets no gang cut until the feed is proven. The whole rule stands down while `binary_sensor.house_activity` reads
  motion — the PIR-only aggregate with a 10-min hold that Keith asked for as the
  robust someone-is-around signal (P2 PIRs; BR3 camera only when neither spot
  changed in 90 s; any BR2 device change as the kids' proxy, since BR2 has no
  sensor). Since 2026-08-04 (commit `56d12a2`) that stand-down holds at BOTH decision
  points: activity is checked at trigger time AND re-checked after the 30-min wait,
  before any gang cut — so a kid waking mid-wait (e.g. at 2 am, pressing an MT wall
  control) can no longer read as a second ghost and get the gang cut on an occupied
  bathroom. Known accepted cost: a BR2 ghost event also pauses the escalation ~20
  min. At home the remediation is MANUAL only: `script.power_cycle_mt_downs` /
  `power_cycle_mbr_downs` cut the gangs 5 min, re-power, and end dark — deliberately
  never automatic, because the PIR cannot prove the shower is empty and an auto-cut
  could black out an occupied bathroom with no motion relight possible.
- **Why / trade-offs:** Second line of defence behind REQ-HOUSE-008; cutting power is
  the only thing a device-side ghost cannot undo. Two known limitations, both
  low-severity, surfaced by the 2026-08-04 adversarial review and accepted-for-now by
  Keith the same day (he explicitly asked they be documented here):
  - **Any re-light counts as a second ghost — even a deliberate one.** The 30-min
    wait treats ANY re-light of a ghost light as a second ghost, including a
    user-context turn-on: if Keith remotely lights a watched light from the app while
    away, that light's gang gets cut and he receives a "ghost" notification.
    Mitigations: the notification itself tells him what happened, and
    `restore_power` re-powers the gang on arrival. Backlog fix: check the second-on's
    context before cutting.
  - **The activity sensor fails OPEN.** If the `binary_sensor.house_activity`
    template errors (e.g. a referenced entity missing during early startup) the
    sensor reads `unavailable`, the `!= 'on'` gates pass, and the escalation proceeds
    unguarded. Practically low-risk — the post-wait check runs 30 minutes after the
    trigger, long past startup. Backlog fix: missing-entity guards in the sensor
    template.
- **Delivered by:**

  | id / entity | alias | role |
  |---|---|---|
  | `1786190000001` | House - Away ghost light escalation (power cut) | off, escalate to gang cut, self-verify |
  | `binary_sensor.house_activity` | House Activity | someone-is-around stand-down gate (template sensor, configuration.yaml) |
  | `script.power_cycle_mt_downs` | Power Cycle MT Downlights | manual at-home remediation |
  | `script.power_cycle_mbr_downs` | Power Cycle MBR Downlights | manual at-home remediation (mbr_down_1 excluded, gang unknown) |
  | `script.restore_power` / `script.coming_home` | Restore Power / Coming Home | arrival re-power + cleanup |

- **Status:** Active (verified enabled 2026-08-04; re-verified enabled in the live sweep of
  2026-08-11, `last_triggered` 2026-08-05 06:31:41).
- **Open questions:**
  1. **NEW, OPEN and UNATTRIBUTED, 2026-08-11 — 60 × `Template variable error: 'wait' is
     undefined` in the log, source not yet proven.** The **most plausible** source is this
     rule (`1786190000001`, the `wait.`-referencing templates around `automations.yaml`
     lines 1692 and 1734), **but that is a hypothesis, not a finding.** It is explicitly
     **NOT** the toilet catch-alls: their `wait.` references follow their own
     `wait_template`, so the variable is defined by the time they are read. **Nothing has
     been shown to misbehave** — a template variable error of this kind evaluates to
     undefined and the surrounding condition typically fails closed — but 60 occurrences is
     not noise. Close-out: ha-watchdog attributes the errors to a specific rule and the
     result is recorded here; only then does a fix get designed.
  2. **NEW, OPEN as a KNOWN BLIND SPOT rather than a defect, 2026-08-11 — this rule cannot
     escalate a toilet override armed by the new arm hatch.** Its ghost test guards on
     `parent_id` / `user_id` only, so a hatch-armed relight is **rejected and never
     escalated**. Cleanup then falls to the toilets' own 30-minute catch-all and 45-minute
     cap, and the dark-cancel rule cannot help because the LED is on. **A false arm while
     away is reachable but has never been observed (0 in 373 opportunities), and no
     `input_boolean.house_away` gate was put on the hatch deliberately** — a stale away flag
     would then block a genuine wall press, a failure mode this house has already suffered
     (REQ-HOUSE-025 residual R3). Close-out: none required unless an away-time false arm is
     actually observed; if one is, this is the rule to revisit.

### REQ-HOUSE-010 — power_on_behaviour is deliberately ON; automations clean up, never reconfigure

- **Stated:** 2026-08-03, Keith (commits `6e38486`, `08fca16`): the "Turn on when the
  power is restored" Aqara app setting is deliberate and house-wide — a physical gang
  flip must light the room for dumb-way use by family and guests.
- **Behaviour:** Every downlight must come back ON when its wall switch restores
  power, so the house keeps working the dumb way — and nothing automated may change
  that setting. Concretely: no automation, script, or agent may set the downlight
  `power_on_behaviour` selects to `off`. When restoring a cut gang relights its
  downlights (arrival, restore_power, wrong-mapping recovery), the cleanup is an
  explicit `light.turn_off` afterwards — never a select change. History: a
  2026-08-01 HA session had set several selects to `off`, fighting the app policy,
  and the BR3/BR2 T1 spots were on `previous`; all reachable selects were re-aligned
  to `on` on 2026-08-03 (MT 2/3, MBR 2/3, corridor 1/2, CT 1/2, BR3 spots 1/2).
  `mbr_down_1` and the two remaining T1 spots were unavailable and still need setting
  when their gangs are re-powered. `mt_down_1`, bridged into HA 2026-08-04
  (REQ-MT-003), was verified `on` with power_on_level 255 at bridging — compliant on
  arrival; never set it to `off`.
- **Why / trade-offs:** The house must keep working the dumb way at every wall gang;
  the cost is that every re-power relights downlights, which the cleanup steps
  absorb.
- **Delivered by:** policy constraint on everything; enforced in
  `script.restore_power` documentation, the `coming_home` cleanup step, and the
  ghost-escalation recovery paths.
- **Status:** Active (2026-08-03).

### REQ-HOUSE-011 — Off-rules must survive reloads and ghost-ons (5-min sweep)

- **Stated:** 2026-08-03 (commit `65ede14`), after the CT 50-min overrun and the MT
  14:57 3-hour ghost proved edge-triggered off-rules never recover a lost edge.
- **Behaviour:** Every room's lights-off rule re-checks its room every five minutes
  in addition to reacting to sensor events, so a missed event can never strand lights
  on. Concretely: every room off-rule (Study, CT, MT, LR, BR3, Kitchen) carries a
  `/5`-minute time-pattern trigger in addition to its sensor edge, with a matching
  sensor-quiet-for condition so the sweep can never turn lights off during a live
  visit (including inside a PIR quiet gap). A reload/restart that eats a pending
  edge timer, or a light that comes on in an already-empty room, is corrected within
  5 minutes.
- **Why / trade-offs:** Slightly more rule evaluations; no behavioural change during
  occupancy.
  **CARVE-OUT, LIVE SINCE 2026-08-06 (commit `441ebf6`, REQ-HOUSE-019 R1.9) — the
  five-minute guarantee no longer holds unconditionally in the two toilets.** While a
  room's shower hold is active, that room's off-rule stands down ENTIRELY, its `/5` sweep
  leg included, and so does the away backstop's branch for that room. This is deliberate:
  the sweep leg is exactly what a held occupancy latch has to suppress, and — because a
  sweep moves only the lights that are actually on — a sweep in a room whose other lights
  are already off or unavailable is indistinguishable from a hand press, measured
  cancelling the CT latch twice. What replaces the sweep during a hold is the hold's own
  hard cap, which HA core enforces and a reload cannot lose (**both 45 min since
  2026-08-07**, REQ-HOUSE-021), plus — **since 2026-08-07** — the 30-minute catch-all's
  warn-and-kill in `1786406400001`/`2`, which REPLACED the vacancy release that used to sit
  here (`1786300000001` and `1786320000005` are DELETED, REQ-HOUSE-023). Every other room's
  sweep is unaffected. REQ-HOUSE-020 is his answer to the residual risk this carve-out
  leaves, and it is **BUILT AND LIVE since 2026-08-06** (commit `812f582`).
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781705620945` | Study - Strips off after no motion 1 min | sweep + 1-min hold |
  | `1785902400001` | CT - Lights off after no motion 4 min | sweep + 4-min hold; **whole rule stands down during a CT shower hold since 2026-08-06** |
  | `1785902400002` | MT - Lights off after no motion 4 min | sweep + 4-min hold (15 min until 2026-08-07, REQ-HOUSE-021); **whole rule stands down during an MT long-visit override since 2026-08-06** |
  | `1781712910632` | LR - Strips off after no motion 1 min | sweep + P2/camera holds |
  | `1781929450900` | BR3 - Spots off after no motion 5 min | sweep + 5-min camera hold |
  | `1785960000003` | Kitchen - Downlights off when kitchen empty | sweep + 2-min/5-min strip hold (REQ-KITCHEN-002) |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-HOUSE-012 — Manual-off override timer: master toilet keeps it, LR and BR3 dismantled — [FULLY DISMANTLED 2026-08-07 → REQ-HOUSE-023]

> **THE MECHANISM THIS ENTRY DESCRIBES NO LONGER EXISTS ANYWHERE IN THE HOUSE.** On
> 2026-08-07 Keith collapsed each toilet onto a single override (REQ-HOUSE-023,
> decision 2). `timer.mt_manual_override` was deleted along with `timer.ct_manual_override`,
> and with them the four automations that armed and cancelled the two
> (`1786025520001`, `1786320000004`, `1786300000001`, `1786320000005`). **No room in the
> house now has an anti-relight override: switching any light off by hand suppresses
> nothing, and the next movement relights the room, at any hour.** For the LR and BR3 that
> has been true since 2026-08-04 and is unchanged; what is new is that the two toilets have
> joined them. That is a deliberate, stated regression — Keith was shown that it undoes the
> exact protection this requirement and REQ-CT-003 existed to provide, and chose one
> override per room anyway. The cost and the evidence behind it are in REQ-HOUSE-023.
> The entry below is kept because its 10-day evidence pull (helped 13, hurt 49) is still
> the best account of the mechanism's real-world value and is the thing to re-read before
> anyone proposes rebuilding one. **Read REQ-HOUSE-023 for what the toilets do now.**

- **Stated:** 2026-08-04, Keith — stated in two steps the same morning. First, after
  the cross-room incident: "the master toilet override timer should only apply to the
  master toilet lights" (per-room scoping). Then, after the evidence pull, narrowed
  further the same day: "only apply the override timer to the master toilet for now,
  there is no need for the rest to have the override timer." The MT-only form is the
  final decision; the intermediate per-room-everywhere form was never built.
- **Behaviour (as originally built — dismantled 2026-08-07 in `a2c6152`):** Switching any
  master-toilet light off by hand during the day
  (06:00–21:00) pauses that room's motion lighting for up to one hour — and only that
  room's. Concretely: any context-less daytime off of an MT light (wall switch or
  Keith's S100 panel; technically ANY off arriving with no automation parent context
  qualifies — which would include a hub-side Aqara rule if one ever appears, though
  none was known when built: Keith confirmed 2026-08-02 there are no MT Aqara-app
  rules, see REQ-MT-001; since 2026-08-04 the newly bridged Down 1 could carry a
  leftover hub-side rule, which the watchdog's first-week watch covers — see the
  REQ-MT-003 open questions) starts `timer.mt_manual_override` for 1 hour. While it runs, ONLY the MT
  motion on-rule stands down; no other room is affected. The timer is cancelled early
  once the MT PIR has been clear for 15 minutes (visit over — matched to the MT
  off-rule's vacancy definition so the cancel never believes the room empty sooner
  than the rule that switches its lights off; a /5-min sweep makes the cancel
  reload/restart-proof); 1 hour is the hard cap. The on-rule's gate is fail-open
  (`!= 'active'` — an `unknown`/`unavailable` timer never blocks relighting) OR'd
  with the 21:00–06:00 night bypass: night motion always relights, and a night
  manual off starts no timer (carried over from REQ-HOUSE-001).
  **CORRECTION 2026-08-05 — the claim previously recorded here, that "the MT 15-min
  off-rule's own offs carry automation context, so they never start the timer", is
  FALSE and is now proven false. The house's own actions DO start this timer.** The
  starter's test is `trigger.to_state.context.parent_id is none`, and a parent context
  only exists when the acting automation was itself triggered by something that
  carried one — i.e. the MT off-rule's P2 vacancy EDGE. An off produced by a
  `time_pattern` trigger carries no context at all, so every `/5` sweep-driven off is
  indistinguishable from a wall press; the same is true of offs from
  `script.leaving_home` and from the away backstop. Measured on 2026-08-05: the timer
  was spuriously started SIX times — four at 08:20:53 by `script.leaving_home`, plus
  08:30:00 and 19:40:00 by the away backstop (`1786104000001`). A further consequence,
  confirmed against `scripts.yaml`: `leaving_home` cancels the timer at step 2 and
  then switches the MT lights off at step 3, so the departure re-starts the very timer
  it just cancelled and MT motion lighting stands down for up to an hour afterwards
  (day hours only). `coming_home` has the same shape when it is run by voice rather
  than by the welcome automation (inferred from the same mechanism — not yet observed).
  **FIXED IN CONFIG 2026-08-06** (commit `4500cf6`, verified in `automations.yaml` and
  live): the starter's condition now additionally requires the off's `context.id` to
  match no automation's and no script's own current context id, so a machine-driven off
  stays identifiable even with a null parent. The `description:` was rewritten in the same
  commit and no longer asserts the false claim. Two limits of the fix are recorded IN that
  description and must not be forgotten: (a) it is a point-in-time snapshot of
  `states.automation`/`states.script`, not a causal trace, so a script whose light-off is
  its FINAL step, after a run longer than ~5 s, has already rewritten its own context and
  would sail through — `script.leaving_home` is caught today only because its MT offs land
  mid-run; (b) the hub-side Aqara rule, roughly 69% of the room's off-switching, arrives
  with a fresh context, a null parent, a null user and no matching entity, so it passes
  the guard and arms the override exactly as before. A `context.user_id is none` clause
  was deliberately NOT added, because that would also stop voice and app offs arming the
  override — a behaviour change Keith has not asked for.
  Related, recorded 2026-08-05/06: REQ-HOUSE-019 Revision R1 names the general answer to
  this whole class of problem — a **context-ownership test** that asks whether a change's
  `context.id` belongs to a live automation, script, or conversation entity, instead of
  inferring "a human did it" from a missing parent. R1 also measured the trap that comes
  with it: the owner slot moves within a fraction of a second (0.31 s in the recorded
  case), so the test only works when evaluated at trigger time in `conditions:`. R1
  applies it to the toilet-LED latch only; whether it is also the right fix HERE is
  ha-architect's call, not this document's. NO
  OTHER ROOM has an override timer any more: a manual daytime off in the LR or BR3
  no longer suppresses motion lighting there — the next motion relights the room.
  Movie Mode is the intentional keep-the-LR-dark tool.
  **SCOPE REVERSED FOR THE COMMON TOILET, 2026-08-06 — REQ-CT-003, and it has now
  SHIPPED (commit `441ebf6`).** Keith asked that
  the common toilet get "its own override" too, after ha-reviewer flagged the gap with a
  measured case (2026-08-05 22:24:08 hand press, undone by a motion relight 8 m 42 s
  later). So the "MASTER TOILET ONLY" scope in this entry's original heading is no longer
  true and the heading now says so. **What has NOT changed:** the LR and BR3 overrides
  stay deleted, and the 4:1 evidence that killed them stands untouched — that pull
  measured the LR and BR3, and the CT was never separately evaluated because it had no
  override to measure. The CT's numbers were NOT inherited from the MT's: it shipped at
  **20 minutes**, not an hour, on a 7-saves-to-3-hurts (2.3:1) reading of the 10-day
  pull, with a **06:00–23:00** gate rather than the MT's 06:00–21:00.
  Also related, 2026-08-06 and now SETTLED IN CONFIG: REQ-HOUSE-019's R2 refinement makes
  a hand-pressed toilet LED-off mean "I am done and leaving" — it cancels **this** timer
  as well as the shower hold, and switches the room's downlights off. The tension a
  reader would otherwise hit in the config — `1786025520001` triggers on `light.mt_led`
  going off, so in day hours the very press meant to release the room would also arm this
  timer — was resolved in favour of the press: the starter now **swallows the arm while
  `timer.mt_shower_hold` is active**, and the latch cancels this timer explicitly on both
  of its branches as belt and braces against the per-light race (a four-light group off
  fires the starter up to four times and not all runs are ordered after the cancel).
- **Why / trade-offs:** The house-wide timer (REQ-HOUSE-001) bit Keith on the morning
  of 2026-08-04: a 06:20 manual off in the master toilet suppressed living-room
  motion lighting when he walked into the LR at ~06:38–06:55 — lux was 5, both LR
  sensors fired, and the on-rule rejected every trigger because the MT-started timer
  was still running. An ha-analyst evidence pull (recorder DB, 2026-07-25 → 08-04,
  all 25 timer windows) found the timer **helped 13 times vs hurt 49** (~4:1 against)
  — 34 of the hurts were cross-room collateral and 15 were same-room re-entry blocks
  (someone coming back into the room they'd darkened and getting no light). That
  evidence drove both halves of the decision: drop the LR/BR3 timers entirely, and
  give the surviving MT timer a vacancy cancel so a manual off's intent dies with the
  visit instead of blocking the next one. Accepted trade-offs, all restated to Keith:
  - **MT shower residual:** the P2 is PIR — a still occupant (shower) reads vacant at
    15 min, so their next motion can relight lights they manually switched off; worst
    case equals the pre-timer world. Re-entries in the 5–15-min vacancy band stay
    blocked; the analyst's 5-min figure is the documented tuning knob (in the cancel
    rule's `description:`) if that grates, at the cost of more shower relights.
  - **LR:** a manual daytime off while dark with continued presence relights on the
    next P2 motion immediately (~2/day per the evidence, mostly evenings); Movie Mode
    is the sanctioned keep-dark tool.
  - **BR3:** same, after the existing 90 s optical holdoff (REQ-BR3-001).
  - **MT context-less offs:** any context-less off starts the timer exactly like a
    wall press — which would include a hub-side Aqara rule if one is ever added
    (none exists: Keith confirmed no MT Aqara-app rules on 2026-08-02, and the
    hub-rule theory for the "random" MT behaviour was retracted then — REQ-MT-001).
    Known and accepted.
- **Delivered by — DISMANTLED. Fate of each component** (verified against
  `automations.yaml` / `configuration.yaml` / `scripts.yaml` and read back live
  2026-08-07):

  | id / entity | last alias | fate |
  |---|---|---|
  | `timer.mt_manual_override` | MT Manual Override | **DELETED** from `configuration.yaml` 2026-08-07 (`a2c6152`). Lived 2026-08-04 → 2026-08-07 |
  | `1786025520001` | MT - Start override timer on manual off (day only) | **DELETED** 2026-08-07 (`a2c6152`) |
  | `1786300000001` | MT - Cancel override and shower-hold timers on vacancy | **DELETED** 2026-08-07 (`a2c6152`). Its override half had nothing left to cancel; its long-visit half was removed deliberately, the catch-all's warn-and-kill replacing the silent vacancy release (REQ-HOUSE-023) |
  | `1781711024405` | MT - Lights on when dark + motion | **KEPT, gate removed.** The override `or` and its night bypass are gone; it gained a "long visit active" arm on the lux gate instead |
  | `script.leaving_home`, `script.coming_home` | Leaving Home / Coming Home | **KEPT, edited** — they now cancel two timers, not four. Edited FIRST, before the deletions, because the `timer.cancel` step has no `continue_on_error` and is step 2 of 6 in `leaving_home`: a stale reference would have aborted the departure before it switched off a single light or armed `input_boolean.house_away` |
  | `timer.mt_shower_hold` | MT Shower Hold → **MT Long Visit Override** | **KEPT**, friendly name only; the object id is deliberately frozen. It is now the master toilet's only override |

- **Status:** **Superseded by REQ-HOUSE-023, 2026-08-07** (commit `a2c6152`). Active and
  live from 2026-08-04 (`d4ea15a` + `b36365c`) to 2026-08-07. It superseded
  REQ-HOUSE-001; its MT-only scope was reversed for the common toilet on 2026-08-06
  (REQ-CT-003), and one day later both were dismantled together. The LR/BR3 dismantling it
  performed on 2026-08-04 is the one part of this entry that is still current policy — and
  is now house-wide rather than an exception. The adversarial review of the original
  implementing diff completed 2026-08-04 — clean, no config fixes required (it did not
  catch the context defect, found 2026-08-05 and fixed 2026-08-06 in `4500cf6`).
- **Open questions:**
  - ~~The starter's `description:` still states the false "automation offs never start the
    timer" claim.~~ **CLOSED 2026-08-06** — rewritten in commit `4500cf6`, verified in
    `automations.yaml`.
  - ~~The spurious-start defect has a designed fix that is NOT approved and NOT
    implemented.~~ **CLOSED 2026-08-06** — the context-ownership guard shipped in
    `4500cf6`. Two residual holes are recorded above and stay open by design, not by
    oversight: a script whose light-off is its final step after a long run can still slip
    through, and the hub-side Aqara rule (about 69% of MT off-switching) still arms the
    timer exactly as before, because HA cannot see it. Close-out for the second: Keith
    finds and deletes that Aqara-app rule (also REQ-MT-001 / REQ-HOUSE-019).

### REQ-HOUSE-013 — Guest Mode suspends automatic lighting in shared spaces — [SUPERSEDED → REQ-HOUSE-014]

- **Stated:** date unknown; present since the earliest git evidence 2026-07-25
  (approximate).
- **Behaviour (as originally built):** While Guest Mode was on, the living-room
  strip rules and both kitchen downlight rules did not run — guests are not plunged
  into darkness or blinked at by the power-cycle trick. Guest Mode
  (`input_boolean.house_guest_mode`) is a multi-day state: `leaving_home`
  deliberately does NOT clear it.
- **Why / trade-offs:** Motion timeouts tuned for the family misfire on guests
  (sleeping on the sofa, unfamiliar with the wall switches). The kitchen gating
  turned out to be broader than Keith wanted — see REQ-HOUSE-014, which narrows the
  scope to the living room only.
- **Delivered by (historical — scope narrowed 2026-08-04, commit `71f38e6`):**

  | id / entity | alias | fate |
  |---|---|---|
  | `input_boolean.house_guest_mode` | House Guest Mode | kept — now LR-only scope (REQ-HOUSE-014) |
  | `1781712894495`, `1781712910632` | LR on/off rules | kept — still gate on the flag (REQ-HOUSE-014) |
  | `1785960000002`, `1785960000003` | Kitchen downlight rules | guest-mode conditions DELETED 2026-08-04 (commit `71f38e6`) |

- **Status:** Superseded by REQ-HOUSE-014 (2026-08-04), which restates everything
  that survives — including the standing answer (Keith, 2026-08-04) that Study, CT,
  MT, and BR3 never gating on Guest Mode is correct and intended.

### REQ-HOUSE-014 — Guest Mode and Movie Mode gate the living room only

- **Stated:** 2026-08-04, Keith: "guest modes and movie night modes should only
  apply to the living room lights."
- **Behaviour:** Guest Mode and Movie Mode suspend automatic lighting in the LIVING
  ROOM ONLY — the LR strip on-rule and off-rule
  (`input_boolean.house_guest_mode` / `input_boolean.lr_movie_mode`). No other room's automation may gate on either mode; every other room
  keeps behaving automatically while a mode is on. Concretely: the kitchen downlight
  rules' Guest Mode conditions were removed (commit `71f38e6`); Movie Mode was
  audited the same day and was already compliant — it gates only the two LR strip
  rules, and the `leaving_home`/`good_night` steps merely reset the flag, which is
  not a gate. This also settles the REQ-HOUSE-013 open question: Study, CT, MT, and
  BR3 never gating on Guest Mode is correct and intended. Guest Mode remains a
  multi-day state that `leaving_home` does not clear (from REQ-HOUSE-013), and Movie
  Mode's flag-clearing on departure/night stays (REQ-LR-004).
- **Why / trade-offs:** The modes exist to protect the room the guests/film actually
  occupy; gating other rooms just breaks their automation for no benefit. Accepted
  consequence, put to Keith with a flag for his veto and not objected to: during
  Guest Mode the kitchen now behaves fully automatically — the evening (19:00–21:30)
  on-off-on warm-white power-cycle can fire with guests present, and the downlights
  auto-off on the normal vacancy delay after the hub-side presence sensor stops seeing
  anyone (2 min inside 19:00–21:30, 5 min otherwise — REQ-KITCHEN-002; it was a flat
  3 min when this trade-off was accepted on 2026-08-04).
- **Delivered by:**

  | id / entity | alias | role |
  |---|---|---|
  | `input_boolean.house_guest_mode` | House Guest Mode | guest flag — LR-only scope |
  | `input_boolean.lr_movie_mode` | LR Movie Mode | movie flag — LR-only scope (see REQ-LR-004) |
  | `1781712894495` | LR - Strips on when dark + motion | gates on both flags |
  | `1781712910632` | LR - Strips off after no motion 1 min | gates on both flags |
  | `1785960000002`, `1785960000003` | Kitchen downlight rules | guest-mode conditions REMOVED here (commit `71f38e6`) — must not be re-added |

- **Status:** Active (implemented 2026-08-04, commit `71f38e6`; live read-back
  confirmed the kitchen conditions are gone and both kitchen automations enabled).
  Supersedes the shared-space scope of REQ-HOUSE-013.

### REQ-HOUSE-015 — Watchdog must distinguish powered Matter drop-offs from wall-switch power cuts

- **Stated:** 2026-08-04, Keith (verbatim): "can you get the watchdog to start
  monitoring the lights that's get dropped off? ie, you know that their power is on,
  but they get dropped off in Matter?"
- **Behaviour:** The house's daily watchdog review must tell apart a light that has
  fallen off the wireless network while its power is still on from a light that has
  simply had its power cut at the wall — the system shows both the same way, so the
  review must check the wall switch that feeds each light. Concretely: on every
  `unavailable` window of a monitored light, the ha-watchdog agent pulls the feed
  gang's history over the same window using the known feed map
  (`mt_down_2` ← `mt_down_main_power` — the only HISTORY-CONFIRMED mapping;
  `mt_down_3` ← `mt_down_shower_power` and `mbr_down_2`/`_3` ← their `*_power`
  gangs are walkaround-NAMED, not proven — provenance corrected 2026-08-04, commit
  `3c359fa`; `ct_down_1`/`_2` ← the `ct_down_power_1`/`_2` PAIR, identified
  2026-08-04 as pair-feeds-pair with which-feeds-which unproven, so a CT window is
  checked against both gangs instead of classified by shape; the BR3 spots remain
  unidentified pending the rename walkaround; and `mt_down_1` — bridged into
  HA 2026-08-04, REQ-MT-003 — is fed by ONE of the two MT gangs, which one unproven:
  the watchdog runs a passive feed-proof protocol, waiting for a natural
  single-gang event to prove it) and classifies: feed `on`
  throughout → a true Matter drop-off, ledgered as `hard_drop` with the feed cited in
  the evidence field and counted in the drop-off correlation record; feed `off` at or
  just before the window start → ledgered as `power_cut`, NOT counted in the
  correlation record; feed unknown → classified from window shape (self-recovery
  suggests drop-off, never-recovers suggests a cut switch), stating which and why. A
  feed gang reading `unavailable` proves nothing about mains — the feeds are
  wall-switch relays that can themselves drop off Matter; sibling gangs on the same
  switch plate are correlated before concluding. Acceptance: a watchdog run over a
  window containing an `unavailable` light whose feed gang was `on` reports it as a
  true Matter drop-off (`hard_drop`, feed cited); the same window shape with the feed
  gang `off` is reported as `power_cut` and stays out of the drop-off correlation
  record. `hard_drop` now means powered drop-off ONLY; ledger rows before 2026-08-04
  predate the split and may mix the two.
- **Why / trade-offs:** The two states are indistinguishable in HA (`unavailable`
  either way), and both prior incidents were misclassified because of it: the BR3
  spots (2026-07-26) and `ct_down_1`/`ct_down_2` (2026-08-02) were read as network
  drop-outs when their feeding wall switches had been cut. The distinction matters
  because the responses differ: a powered drop-off is a Thread/Matter network health
  problem (exactly what the correlation record is hunting), while an unpowered one is
  a wall-switch cut that never self-recovers and needs the switch re-powered, not
  network diagnosis.
- **Delivered by:** an AGENT PROCESS (the ha-watchdog daily sweep), not an HA
  automation — no HA config changed (commit `d5c959d`, 2026-08-04, agent brief only).
  Note: the existing "House - Toilet downlight offline alert" automation
  (`1785952800001`, REQ-HOUSE-003) still alerts on raw `unavailable` without this
  feed check — only its MT alerts are gang-suppressed; the CT pair alerts even on a
  plain wall-switch cut.

  | component | role |
  |---|---|
  | `Z:\.claude\agents\ha-watchdog.md` | agent brief — mandates the feed check on every `unavailable` window, carries the known feed map (extended 2026-08-04, commits `ff700ff`/`3c359fa`: Down 1 as fifth LED-driver node with passive feed-proof protocol and first-week hub-side-rule watch; CT pair identified; provenance corrected). The brief's cascade check is its own requirement — REQ-HOUSE-017 |
  | `Z:\.claude\watchdog\incidents.csv` | incident ledger — gained the `power_cut` type alongside `hard_drop` (which is now powered-drop-off-only) |

- **Status:** Active (2026-08-04; brief committed `d5c959d`, extended
  `ff700ff`/`3c359fa`).
- **Open questions:**
  - The BR3 spots still have unidentified feed gangs (2026-07-26 rename walkaround
    unfinished) — their windows can only be classified by shape; the CT pair's
    which-feeds-which and `mt_down_1`'s feed (one of the two MT gangs) are
    unproven. Close-out: the walkaround identifies the BR3 gangs, and the passive
    feed-proof protocol (a natural single-gang event) settles the CT and Down 1
    mappings; the feed map in the watchdog brief is extended each time.
  - ~~Should the REQ-HOUSE-003 alert automation gain the same feed check, so the CT
    pair stops alerting on plain wall-switch cuts?~~ CLOSED 2026-08-04 — delivered
    by commit `389fe7a` (and hardened by `ca3c6dd`): the alert now requires both CT
    gangs on and stable 5+ min before a CT node pings (see REQ-HOUSE-003).

### REQ-HOUSE-016 — Leaving home also switches the TV off — [UNDER REVIEW 2026-08-11 → REQ-HOUSE-026: the off command has been observed WAKING the TV, and Keith has ruled that an unreliable TV comes out of the departure entirely]

- **Stated:** 2026-08-04 (later the same evening as REQ-MT-003), Keith: "I added my
  television to HA, can you add it to the leaving home automation, to turn it off?"
- **Behaviour:** When Keith tells the house he is leaving, the television must
  switch off along with the lights. Concretely: `script.leaving_home` (REQ-HOUSE-004)
  gains a `media_player.turn_off` for `media_player.tv` (friendly name "TV",
  device_class tv, supports TURN_OFF; a companion `remote.tv` also exists — not
  used by this requirement). Scope is the leaving-home command ONLY: the TV is
  deliberately NOT in the away 5-min lights-off backstop (REQ-HOUSE-008) and NOT
  touched by `coming_home` — Keith asked for neither, and a TV that comes on while
  away is out of scope by design for the same reason the fans and BR2 spots are
  excluded from the away defences: away can be armed with kids asleep (or awake) at
  home, and a kid's TV session must not be cut by a sweep.
- **Why / trade-offs:** Completes the one-command departure shutdown — the TV was
  the visible gap once it joined HA today. Accepted consequence of the narrow
  scope: a TV switched on while the house is away (by a kid at home, or by itself)
  stays on until someone deals with it — nothing sweeps it off.
- **Delivered by:** commit `3b603e2` (2026-08-04), exactly as predicted at Record
  time; smoke-tested against the loaded config the same evening.

  | id / entity | alias | role |
  |---|---|---|
  | `script.leaving_home` | Leaving Home | `media_player.turn_off` on `media_player.tv` as its own step after the light sweep (media_player cannot ride the `light.turn_off` target list), with `continue_on_error` so a sulky TV never blocks closing the zip or arming House Away |

- **Status:** Active but **UNDER REVIEW as of 2026-08-11 — see REQ-HOUSE-026** (delivered
  2026-08-04, commit `3b603e2`; config loaded and smoke-tested). The step is still in
  `script.leaving_home` and unchanged. What has changed is confidence in it: on 2026-08-11
  Keith reported that the departure **switches the TV ON**, and the recorder confirms the TV
  going `on` unattended after **3 of the 7 departures** since it joined HA — once for 59
  minutes in a flat marked away. Keith's rule, recorded in full under REQ-HOUSE-026: **if HA
  cannot reliably tell whether the TV is on or off, the TV comes out of the leaving-home
  protocol entirely.** That question is unanswered, so this requirement is **neither confirmed
  nor superseded** — it is on hold. If the removal branch fires, this entry becomes
  `Superseded by REQ-HOUSE-026` and REQ-HOUSE-026 will restate standalone whatever survives.
  **Open question 3 below is the one that predicted this and it must not be closed as stale.**
- **Why (addendum, reviewer note 2026-08-04):** the TV is a new persistent optical
  source in the living-room camera's view — a Samsung self-wake flicker in the
  empty flat could false-fire the coming-home welcome and disarm away
  (REQ-HOUSE-005). Self-announcing via the welcome's phone ping; accepted, no
  config change.
- **Open questions:**
  - A second, older entity `media_player.tv_65_oled` ("TV 65\" OLED", a stale
    dlna_dmr twin of the same set) reads `unavailable` with zero
    supported_features (live checks 2026-08-04). It is NOT wired anywhere and was
    deliberately left untouched. Close-out: Keith confirms whether to delete it or
    what it is for.
  - Should the TV ever join the away backstop sweep or the coming-home routine?
    Currently out of scope by design (kids-at-home reasoning above). Close-out:
    Keith answers whether a TV found on while away should be swept off, or confirms
    the current leave-it-alone scope as final.
  - Tester observation (2026-08-04): the samsungtv integration reported the TV
    `off` continuously from 20:32 local on its first day — state reliability is
    unproven. Close-out: verify the entity tracks real on/off across a few days of
    normal use before ANY automation conditions on `media_player.tv` state (turning
    it off blind, as leaving_home does, is safe either way).
    **UPDATE 2026-08-11 — this question is now the hinge of a live defect, and one clause of
    it was WRONG.** The parenthesis *"turning it off blind, as leaving_home does, is safe
    either way"* has been falsified: a blind off aimed at a set that HA reads `off` is exactly
    the case in which the TV came ON (REQ-HOUSE-026, three measured occurrences). Blind
    commands were assumed harmless; they are not, for this device. The reliability question
    itself is now Keith's stated decision trigger — see REQ-HOUSE-026, acceptance test A2.

### REQ-HOUSE-017 — Watchdog reports rooms left motion-blind when a gang cut orphans battery sensors (stub — wording awaiting Keith)

- **Stated:** 2026-08-04 — NOT stated by Keith directly; inferred from the trigger
  incident and recorded by the Sync pass because the change (commit `288209e`) had
  no covering requirement. Trigger incident: when the CT wall plate was cut at
  07:51 on 2026-08-04, the CT motion sensor — a battery device that routes its
  radio traffic through the mains-powered downlight drivers, which double as
  Thread ROUTERS — was orphaned and sat `unavailable` for 12 hours; CT motion
  lighting was silently dead the whole time (the P2 re-associated ~5 min after the
  first driver rejoined).
- **Behaviour:** Cutting a wall gang can knock out more than the lights behind it —
  the room's battery sensors can lose their radio route and die with it, leaving
  the room's motion automations silently blind; the daily watchdog review must
  catch and report that. Concretely: for every `power_cut` or `hard_drop` window on
  a downlight driver, the watchdog also sweeps the SAME ROOM's battery sensors
  (`binary_sensor.*_occupancy`, `sensor.*_illuminance`, etc.) for overlapping
  `unavailable` windows, and reports the room's motion automations as blind for
  that period — a dead-PIR window is data loss, not "no activity".
- **Why / trade-offs:** Without the cascade check, a motion-blind window reads as a
  quiet room — the off-rules' sensor-quiet conditions and the ghost defences all
  trust sensors that may simply be dead. Reporting-only for now: no automation
  reacts to a blind window.
- **Delivered by:** an AGENT PROCESS, not an HA automation (commit `288209e`,
  2026-08-04, pre-dating this Sync — flagged then as never synced).

  | component | role |
  |---|---|
  | `Z:\.claude\agents\ha-watchdog.md` | agent brief — cascade check section: per power_cut/hard_drop window, sweep same-room battery sensors and report motion-blind windows |

- **Status:** Active (2026-08-04; stub pending Keith's confirmation of the wording).
- **Open questions:**
  - Stub entry added by the Sync pass without a direct Keith statement — Keith to
    confirm (or reword) that this is a standing requirement: "when a power cut
    takes out a room's sensors, I want to be told the room was blind." Close-out:
    Keith confirms or amends; the stub marker leaves the heading.

### REQ-HOUSE-018 — Where a presence sensor is not in HA, the light it drives IS the room's presence signal

- **Stated:** 2026-08-05 (~22:40), Keith, verbatim: "oh that is a good idea, since
  FP2 cannot be added to HA, it's triggering of the kitchen strips throughout the day
  can give you an idea of the presence in the kitchen. Similarly for the Private
  lobby, the FP2 triggering the lights on and off in the Private lobby can give you an
  idea of the presence in the private lobby."
- **Behaviour:** When a room's presence sensor lives in the Aqara hub and Home
  Assistant cannot see it, the light that sensor switches by itself counts as the
  house's evidence that someone is in that room, and automations are allowed to act
  on it. This is a standing PRINCIPLE, not a new behaviour. Keith names two
  instances:
  - **Kitchen** — `light.kitchen_strip_1` / `_2`. Already in use since 2026-08-01:
    strip-on is the presence trigger for the evening warm-white rule and both strips
    off is the vacancy signal for the off-rule (REQ-KITCHEN-001, REQ-KITCHEN-002).
  - **Private Lift Lobby (PL)** — `light.pl_strip`, friendly name "Private Lift
    Strip". Identified 2026-08-05 as the same kind of signal, and **not consumed by
    anything today**: no automation and no script reads it as a trigger or a
    condition. It appears in HA config only as a TARGET of switch-off commands
    (`script.leaving_home`, `script.good_night`, and both the detection template and
    the off-list of `1786104000001` House - Lights off backstop while away).
  Constraints that come with the principle, all of which must NOT be broken:
  - A proxy light is evidence of presence only while HA is not the one switching it.
    Any edge that carries an HA context (a script, a sweep, a voice command) is HA's
    own action and must be ignored as a presence reading — on 2026-08-05 the
    08:20:55 PL off was a voice command via
    `assist_satellite.home_assistant_voice_0ab8c4_assist_satellite`, not a departure.
  - A proxy light going off is NOT the moment the person left. The hub-side sensor
    runs its own hold first, so every HA-side delay is measured from late (see
    trade-offs).
  - This entry records the principle and identifies the PL signal. It does NOT
    authorise, describe, or imply any PL lighting behaviour — no PL automation
    exists and none is designed. Any PL behaviour is a separate requirement to be
    stated by Keith and designed by ha-analyst/ha-architect.
- **Why / trade-offs:** The FP2 presence sensors cannot be added to Home Assistant
  (believed a hub/Matter limitation — unverified, source is Keith), so the light they
  drive is the only observable HA has for those rooms. Free presence data in rooms
  that otherwise have none. Accepted downsides:
  1. **The clock starts late.** The signal changes when the LIGHT changes, not when
     the person moves. The hub-side sensor's own hold runs first — measured at
     roughly 20–60 s in the kitchen on 2026-08-05 — so a 2-minute HA delay is about
     2.5–3 minutes in the room (this is exactly the effect recorded in
     REQ-KITCHEN-002).
  2. **The meaning can move with no HA-visible cause.** The signal is whatever the
     Aqara-app rule chooses to do. If Keith edits the hub-side rule (sensitivity,
     hold time, schedule), every HA automation keyed off the proxy changes behaviour
     silently, with nothing in the git history to explain it.
  3. **HA writing to a proxy light corrupts its own signal.** Every sweep or command
     that switches a proxy light off produces a fake "room went empty" edge. This is
     live today for PL: the away backstop switches `light.pl_strip` off every 5
     minutes while away is armed, and would fight a hub-side FP2 that keeps relighting
     it.
  4. **Transit rooms read differently from occupied rooms.** PL's pattern on
     2026-08-05 was 25 on/off pulses, most of them short — 21:22:29 on → 21:23:09 off
     (40 s), 22:24:05 on → 22:24:20 off (15 s) — consistent with people crossing a
     lift lobby rather than staying in it. Longer holds do occur (19:49:13 → 20:05:10,
     ~16 min). A vacancy rule tuned for a kitchen would behave very differently here.
- **Delivered by:** the principle is realised in the kitchen only. The PL row is an
  identified signal with no consumer.

  | id / entity | alias | role |
  |---|---|---|
  | `light.kitchen_strip_1`, `light.kitchen_strip_2` | Kitchen Strip 1 / 2 | kitchen presence proxy — hub-side FP2 drives them; HA reads them as the presence signal |
  | `1785960000002` | Kitchen - Downlights warm white on presence (evening) | consumes the kitchen proxy (strip-on = presence) |
  | `1785960000003` | Kitchen - Downlights off when kitchen empty | consumes the kitchen proxy (both strips off = vacancy) |
  | `light.pl_strip` | Private Lift Strip | PL presence proxy — IDENTIFIED 2026-08-05, consumed by nothing; only ever a target of off-commands |

- **Status:** Partially delivered (2026-08-05) — the principle is recorded and is
  already how the kitchen works; the PL signal is identified but entirely unused, and
  no PL automation exists.
- **Open questions:**
  - What, if anything, should the PL signal drive? Keith has stated the signal is
    useful, not what to do with it. Close-out: Keith states a PL behaviour (or states
    that the signal is for reporting/analysis only) and it is recorded as REQ-PL-001.
  - Conflict to resolve before any PL behaviour is built: `1786104000001` (away
    backstop) currently sweeps `light.pl_strip` off unconditionally, on the stated
    grounds that PL has "no HA-visible presence". That premise is now wrong. PL may
    belong in the sweep's presence-aware group instead (rooms skipped while their
    signal reads motion), which matters because away can be armed with kids at home.
    Close-out: ha-analyst/ha-architect rules on it and the result is recorded here or
    under REQ-HOUSE-008.
  - The PL FP2's own hold time is unmeasured (the kitchen's 20–60 s is a kitchen
    figure). Close-out: measure it, or accept the kitchen figure explicitly.
  - Are there other rooms with a hub-side FP2 whose light is an unrecognised presence
    proxy? Close-out: Keith inventories the Aqara-app rules, or a sweep for
    context-less light changes identifies them.
  - Hardware claim recorded as believed, not verified: that the sensors are FP2s and
    that they "cannot be added to HA". Neither is observable from HA (the sensors are
    not in it); the source is Keith. Close-out: confirmed from the Aqara app, or a
    bridging attempt settles it.

### REQ-HOUSE-019 — A hand-pressed toilet LED means "I am still in here" (occupancy latch, both toilets) — [BUILT 2026-08-06; SHOWER-HOLD FRAMING SUPERSEDED 2026-08-07 → REQ-HOUSE-023; design history R1/R2 retained below]

> **THE LATCH SURVIVES; THE "SHOWER HOLD" FRAMING DOES NOT.** On 2026-08-07 Keith made
> this latch each toilet's **single, general long-visit override** (REQ-HOUSE-023). What
> that changes about the entry below:
> - It is no longer shower-specific. `timer.mt_shower_hold` / `timer.ct_shower_hold` are
>   now called "MT/CT Long Visit Override" in the UI. **The object ids are deliberately
>   FROZEN at `*_shower_hold`** — renaming them would mint new entity_ids and orphan the
>   `restore: true` records for no behavioural gain — so config and this document will go
>   on saying `shower_hold` forever. Do not "tidy" that.
> - **Arming now LIGHTS THE ROOM.** A hand press used to arm a timer and nothing else,
>   which left a person who pressed it in a bright room standing in the dark. It now starts
>   the timer and then lights the downlights on the hour's ladder, **with no lux gate at
>   all**.
> - **The vacancy release is DELETED.** The "quiet time with the latch held before it lets
>   go" row in the table below (MT 30 min, CT 12 min) no longer exists — `1786300000001`
>   and `1786320000005` are gone. A long visit now ends only by hand, by the catch-all's
>   30-minute warn-and-kill, or by the hard cap — and the cap now gets the same flash and
>   grace as a quiet timeout instead of expiring silently.
> - **The caps are both 45 min** (rescaled 2026-08-07 by REQ-HOUSE-021, not by this entry).
> - **The opposite mechanism it was carefully distinguished from is gone.** Every reference
>   below to `timer.mt_manual_override` / `timer.ct_manual_override`, to precedence between
>   the two timers, or to a starter "swallowing an arm", is history: those timers and their
>   four automations were deleted (REQ-HOUSE-012, REQ-CT-003).
>
> Everything else here still stands and is load-bearing — R1's context-ownership test, R1.4's
> "evaluate it in `conditions:`, not `actions:`", R1.9's off-rule stand-down, R2's
> "a release means I am done and leaving", and the `from: 'on'` / `from: 'off'` trigger
> shapes. Read REQ-HOUSE-023 for the current behaviour.

- **Stated (1 of 2 — the original proposal):** 2026-08-05 (~23:15), Keith, verbatim: "How about we take the human press
  as the MT_LED turning on as an indicator of the override timer? ie, when I want to
  shower and i dont want the lights to off mid shower, I will turn on the MT_LED
  switch manually as an indicator. And to indicate that I have leave the shower, I
  will turn off the MT_LED. how about this? similarly for the CT, using the LED as a
  trigger. I understand that with this, we will not have the LED triggered on
  automatically. unless you have a way around it. if not, the downlights
  automatically triggering on is good enough for both toilets." Said in response to
  being shown that day's master-toilet evidence (see Why / trade-offs).
- **Stated (2 of 2 — the decision, and the one that governs):** 2026-08-05 (~23:59),
  Keith. He was offered four options — (a) build it in the MASTER TOILET ONLY
  (ha-architect's recommendation), (b) fix only the redundant-`turn_on` bug and build
  no latch, (c) build it in BOTH toilets with the full latch design, (d) design it and
  build nothing. **Keith chose (c): both toilets, the full latch design, including the
  relight leg.** This was chosen AGAINST ha-architect's explicit recommendation, with
  the CT regression risk stated to him in advance and in the terms recorded under
  "The advice Keith overrode" below. **This entry exists so that a future session does
  not re-litigate the choice or quietly "correct" it back to MT-only: the decision was
  taken with the counter-evidence in hand, and it is Keith's to take.**
- **Stated (3 of 3 — refinement of what "release" means):** 2026-08-06 (~00:20), Keith,
  verbatim: *"I tested the override timer using the CT_LED trigger, I turned it off but
  it doesn't seem like the override timer was turned off when I turned off the CT_LED.
  please ensure that the users turning of the CT_LED and MT_LED as a sign to turn off
  the override timer, and kicks things back to status quo."* Recorded and analysed as
  **Refinement R2** below. In one line: a hand-pressed LED-off must return the room to
  **full status quo**, not merely cancel the shower hold.
- **Behaviour (DECIDED and DESIGNED — nothing is built yet):** Switching a
  toilet's LED on by hand is to mean "I am in here, do not switch the lights off";
  switching it off by hand is to mean "I have left, the normal timeouts resume." It
  applies to BOTH toilets — the master toilet and the common toilet — with one
  mechanism, ported per-room with different numbers. It is a deliberate human signal,
  not a sensor reading: the house treats
  a person's press as evidence of occupancy that its motion sensor cannot supply.
  **The LEDs KEEP their automatic lighting — Keith loses nothing** (settled by
  ha-architect, recorded 2026-08-05). Keith had accepted a cost — "with this, we will
  not have the LED triggered on automatically" — and asked "unless you have a way
  around it". **The answer is yes, and the cost is NOT paid:** the motion rules go on
  switching both LEDs on exactly as they do today, and the latch simply ignores those
  ons. In plain terms: walk into either toilet and the light still comes on by itself;
  pressing the switch by hand is an extra thing you can do, not a replacement for what
  the house already does.
  The agreed parameters, per room:

  | | Master toilet | Common toilet |
  |---|---|---|
  | Latch switch | `light.mt_led` | `light.ct_led` |
  | Hard cap (latch expires regardless) | `02:00:00` | `00:45:00` |
  | Vacancy release (quiet time with the latch held before it lets go) | `00:30:00` | `00:12:00` |
  | Stated basis | the MT design's own figures | 3× the room's 4-min timeout (REQ-CT-002) |

  The CT numbers are ha-architect's stated port, deliberately tighter than the MT's
  because the CT's timeout and its visits are shorter; the MT numbers are the ones that
  port was scaled from. Both are recorded here as the AGREED values — an implementer
  who wants different ones must come back to Keith. (Only the CT's basis was stated in
  those terms; the MT's 2 h / 30 min are recorded as given, not as a derived rule.)
  Three things the design must do, all decided:
  1. **Hold off the off-rule** while the latch is held (the room's own off-rule and the
     `/5` sweep leg of it, REQ-HOUSE-011). **R1 makes this the PRIMARY fix, and makes
     the CT case mandatory and explicit — see R1.9: `1785902400001` and the CT branch of
     `1786104000001` must both check the CT latch timer.**
  2. **Release** on any of: a hand-pressed LED-off, the hard cap expiring, or the
     vacancy release maturing. **R1 revises how a hand press is recognised — two tests,
     in two different places (R1.3–R1.5). R2 revises what a release DOES: a hand-pressed
     LED-off means "I am done and leaving" — it cancels EVERY hold and suppression on
     the room (not just the shower hold) and switches the room's downlights off
     immediately, on both toilets (R2.1, R2.3). The cap and the vacancy release are
     untouched by R2 — only the hand press darkens the room.**
  3. **Relight leg (explicitly included in Keith's choice):** if the room's lights go
     off while the latch is held and HA did not do it, HA switches them back on. See
     the hub-rule finding below for what this can and cannot achieve. **REVISED BY R1:
     the MT relight leg stands but needs the ownership block (R1.8); the CT relight leg
     is deliberately dropped as pointless in that room (R1.10).**
  **The ONLY change to the two on-rules is a redundancy guard — nothing is removed.**
  `1781711024405` (MT) and `1781709066696` (CT) each gain one term to their EXISTING
  LED `if` condition — `states('light.mt_led') != 'on'` and
  `states('light.ct_led') != 'on'` respectively — ANDed in FRONT of the whole existing
  expression. That suppresses only commands that were already no-ops, and it is what
  defuses the 8% redundant-`turn_on` toggle (Finding 1). It does not stop the LED being
  lit when the LED is off.
  **Consequence that decides whether this is safe — the common toilet does NOT go
  dark.** Because the new term is ANDed in front of the existing expression rather than
  replacing it, the CT on-rule keeps BOTH of its existing branches verbatim: the
  `6 <= now().hour < 23` day branch, and the escape that fires the LED anyway when both
  CT downlights are unreachable. So a repeat of the 2026-08-05 19.3-hour CT downlight
  outage still lights `light.ct_led` on motion — including at night, when the LED would
  normally be held off as too bright. The room that spends most of its life with
  unavailable downlights keeps its light of last resort.
  What this requirement does
  NOT say, and must not be read as saying:
  - It is NOT the existing `timer.mt_manual_override` (REQ-HOUSE-012) under a new
    name. That timer means "I switched the lights OFF by hand, do not relight me";
    this latch means "I switched the LED ON by hand, do not switch me off." They are
    complementary — one suppresses turn-ONs, the other would suppress turn-OFFs — and
    the document must never conflate them.
  - It does NOT authorise any change to the timeouts. The MT stays at 15 minutes
    (REQ-MT-002) and the CT at 4 minutes (REQ-CT-002) unless separately restated.
  - Only a HUMAN (or otherwise device-originated) LED-on may arm the latch. HA's own
    LED turn-ons — the motion on-rule's, a script's, a sweep's — must not arm it, or
    the house would be latching itself on. This is what lets the automatic lighting
    survive: the on-rule's ons are invisible to the latch.
  **Hard requirement, now unconditional (was conditional when this entry was first
  written): the house must NEVER send a `light.turn_on` to a toilet LED that is
  already on.** The toggle behaviour is confirmed real — see "Finding 1" under Why —
  and it is a prerequisite for the latch working at all: without the guard, Keith
  presses the LED on to assert "I'm showering", the on-rule re-fires on his next
  movement, sends a redundant `turn_on`, and the device toggles itself OFF, dropping
  the latch mid-shower. Every LED branch that can fire at a moment the LED may already
  be on must be guarded on the LED actually being off.

  **How the house tells a press from its own command — the mechanism the whole design
  rests on (ha-architect, measured 2026-08-05 over 10 days):** every LED change HA
  causes carries a `context.parent_id` pointing at the automation run that caused it;
  every change a person or the hub causes has `parent_id: None`. Measured on
  `light.mt_led`: **182 automation-driven ONs and 157 automation-driven OFFs, ALL with
  a parent; 14 ONs and 37 OFFs with no parent at all. Zero crossover** — no
  automation-driven change looked human and no human change looked automation-driven.
  So the latch listens only to the parent-less changes and the on-rules can go on
  lighting the LEDs at every motion edge. **This zero-crossover figure is also
  acceptance test 1: re-measure it after the build and it must still be zero.**
  Two things that must be read alongside it, so nobody trips over an apparent
  contradiction elsewhere in this document:
  - The bare `parent_id is none` test is NOT safe everywhere. It was proved unsound the
    same day for the manual-OFF override starter, where a `/5` time_pattern run and
    script-driven offs carry no parent and were read as manual (REQ-HOUSE-012, 6
    spurious starts). The zero-crossover result above is specific to the two LED
    entities over 10 days; it is not a licence to reuse the test on the downlights.
  - **[SUPERSEDED BY REVISION R1 — see below. Do not act on this paragraph.]** As
    originally designed, the release side handled that unsoundness with the solo test
    alone: HA's own context-less offs (the `/5` sweep, `leaving_home`, the away
    backstop) were said to switch the LED off TOGETHER with the downlights, so the solo
    test would filter them out along with the hub's grouped offs. ha-architect's stated
    basis attributed the grouped population to the hub signature and assumed the sweep
    and script offs land in the same grouped bucket. **That reasoning is unsound and was
    measured wrong on 2026-08-05:** a group off produces no sibling state change
    whenever the siblings are ALREADY in the target state, so a sweep can look exactly
    like a hand press. Revision R1 adds a second, independent test to cover it.
  **Arming and releasing are deliberately ASYMMETRIC:**
  - **Arming** accepts ANY parent-less LED-on. Voice counts and works for free —
    `light.mt_led` is already exposed to conversation and a voice-driven on produces a
    `user_id` but no `parent_id`, so "turn on the master toilet LED" arms the latch. No
    exposure change, no alias change, no Jarvis prompt section is needed (REQ-HOUSE
    Jarvis modes are untouched).
  - **Releasing** requires a **solo** LED-off: a parent-less LED-off with NO downlight
    movement within ±8 s. Basis, measured over 10 days: of 40 parent-less MT LED-offs,
    **12 came grouped with the downlights** (the hub-side / house-sweep signature) and
    **28 were solo** (a real hand press on the way out). **REVISED BY R1: the solo test
    stays, but it is no longer sufficient on its own — a second, context-ownership test
    is ANDed with it, and the two are evaluated in different places. See Revision R1.**
  - Why asymmetric: a false ARM costs at most one capped burn (the hard cap and vacancy
    release bound it); a missed arm costs the whole feature — the lights go out
    mid-shower, which is the thing being fixed.

  **REVISION R1 — 2026-08-05/06, issued by ha-architect after a defect was found in the
  release leg and verified against the recorder DB. It supersedes the parts of the
  design marked above. Nothing is built; this is still a design.**

  *In plain words:* the house was going to recognise a hand press by checking that
  nothing else in the room moved at the same moment. That check can be fooled. When the
  house sweeps a room's lights off, the other lights produce no change at all if they
  were **already off** — or unreachable — so a sweep looks exactly like a hand press,
  and the latch would let go with someone still in the shower. The fix is to ask a
  second question the sweep cannot dodge: *did Home Assistant itself just do this?*

  **R1.1 — The defect, measured.** The original release guard rejected a hand-pressed
  LED-off if any downlight moved within ±8 s, on the reasoning that grouped offs are the
  hub's signature and a solo off is Keith's hand. **That reasoning is unsound.** A group
  off produces no sibling state change whenever the siblings are *already in the target
  state* — and `unavailable` is only one way to be already-not-`on`. Of the **8**
  HA-driven, parent-`NULL` LED-offs in the 10-day window, **2 would have falsely
  released a held latch**:

  | When (local) | Entity | Cause | Why nothing grouped |
  |---|---|---|---|
  | 2026-08-04 07:10:00 | `light.ct_led` | `1785902400001` (`automation.ct_lights_off_backstop_after_long_visit`, "CT - Lights off after no motion 4 min") — its `/5` sweep leg | BOTH CT downlights were `unavailable` |
  | 2026-08-05 08:26:01 | `light.ct_led` | `1786104000001` (`automation.house_lights_off_backstop_while_away`) — its `/5` sweep | same shape |

  **This bites hardest in the common toilet — the room Keith took against advice.**
  `ct_down_1` is `unavailable` **83.9%** of the window and `ct_down_2` **71.0%**, so
  "the downlights cannot move" is that room's NORMAL condition, and the solo test is
  weakest exactly where the latch is newest.
  The one case previously unexplained is now closed: **2026-08-03 08:25:47 on
  `mt_led`**, downlights available yet nothing grouped, was **Keith saying "leaving
  home" to Jarvis** — `script.leaving_home` running under one context with
  `parent_id: None` — and no MT downlight moved because the hub had already switched
  them all off **158 seconds earlier**. So the general statement to record is
  **"siblings already off"**, not "siblings unavailable".

  **R1.2 — Re-classification (this corrects an overstatement made when the defect was
  first reported).** Of those 8, only **2** are true false-releases — both the `/5`
  sweeps in the table. The other 6 are cases where **releasing the latch is CORRECT**:
  three `script.leaving_home` runs, one direct Jarvis `light.turn_off`, and one HA-app
  press with `user_id` set. And both true failures are sweeps of automations **that a
  held latch already stands down**. Therefore: **suppression is the primary fix and
  detection is the backstop** — the latch's job is to stop those sweeps running at all,
  and the guard below is the safety net for when one slips through.

  **R1.3 — The fix: a context-ownership test.** Reject any LED change whose
  `context.id` belongs to a live automation, script, or conversation entity. This
  identifies HA's own actions **by cause**, rather than inferring cause from whether
  siblings happened to move.

  **R1.4 — TRAP 1: WHERE the test runs is part of the requirement, not a style choice.**
  **The ownership test MUST be evaluated at trigger time, in `conditions:` — never in
  `actions:` after the delay.** `states.automation.X.context.id` is a single moving slot
  holding only that entity's most recent state write. Measured: on 2026-08-05 the away
  sweep issued the CT LED off at **08:26:01.484** and rewrote its own state with a fresh
  context at **08:26:01.794 — 0.31 s later**. Replaying the same test gives
  `owned=True` at t+0.2 s and `owned=False` at t+8 s. The test therefore **fails open**:
  a miss becomes a false release, not a false rejection. **Record the rule verbatim:**
  *the context-ownership test goes in `conditions:`; the solo test goes in `actions:`
  after the delay; never the other way round.* A future refactor that moves the
  ownership test behind the delay — to sit "tidily" next to the solo test — looks
  harmless and **silently restores this exact defect**.

  **R1.5 — TRAP 2: both tests are required; neither is redundant.** They fail in
  OPPOSITE directions, so removing either reopens a different hole:
  - The **ownership** test catches 2026-08-04 07:10:00 (a sweep with nothing to group
    with), which the **solo** test misses entirely.
  - The **solo** test catches the nine MT hub group-offs plus 2026-07-31 14:42:51,
    2026-08-02 18:32:05 and 2026-08-02 22:07:33 — which the **ownership** test
    *accepts*, because the hub has no HA owner at all.
  - Combined at trigger time, all **48** parent-less LED-offs classify correctly bar one
    benign false rejection (2026-08-03 23:07:55, Keith's app press) — cost: he presses
    once more.

  **R1.6 — `conversation` entities are included in the ownership test deliberately**, so
  a Jarvis-driven off does not release the latch and the relight leg does not fight
  Keith's own voice command.
  **STILL TRUE, AND IT NEARLY STOPPED BEING TRUE ON 2026-08-11.** The arm hatch added for
  REQ-HOUSE-025 (`4c56e0b`) sits beside this test as an `or` branch, so anything it admitted
  **skipped this arm entirely** — a single voice turn issuing `turn_off` then `turn_on` on a
  toilet LED shares one conversation context and matches the hatch's fingerprint exactly.
  Closed by `ad16485` the same evening, which re-tests the conversation slot **inside** the
  hatch. **The general rule this produced: a widened ownership test must re-state every guard
  it bypasses.**

  **R1.7 — The ownership test applies to the ARM leg too.** This closes a latent
  fragility: nothing currently turns either LED on via a script or time-pattern
  (verified — `mt_led` 182/182 and `ct_led` 137/137 automation-driven ONs are parented;
  ZERO HA-commanded ONs with a null parent), but the moment something does, the arm leg
  would break silently. The test goes in now, while it costs nothing.

  **R1.8 — The relight rule is corrected.** The original relight gate
  (`parent_id is none and user_id is none`) does **NOT** stop HA fighting its own
  sweeps — verified: the MT off-rule and the away backstop each produced 2 parent-less
  MT downlight offs, and Jarvis produced 6; **all 10 would have been fought.** The
  relight leg takes the **same ownership block in `conditions:`**. Replay of every
  parent-less MT downlight off: **138 unowned** (the hub — correctly relit), **6
  conversation**, **2** MT off-rule, **2** away backstop (all correctly excluded).

  **R1.9 — NEW, MANDATORY CT obligation created by Keith's both-toilets decision.**
  **`1785902400001` ("CT - Lights off after no motion 4 min") must gain
  `{{ states('timer.ct_shower_hold') != 'active' }}`. This is mandatory, not
  optional.** Without it, the CT off-rule's own `/5` sweep is the very thing that
  releases the CT latch — in the room where the guard is weakest (R1.1). **The away
  backstop's CT branch (`1786104000001`) needs the same condition.** This obligation did
  not exist in the original design, which recommended MT-only; it is a direct
  consequence of the decision Keith made. Note the scope change: `1785902400001` was
  previously recorded as OUT of scope for config changes (Keith dropped the
  `continue_on_error` fix for it) — **it is back in scope, for this different and
  mandatory reason.**

  **R1.10 — The CT relight leg is deliberately SKIPPED.** Only 22 unowned CT downlight
  offs in 10 days, and the CT downlights are usually unreachable, so there is normally
  nothing to relight. To be revisited if the CT Matter node stabilises. (The MT relight
  leg is unaffected and stays, per Keith's choice of the full design.)

  **R1.11 — ha-architect's dissent on the CT latch is restated and STANDS.** Its
  recommendation remains MT-only, for the reasons under "The advice Keith overrode"
  below. **The decision is Keith's and is unchanged: both toilets.** The dissent is
  recorded so it is not mistaken for a pending question — it is not one.

  **R1.12 — New acceptance test (test 2).** Replay all parent-less LED-offs with the
  guard evaluated at **t+0.2 s** and again at **t+8 s**. **The two runs MUST disagree on
  2026-08-05 08:26:01.** If they agree, the replay harness is not modelling the moving
  owner slot and the test is verifying nothing. (Acceptance test 1 remains the
  zero-crossover re-measure above.)

  **(End of Revision R1.)**

  **REFINEMENT R2 — 2026-08-06 (~00:20 and ~00:45), stated by Keith. It changes what a
  release DOES, on both toilets. Nothing is built; this is still a design.**

  *In plain words:* pressing the toilet LED off by hand means "I am done and leaving."
  The house must take that literally — clear every hold and suppression on the room AND
  switch the room's downlights off then and there, so the room goes back to behaving
  normally from a dark start. Not "cancel the shower hold and leave everything else as
  it was."

  **R2.1 — The gap Keith's first statement exposed (design defect, not a live bug).**
  The R1 design is asymmetric in a way nobody intended: the **arm** branch cancels
  `timer.mt_manual_override` (REQ-HOUSE-012), but the **release** branch cancels only
  the shower hold, `timer.mt_shower_hold`. So if the override timer happened to be
  running when Keith pressed the LED off, the hold would clear while the override
  suppression kept running — and motion would still not relight the room. Worst case:
  **up to an hour of a toilet that will not light on motion, immediately after the
  occupant signalled he was done.** The rule R2 lays down is therefore a general one:
  *a release cancels every timer that is holding the room away from normal behaviour,
  not just the one the releasing automation happens to own.*

  **R2.2 — Keith's test could not have worked, and this must not be filed as a bug
  report.** Verified live at the time he wrote it (2026-08-06 ~00:20):
  - **Nothing is built.** No automation in the config triggers on either LED going off
    as a release. Every `light.ct_led` / `light.mt_led` reference in `automations.yaml`
    is a turn-on/turn-off target or a state condition inside the on- and off-rules.
  - **There is no CT timer to turn off.** `timer.mt_manual_override` was the only timer
    entity in the house, `idle`, and there is no CT counterpart yet (REQ-CT-003 is the
    request that creates one).
  So the CT LED-off he pressed had nothing to cancel and no rule listening. He has been
  told. **Recorded as a measurement note so a later reader does not mistake it for
  evidence:** the scribe's own live read at 2026-08-06 ~00:55 found
  `timer.mt_manual_override` had gone `active` at **2026-08-06 00:06:17.261 SGT** and
  back to `idle` (`last_transition: cancelled`) **0.31 s later at 00:06:17.568**, under a
  user context with no automation parent — an API-driven start/cancel pair, i.e. a test
  probe, not a house event and not Keith's press. It also cannot have been the
  REQ-HOUSE-012 starter, which is gated 06:00–21:00.

  **R2.3 — DECIDED 2026-08-06 (~00:45): a release also switches the downlights OFF, on
  both toilets.** Keith, verbatim: *"hmm, thinking about it, I will only off the LED
  when I'm done. turning off the LED, you should also proceed to turn off the other 3
  downlights. Same treatment for the CT too."* This **closes** the question of whether a
  release should switch the lights off or merely restore normal timeouts. The answer is
  **switch them off**: cancel the hold, clear the suppressions, and darken the room
  immediately. The gesture's meaning is now "I am done and leaving", not "my shower is
  over".

  **R2.4 — The advice this overrode, and why the objection no longer applies.**
  ha-architect recommended restoring timeouts only, on the grounds that Keith might press
  the LED while still in the room — wet and standing still — and that the P2 is a PIR, so
  recovering from an immediate blackout costs a wave in the dark; it noted that the MT
  off-rule's 15 minutes was earned over eight days of history and 80 recorded wrongful
  turn-offs, and that an instant off throws that away. **Keith's answer removes the
  objection rather than ignoring it:** he has committed to pressing the LED off *only when
  he is done*, which makes the press a departure signal, not an end-of-shower signal — and
  the darkness it produces is the darkness he asked for. Both halves are recorded so this
  is not re-litigated in either direction.

  **R2.5 — The consequence Keith's decision creates: a false release is now much more
  expensive.** Under R1 a misclassified release merely re-armed a timeout and the room
  stayed lit; under R2 it **blacks out an occupied room instantly**. Both measured
  false-release cases would have done exactly that to an occupied common toilet:
  2026-08-04 07:10:00 (the CT off-rule's `/5` sweep) and 2026-08-05 08:26:01 (the away
  sweep) — both with the CT downlights `unavailable`, so nothing grouped and the solo test
  was fooled (R1.1). Whether the ownership-plus-solo guard is strong enough to carry this
  heavier consequence is an open question with ha-architect (below).

  **R2.6 — The night case gets CLEANER, not worse, under R2.** At night the LED is what
  Keith pressed to arm the latch in the first place, so it exists to be pressed off; and
  the press now takes the downlights with it. One press, room dark. (The separate
  night-gesture hole R2.7 describes still applies to the *unlatched* night case.)

  **R2.7 — OPEN: is "turn the LED off" even available as a gesture at night?** Between
  23:00 and 06:00 the on-rules deliberately leave both LEDs dark and run the downlights'
  12% night tier (Keith 2026-08-02, "too bright at night" — REQ-MT-001 / REQ-CT-001,
  verified in the on-rules' `6 <= now().hour < 23` LED branch). At 3 a.m. the LED is
  normally already off, so **there is nothing to switch off as a release**, and arming
  the latch lights the very LED Keith asked to stay dark. This may be a real hole in the
  gesture's mental model rather than a detail — recorded as an open question, not
  answered here.

  **(End of Refinement R2.)**

  **AS BUILT — 2026-08-06, commit `441ebf6`, verified in `automations.yaml` /
  `configuration.yaml` and read back live the same day.** Everything above is the design
  history and is retained because the reasoning is the point; this is what actually runs.
  - **Four timer helpers now exist**, all in `Z:\configuration.yaml` with `restore: true`,
    all verified live: `timer.mt_shower_hold` (2 h), `timer.ct_shower_hold` (45 min),
    `timer.mt_manual_override` (1 h) and `timer.ct_manual_override` (20 min). The build
    therefore required, and got, a full HA restart.
  - **Two latch rules**, one per toilet, each with an arm branch and a release branch.
  - **Both tests shipped where R1.4 said they must**: the context-ownership test is in
    `conditions:` on every leg, the solo test in `actions:` after an 8-second delay. The
    YAML carries an explicit comment at each site warning that moving the ownership test
    into `actions:` silently reintroduces the defect.
  - **A trigger detail that was NOT in the design and matters:** both latch rules trigger
    on `from: 'on'` → `to: 'off'` and `from: 'off'` → `to: 'on'`, never a bare `to:`. A
    bare `to: 'off'` would also fire on `unavailable` → `off` — a Matter node RECOVERING,
    which happened twice per LED in the 10 days to 2026-08-06. Under R2 semantics that
    would black out an occupied room on a network glitch. Do not "simplify" these
    triggers.
  - **The release branch is deliberately NOT gated on the hold.** Keith's instruction is
    unconditional, so EVERY solo hand LED-off darkens the room, whether or not a hold was
    ever armed; only the timer cancels are conditional. This is a live consequence worth
    knowing as a household user: pressing a toilet LED off by hand switches that toilet's
    downlights off too, always.
  - **Cancel order is load-bearing:** the hold is cancelled BEFORE the `turn_off`, or the
    MT relight rule would see a hold-active downlight-off and fight it.
  - **The MT relight leg shipped; the CT's did not** (R1.10), as designed. The MT relight
    is bounded by a 60-second cooldown read from `this.attributes.last_triggered` — not
    from the entity slug, which lies in this house — and it re-applies the time-of-day
    ladder rather than a flat brightness.
  - **The off-rules stand down as R1.9 demanded:** `1785902400002` and `1785902400001`
    each carry their room's `!= 'active'` hold test, `/5` sweep leg included.

  Hardware facts confirmed live 2026-08-05: `light.mt_led` ("Master Toilet LED") and
  `light.ct_led` ("Common Toilet LED") are on/off-only devices — `supported_color_modes:
  ['onoff']` — they cannot dim, which is why they are already switched off overnight
  (REQ-MT-001 / REQ-CT-001) and why they can carry a clean two-state signal.
- **Why / trade-offs:** It is a second presence signal that costs NO hardware. The
  principled fix recorded under REQ-MT-002 — "add a second presence signal (humidity
  or mmWave) before shortening again" — requires a purchase: there is no humidity
  sensor anywhere in the house and no mmWave in the master toilet. Keith's proposal
  substitutes a deliberate human action for that sensor.
  The evidence that prompted it, all 2026-08-05 unless stated:
  - The MT P2 is a PIR: it cannot hold a seated or showering person (project memory;
    consistent with REQ-MT-002's history of 19.5-min quiet gaps during real visits).
  - It is additionally re-triggering on master-BEDROOM movement through the open
    doorway: MT P2 on at 21:39:24 → MBR lights on at 21:40:30, and MT P2 on at
    21:51:30 → MBR lights on at 21:52:22. So MT "occupancy" is polluted by the room
    next door.
  - The master toilet was lit 4 h 10 m today, 67% of it with the P2 reading
    unoccupied, including two continuous burns of 74 min and 107 min. `light.mt_led`
    has been on since 21:11:30 local — over two hours at the time Keith stated this —
    because the off-rule's condition was never satisfiable.
  - Restated precisely (tester, 2026-08-05 — the earlier "15 minutes is unreachable"
    was imprecise): 15 minutes of quiet is unreachable INSIDE an occupied block (the
    largest internal quiet gaps in today's 74-min and 107-min burns were 6.9 min and
    11.7 min), but is plentiful BETWEEN visits — 108 gaps of ≥15 min in 7 days,
    15.4/day — and the 15-min rule genuinely fires 6.65 times/day. It fired only 3
    times today because something else had already switched the lights off before the
    gap matured (see the hub-rule finding below).
  - Shortening the timeout is demonstrably NOT where the win is, and **the MT timeout
    question is now CLOSED at 15 minutes** (2026-08-05). The tester's
    counterfactual over 7 days makes 15 min the knee: it is the shortest timeout with
    ZERO wrongful offs, and at 15 min only ~3.7 min/day of lit time is even removable
    by a shorter timeout. The latch, not the timeout, is the lever. See REQ-MT-002 for
    what this supersedes.
  **The advice Keith overrode (recorded verbatim in substance, 2026-08-05 ~23:59).**
  ha-architect recommended building the latch in the MASTER TOILET ONLY and leaving the
  common toilet alone. Keith chose both. The reasoning he overrode, so nobody has to
  reconstruct it:
  - **The CT LED is not a spare signal lamp — it is that room's actual working light.**
    Over the recorded window `light.ct_down_1` was `unavailable` **83.9%** of the time
    and `light.ct_down_2` **71.0%** (33 separate unavailability windows longer than 30
    minutes, many of them 8–20 hours), while `light.ct_led` was unavailable **0.0%**.
    Repurposing it as an override signal is, on this evidence, the highest-regression
    change available anywhere in the config.
  - **The whole household presses it, several times a day, from outside the room.**
    48 parent-less ONs and 41 parent-less OFFs in 10 days (~4–5/day) on the CT LED,
    versus roughly 1/day on the MT. **44 of those 48 ONs happened while
    `binary_sensor.ct_p2_occupancy` read `off`** — consistent with the switch plate
    being outside the door (`light.ct_led` shares Aqara H1 Pro device `158d1015` with
    `ct_down_power_1`/`_2`). Every one of those presses would arm a latch the presser
    does not know exists.
  - **The CT has no shower problem to solve.** Its failure mode is a 4-minute mid-visit
    blackout that relights in 2–12 s from the ceiling mount (measured 2026-08-05 at
    19:57:27 and 20:27:00) — a trade-off Keith already looked at and accepted on
    2026-08-01 (REQ-CT-002).
  Keith heard all three and chose both toilets with the full design anyway. **That is
  the decision of record.** The residual risks it carries are listed under "Accepted /
  known costs" below, not as open questions, because they are accepted, not undecided.
  **Finding 1 (2026-08-05) — the redundant-`turn_on` toggle is CONFIRMED REAL, and is a
  standalone bug independent of this requirement.** Census across the whole recorder
  database: of **25** `turn_on` commands sent to an LED that was already on, **2 ended
  with the LED off — 8.0%**; of **319** `turn_on` commands sent to a dark LED, **zero**
  did. The two failures were `light.mt_led` at 2026-08-03 22:34:45 and `light.ct_led`
  at 2026-08-05 08:19:29. The four downlights never do it across 231 commands, so this
  is specific to the two `onoff`-only H1 Pro LED gangs. n=25 is small (95% confidence
  interval roughly 1–26%) but the direction is unambiguous and the dark-LED control
  group is clean. This is why "never send a redundant `turn_on` to either LED" is now a
  hard requirement above, and a prerequisite for the latch working at all. It is worth
  fixing on its own merits even if the latch were never built.
  **Finding 2 (2026-08-05) — the blackouts Keith wants to stop are NOT caused by any HA
  automation, and an HA-side latch cannot stop them.** Traced on 2026-08-05: at
  21:40:28 all three MT downlights went off within 232 ms with no HA cause at all,
  **while HA's own `binary_sensor.mt_p2_occupancy` still read `on`**; HA only saw
  occupancy clear at 21:40:57, and the on-rule relit the room at 21:41:33. The same
  shape recurs at 00:15:36, 01:01:25, 02:56:31 and 05:33:30 — always all three
  downlights inside ~300 ms, always ~30 s from an HA occupancy edge, with the SIGN of
  the offset flipping (+31.2, +30.4, −29.6, +29.0 s). A flipping sign rules out HA
  being the cause and indicates a second, independent PIR hold — an Aqara-app rule
  running on the hub's own occupancy. This is believed hub-side behaviour (unverified —
  the rule is not in HA; the source is the timing and the context-less offs).
  **The consequence, stated plainly: an HA-side latch cannot stop the hub. The relight
  leg only puts the lights back roughly 5 s later. The real fix is Keith finding and
  deleting that Aqara-app rule; until he does, this requirement is partial protection
  by design and Keith knows it.**
  Accepted / known costs, stated by Keith or measured:
  1. ~~The LED stops being switched on automatically — downlights-only automatic
     lighting for both toilets.~~ **NOT A COST — withdrawn 2026-08-05.** Keith offered
     to pay this and asked whether there was a way around it; ha-architect found one
     (context parentage, see Behaviour). The LEDs keep their automatic lighting in both
     toilets and the CT's unavailable-downlights escape is preserved verbatim. Kept
     here struck through rather than deleted, because the cost was quoted to Keith when
     he made the decision and he may remember agreeing to it.
  2. It depends on Keith (and the household) remembering to press it, and to press it
     again on the way out. Bounded, not eliminated, by the hard cap and the vacancy
     release in the parameter table above.
  3. It is a signal only HA can honour. The hub-side Aqara rule (Finding 2) can still
     darken the room regardless; the relight leg answers it ~5 s late, and only until
     the hub fires again.
  4. **CT regression risk, accepted 2026-08-05:** on the evidence above, household
     members will arm the CT latch several times a day without knowing it, mostly from
     outside the room, in the one room whose downlights spend most of their life
     `unavailable`. The 45-minute hard cap and 12-minute vacancy release are what bound
     the damage. Keith accepted this after being shown it.
- **Delivered by:** shipped 2026-08-06 in commit `441ebf6`; **rows re-verified against
  `automations.yaml` / `configuration.yaml` and read back live on 2026-08-07**, after
  REQ-HOUSE-021 rescaled the caps and REQ-HOUSE-023 recast the latch as the room's single
  long-visit override. Roles below are the CURRENT ones; where 2026-08-07 changed or
  deleted a component it is marked.

  | id / entity | alias | role |
  |---|---|---|
  | `light.mt_led` | Master Toilet LED | the MT latch switch (on/off-only device) |
  | `light.ct_led` | Common Toilet LED | the CT latch switch (on/off-only device) |
  | `1786320000001` | MT - Long visit override latch (manual LED) — **re-aliased 2026-08-07** | the MT latch: on a hand LED-on it starts `timer.mt_shower_hold` (45 min) **and then lights all three downlights on the hour's ladder with no lux gate** — `timer.start` strictly FIRST, so a `/5` sweep tick landing between the two cannot black out the room the human just lit. On a solo hand LED-off it cancels the timer and switches the three downlights off. Ownership tests in `conditions:`, re-arm guard then solo test after an 8 s delay, `from:`-qualified triggers, `mode: queued`/`max: 5` |
  | `1786320000003` | CT - Long visit override latch (manual LED) — **re-aliased 2026-08-07** | the CT counterpart, now identical bar the bulb count: same 45 min, same arm-lights-the-room behaviour, both CT downlights off on release |
  | `1786320000002` | MT - Relight downlights while long visit override active — **re-aliased 2026-08-07** | the relight leg Keith insisted on (R1.10). While an override runs, an MT downlight that goes off with no HA-visible cause is put back after a 5 s settle, on the time-of-day ladder, with a 60 s cooldown read from `this.attributes.last_triggered`. Never touches the LED. **Has never actually fired — `last_triggered: None` as at 2026-08-07** |
  | `1786320000006` | CT - Relight downlights while long visit override active | the CT mirror, built 2026-08-07 by REQ-HOUSE-022; also never fired |
  | `1786300000001` | MT - Cancel override and shower-hold timers on vacancy | **DELETED 2026-08-07** (`a2c6152`). The MT vacancy release is gone; the catch-all's warn-and-kill replaces it |
  | `1786320000005` | CT - Cancel override and shower-hold timers on vacancy | **DELETED 2026-08-07** (`a2c6152`), same reason |
  | `1786406400001` / `1786406400002` | MT / CT - Long visit release and catch-all | **took over the release job 2026-08-07** (REQ-HOUSE-020 → REQ-HOUSE-023). 30 min of quiet, or the 45 min cap expiring, produce three flashes, 30 s of grace, then every light in the room off |
  | `1786500000001` / `1786500000002` | MT / CT - Cancel long visit override when the room goes dark | **NEW 2026-08-07** (Keith's decision 6). If every light in the room is off 10 s after any light went off, an armed override is meaningless and is cancelled. Catches a voice or app off, which the latch's ownership guards must keep rejecting |
  | `timer.mt_shower_hold`, `timer.ct_shower_hold` | **MT / CT Long Visit Override** (friendly name changed 2026-08-07; object ids deliberately frozen) | the latches themselves — **both 45 min** since 2026-08-07 (REQ-HOUSE-021), `restore: true`, in `Z:\configuration.yaml`. The caps are core-enforced and reload-proof, which is what makes standing the off-rules down safe |
  | `1785902400002` | MT - Lights off after no motion 4 min | stands down entirely while the MT override is active, `/5` sweep leg included (R1.9); 4 min since 2026-08-07 (REQ-HOUSE-021) |
  | `1785902400001` | CT - Lights off after no motion 4 min | same for the CT (R1.9, mandatory); 4 min (REQ-CT-002). Gained `continue_on_error` on 2026-08-07 under REQ-HOUSE-022, reversing Keith's earlier decision to drop it |
  | `1786104000001` | House - Lights off backstop while away | its toilet branches carry the same stand-down conditions (R1.9). Its `/5` sweep produced the second measured false release, 2026-08-05 08:26:01, and its 0.31 s context rewrite is what proves the ownership test must sit in `conditions:` (REQ-HOUSE-008) |
  | `1781711024405` | MT - Lights on when dark + motion | KEEPS switching the LED on automatically — Keith's decision 5 of 2026-08-07, taken with the two-press daytime arm gesture stated to him. Carries `states('light.mt_led') != 'on'` in front of its LED `if` (the Finding 1 redundant-`turn_on` bug), and since 2026-08-07 an active override as a fourth arm on its LUX gate. Its old override gate is deleted |
  | `1781709066696` | CT - Lights on when dark + motion | same for the CT; its unavailable-downlights escape survives verbatim — this rule was the only reason the CT had any light during the 2026-08-05 19.3 h downlight outage |
  | `1786025520001` | MT - Start override timer on manual off (day only) | **DELETED 2026-08-07** (`a2c6152`) with the anti-relight mechanism |
  | `1786320000004` | CT - Start override timer on manual off (day only) | **DELETED 2026-08-07** (`a2c6152`), same |
  | `timer.mt_manual_override`, `timer.ct_manual_override` | MT / CT Manual Override | **DELETED 2026-08-07** (`a2c6152`). They were the DIFFERENT, opposite overrides (REQ-HOUSE-012, REQ-CT-003); R2.1's "the release leg cancels these too" is now moot |
  | `script.leaving_home`, `script.coming_home` | Leaving Home / Coming Home | both cancel the two surviving toilet timers (four until 2026-08-07), so neither a departure nor an arrival can leave a room held |
  | *(design constraint, no component)* release = full status quo | — | **R2.1/R2.3 — a hand-pressed LED-off cancels every timer holding the room away from normal behaviour AND switches that room's downlights off immediately.** An implementation that cancels only its own hold timer reproduces the defect Keith's 2026-08-06 statement was aimed at |
  | *(design constraint, no component)* ownership test placement | — | **R1.4 — the context-ownership test lives in `conditions:` on every leg (arm, release, relight); the solo test lives in `actions:` after the delay. Never the other way round.** It fails OPEN if moved: a miss becomes a false release. Any reviewer or refactor that "tidies" the two tests together is reintroducing the defect. The shipped YAML carries this warning as a comment at each site |

- **Status:** **Active — shipped 2026-08-06** (commit `441ebf6`); **shower-hold framing
  superseded 2026-08-07 by REQ-HOUSE-023** (commits `a2c6152`/`bc17e2e`/`8a2ffe7`), which
  made the latch each room's single, general long-visit override. Decided and designed
  2026-08-05, REVISED (R1) 2026-08-05/06 and REFINED (R2) 2026-08-06, then built with the
  agreed parameters unchanged: both toilets, MT 2 h cap / 30 min vacancy release, CT
  45 min / 12 min, the MT relight leg included and the CT's deliberately omitted. Of those
  parameters, none now survives as stated: both caps are 45 min (REQ-HOUSE-021), both
  vacancy releases are DELETED (REQ-HOUSE-023), and the CT got its relight mirror
  (REQ-HOUSE-022). The latch MECHANISM — the two tests, their placement, the trigger
  shapes, the release semantics — is what survives, and it survives intact and re-verified
  live 2026-08-07.
  Partial by design, and Keith knows it — an HA-side latch cannot stop the hub-side Aqara
  rule that does roughly 69% of the master toilet's off-switching (Finding 2); the relight
  leg only answers it about 5 seconds later, and as at 2026-08-07 has never once done so.
  Related and BUILT since 2026-08-06 (`812f582`): REQ-HOUSE-020's 30-minute catch-all sits
  underneath this latch, for the case where somebody arms it and forgets — and since
  2026-08-07 it is also the latch's own release mechanism. Read the two together.
- **Open questions:** (the auto-on, CT-dark, CT-scope, backstop, toggle-hazard,
  timeout and lights-off-on-release questions are all CLOSED — see the closed list at
  the end)
  - **Is ownership-plus-solo strong enough now that a false release blacks out a room?**
    (R2.5.) Under R1 a misclassified release cost a re-armed timeout; under R2 it darkens
    an occupied toilet on the spot, and both measured false-release cases were in the CT,
    where the solo test is weakest. With ha-architect. **This is now a question about
    LIVE behaviour, not about a design: the build shipped on 2026-08-06 with the two tests
    as they stand, and with the release branch ungated by the hold, so every solo hand
    LED-off darkens the room.** Close-out: ha-architect either strengthens the guard or
    states on the record that the existing two tests carry the heavier consequence — and
    either way a week of live releases is reviewed for false positives.
  - ~~**NEW 2026-08-06 — REQ-HOUSE-020's warning flash would imitate this latch's own
    triggers.**~~ **CLOSED 2026-08-07, proven live in both rooms.** The warning was built
    as a brightness DIP (178 → 3 → 178, three times) rather than an off/on wherever a
    downlight is lit, and the tester confirmed from the state machine that **no state row
    exists between `on` and `off` during the dip** — the entity never reads `off`, so the
    flash is not even a trigger match for the latch, the relight rule, the away ghost
    escalation, or the new dark-cancel rule. They are designed out, not merely guarded. The
    LED on/off fallback (which DOES toggle, and only runs when the LED is the room's sole
    lit fixture) is handled instead by the `led_from` variable in `1786406400001`/`2` — see
    REQ-HOUSE-023 defect F3.
    **SCOPE CORRECTION 2026-08-11 (REQ-HOUSE-025, `4c56e0b`): "designed out" applies to the
    DIP branch only.** `led_from` protects the rule's own grace clock from its own flash; it
    does **not** stop the fallback's six LED edges being trigger matches for the latch. Those
    are stopped by the latch's ownership tests and, since 2026-08-11, by the arm hatch's
    explicit exclusion of the catch-all by `attributes.id`. **In the common toilet the
    fallback is the normal branch, so this is not a corner case there.**
  - ~~**Should a hand-pressed LED-off also ARM the room's manual override?**~~ **MOOT
    2026-08-07** — there is no manual override to arm; both were deleted (REQ-HOUSE-023,
    Keith's decision 2). A hand-pressed LED-off now cancels the room's long-visit override
    and switches the room off, and the next movement relights it with nothing suppressing
    that. The "under the first reading, a daytime press buys up to an hour of a toilet that
    will not light on motion" worry recorded here is exactly the failure mode Keith chose to
    remove house-wide; the accepted cost of removing it is in REQ-HOUSE-023.
  - **Does R2 stay coherent on the CT when the downlights are `unavailable`?** They were
    unavailable 83.9% / 71.0% of the recorded window, so on the common toilet "switch the
    LED off and take the downlights with it" often means the LED *was* the room's light
    and there is nothing else to switch. **Partially answered by the build:** the CT
    release's `turn_off` carries `continue_on_error: true`, so it attempts both downlights
    and an unreachable one cannot abort the rest. What is still unanswered is whether the
    gesture MEANS anything in that state. With ha-architect. Close-out: ha-architect states
    what the CT release does when its downlights cannot be reached.
  - **Night interaction — now TWO questions, and R2.7 makes the second one sharper.**
    Between 23:00 and 06:00 the LED is deliberately kept off as too bright, with the
    downlights' 12% tier as the whole night light (REQ-MT-001 / REQ-CT-001).
    (a) A manual LED-on at 03:00 is Keith's choice to make, but what the house then does
    — leave it on, or re-apply the night rule at the next motion — needs stating.
    (b) **Is "turn the LED off" even available as a gesture at night?** At 3 a.m. the LED
    is normally already off, so there is nothing to press off as a release, and arming
    the latch lights the very LED Keith asked to stay dark. This may be a hole in the
    gesture's mental model rather than a detail. (R2.6 notes the one case that does get
    cleaner: once the latch IS armed at night, the LED exists to be pressed off, and
    under R2 that press takes the downlights with it — one press, room dark.) Close-out:
    Keith states what he wants at night, or ha-architect proposes and he confirms.
  - **~~One timer helper or two?~~ — SETTLED 2026-08-06 and now BUILT; kept for the
    trail.** One hold helper per toilet plus one override helper per toilet: all four —
    `timer.mt_shower_hold`, `timer.ct_shower_hold`, `timer.mt_manual_override`,
    `timer.ct_manual_override` — exist in `Z:\configuration.yaml` with `restore: true` and
    were verified live on 2026-08-06. The build required, and got, a full HA restart.
    CLOSED.
  - **Keith still has an Aqara-app rule to delete (the only thing that actually fixes
    the blackouts).** Per Finding 2, an out-of-HA hub rule is switching the MT
    downlights off ~30 s from the hub's own occupancy clearing, and no HA-side latch
    can stop it — the relight leg only undoes it ~5 s later, and the hub can simply
    fire again. Close-out: Keith finds and deletes that rule in the Aqara app and it is
    recorded here. This also contradicts the 2026-08-02 statement under REQ-MT-001 that
    "the Aqara app has no MT rules" — flagged there.
  - **Closed on 2026-08-05, recorded so they are not reopened by accident:**
    - *"Unless you have a way around it" — can the LED still be lit automatically?*
      CLOSED: **yes, and nothing is lost.** Context parentage separates the house's own
      ons from human ones with zero crossover over 10 days; the on-rules keep lighting
      the LEDs and only gain a redundancy guard.
    - *Does the CT go dark if its downlights drop again?* CLOSED: **no.** The CT
      on-rule's day branch and its unavailable-downlights escape are preserved verbatim,
      so a repeat of the 19.3 h outage still lights the CT LED on motion.
    - *Scope — MT only or both toilets?* CLOSED: **both**, Keith's decision against
      advice (see Why).
    - *What if he forgets to switch the LED off?* CLOSED: hard cap plus vacancy release,
      per the parameter table.
    - *Does the latch also suppress the `/5` sweep (REQ-HOUSE-011)?* CLOSED: **yes** —
      the latch holds back the room's off-rule including its `/5` sweep leg, otherwise
      it would be defeated within 5 minutes.
    - *Is the redundant-`turn_on` toggle real?* CLOSED: **yes**, 2/25 vs 0/319 (Finding
      1). The constraint is now unconditional and is a prerequisite, not a nicety.
    - *Should the latch also RELIGHT after an external off?* CLOSED: **yes**, Keith
      chose the full design including the relight leg, knowing it cannot beat the hub.
    - *Should the MT timeout change?* CLOSED: **no** — `1785902400002` stays at 15
      minutes (see REQ-MT-002).
  - **Closed on 2026-08-06:**
    - *On release, should the house switch the lights off immediately, or only restore
      the normal timeouts?* CLOSED: **switch them off** — Keith, 2026-08-06 ~00:45, on
      both toilets (R2.3). Decided against ha-architect's recommendation of
      timeouts-only, and the recommendation's objection (a press while still in the room,
      wet and motionless, with a PIR that needs a wave to recover) no longer applies
      because Keith redefined the gesture: he will press the LED off only when he is done
      (R2.4). What this DID create is live — see R2.5 and the first open question above.
    - *Does a release cancel the manual override too, or only the shower hold?* CLOSED:
      **every hold and suppression on the room** (R2.1). "Kicks things back to status
      quo" is Keith's own wording and is to be read literally.

### REQ-HOUSE-020 — Catch-all: a toilet left lit goes dark after 30 minutes of no movement, with a three-flash warning — [BUILT AND LIVE 2026-08-06; PROMOTED 2026-08-07 TO ALSO BE THE LONG-VISIT RELEASE → REQ-HOUSE-023]

> **STILL FULLY ACTIVE, AND IT NOW HAS A SECOND JOB.** On 2026-08-07 the two rules that
> deliver this requirement (`1786406400001` / `1786406400002`) became the way a long visit
> ENDS, not merely the net underneath it (REQ-HOUSE-023). Two additions:
> - **A hard-cap trigger.** When a room's 45-minute long-visit override expires, this rule
>   now fires on the `timer.finished` EVENT and gives the expiry the same three flashes,
>   30 s of grace and lights-off as a quiet timeout. That is Keith's decision 4: a cap
>   expiry must never be a silent fallback to the 4-minute rule. (It must be the event and
>   not a `from: 'active' to: 'idle'` state edge — the state edge also fires on
>   `timer.cancel`, i.e. on this rule's own release step, and the rule would re-enter
>   itself.)
> - **It replaces the deleted vacancy release.** `1786300000001` / `1786320000005` used to
>   let a held room go quietly after 30 / 12 minutes clear. They are deleted; this rule's
>   warn-and-kill is what ends the visit instead.
>
> Everything below still holds, including the ungated firing Keith confirmed. **One thing
> he should be told plainly and is recorded in REQ-HOUSE-023: replaying 10 days of history
> for "room lit AND PIR quiet ≥ 29:30" gives 11 MT episodes and 17 CT episodes — roughly
> 20 flash-and-kill events a week across the two toilets. "Catch-all" undersells the
> frequency.**

- **Stated:** 2026-08-06, Keith, verbatim: *"for the toilet automation, I need a
  catch-all automation in case someone forgets to turn off the LED. Let's set that if
  there is no movement for 30 minutes, all the toilet lights will trigger to off. and
  the indicator to the occupant is that the lights will flash 3 times to indicate that
  they will be off. activate all agents to write this for both toilets. after which.
  give me a brief summary on the toilet automations (they should be consistent for both
  toilets)."* Said the same day as, and shortly after, the shower-hold latch and the CT
  override timer actually shipped (commit `441ebf6`, verified live) — so this lands on
  top of behaviour that is now live, not on top of a design.
  **Confirmed 2026-08-06 (same day, after the build shipped), Keith, verbatim:** *"sorry,
  what does the 'hold' refer to? we should be just talking about when the override timer
  was triggered by the LED turning on, then yes, same implementation for both toilets, if
  the lights are on hold for more than 30 minutes without any movements in the toilets, it
  should flash 3 times to warn any occupants, then proceed to turn off all lights. Please
  ensure that ALL automations are the same for both toilets."* This closes open question 2
  — **the catch-all fires THROUGH an active shower hold, on Keith's own word, and is no
  longer an assumption.** (His question about what "hold" means, and the fact that his
  description of it conflates the shower hold with the override timer, is recorded under
  REQ-HOUSE-021 and in the glossary; his intent here is unambiguous.) The last sentence,
  *"ensure that ALL automations are the same for both toilets"*, goes further than this
  requirement and is recorded as its own requirement, **REQ-HOUSE-021**.
- **Behaviour (BUILT AND LIVE 2026-08-06, commit `812f582`):** If nobody has moved in a toilet for half
  an hour, every light in that toilet switches off — and the lights flash three times
  first, so that anyone still in the room is warned it is about to happen. It applies to
  both toilets, and Keith asked for the two rooms to behave consistently with each other.
  Concretely, "every light in that toilet" is, verified live 2026-08-06: master toilet —
  `light.mt_led` plus `light.mt_down_1`, `_2` and `_3` (four lights); common toilet —
  `light.ct_led` plus `light.ct_down_1` and `_2` (three lights). "No movement for 30
  minutes" means the room's own PIR (`binary_sensor.mt_p2_occupancy` /
  `binary_sensor.ct_p2_occupancy`) has read clear for 30 minutes — the same sensor the
  room's ordinary timeout uses, carrying all the same blind spots: it cannot see a still
  person, and the master toilet's additionally re-triggers on master-BEDROOM movement
  through the open doorway (REQ-HOUSE-019).
  **What Keith is aiming at — the forgotten LED.** Since 2026-08-06 a hand-pressed
  toilet LED arms that room's shower hold, and while the hold is held the room's ordinary
  off-rule stands down completely, its five-minute sweep included, deliberately
  (REQ-HOUSE-019 R1.9). So "someone forgets to turn off the LED" is exactly the case in
  which the room's normal timeout has been switched off by design. This requirement is
  the safety net underneath that.
  What must NOT happen:
  - It must **not** become the room's ordinary timeout, and *this* requirement changes no
    ordinary-timeout number. As built it left the master toilet at 15 minutes and the
    common toilet at 4 minutes (REQ-MT-002, REQ-CT-002). Being longer than both, it can
    only ever be the rule that fires when the ordinary rule was suppressed or blocked —
    which is what "catch-all" means. **Note for later readers:** the master toilet's 15
    minutes were separately reopened by Keith on 2026-08-06 and are to become 4 minutes
    (REQ-HOUSE-021). That is a different decision by a different statement; it does not
    make this rule the ordinary timeout, and 30 minutes stays 30 minutes.
  - The warning flash must **not** be read by the house as a hand press. The two latch
    rules trigger on precisely the transitions a flash produces — an LED going off→on
    arms the room's hold, and on→off releases it AND darkens the room immediately
    (REQ-HOUSE-019 R2.3). A flash of an LED is, at the state-machine level, three
    presses. The shipped latch rules do carry the context-ownership test that should
    reject the house's own flashes (R1.3, evaluated in `conditions:` per R1.4), but this
    would be the first rule in the house that deliberately drives a latch entity in a
    loop, and that guard has never been tested under it.
    **THIS BULLET AGED WELL AND IS NOW SETTLED, 2026-08-11 (REQ-HOUSE-025, `4c56e0b`).**
    Where the flash runs as a brightness dip there is no state row at all, so nothing to
    reject; where it runs as the **LED on/off fallback** — the common toilet's normal path —
    it is exactly what this bullet feared: **six real LED edges, three arm-shaped and three
    release-shaped.** They have always been rejected by the ownership tests, and the new arm
    hatch now **excludes this rule by `attributes.id` while it is running**, precisely so that
    a flash can never be mistaken for the hand press the hatch was built to let through.
  - It must **not** be undone by the master toilet's relight rule
    (`1786320000002`), which puts MT downlights back on while a hold is active.
  - It must **not** black out a room that is genuinely occupied. The evidence says the
    30-minute window makes that unlikely — the largest quiet gap measured INSIDE an
    occupied master-toilet burn was 11.7 minutes (inside the 74- and 107-minute burns of
    2026-08-05, REQ-MT-002) — but "unlikely" is not "impossible", and a long still bath
    is the case nobody has measured.
  - No mode gate belongs on it. Guest Mode and Movie Mode are living-room-only
    (REQ-HOUSE-014) and neither toilet gates on them; nothing here changes that.
  **Two of Keith's numbers, and the rest decided in the build.** The 30 minutes and the
  three flashes are his; so, since his confirmation of 2026-08-06, is "it fires through an
  active hold". Everything else — the flash pattern, which lights flash, the grace period,
  the movement cancel — was settled by ha-architect in commit `812f582` and is recorded
  here **as built**, verified in `automations.yaml` and read back live on 2026-08-06:
  - **It is deliberately ungated.** It fires through an active `timer.mt_shower_hold` /
    `timer.ct_shower_hold`, through either manual-override timer, at any hour, and whether
    or not away is armed. This is Keith's confirmed reading of his own words.
  - **The warning is a brightness DIP, not an off/on flash, wherever a downlight is lit** —
    three cycles of `brightness_pct: 1` (Matter level 3, so the entity never reports `off`)
    and back to the room's time-of-day tier, 600 ms down / 800 ms up. That produces no
    on→off transition at all, so the shower-hold latch, the override starter and the MT
    relight rule are *designed out* of it rather than merely guarded against it, and the
    away ghost escalation — whose only guard is parent/user context, which a sweep-driven
    run would pass — cannot be reached either. Measured on `light.mt_down_2`: state read
    `on` in all 34 REST samples and `last_changed` never moved across three cycles.
  - **The LED off/on fallback runs only when the LED is the room's only lit fixture**, and
    ends with the LED ON, so it never sends a `turn_on` to an already-lit LED (the 2-in-25
    toggle-off defect, REQ-HOUSE-019 Finding 1).
  - **An occupant CAN cancel it by moving.** After the flash the rule waits up to 30
    seconds for the room's PIR to read occupied; if it does, the run stops and the lights
    are left on.
  - **The clock is time-since-last-change arithmetic, not `state: 'off' for:`**, because
    the latter evaluates False on an unavailable sensor — i.e. it would switch the rule off
    in one of the very situations it exists for. Unavailable/unknown counts as "not
    moving" and the clock restarts from the moment the sensor died. **Accepted residual,
    stated to Keith:** with a dead PIR a genuinely occupied toilet goes dark at 30 minutes
    and waving cannot rescue it — only the wall plate.
  - **It trips at PIR-clear 29:30, not 30:00**, so the warning precedes Keith's stated
    deadline rather than trailing it, and so the three flashes always complete before
    `1786300000001` cancels the MT hold at PIR-clear 30:00 and re-arms the 15-minute rule's
    sweep. The off lands at about 30:04.
  - **Order is load-bearing:** the shower hold is cancelled BEFORE the `turn_off` (so the
    MT relight rule cannot see a hold-active downlight-off and relight the room), the
    `turn_off` is deliberately NOT the run's last step (a terminal off is rewritten with a
    fresh context and would masquerade as a hand press), and both of the room's timers are
    cancelled unconditionally at the end.
  - **The two rooms' rules are structurally identical** — same triggers, same conditions,
    same flash, same order, differing only in the room's own entity names and light count.
    That was verified line-for-line on 2026-08-06 and is what Keith's *"ensure that ALL
    automations are the same for both toilets"* asks for; the wider harmonisation his words
    also demand is REQ-HOUSE-021.

  **Acceptance tests (the rule SHIPPED 2026-08-06; no test result is recorded here yet —
  see open question 9):**
  - **A1 — it fires where the ordinary rule cannot.** Arm the room's hold by hand, leave
    the room genuinely empty, and confirm all of that toilet's lights are off within
    30 minutes plus the flash and grace. Both toilets.
  - **A2 — it does not fire during a real visit.** Replay the recorded PIR history and
    confirm no 30-minute clear window falls inside an occupied block. The figure to beat
    is the 11.7-minute largest internal quiet gap already on record; the test is to
    confirm it stayed unreachable, not to assume it did.
  - **A3 — the flash neither arms nor releases a latch.** With a hold ACTIVE, run the
    flash: the hold must still be active when the flash ends, and only the catch-all's
    own `turn_off` may darken the room. With the hold IDLE, run the flash: no hold may
    arm and neither manual-override timer may start. This is the R1.3/R1.4 ownership
    test under a load it has never carried.
  - **A4 — the flash sends no redundant `turn_on` to a lit LED.** The two LED gangs are
    on/off-only H1 Pro devices and a `turn_on` to an already-on LED ended with it OFF in
    2 of 25 recorded cases (REQ-HOUSE-019 Finding 1). Count every command the flash
    issues and confirm none of them is one.
  - **A5 — unavailable lights do not abort it.** With the common toilet's downlights
    `unavailable` — their normal condition, 83.9% and 71.0% of the recorded window — the
    flash and the off must still complete and the LED must still go off.
  - **A6 — the relight rule does not undo it.** With the MT hold active, the catch-all's
    off must not be relit by `1786320000002` in the following 60 seconds.
  - **A7 — the two toilets match.** Same trigger shape, same flash, same all-lights-off,
    on both rooms; any difference is limited to the ones Keith confirms under open
    question 6.
- **Why / trade-offs:** Keith's own reason is the forgotten LED. The mechanism behind it,
  stated precisely because "why does a 30-minute rule matter when 15- and 4-minute rules
  already fire?" is the first question any reader will ask:
  1. **The ordinary timeouts are not always allowed to run.** Since commit `441ebf6`,
     `1785902400002` (MT, 15 min) and `1785902400001` (CT, 4 min) each stand down
     ENTIRELY while their room's shower hold is active — the `/5` sweep leg included, and
     that suppression is deliberate, because a sweep would otherwise undo the hold within
     five minutes (REQ-HOUSE-019 R1.9). A hand-pressed LED is what arms that hold. So the
     forgotten press disables the very rule that would have cleaned up after it.
  2. **What bounds a forgotten latch TODAY — it is not unbounded.** Each hold has a
     core-enforced hard cap and a vacancy cancel: master toilet 2 h cap with release after
     the PIR is clear 30 minutes (`1786300000001`), common toilet 45 min cap with release
     after 12 minutes clear (`1786320000005`). Once the hold is cancelled the room's
     ordinary vacancy condition is already long satisfied, so the lights go out at the
     next `/5` sweep. Worst case on a genuinely empty room today is therefore roughly
     30–35 minutes in the master toilet and 12–17 in the common toilet. It is only
     unbounded-in-practice when the PIR keeps reporting movement that is not in the room —
     the master toilet's doorway pollution — and then the hard cap is what ends it: 2 h,
     or 45 min.
  3. **The manual-override timers are NOT the cause and this must not be read as aimed at
     them.** `timer.mt_manual_override` (REQ-HOUSE-012) and `timer.ct_manual_override`
     (REQ-CT-003) suppress turn-ONs — "do not switch my lights back on". They can never
     keep a light burning. The latch and the override are opposites and the document must
     not conflate them (see the glossary).
  So what the catch-all actually adds, on today's live behaviour:
  - **Master toilet:** it lands within a few minutes of what the hold's own 30-minute
    vacancy release already produces, so most of the time it will be a belt beside an
    existing brace. Its real value is the cases the vacancy release cannot reach — a hold
    kept alive by doorway-polluted "movement", and any state in which the sensor itself
    stops answering.
  - **Common toilet:** 30 minutes is 2.5× that room's 12-minute hold release and 7.5× its
    4-minute timeout, so on the common toilet the catch-all will essentially never be the
    rule that fires. Recorded so nobody reads "30 minutes" as a tightening of the CT.
  - **Both:** where it is genuinely new is the class of failures where the ordinary rule
    never gets its chance at all — a suppression that outlives its room, a rule disabled
    or mid-reload, or a light switched on in a room the house believes is empty. That is
    the same class of gap the `/5` sweeps were introduced for (REQ-HOUSE-011).
  **Consistency, which Keith asked for explicitly, meets a house that is deliberately
  asymmetric. [HISTORY — every asymmetry listed here was closed on 2026-08-07 by
  REQ-HOUSE-021 and REQ-HOUSE-022, and the "same shape, not same numbers" reading was
  overruled by Keith in favour of identical implementations. Kept for the reasoning.]**
  The two toilets differed on purpose: 15-minute vs 4-minute timeouts;
  2 h/30 min vs 45 min/12 min holds; 1 h vs 20 min overrides; a 21:00 vs a 23:00 night
  boundary on the override gate; and the master toilet has a relight rule with no common-
  toilet counterpart (REQ-HOUSE-019 R1.10). Every one of those was a decision with a
  recorded reason. The reading taken here is that Keith means the two rooms should have
  the same SHAPE — same rules, same gestures, same outcomes — not identical numbers; that
  reading is put to him as open question 6 rather than assumed.
- **Delivered by:** **BUILT 2026-08-06** in commit `812f582`; **extended 2026-08-07** by
  commits `a2c6152`/`bc17e2e`/`8a2ffe7` (REQ-HOUSE-023) to also be the long-visit release.
  Rows verified against `automations.yaml` and read back live on 2026-08-07.

  | id / entity | alias | role |
  |---|---|---|
  | `1786406400001` | MT - Long visit release and catch-all (no motion 30 min / override cap) — **re-aliased 2026-08-07** | the master toilet's rule: three flashes, 30 s grace, then all four lights off. Triggers: PIR clear 29:30, the `/5` sweep, and (since 2026-08-07) the `timer.finished` EVENT on `timer.mt_shower_hold`. `mode: queued`, `max: 2` |
  | `1786406400002` | CT - Long visit release and catch-all (no motion 30 min / override cap) — **re-aliased 2026-08-07** | the common toilet's counterpart; all three lights off. Identical implementation bar the bulb count (REQ-HOUSE-022) |
  | `1785902400002` | MT - Lights off after no motion 4 min | the ordinary timeout this sits UNDER; 4 min since 2026-08-07 (REQ-HOUSE-021). Stands down while the room's override is active — the gap this rule covers |
  | `1785902400001` | CT - Lights off after no motion 4 min | same for the CT at 4 min (REQ-CT-002) |
  | `1786320000001` / `1786320000003` | MT / CT - Long visit override latch (manual LED) | the latch this is the net for, and since 2026-08-07 the thing this rule releases. The brightness-dip flash produces NO `on`→`off` state row, so it is not a trigger match for either latch — designed out, verified live. **CORRECTED 2026-08-11 (REQ-HOUSE-025): the dip branch only. This rule's LED on/off fallback branch and its terminal `turn_off` toggle the LED six times, all trigger matches, stopped by the latch's ownership tests and now excluded by id in the latch's arm hatch (`4c56e0b`)** |
  | `1786320000002` / `1786320000006` | MT / CT - Relight downlights while long visit override active | must not fight this rule's off; handled by cancelling the timer strictly BEFORE the `turn_off` (verified live: `timer.cancel` lands first) |
  | `timer.mt_shower_hold`, `timer.ct_shower_hold` | MT / CT Long Visit Override | both 45 min, `restore: true`, `Z:\configuration.yaml`. Their expiry is now one of this rule's triggers |
  | `1786500000001` / `1786500000002` | MT / CT - Cancel long visit override when the room goes dark | the 10 s delay in these rules is sized to clear this rule's ~4.2 s flash and its six-round-trip LED fallback |
  | `1786104000001` | House - Lights off backstop while away | the away counterpart — its `/5` sweep already switches the toilet lights off when `input_boolean.house_away` is on. The two do not double-flash: the away sweep does not flash at all |

- **Status:** **Active — built and live 2026-08-06** (commit `812f582`), **extended
  2026-08-07** (REQ-HOUSE-023). Both rules verified enabled live 2026-08-07. Cap expiry →
  flash → 30 s grace → all lights off was exercised end to end in BOTH rooms on 2026-08-07
  and passed, with `timer.cancel` strictly before `light.turn_off`. **NOT proven: the
  30-minute QUIET path has never executed end to end** — all warning evidence comes from
  cap-triggered runs, which differ in three live ways (see REQ-HOUSE-023, verification).
- **Open questions:** the eight design questions this entry carried are answered by the
  build; the answers are kept because the reasoning is the point.
  1. ~~**Can an occupant cancel the flash by moving, and how long is the grace?**~~
     **ANSWERED: yes, and 30 seconds.** Movement during the flash or the grace aborts the
     kill and leaves the lights on; so does the LED coming back on. The abort leaves the
     override ARMED rather than restarting it — restarting would reset the 45-minute hard
     cap on every aborted warning and turn it into a soft one. **One counter-intuitive
     point that must be told to occupants:** during a long visit the LED is already ON, so
     the abort gesture is **off then on**, two presses, not one — a single press-off is the
     latch's "I am done" release and darkens the room *faster*. **Keith stated the same
     off-then-on gesture himself for ARMING on 2026-08-11 (REQ-HOUSE-025), so it is
     understood and accepted; whether it reliably takes is a separate, open defect.**
  2. ~~**Does the catch-all fire THROUGH an active hold and an active override?**~~
     **ANSWERED by Keith himself, twice.** It fires through a hold (2026-08-06), and on
     2026-08-07 he confirmed it stays **ungated** — firing with no override active at all
     (his decision 3). The reason given at the time was that the 4-minute rule used
     `state: 'off' for:`, which returns False on an `unavailable` PIR and therefore
     *silently cannot fire* in exactly the failure this rule exists for.
     **THAT REASON IS NO LONGER TRUE, from 2026-08-09 (`b887e79`, REQ-HOUSE-024).** Both
     4-minute rules now count with `last_changed` arithmetic and fire on a dead sensor, so
     with the override idle this rule's dead-PIR branch is **unreachable** — the 4-minute
     rule darkens the room long before 30 minutes of quiet accrue. The decision to stay
     ungated still stands on its *other* grounds (a light on in a room the house believes
     empty; an override running its course), and Keith has not been asked to revisit it. Both
     release rules' `description:` blocks asserted the withdrawn reason **twice each**; all
     four occurrences were corrected in config by `91b2c57` on 2026-08-10, descriptions only,
     no logic changed.
  3. ~~**What flashes, and what is a flash?**~~ **ANSWERED: a brightness DIP** (to
     `brightness_pct: 1`, which maps to Matter level 3, not 0) on whichever downlights are
     lit — 3 × (dip, 600 ms, restore, 800 ms). Nothing in this house supports `flash:` or
     `effect:`. The dip never produces an `off` state row, which is what keeps it invisible
     to the latch, the relight rule, the dark-cancel rule and the away ghost escalation.
     When the LED is the room's ONLY lit fixture there is a fallback that genuinely toggles
     it off/on three times; that branch ends with the LED ON.
  4. ~~**What happens when the room's motion sensor is unavailable?**~~ **ANSWERED: this
     rule keeps counting.** It uses `last_changed` arithmetic rather than
     `state: 'off' for:`, treats unavailable/unknown as "not moving", and restarts the
     clock from the moment the sensor died so a genuine occupant gets a fresh 30 minutes.
     **Accepted residual, stated to Keith:** with a dead PIR a genuinely occupied toilet
     goes dark at 30 min and waving cannot rescue it — only the wall plate, which is at
     arm's reach.
  5. ~~**What does it do when the room is already partly dark or unreachable?**~~
     **ANSWERED:** it flashes whatever is lit, falls back to the LED when no downlight is,
     and stops at the `choose`'s default when nothing is lit at all.
  6. ~~**"They should be consistent for both toilets" — how far does that go?**~~
     **ANSWERED by Keith 2026-08-07 — all the way.** Recorded as REQ-HOUSE-022, a standing
     directive; the numbers were harmonised by REQ-HOUSE-021.
  7. ~~**Must the catch-all's own off be invisible to the override starters?**~~ **MOOT** —
     the override starters were deleted 2026-08-07 (REQ-HOUSE-023). What replaced the
     concern is that the rule's own `turn_off` must not masquerade as a hand press to the
     LATCH: **proven live 2026-08-07 in both rooms** — the release rule's `turn_off` did
     trigger the latch and was correctly rejected on `parent_id`.
  8. **Keith also asked for a plain summary of the toilet automations across both rooms**
     ("after which. give me a brief summary on the toilet automations"). That is a
     deliverable to Keith, not a config change, and it is not this register. **Still open.**
     Close-out: the orchestrator delivers the summary; noted here so the second half of his
     request is not quietly dropped.
  9. **NEW 2026-08-07 — frequency.** Replaying the 10-day recorder for "(room lit) AND
     (PIR quiet ≥ 1770 s)" gives **11 distinct MT episodes and 17 CT episodes**, i.e. this
     rule will fire roughly 1–2× per day per room — about **20 flash-and-kill events a week
     across both toilets**. That is not a defect; it is what an ungated catch-all does.
     Close-out: Keith is told the number plainly, and either accepts it or reverses
     decision 3 (the ungating) — the lever is decision 3, NOT the 30-minute timing.

---

### REQ-HOUSE-021 — Both toilets run the same off-rule and the same derived timers (master rescaled to the common toilet) — [BUILT AND LIVE 2026-08-07]

- **Stated:** 2026-08-07, Keith, opening with a fault report — *"can you check why does my
  master toilet lights not turn off?"* — and then, on being shown the MT was working
  correctly at its configured 15 min: *"the lights are supposed to turn off 4 minutes
  after there is no action, when the override is not activated. Why does it not turn off
  after 4 minutes? and we supposed to have consistent automations for both toilets."*
- **The report was not a fault.** Diagnosis before any change: the MT off-rule was firing
  perfectly, at 15:00–15:01 after every PIR-clear edge, seven times in the 12 h to
  07:10 (18:56:30, 19:51:44, 20:26:27, 21:46:43, 22:22:54, 02:00:15, 04:20:48 local), all
  attributed in the logbook to `1785902400002`. Keith's "4 minutes" was the **common**
  toilet's number (REQ-CT-002). The master had never been on 4 min — it went 2/10 min →
  25 min (2026-08-01) → 15 min (2026-08-03, his own request). So this requirement is a
  **new decision**, not a bug fix, and it is recorded as one.
- **Decision:** Both toilets run **4 minutes**, and every timer derived from the room's
  timeout is rescaled so the master is a mirror of the common toilet. Keith chose "both at
  4 min" over "both at 15 min", a middle value, and leaving the asymmetry in place, and
  separately chose to rescale the derived timers rather than move the timeout alone.
- **What changed (master toilet only; the common toilet is the reference and is untouched):**

  | Setting | Was (MT) | Now (MT) | Matches CT |
  |---|---|---|---|
  | Off-rule timeout (`1785902400002`) | 15 min | **4 min** | yes |
  | `timer.mt_manual_override` cap | 1 h | **20 min** | yes |
  | `timer.mt_shower_hold` cap | 2 h | **45 min** | yes |
  | Override vacancy-cancel (`1786300000001`) | PIR-clear 15 min | **PIR-clear 4 min** | yes |
  | Shower-hold vacancy-cancel (`1786300000001`) | PIR-clear 30 min | **PIR-clear 12 min** | yes |
  | 30-min catch-all (`1786406400001`) | 30 min | 30 min (unchanged) | already matched |

  The timer caps live in `configuration.yaml`, not `automations.yaml`, and were rescaled
  there as well as in the `timer.start` calls — both were needed, since the helper default
  is what a restore falls back to.
  **PARTLY OVERTAKEN LATER THE SAME DAY (2026-08-07, REQ-HOUSE-023).** Of the six rows
  above, three no longer exist: `timer.mt_manual_override` was deleted, and so were both
  vacancy-cancel rows (`1786300000001` was deleted outright). What survives from this
  ruling, and is the current state of the house: **the off-rule is 4 min in both rooms, and
  the long-visit override cap is 45 min in both rooms.** The rescaling was not wasted work
  — 45 min is the cap Keith then chose to keep as a hard ceiling — but a reader must not
  take the deleted rows as live.
- **Why / trade-offs — the cost is real and was stated to Keith before he chose:**
  The 2026-08-05 seven-day counterfactual made **15 min the knee** for the master: the
  shortest timeout with ZERO wrongful offs. Below it, 12 min ≈ 1 wrongful off/week, 10 min
  ≈ 3/week, and below 8 min the rate climbs steeply. **4 min is far below that knee**, so
  the master will now go dark mid-visit on a seated or showering visit *routinely, not
  occasionally* — the same trade the common toilet has run since 2026-08-01, where ~half of
  visits go dark mid-visit and a wave relights them. Keith accepted this.
  **What makes it defensible now and did not on 2026-08-05:** the human-asserted LED latch
  (REQ-HOUSE-019) shipped 2026-08-06. A hand-pressed LED ON arms `timer.mt_shower_hold` and
  stands the whole off-rule down. REQ-MT-002's closure explicitly set "new evidence" as the
  bar for reopening and named the latch as the intended lever instead of the number; the
  latch existing is that new evidence. **It only protects a visit where the LED was actually
  pressed — an unpressed shower WILL go dark at 4 min.**
- **This REOPENS and SUPERSEDES the closure in REQ-MT-002.** That requirement recorded the
  MT timeout as CLOSED at 15 min on 2026-08-05 with "do not re-open it". It is reopened here
  by Keith directly, on the consistency argument plus the latch. REQ-CT-002's standing
  warning — *"The MT deliberately uses 15 min instead; do not copy this value there"* — is
  **retired**: the two off-rules are now deliberate twins, and a future change to one is a
  question about both.
- **Second-order effects checked, not assumed:**
  1. **The catch-all's "E7 race" rationale is now obsolete.** `1786406400001` starts its
     flash at PIR-clear 29:30 partly because `1786300000001` used to cancel the shower hold
     at PIR-clear 30:00, re-arming the off-rule's `/5` sweep inside a 4-second window. With
     the hold cancel moved to 12 min, that cancel now lands **17.5 minutes before** the flash
     begins, so the race cannot occur. 29:30 is kept — the other reason (warning precedes
     Keith's stated deadline rather than trailing it by 33 s) is unaffected. The CT catch-all
     already documented the same non-race for its own 12 min; both rooms now read alike.
  2. **The catch-all still has a job.** It went from double the off-rule to 7.5× it, but it
     was never a timeout — it is the backstop for cases where the off-rule *cannot run*: a P2
     stuck `unavailable` (which makes every `state: 'off' for:` test in both the off-rule and
     the vacancy cancel evaluate False, while the catch-all's `last_changed` arithmetic keeps
     counting), a hold surviving on MBR-doorway motion, or a light lit in a room the house
     believes is empty. Those are unchanged.
     **NARROWED 2026-08-09 → REQ-HOUSE-024.** The first of those three cases — the P2 stuck
     `unavailable` — is being taken away from the catch-all: Keith ruled that both 4-minute
     off-rules must count a silent sensor as vacant, so the exposure drops from ~30 min to
     4 min. The catch-all keeps the other two cases and is NOT a deletion candidate.
  3. **The shower-hold stand-down matters MORE at 4 min, not less.** 4 minutes of stillness
     is utterly ordinary mid-shower. The independent-`if` structure of `1786300000001` (never
     shared top-level conditions) is what stops the hold collapsing onto the off-rule's own
     window; the 3:1 ratio between the two cancels is preserved, now on the CT's 4/12 rather
     than the MT's former 15/30.
  4. **The hub-side Aqara rule is untouched** and still does ~69% of the master's actual
     off-switching, ~30 s off the hub's own occupancy edge. HA can neither see nor stop it.
     Shortening HA's timeout does not change that share; it only means HA's own rule now
     fires before the hub more often than it did.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1785902400002` | MT - Lights off after no motion **4 min** (renamed) | the timeout itself |
  | `1786025520001` | MT - Start override timer on manual off (day only) | `timer.start` duration 1 h → 20 min |
  | `1786300000001` | MT - Cancel override and shower-hold timers on vacancy | both vacancy windows 15/30 → 4/12 min |
  | `1786320000001` | MT - Shower hold latch (manual LED) | `timer.start` duration 2 h → 45 min |
  | `configuration.yaml` | `timer:` block | `mt_manual_override` 1 h → 20 min; `mt_shower_hold` 2 h → 45 min |

  Descriptions rewritten in the same change so no rule still argues for its old number, and
  the retired cross-references (`1785902400001`'s "MT uses 15 min instead", `1786320000003`'s
  "45 min, not the MT's 2 h", `1786320000004`'s "20 min, not the MT's 1 h",
  `1786406400002`'s E7 note) updated to say the divergence is gone.
- **Status:** Built and live 2026-08-07. `check_config` passed; `automation.reload` and
  `timer.reload` run; live read-back confirms all four toilet timers and all 13 toilet
  automations enabled with the new values. **(As at 2026-08-07 that is two timers and 12
  automations — REQ-HOUSE-023 deleted two timers and four rules, and added two, later the
  same day.)**
- **Explicitly NOT changed by this requirement — still live divergences between the rooms,
  each needing its own decision:**
  1. **The override starter's day gate.** MT `1786025520001` is 06:00–21:00; CT
     `1786320000004` is 06:00–23:00. The CT's 23:00 is documented as *this room's own night
     boundary* and a deliberate refusal to copy the MT's 21:00 — a copied 21:00 would have
     put the 2026-08-05 22:24:08 press that motivated the latch work outside the gate
     entirely. Note the MT on-rule's own night boundary is 23:00, so the MT gate's 21:00 may
     simply be stale. **Not touched: this is a behaviour choice, not a derived timer.**
  2. **The `conversation` arm in the ownership guard.** CT `1786320000004` rejects voice offs
     (6 of 8 spurious arms in the 10-day pull were Jarvis); MT `1786025520001` deliberately
     omits it so a voice off DOES arm the MT override. Recorded as intentional at the time.
  3. **`continue_on_error` on the off action.** MT `1785902400002` has it (reviewer fix D4);
     CT `1785902400001` does not, because **Keith dropped that fix separately** — see
     REQ-HOUSE-019 R1.9, which records `1785902400001` as back in scope for a different
     reason while leaving this one out. Worth revisiting given the CT downlights' measured
     83.9% / 71.0% unavailable rates, but it is Keith's call and was not part of this ruling.

  **All three of the above were closed the same day** — the first two by REQ-HOUSE-022 (both
  boundaries to 23:00, `conversation` arm added to both), the third by REQ-HOUSE-022 as well
  (`continue_on_error` added to `1785902400001`). The first two then became moot hours later
  when REQ-HOUSE-023 deleted the override starters and the on-rules' override gates outright.
  `continue_on_error` on the CT off-rule survives and is live.
- **Open questions:**
  1. **Does 4 min hold up in the master in practice? — STILL OPEN, and now harder to read.**
     The counterfactual predicts routine mid-visit darkness. Two things changed on
     2026-08-07 that will muddy the count: the long-visit override now LIGHTS the room when
     armed (so an armed visit will not appear as a wrongful off at all), and the ungated
     30-minute catch-all adds ~11 MT / ~17 CT flash-and-kill episodes per 10 days of its own
     (REQ-HOUSE-023). Close-out: re-run the wrongful-off count over the 7 days to
     2026-08-14, **separating off-rule offs from catch-all offs**, and put the number to
     Keith, so the decision is revisited on evidence rather than on irritation.
  2. ~~**Should the two divergences above (day gate, conversation arm) also be aligned?**~~
     **CLOSED 2026-08-07 → REQ-HOUSE-022.** Keith answered before being asked: "I need to
     emphasize the same implementation for all automations for both toilets, please do not
     let me repeat myself anymore." All three divergences were closed, plus a fourth
     (the missing CT relight rule) found by a full audit.

---

### REQ-HOUSE-022 — The two toilets run the SAME implementation, rule for rule — [BUILT AND LIVE 2026-08-07]

- **Stated:** 2026-08-07, Keith, after REQ-HOUSE-021 had aligned only the timeouts and the
  derived timers: *"I need to emphasize the same implementation for all automations for both
  toilets, please do not let me repeat myself anymore."* This is a **standing directive**,
  not a one-off change request. It is recorded here so no future change re-introduces a
  divergence and no future session asks him to re-decide it room by room.
- **Also asked, and answered without a config change ON THIS DAY — but ANSWERED WITH ONE a
  few hours later, see REQ-HOUSE-023:** *"What is the difference between the shower hold and
  override? if there is no difference, just simply and consolidate."*
  **They are opposites, and were NOT consolidated *in the sense of merging them*.** Keith's
  premise — "the point of the override is so that the user can indicate when they are going
  to shower, and after that indication, the lights will not go off" — describes the **shower
  hold**, not the override. Recorded here because the misconception is the natural reading of
  the name and will recur:

  | | `*_shower_hold` (REQ-HOUSE-019) | `*_manual_override` (REQ-HOUSE-012 / REQ-CT-003) |
  |---|---|---|
  | Armed by | a hand-pressed LED **ON** | any room light going **OFF** with no HA-visible cause |
  | Asserts | "I am here — **do not switch off**" | "I switched these off — **do not switch back on**" |
  | Suppresses | the **off**-rule, its `/5` sweep, and the away backstop | the **on**-rule (motion will not relight) |
  | Released by | hand LED off, PIR-clear 12 min, or the 45 min cap | PIR-clear 4 min, or the 20 min cap |

  Merging them would produce a single signal that simultaneously keeps lights on and keeps
  them off. **The feature Keith wants already existed and is the left-hand column**: press
  the LED on by hand and the off-rule stands down entirely.
  **WHAT ACTUALLY HAPPENED, 2026-08-07 (REQ-HOUSE-023):** shown that table, Keith took the
  third option nobody had offered — **delete the right-hand column.** The
  `*_manual_override` timers and their four automations were removed from both toilets, and
  the `*_shower_hold` latch became each room's single override, renamed "Long Visit
  Override". So the answer to his question stands (they were opposites, they were not
  merged) but the world it describes is half gone. **This table is now HISTORY.** Read
  REQ-HOUSE-023 for the one mechanism that remains. Its open question 1 below —
  discoverability — survives and matters more, not less.
- **What changed — a full audit of all seven rule pairs, not just the ones previously
  flagged.** Four divergences existed; all four are closed:

  | # | Divergence | Was | Now |
  |---|---|---|---|
  | 1 | On-rule night bypass of the override (`1781711024405` / `1781709066696`) | MT 21:00–06:00, CT 23:00–06:00 | **both 23:00–06:00** |
  | 2 | Override starter day gate (`1786025520001` / `1786320000004`) | MT 06:00–21:00, CT 06:00–23:00 | **both 06:00–23:00** |
  | 3 | Ownership guard `conversation` arm (`1786025520001`) | CT rejected voice offs, MT did not | **both reject voice offs**. **AND IT WAS NEARLY LOST AGAIN 2026-08-11:** the arm hatch added by `4c56e0b` is an `or` branch, so a hatch-admitted arm skipped the whole original guard **including this arm** — one Jarvis turn issuing `turn_off` then `turn_on` on a toilet LED would have armed a 45-minute override. Caught in review as R1 and closed by `ad16485`, which re-tests the conversation slot inside the hatch (REQ-HOUSE-025) |
  | 4 | `continue_on_error` on the off action (`1785902400001`) | MT had it, CT did not | **both have it** |
  | 5 | Relight-while-hold rule | MT only (`1786320000002`) | **CT mirror built as `1786320000006`** |

  **#1 and #2 are the same boundary and MUST move together** — the starter's day gate and the
  on-rule's night bypass are complementary. Split them and a window opens where the override
  can be armed but never bypassed. 23:00 was chosen over 21:00 because it is each room's own
  night boundary everywhere else (both on-rules gate the LED on `6 <= h < 23`, and both
  brightness ladders end their last daytime tier at 23), and because the CT's 23:00 is
  evidence-backed: a copied 21:00 would have put the 2026-08-05 22:24:08 press that motivated
  the whole latch design outside the gate entirely. The MT's 21:00 appears to have been stale.
  **#3** follows the CT's measured evidence — 6 of the 8 spurious CT arms in the 10-day pull
  were Jarvis. A voice "turn the toilet lights off" is not a wall press and should not
  suppress motion relighting for 20 min.
  **#4** reverses Keith's earlier separate decision to drop it, under this standing directive.
  It is also the safer direction on its own merits given the CT downlights' measured 83.9% /
  71.0% unavailable rates — one unavailable light must not abort the rest of the sweep.
  **#5** retires the design's "No CT equivalent" note. The original objection was that the CT's
  radio unreliability made a relight "more likely to fight a dead radio than a ghost".
  **That objection does not survive inspection:** a Matter node dropping off goes
  `on → unavailable` and a recovering one goes `unavailable → off`; the trigger requires
  `from: 'on' to: 'off'` explicitly, so **neither edge of a radio dropout can fire it** — the
  same `from:` that both latch rules already document as load-bearing for this exact reason.
  The other half of the objection (the CT has no hub-side Aqara rule) is still true and simply
  means the CT rule will fire rarely, which is what a backstop does.
- **Verification:** a normalised structural diff of all seven pairs — descriptions stripped,
  `mt_`→`ct_` renamed, and the master's third downlight removed so the comparison is about
  implementation rather than bulb count — reports **IDENTICAL for all seven**. Live after
  reload: 7 MT rules and 7 CT rules, every one paired and `on`. The `conversation` guard was
  confirmed to resolve against real entities (`conversation.home_assistant`,
  `conversation.google_ai_conversation`) rather than silently evaluating False.
- **Delivered by:**

  | id | alias | change |
  |---|---|---|
  | `1781711024405` | MT - Lights on when dark + motion | night bypass 21:00 → 23:00 — **then the whole override gate, night bypass included, was DELETED hours later by REQ-HOUSE-023** |
  | `1786025520001` | MT - Start override timer on manual off (day only) | day gate 21:00 → 23:00; `conversation` arm added — **then the rule itself was DELETED by REQ-HOUSE-023** |
  | `1785902400001` | CT - Lights off after no motion 4 min | gained `continue_on_error: true` — **survives, live** |
  | `1786320000006` | **CT - Relight downlights while long visit override active** (re-aliased later the same day) | **NEW** — exact mirror of `1786320000002`; **survives, live**, though as at 2026-08-07 neither relight rule has ever fired (`last_triggered: None` on both) |

- **Status:** **Active as a standing directive** — and it is the directive, not the four
  edits, that is the requirement. Built and live 2026-08-07: `check_config` passed,
  `automation.reload` run, live read-back confirmed 7/7 paired rules enabled. **Two of the
  four edits were then overtaken the same day by REQ-HOUSE-023**, which deleted the override
  starters and the on-rules' override gates. The directive itself was honoured by that
  change and by every part of it: the two rooms went from 7 rules each to **6 rules each,
  and the 2026-08-07 build is implementation-identical in both**, bulb count aside.
- **The ONE remaining asymmetry, and it is physical, not an implementation choice:**
  `1786190000001` (House - Away ghost light escalation) cuts wall gangs for MT / MBR /
  corridor downlights and has no CT branch. It can only act on a **proven** gang mapping
  (`light.mt_down_2 → light.mt_down_main_power`, `light.mt_down_3 → light.mt_down_shower_power`,
  and the two MBR pairs). **No CT gang mapping exists**, and cutting an unmapped or wrong gang
  orphans the room's Thread-routed P2 and silently kills its motion lighting. This cannot be
  mirrored by editing YAML — it needs a physical walkaround to prove which gang feeds each CT
  downlight. Recorded as blocked-on-hardware, not as a deferred choice.
- **Open questions:**
  1. **Does Keith know the long-visit override exists and how to arm it? — STILL OPEN, and
     partly answered by his own spec.** He described its exact behaviour while naming the
     other mechanism, which suggested the feature was not discoverable. On 2026-08-07 he
     then wrote the arming gesture into his own requirement — *"we use the human manually
     triggering the dumb LED light ON as an indication that the user wants to override the
     baseline automation"* — so he clearly knows the gesture now. **What was NOT closed was
     whether it is usable in daylight:** because HA keeps switching the LED on during short
     visits (his decision 5), arming a long visit by day is a TWO-press gesture, off then
     on, since his first press is a release that darkens the room. He chose that knowingly.
     **CLOSED YES, 2026-08-11 (REQ-HOUSE-025).** Keith restated the requirement unprompted
     and specified the gesture himself, both cases: *"if the LED is on, the user will off it,
     then on it to trigger the override. If the LED is off due to the timing, the user just
     need to trigger it on."* He knows it, uses it, and does not want HA to stop driving the
     LED. **Consequence for anyone diagnosing a failure: "he probably only pressed once" is no
     longer an available explanation** — and there IS a live failure to diagnose, the
     master-toilet arm defect of 2026-08-11 (REQ-HOUSE-025 open question 1), which is a
     separate, mechanical problem and not a discoverability one.
  2. **The CT gang walkaround** (above) — needed before the ghost escalation can cover the
     CT. **STILL OPEN, unchanged.**
  3. **What is "CT_Down_3"? — STILL OPEN, carried forward, unanswered by Keith.** He has
     referred to a third common-toilet downlight. HA has only `light.ct_down_1` and
     `light.ct_down_2` bridged. If a third physical fixture exists it is invisible to all
     six of the CT's rules — it would not be lit by motion, not flashed as a warning, not
     switched off by the 4-minute rule, the catch-all, the latch's release or the away
     backstop. Close-out: Keith says whether a third CT downlight physically exists and, if
     so, it is bridged and wired in like `light.mt_down_1` was (REQ-MT-003).

---

### REQ-HOUSE-023 — Both toilets have exactly TWO scenarios and ONE override: short visit, long visit — [BUILT AND LIVE 2026-08-07]

- **Stated:** 2026-08-07, Keith, near-verbatim: *"There are only 2 scenarios, short toilet
  visits and long toilet visits. Both of which, lights will be triggered when the brightness
  is less than 50 lux. SHORT VISIT (baseline) — lux low, movement detected, lights on. No
  movement for 4 minutes, lights off. LONG VISIT (exceptional) — to accommodate longer
  visits and to not let the lights switch off even when there is no movement within 4
  minutes (sitting on the toilet bowl, unable to detect movement in the shower etc), we use
  the human manually triggering the dumb LED light ON as an indication that the user wants
  to override the baseline automation. That should trigger the lights on, EVEN IF THE LUX IS
  MORE THAN 50 (maybe the user wants a brighter room). The lights remain on unless there is
  no movement detected within 30 minutes since the override is triggered. On no movement —
  turn the override off, flash 3 times to warn occupants, then turn off the lights in 30
  seconds. For a normal scenario, assuming there were movements detected within the 30
  seconds, let the user trigger the override off manually by switching the LED switch off
  physically. That indicates to the system to turn all the lights in the room off."*
- **Also stated, and it is what set this off:** *"What is the difference between the shower
  hold and override? if there is no difference, just simply and consolidate."* The answer —
  they were exact opposites, one keeping lights on and one keeping them off — is recorded in
  full in REQ-HOUSE-022 and is **not repeated here**. What matters is what he did with that
  answer: rather than merge them, he **deleted one**. The anti-relight override is gone from
  both toilets and the LED latch is now each room's single override.
- **Behaviour:** A toilet does one of two things and nothing else. **Normally** you walk in,
  the room is dark, the lights come on, and four minutes after the last movement they go off
  again. **If you want a long visit** — a shower, a sit-down, anything where you will stop
  moving — you press the wall LED switch on by hand. The room lights up straight away, at
  full ordinary brightness for the time of day, **even in broad daylight**, and it stays lit.
  It stays lit until one of three things happens: you press the LED off yourself, in which
  case every light in the room goes off immediately; or half an hour passes with no movement
  at all, in which case the lights flash three times as a warning, wait half a minute, and
  then go off; or three quarters of an hour passes since you pressed the switch, at which
  point you get exactly the same three flashes and half-minute warning. During the flashes
  and the half minute you can call it off by moving, or by pressing the LED off and straight
  back on again — and it is off-then-on, two presses, because the LED is already on.
  What must NOT happen:
  - **There is no second override, and no rule anywhere now suppresses a turn-ON.**
    Switching a toilet's lights off by hand no longer stops motion relighting them. That is
    a deliberate regression, chosen — see Why, decision 2.
  - **The warning flash must never read as a hand press.** Where a downlight is lit the
    flash is a brightness dip, not an off/on, and the light never reports itself as off; the
    room's own rules therefore cannot see it at all.
    **CORRECTED 2026-08-11 (REQ-HOUSE-025, `4c56e0b`) — that is true of the BRIGHTNESS-DIP
    branch only, and as written it overstated the case.** Both release/catch-all rules also
    carry an **LED on/off fallback branch** (`turn_off` / 600 ms / `turn_on`, ×3) and a
    terminal `turn_off` that includes the LED — **six LED edges, every one of them a trigger
    match for that room's latch**, three arm-shaped and three release-shaped. **In the common
    toilet that fallback is the NORMAL branch**, because its downlights are usually
    unavailable. They have always been rejected by the latch's ownership tests, and since
    `4c56e0b` the latch's new arm hatch **also excludes the catch-all by id** for precisely
    this reason. The requirement — a flash must never arm or release anything — still holds;
    what was wrong was the claim that it holds *by construction* everywhere.
  - **A hard-cap expiry must never be silent.** It gets the identical flash and grace as a
    quiet timeout, never a quiet drop back to the four-minute rule.
  - **The house's own lights-off must never masquerade as a person's.** The rule that
    darkens the room does trigger the latch, and is rejected on ownership — verified live.
  - **No mode gate belongs on any of this.** Guest Mode and Movie Mode are living-room-only
    (REQ-HOUSE-014).
  - **No power gang is cut, and no `power_on_behaviour` is rewritten** (REQ-HOUSE-010) —
    cutting a gang orphans the room's Thread-routed motion sensor and kills its lighting
    silently.
  - **Both rooms are identical**, bulb count aside — REQ-HOUSE-022 is a standing directive.
- **Why / trade-offs — SIX BINDING DECISIONS, each put to Keith explicitly and each chosen
  with its cost stated:**
  1. **The 45-minute hard cap is KEPT**, to defeat a stuck-on motion sensor. **Cost he
     accepted:** 45 minutes is shorter than a long bath, so a genuinely long visit can still
     lose its override. Without the cap, a sensor stuck reading "occupied" would hold a room
     lit indefinitely, because the override stands the four-minute rule, its five-minute
     sweep and the away backstop all down.
  2. **The anti-relight `manual_override` mechanism is DELETED ENTIRELY** — one override per
     room, not two. **Cost he accepted, and it is the largest one here:** switching the
     lights off by hand on a short visit now lets your own exit movement switch them back
     on. That is precisely what REQ-HOUSE-012 and REQ-CT-003 existed to stop, and the common
     toilet's own measured record for that mechanism was **7 saves to 3 hurts** — i.e. it
     was doing more good than harm in that room when it was deleted. He chose simplicity
     over that margin.
  3. **The 30-minute warn-and-kill stays UNGATED** — it fires with no override active at
     all. **Reason given at the time:** the four-minute rule tested `state: 'off' for:`,
     which returns False on an `unavailable` motion sensor and therefore *silently cannot
     fire* in exactly the failure the catch-all exists for. **Cost:** frequency — see the
     open questions; this is roughly 20 flash-and-kill events a week across the two toilets.
     **THAT REASON IS NOW FALSE — REQ-HOUSE-024 shipped 2026-08-09 (`b887e79`).** Both
     four-minute rules now treat an `unavailable` sensor as vacant, so the hole is closed and
     **the catch-all's dead-PIR branch is unreachable whenever the override is idle** — the
     four-minute rule gets there first. It is reachable only while an override is active, and
     there it is the 30-minute quiet path or the 45-minute cap doing the work, not the
     dead-PIR argument. **The decision to leave the catch-all ungated still stands on its
     other grounds** — a room lit while the house believes it empty, and an override running
     its course — and Keith has not been asked to revisit it. But **no reader may take "the
     four-minute rule cannot fire on a dead sensor" as a current fact.** The two release
     rules' `description:` blocks said it in two places each; all four were corrected in
     config by `91b2c57` on 2026-08-10 (descriptions only, no logic changed), which also
     records that the four-minute rule now reaches the dead-sensor case **26 minutes sooner**
     than the catch-all does.
  4. **A cap expiry gets the same flash and 30-second grace as a quiet timeout**, never a
     silent fallback to the four-minute rule.
  5. **Home Assistant KEEPS turning the LED on during short visits.** He was shown that this
     makes the daytime arm gesture **two presses** — the LED is a toggle and HA has already
     lit it, so his first press is a release that darkens the room — and chose it anyway
     over having HA stop driving the LED. **Cost:** the arming gesture is not one press by
     day. What keeps it cheap is the latch's re-arm guard: if the LED is back on at the
     8-second mark the release aborts outright, so the press-off costs about a one-second
     LED blink.
     **CONFIRMED BY KEITH 2026-08-11 (REQ-HOUSE-025), and this changes how failures must be
     diagnosed.** He restated the requirement in full and specified the two-press arm himself
     — *"if the LED is on, the user will off it, then on it to trigger the override"* — as the
     intended user action, not as a complaint. The decision stands, the cost is accepted
     knowingly and with four days' use behind it, and **the two-press gesture is no longer a
     candidate explanation for an "it did not arm" report.** Note that there IS such a report
     open: the master-toilet arm failed three times on 2026-08-11 (REQ-HOUSE-025 open
     question 1), cause unknown.
  6. **A voice or whole-room off cancels the override** — a new sixth rule per room. The
     latch's own release branch cannot serve this, because its ownership guards exist
     precisely to reject voice, script and sweep offs and must keep doing so. Without this
     rule, "Jarvis, turn the toilet lights off" during a long visit would leave the override
     armed over a dark room for up to 45 minutes, with the off-rule and the away backstop
     stood down the whole time.
- **What shipped — seven rules per room down to six, both rooms identical:**

  | MT id | CT id | role |
  |---|---|---|
  | `1781711024405` | `1781709066696` | on-rule: lux < 50 + motion. Gained a **fourth arm on the lux gate** so an active override bypasses it entirely; the **whole override gate was deleted** |
  | `1785902400002` | `1785902400001` | off after 4 min — **logic byte-for-byte unchanged**; this is Keith's "short visit" |
  | `1786320000001` | `1786320000003` | the override latch (**renamed** "Long visit override latch"). Arming now runs `timer.start` and **then** lights the downlights on the hour's ladder regardless of lux — that order is load-bearing |
  | `1786320000002` | `1786320000006` | relight while the override is active (**renamed**) |
  | `1786406400001` | `1786406400002` | release + catch-all (**renamed**). Gained a `timer.finished` EVENT trigger for the cap, a `cap_run` flag, `grace_from`/`led_from`/`led_flash` variables, `mode: queued max: 2`, and the F8 quiet-clock re-assert guard |
  | `1786500000001` | `1786500000002` | **NEW** — cancel the override when the room goes dark (decision 6) |

- **Delivered by:** commits `a2c6152` (the change), `bc17e2e` (six review fixes), `8a2ffe7`
  (one further fix). Every row verified against `automations.yaml` / `configuration.yaml` /
  `scripts.yaml` and read back live on 2026-08-07.

  | id / entity | alias | role |
  |---|---|---|
  | `1781711024405` | MT - Lights on when dark + motion | on-rule; override gate removed, long-visit lux bypass added |
  | `1781709066696` | CT - Lights on when dark + motion | the same, mirrored |
  | `1785902400002` | MT - Lights off after no motion 4 min | the short visit; stands down while the override is active |
  | `1785902400001` | CT - Lights off after no motion 4 min | the same, mirrored |
  | `1786320000001` | MT - Long visit override latch (manual LED) | arms the long visit AND lights the room; a solo hand LED-off releases it and darkens the room |
  | `1786320000003` | CT - Long visit override latch (manual LED) | the same, mirrored |
  | `1786320000002` | MT - Relight downlights while long visit override active | puts back a downlight extinguished with no HA-visible cause during a long visit. **Has never fired** |
  | `1786320000006` | CT - Relight downlights while long visit override active | the same, mirrored. **Has never fired** |
  | `1786406400001` | MT - Long visit release and catch-all (no motion 30 min / override cap) | the release and the catch-all in one body (REQ-HOUSE-020) |
  | `1786406400002` | CT - Long visit release and catch-all (no motion 30 min / override cap) | the same, mirrored |
  | `1786500000001` | MT - Cancel long visit override when the room goes dark | decision 6. Commands NO lights, only a timer, so it cannot fight anything or re-enter |
  | `1786500000002` | CT - Cancel long visit override when the room goes dark | the same, mirrored |
  | `timer.mt_shower_hold` | **MT Long Visit Override** | 45 min hard cap, `restore: true`. **Object id deliberately FROZEN** at `*_shower_hold` — renaming would mint a new entity_id and orphan the restore records for no behavioural gain. Only the friendly name changed |
  | `timer.ct_shower_hold` | **CT Long Visit Override** | the same, mirrored |
  | `script.leaving_home` | Leaving Home | now cancels two toilet timers, not four. **Had to be edited FIRST** — see below |
  | `script.coming_home` | Coming Home | the same |

  **The scripts had to be edited before anything was deleted, and this is worth recording.**
  Both cancelled all four timers in a single `timer.cancel` step with **no
  `continue_on_error`**, and in `leaving_home` that is **step 2 of 6**. A stale reference to
  a deleted timer would have aborted the departure script before it switched off a single
  light or armed `input_boolean.house_away` — i.e. leaving the house would have silently
  stopped working. The ordering was deliberate, not lucky.

  **Fate of what was removed:**

  | id / entity | last alias | fate |
  |---|---|---|
  | `1786025520001` | MT - Start override timer on manual off (day only) | **DELETED** |
  | `1786320000004` | CT - Start override timer on manual off (day only) | **DELETED** |
  | `1786300000001` | MT - Cancel override and shower-hold timers on vacancy | **DELETED** — both halves. The override half had nothing left to cancel; the long-visit half was removed on purpose, the catch-all's warn-and-kill replacing a silent vacancy release |
  | `1786320000005` | CT - Cancel override and shower-hold timers on vacancy | **DELETED**, same |
  | `timer.mt_manual_override` | MT Manual Override | **DELETED** from `configuration.yaml` |
  | `timer.ct_manual_override` | CT Manual Override | **DELETED** from `configuration.yaml` |

- **Review history — three rounds, each finding a real defect in code that looked correct.
  This is recorded because it is the interesting part, and because two of the three defects
  were introduced by the fix for the round before.**
  - **F1 (critical — from the ARCHITECT's own design, shipped in `a2c6152`, reverted in
    `bc17e2e`).** The latch's solo-press guard was rewritten to filter the downlights to
    those reading `off` or `unavailable`. With every downlight `on` the filter yields an
    empty sequence, `[] | max | default(0)` is `0`, and `0 < led_ts - 8` is **always True**
    — the guard became a no-op that always passes. It is reachable: the relight rule puts
    downlights back 5 s after a group off, which is 3 s **inside** the latch's 8 s settle,
    so at the 8 s mark all downlights are `on` and the filter empties. **Consequence:**
    mid-shower, a hub-side group off would black out the room and cancel the override, and
    the occupant could not recover by waving because the sensor is a PIR and cannot see a
    still person. The triggering pattern occurred **~13 times in the 10-day recorder pull**.
    The unfiltered `max()` was restored, with its accepted cost (an arm followed by a
    genuine departure press inside 8 s is blocked, and the room stays lit until the release
    rule gets it — the right way round: *a wrong arm costs a delayed off, a wrong release
    costs a dark occupied toilet*).
  - **F2–F7 (in `bc17e2e`).** The new dark-cancel rule treated `unavailable` as dark on a
    radio glitch — fixed with `from: 'on'` on the LED trigger leg, and its delay raised
    5 s → 10 s so a slow flash cannot outlast it. `grace_from` was being captured **after**
    the flash, throwing away a fifth of the occupant's chance to object. `mode: single`
    could swallow a cap expiry. A doc-wording error. A 2-second window in which the terminal
    cancel could erase a **fresh** override the occupant had just armed — the cancel is now
    gated on the timer not having moved. Two stale registry orphans cleaned up.
  - **F8 (medium — introduced BY the F4 fix, in `8a2ffe7`).** `mode: queued` stops a cap
    expiry being swallowed, but it equally stops a redundant *quiet* trigger being swallowed
    — and a queued run does **not** re-evaluate its conditions. With a dead motion sensor,
    an occupant who had successfully aborted a warning would be darkened ~35 s later by the
    queued second run, with the override he had just armed erased. **A `/5` tick lands
    inside a ~34 s run about 11% of the time.** Fixed with a quiet-clock re-assert guard at
    the top of `actions:`, exempting cap runs.
  - **A refused instruction, recorded because the refusal was correct.** On F3 the developer
    **declined a literal instruction from the orchestrator** to hoist `grace_from` above the
    flash. A bare hoist would have **permanently disabled the common toilet's warning path**:
    the CT's LED-flash branch (its normal branch, because its downlights are usually
    unavailable) leaves the LED on about 0.8 s before the wait starts, so the rule would have
    aborted on its own warning, forever. The developer split the variable instead —
    `grace_from` before the flash for movement, `led_from` after it for LED presses on a
    flash run. **The reviewer independently reached the same diagnosis.**
- **Verification — be precise about what is and is not proven.**
  **PROVEN LIVE** (orchestrator-run, both rooms, 2026-08-07):
  - A hand LED press at high lux arms the override to 45:00 **and** lights the downlights at
    the exact hour ladder: MT at lux 342.9, CT at lux 571.0, both to brightness 178 / 4000 K
    (70% of 255 at hour 11). `timer.start` landed **1.4 ms before** the `turn_on`, confirming
    the required ordering.
  - The three-flash warning: brightness dips 178 → 3 → 178, three times, in both rooms — and
    crucially **the state string never read `off`.** The tester confirmed from the state
    machine that **no state row exists between `on` and `off`**, so the dip cannot reach the
    away ghost escalation, the relight rule, the latch's solo test or the dark-cancel rule.
    **Scope correction, 2026-08-11 (REQ-HOUSE-025):** this was proven for the **dip** branch,
    which is what ran in that exercise. The rules' **LED on/off fallback** branch — the CT's
    normal path — produces six real LED edges that ARE trigger matches, and is held off by
    ownership tests plus, now, the arm hatch's explicit exclusion. Do not quote the sentence
    above as covering the whole rule.
  - Cap expiry → flash → 30 s grace → all lights off, in both rooms, with `timer.cancel`
    strictly before `light.turn_off`.
  - The release rule's own `turn_off` **did** trigger the latch and was **correctly rejected
    on `parent_id`** — proving the rule's own off cannot masquerade as a hand press.
  - Both rooms were restored to their exact starting state afterwards.
  - **R0 — THE QUEUE RACE. PASSED**, master toilet, 2026-08-07 04:01Z. This is the proof
    that Keith's decision 4 actually holds: **a cap expiry is delivered even when a run is
    already in flight, rather than being swallowed.** Set-up: the motion sensor genuinely
    quiet 1890 s and the timer idle; all three downlights lit at 80% / 4500 K with
    `light.mt_led` deliberately left OFF, so `lit_downs` was non-empty and the brightness-dip
    branch ran; `automation.trigger` on `1786406400001` with `skip_condition: true`; then
    `timer.start` on `timer.mt_shower_hold` for 20 s at t+6 s, so the cap would expire while
    run 1 sat in its 30 s grace. Three traces from `trace/get`:

    | time | trigger | `cap_run` | stopped at |
    |---|---|---|---|
    | 04:00:00.124 | time pattern | `None` | `condition/1/conditions/3` — the `/5` sweep, room dark, correct |
    | 04:01:32.995 | `None` | `False` | `action/11/then/0` — run 1, the quiet run |
    | 04:01:58.002 | event `timer.finished` | `True` | `action/3/default/0` — **run 2, the CAP run, queued** |

    All three pass criteria met: a second run exists; its trigger is the `timer.finished`
    event; and `cap_run` is `True` on the dequeued run. `mode: queued, max: 2` therefore
    genuinely delivers the cap. Run 2 stopping at the `choose`'s `default` is **correct and
    was predicted by ha-reviewer** — run 1 had already darkened the room, so `lit_downs` was
    empty and `led_flash` false: no double flash, no re-cancel, no misfire. MT restored to
    all-off, timer idle.
  - **TEST-HARNESS CAVEAT, recorded so nobody reads it as a defect.** R0's FIRST attempt
    appeared to fail with "cap swallowed". It was an artifact of the harness:
    **`automation.trigger` over REST BLOCKS until the automation run completes**, and this
    rule takes ~34 s (4.2 s flash + 30 s grace), so a 20 s HTTP timeout killed the client
    mid-run and the error path restored the room before any trace could be read. The service
    call had in fact been delivered and the run did execute (trace at 04:00:14.929).
    **Every runbook in the ha-tester report uses `automation.trigger` and will hit this.**
    Fire it off-thread or allow a >60 s timeout, and **never read a client-side timeout as a
    rule failure.**

  **A CORRECTION THE REGISTER MUST CARRY.** The orchestrator initially reported that test
  T12 — stuck-sensor suppression on a cap run — had PASSED, claiming the motion sensor read
  `on` throughout. **The recorder disproved it:** the sensor went `off` **14.7 s before** the
  cap fired, and the trace shows the sensor was never consulted at all, because `cap_run`
  short-circuits it. **T12 therefore remains UNPROVEN**, and R0 does NOT cover it: R0 proves
  the cap is *delivered* through a queue, not that the PIR vote is *disabled* on a cap run.
  Those are the two separate jobs `cap_run` exists to do, and only the first is proven.
- **Status:** **Active — built and live 2026-08-07** (commits `a2c6152`, `bc17e2e`,
  `8a2ffe7`). `check_config` passed, automations and timers reloaded, and a live sweep on
  2026-08-07 confirms **26 automations, all enabled**, 12 of them the toilets', and both
  surviving timers live and `idle` with their new friendly names.
- **Open questions — all genuinely open, none rhetorical:**
  1. **T12 (stuck-sensor suppression on a cap run) is UNPROVEN — STILL OPEN.** The 45-minute
     cap exists to defeat a motion sensor stuck reading `on`, and `cap_run` is what stops
     that stuck sensor renewing its own suppression forever. **Nothing has yet exercised
     that.** It needs a person in the toilet holding the PIR `on` while the cap lands.
     Close-out: that run is performed and recorded here. **R0 does not close this** — see
     item 2.
  2. ~~**R0, the queue-race proof, was in flight at the time of writing.**~~ **CLOSED
     2026-08-07 — R0 PASSED**, evidence and traces recorded under Verification above. It
     proves `mode: queued, max: 2` delivers a cap expiry that lands while another run is in
     flight, which is what decision 4 rests on. **It proves only that half:** the other job
     of `cap_run`, disabling the PIR vote on a cap run, is item 1 and remains open. Note also
     that R0's run 1 was a `skip_condition: true` trigger, not a genuine quiet entry, so R0
     does not close item 6 either.
  3. **The master toilet has essentially NO organic evidence under the shipped code** —
     zero motion events between the reload and the simulated visit. Every MT conclusion
     rests on one simulated arm plus static and template analysis. Close-out: a week of real
     MT traffic is reviewed.
  4. **`script.leaving_home` / `script.coming_home` have not actually run since the change.**
     Static analysis passes and a direct `timer.cancel` on both surviving timers succeeded as
     a proxy, but one deliberate run is warranted given that a failure here breaks leaving
     the house. Close-out: Keith or the orchestrator runs each once and the result is noted.
  5. **T19 is entirely open: what happens if the 45-minute cap expires while Home Assistant
     is DOWN?** No historical restart has ever spanned an active override, and it is unknown
     whether `timer.finished` is replayed on startup. **If it is not, the room drops back to
     the four-minute rule with no warning — the exact silent fallback decision 4 forbids.**
     Close-out: establish the behaviour; if the event is not replayed, a startup
     reconciliation rule is needed.
  6. **The 30-minute QUIET path has never executed end to end — STILL OPEN.** All warning
     evidence still comes from cap-triggered runs, which differ from quiet runs in three live
     ways. **R0 does not close this:** its run 1 was fired by `automation.trigger` with
     `skip_condition: true`, i.e. the rule's own quiet entry conditions were bypassed rather
     than satisfied. Close-out: one genuine quiet-path run observed end to end.
  7. **Both relight rules have NEVER fired** (`last_triggered: None` on both, 2026-08-07).
     They are the answer to the hub-side Aqara rule that does ~69% of the master toilet's
     off-switching, so their never having fired is unexplained rather than reassuring.
     Close-out: either an occurrence is observed, or the reason they cannot fire is found.
  8. **FREQUENCY — Keith should be told this plainly, and it is not a defect.** Replaying
     the 10-day recorder for "(room lit) AND (motion sensor quiet ≥ 1770 s)" gives **11
     distinct MT episodes and 17 CT episodes**. So the ungated catch-all — his decision 3 —
     will fire roughly **1–2× per day per room, about 20 flash-and-kill events per week
     across both toilets.** That is what he asked for, but the word "catch-all" undersells
     it. **If he finds it intrusive, the lever is decision 3 (the ungating), NOT the
     timings.** Close-out: the number is put to him and he either accepts it or gates the
     rule on an active override.
  9. **Carried forward, still unanswered by Keith: what is "CT_Down_3"?** He has mentioned a
     third common-toilet downlight; HA has only `light.ct_down_1` and `light.ct_down_2`
     bridged. **If a third physical fixture exists it is invisible to all six of the common
     toilet's rules** — never lit, never flashed, never switched off. Close-out: Keith
     confirms whether it exists, and if so it is bridged and wired in as `light.mt_down_1`
     was (REQ-MT-003). Also carried forward: **does 4 minutes hold up in the master in
     practice** (REQ-HOUSE-021 open question 1) and **the CT gang walkaround**
     (REQ-HOUSE-022 open question 2).

---

### REQ-HOUSE-024 — A motion sensor that has stopped reporting counts as an empty room, on the same 4-minute clock (both toilets)

- **Stated:** 2026-08-09, Keith, verbatim and in full: *"make unavailable count as vacant
  in both toilets"*. Said after being shown the evidence below and after being given three
  options; the option he picked is recorded under Why, decision 1.
- **Behaviour:** When a toilet's motion sensor stops reporting altogether, the house
  treats that room as empty instead of freezing: the lights still go out about four minutes
  later, exactly as if the sensor had simply said "nobody here". A sensor that has gone
  silent is never read as somebody being present.
  **The four minutes are counted from the moment the sensor went silent, not from your last
  movement** — so in the worst case a room can stay lit for about eight minutes after the
  sensor dies, and about nine minutes after the last real movement in it. That is deliberate
  and Keith has agreed it. On a healthy sensor the wait from your last movement is **five
  minutes**, not four — four minutes of rule plus the sensor's own one-minute hold.
  **A limit of that grace, measured and recorded 2026-08-10 rather than assumed:** the
  "a real occupant gets a fresh four minutes after a failure" promise only holds for the
  first four minutes of an outage. Once the sensor has been silent for longer than four
  minutes the room is permanently judged empty, so **anything that comes on after that is
  switched off by the next five-minute sweep, with a grace approaching zero**. Over the CT's
  1627.5 unavailable-minutes in the week to 2026-08-09 that "fresh four minutes" regime
  covered **28.0 minutes — 1.7% of outage time**. In practice this is desirable: what comes
  on during an outage is usually a ghost relight (a downlight rejoining the network already
  lit), and a person who lights the room by hand is protected by the long-visit override,
  which arms about 3 ms after the press.
  In implementation terms this means both 4-minute off-rules — MT `1785902400002` and
  CT `1785902400001` — treat `unavailable` and `unknown` on
  `binary_sensor.mt_p2_occupancy` / `binary_sensor.ct_p2_occupancy` identically to `off`,
  on the same `00:04:00` clock, with no separate longer "blind" timeout.
  **What must NOT happen:**
  - **No second, longer clock.** Keith was offered a 10-minute and a 15-minute blind
    timeout and refused both. One number, 4 minutes, whatever the sensor is doing.
  - **The room must still stand down completely while a long-visit override is active**
    (REQ-HOUSE-023). A dead sensor must not become a way to darken a room somebody
    deliberately held lit — this is the single most important guard in the change,
    because during an outage the override is the *only* thing keeping a long visit lit.
  - **The "is any light in this room actually on?" arm stays.** The rule must never fire
    over an already-dark room, and a silent sensor must not turn the `/5` sweep into a
    rule that commands lights off every five minutes for no reason.
  - **A silent sensor must never light a room.** Nothing in this change touches the
    on-rules (`1781711024405` / `1781709066696`); `unavailable` is vacancy, never motion.
  - **The 30-minute catch-all is not touched** (`1786406400001` / `1786406400002`). It
    keeps its own `last_changed` arithmetic and its fail-closed `s is not none` arm.
  - **No missing-entity foot-gun.** If the sensor entity is absent entirely (not merely
    unavailable) there is no time reference at all, and a naive template would evaluate
    True on every `/5` tick and strip the room of its 4-minute grace. The rule must fail
    CLOSED there, the way the catch-all already does.
  - **Both rooms or neither** — REQ-HOUSE-022 is a standing directive; the two off-rules
    must still diff IDENTICAL afterwards.
  - **No mode gate, no gang cut, no `power_on_behaviour` change** (REQ-HOUSE-010,
    REQ-HOUSE-014) — unchanged from every other toilet rule.
- **The problem that prompted it — CORRECTED 2026-08-10 after the original evidence was
  re-measured against the recorder, then corrected a second time the same day when the first
  correction over-swung. Every point below was rewritten; what was withdrawn is spelled out
  so nobody re-derives it.** The requirement itself is unchanged and still worth having — it
  is free, reload-proof and closes a genuine hole — but it must not be remembered as a fix
  for 27 hours of failure, nor dismissed as a change that never mattered.
  1. **The rule was structurally dead during an outage, and silently so.** Both off-rules
     gated on `condition: state ... state: 'off' for: '00:04:00'`. That condition evaluates
     **False** on an `unavailable` sensor — not "unknown", not "wait", but False — so for
     the whole duration of any sensor outage the room simply had no 4-minute rule. Nothing
     logged an error; the lights just stayed on. **This point stands and is the reason the
     change shipped.**
  2. **The sensor outages are real and they are one room's — but this is a
     SENSOR-RELIABILITY fact, not the size of this hole.**
     `binary_sensor.ct_p2_occupancy` was unavailable for **27.1 h of the 168 h to
     2026-08-09 23:00 local — 16.146% of the week** (re-measured 2026-08-10 from the
     recorder; the figure reproduces exactly), in 8 windows: 2026-08-04 00:11 (132.0 min),
     02:37 (29.4), 03:20 (14.5), 07:14 (6.1), 07:38 (**722.0**); 2026-08-07 23:23
     (0.53 **seconds**); 2026-08-09 08:01 (108.6), 10:15 (**614.9**).
     `binary_sensor.mt_p2_occupancy` measured **0.0% to one decimal place** over the same
     week — **not zero**: it had one 0.556-second window at the 2026-08-07 23:23 house-wide
     restart. Harmless (far under 240 s, it can never fire the rule), but the register
     should not say 0.0% flatly.
  3. **THE ACTUAL SIZE OF THE HOLE IS 12.3 MINUTES, NOT 27 HOURS — the original headline
     overstated it by roughly 130×, and the correction is Keith's own.** The condition that
     matters is not "sensor dead"; it is **sensor dead AND a light in that room actually on
     AND the long-visit override idle**. Replayed over the same 7-day window that gives
     16.1%, that intersection is **12.3 minutes, all of it in the common toilet, in exactly
     two windows** — 2026-08-04 **07:14:50–07:21:00** and **07:45:30–07:51:40**, both with
     `light.ct_led` as the only lit fixture. The master toilet's exposure is **0.0 minutes
     over that week — but 2.0 minutes over all retained history** (2026-07-31
     17:26:58–17:28:56, when `light.mt_down_3` rejoined the network **already lit** while the
     master's P2 was dead). **Always state the window with this figure; never record a flat
     zero for the master.** Narrowing further to the sub-window in which the widened rule
     could actually have commanded an off (dead for ≥ 240 s as well) leaves **8.3 minutes**.
     **Why the gap is so large, and this reason belongs in the entry:** during a gang-cut
     outage the downlights are themselves `unavailable`, so the "is any light in this room
     on?" arm is False in **8 of the 12 recorded windows** and the rule could only ever have
     acted on the LED. On 2026-08-09, for instance, `light.ct_down_1` and `light.ct_down_2`
     read `unavailable` for the whole 10:15–20:30 outage.
  4. **WITHDRAWN — the motivating example does not support the requirement.** This entry
     originally read: *"During today's 10:15–20:30 CT outage the 13:12 visit stayed lit
     8.1 minutes and ended only on a manual LED press."* Both halves are true; the inference
     is not. **The long-visit override was active for that entire 8.07 minutes** —
     `light.ct_led` on 13:12:15.122, `timer.ct_shower_hold` `active` 13:12:15.125,
     `light.ct_led` off 13:20:19.458 (verified in the recorder 2026-08-10). The off-rule's
     **first** condition stands the whole rule down while that timer is active, so this
     change would not have shortened that visit by one second. The 08:00:41 case on the same
     day is the same shape. **That is the whole of the withdrawal: the two 2026-08-09 CT
     visits cited as the motivating evidence were override-covered.** A stronger version of
     this correction — "there is not one instance in retained history where the change alters
     the outcome" — was drafted on 2026-08-10 and is **also wrong**; it contradicts the
     12.3 minutes of exposure in point 3. See point 5.
  5. **Where the change DOES alter the outcome — two confirmed instances, both in the common
     toilet on 2026-08-04, and one further window worth knowing about.** Replayed against the
     shipped rule:
     - **07:14:50 window — confirmed.** `light.ct_led` was on from 07:12:36; the P2 died
       07:14:49.246. The new trigger leg fires at **07:18:49** with the LED lit and no
       override in existence. The LED actually stayed on until **07:24:55** — the change
       saves **6.1 minutes**.
     - **07:45:30 window — confirmed.** The P2 had been dead since 07:38:27 when
       `light.ct_led` came on at 07:45:26, so the vacancy template was already True and the
       **`/5` sweep takes it at 07:50:00**. It actually stayed lit to **07:51:36**, and even
       then only because the wall gangs were cut. The change saves **~1.6 minutes** — and
       this is the case that shows the sweep, not the trigger leg, doing the work.
     - **MT 2026-07-31 17:26:58 — the master's only exposure window, and it is the
       ghost-relight path.** `light.mt_down_3` rejoined the network **already lit** at
       17:26:57.704, 5.4 min into a dead-P2 window, and burned for **85 minutes** until
       18:52:04. This is the shape of failure the change exists for. **But a strict replay
       says the change would probably NOT have altered this particular outcome**: the trigger
       leg fires at 17:25:35, ninety seconds before the light comes on, the P2 recovers at
       17:28:55, and no `/5` tick falls between 17:26:57 and 17:28:55 — so no trigger lands
       inside the 2.0-minute window. (The master was also on a 15-minute clock then, not 4,
       so the replay is approximate.) **Recorded as a disagreement rather than smoothed
       over:** it was relayed as a third altered outcome; the timestamps are exactly as
       relayed, but the trigger arithmetic does not support the conclusion. It remains a real
       exposure window and a real illustration of the ghost-relight path.
  6. **What the change is actually worth, stated plainly.** It converts a rule that was
     *structurally incapable* of firing during a sensor outage into one that can, and it
     costs nothing. On the record to date it would have saved about **7.7 minutes of a lit
     empty toilet across a week**, in two incidents, and it is insurance against a worse
     outage than any yet recorded. It is **not** a 27-hour fix and must never be quoted as
     one — but neither is it a no-op.
  7. **The prior bound was 30 minutes, and that part is unchanged.** The catch-all
     `1786406400002` already did the right thing — `last_changed` arithmetic, unavailable
     treated as not-moving, fail-closed arm. This requirement shortens the theoretical worst
     case from ~30 min to 4 min. See the contradiction it creates for REQ-HOUSE-020 /
     REQ-HOUSE-023 under **Consequences for other entries**, below.
- **Why / trade-offs — the sharp edge was put to Keith BEFORE he chose, and he chose the
  tighter number anyway. This paragraph is the reason this entry exists:**
  1. **He picked "4 minutes flat" from three options.** Offered (a) 10 min blind / 4 min
     normal — the recommendation put to him, (b) 15 min blind / 4 min normal, (c) 4 min
     flat. He chose **(c)**: a single clock, unavailable treated exactly as off.
  2. **The residual he was shown and accepted, in his own situation's terms:** *with a
     dead motion sensor the room now goes dark 4 minutes in, and waving cannot rescue
     it.* The on-rule is triggered by the sensor going `on`, and a sensor that has died
     never does — so **only the wall plate brings the light back**. During a multi-hour
     outage like 2026-08-09's, that repeats on **every** visit. This is the same class of
     residual already recorded on the catch-all ("with a dead PIR a genuinely occupied
     toilet goes dark at 30 min and waving cannot rescue it — only the wall plate, which
     is at arm's reach"), now moved from 30 minutes to 4.
  3. **The partial mitigation, and its exact limit — and this is why the measured exposure
     is minutes rather than hours.** A room lit **by hand** during an outage has the
     long-visit override armed by that very press (REQ-HOUSE-023: a hand LED-on lights the
     room even at high lux and arms the 45-minute override), and the off-rule stands down
     entirely while it is active. Since REQ-HOUSE-019 shipped on 2026-08-06, essentially
     every hand-lit toilet visit is override-protected, so the real exposure is **a sensor
     dying mid-visit in a room that was lit by motion** — and nothing else. Both of the two
     measured exposure windows (point 3 above) predate the override's existence.
  4. **The baseline that must not regress — re-measured 2026-08-10.** Over the 7 days to
     2026-08-09 23:00, **99 CT and 25 MT** motion-off edges were followed by a lights-off at
     240–241 s (a conservative count: it includes edges over already-dark rooms, so the
     denominator is inflated; the originally recorded 104/133 and the post-hoc 101/104 are
     the same phenomenon counted differently). Two CT runs fired on the dot on 2026-08-09 at
     23:06:08 and 23:12:51 local, immediately before the change. The change must be
     invisible on the healthy path — see T2, which it passes.
  5. **This narrows REQ-HOUSE-023 decision 3 further than originally written — it makes one
     of that decision's two stated reasons FALSE.** See **Consequences for other entries**
     below. The catch-all is still not a candidate for deletion; its *other* jobs survive.
  6. **This does not fix the sensor.** A 16.1%-unavailable motion sensor is a wiring, radio
     or hardware problem; this requirement only stops that fault silently disabling a
     lighting rule. See open question 3, which was re-pointed on 2026-08-10.
- **Consequences for other entries — recorded 2026-08-10, because two live rule
  descriptions and two register entries now assert something that is no longer true:**
  1. **Both release/catch-all rules (`1786406400001` / `1786406400002`) carried a rationale
     for staying UNGATED that is now false — CORRECTED IN CONFIG by `91b2c57`, 2026-08-10.**
     They said, of the 4-minute off-rule, that it *"uses `state: 'off' for:`, which returns
     False on an unavailable PIR and therefore silently cannot fire in exactly the failure
     this rule exists for."* Since `b887e79` that sentence describes a rule that no longer
     exists. **The sentence appeared TWICE in each rule** — once in the "still deliberately
     ungated" paragraph and again in the "NOT a tightening" paragraph's `(b)` clause — so
     four occurrences in all, and `91b2c57` fixed all four. The same claim appears in this
     register at REQ-HOUSE-020 open question 2 and REQ-HOUSE-023 decision 3, and both have
     been annotated.
  2. **The release rules' dead-PIR branch is now unreachable in the case it was written
     for.** With the override **idle**, a dead sensor and a lit room, the 4-minute rule now
     darkens the room at 4 minutes, so the release rule can never reach 30 minutes of quiet
     in that state. It is reachable only while the override is **active** — and there it is
     the 30-minute quiet path or the 45-minute cap doing the work, not the dead-PIR
     argument. The catch-all's surviving jobs are (a) a light on in a room the house
     believes empty, (b) an override running its course, (c) any state the off-rule's own
     conditions cannot reach.
  3. **The config-side correction LANDED as `91b2c57` (2026-08-10 00:35:58 +0800),
     descriptions only.** Seven false statements were fixed across the two off-rules and the
     two release rules; **zero logic changed**, proven by a structural diff with descriptions
     stripped, and the twin diff is IDENTICAL before and after. This register and the YAML now
     tell the same story: the withdrawn motivating example, the 12.3-minute exposure, the
     1.7% "fresh 4 min" regime, the 5:00 / ~9:00 timings, the gang-cut diagnosis, and the
     unreachable dead-PIR branch all appear in both. `91b2c57` also deleted a stale CT-only
     sentence claiming `continue_on_error` was "deliberately still NOT set" on the off-rule's
     `turn_off` — it has been set since `28e02e8`, and the MT twin never carried the sentence,
     so it was a twin asymmetry as well as a falsehood.
- **Delivered by — BUILT and live. Commit `b887e79` (2026-08-09 23:24:44 +0800), branch
  `req-house-021-022-toilet-consistency`; prose corrected in `91b2c57` (2026-08-10 00:35:58,
  descriptions only, no logic changed).** Both rules verified enabled and loaded on the live
  box on 2026-08-10; both have fired since the change.

  | id | alias (current) | role |
  |---|---|---|
  | `1785902400001` | CT - Lights off after no motion 4 min | the common toilet's 4-minute off-rule. Vacancy is now `last_changed` arithmetic at 240 s (`s is not none and s.state != 'on' and now() − last_changed ≥ 240`), so `unavailable`/`unknown` count as "not moving"; a second state trigger `to: [unavailable, unknown] for: 00:04:00` was added for promptness. Everything else byte-identical — the `timer.ct_shower_hold` stand-down stays the FIRST condition, the any-light-on `or` stays, the `/5` sweep stays |
  | `1785902400002` | MT - Lights off after no motion 4 min | the same, mirrored on `binary_sensor.mt_p2_occupancy` and the master's three downlights. Structural diff against the CT rule verified IDENTICAL on 2026-08-10 modulo the `ct_`/`mt_` prefix and `light.mt_down_3` (T6) |

  **Design points that were recorded as risks before the build and are now settled facts:**
  the trigger-side leg WAS added, so the design intent is 4:00 rather than the `/5` sweep's
  4:00–9:00 — but see open question 1, which stays open because that leg has never actually
  fired. No `armed` term was carried over from the release rules' copy of the template; it
  would float the clock to the override's arm time, and the first condition already stands
  the rule down whenever that override is active, so it would be dead code.
- **Delivered by: NOTHING YET at the time of writing.** An ha-developer pass was in flight
  on branch `req-house-021-022-toilet-consistency` when this entry was written, and the
  implementing commit did not yet exist. The table below is the **agreed touch points**,
- **Acceptance tests — written 2026-08-09 for ha-tester, both rooms; results recorded
  2026-08-10 against every one of them. Summary: T2, T3, T4, T6, T7, T8 and T9(b) PASS;
  T1 and T9(a) UNTESTED-live; T5 FAILS on a pre-existing defect this suite caught.**
  - **T1 — it fires where it previously could not.** Room lit by motion, override idle,
    sensor `unavailable`: every light in that room must be off. → **UNTESTED-live.** No
    sensor outage has occurred since the change shipped; the CT P2 has been healthy
    continuously since 2026-08-09 20:30:48. Nothing to observe, and nothing was forced. This
    is the same gap that keeps open question 1 open.
  - **T2 — the healthy path does not regress.** Ordinary short visits must still go dark at
    4:00. → **PASS, proven twice post-change.** Two CT runs after the reload measured
    **240.004 s and 240.003 s** automation-side. Independently re-measured 2026-08-10 from
    the recorder wall-clock (sensor `off` edge → first light `off` row, which includes the
    Matter command and device report): **240.357 s and 240.456 s** post-change, against
    240.179 s and 240.355 s on the two immediately-preceding pre-change runs. Baseline
    context: 99 CT and 25 MT off-edges landed in 240–241 s over the 7 days to 2026-08-09.
    No regression.
  - **T3 — the long-visit override still wins, especially with a dead sensor.** → **PASS,
    proven live.** With the override active the rule cannot fire even with a light on and
    the sensor dead well past 240 s — the `timer.*_shower_hold` stand-down is the FIRST
    condition and short-circuits everything after it. **This is the test that would have
    condemned the change**, and it is the same mechanism that invalidated the original
    motivating example (see "The problem that prompted it", point 4).
  - **T4 — a silent sensor is never presence.** → **PASS, structural.** The on-rules
    (`1781709066696` / `1781711024405`) are untouched by `b887e79`; their trigger is the P2
    going `on`, which a dead sensor never does. But see the **open defect** below — the
    *recovery* edge is a different matter, and it is not clean.
  - **T5 — recovery is clean.** Drive `on → unavailable → off → on`: neither the death edge
    nor the recovery edge may produce a spurious immediate off or on. → **FAIL, on a
    PRE-EXISTING defect that this suite caught.** Not introduced by `b887e79` (the on-rules
    are untouched) and **not fixed**. See the open defect below.
  - **T6 — the two rooms are still identical.** → **PASS.** Normalised structural diff of
    `1785902400001` against `1785902400002` (descriptions, aliases and ids stripped,
    `ct_`↔`mt_` normalised) reports **IDENTICAL** apart from the master's third downlight
    `light.mt_down_3`, which is the sanctioned exception. Re-verified independently
    2026-08-10.
  - **T7 — no double kill.** → **PASS.** The catch-all's own arithmetic path is unchanged by
    `b887e79`, and it cannot flash an already-dark room — its `choose` falls through to the
    default when nothing is lit.
  - **T8 — fail closed on a missing entity.** → **PASS.** The `s is not none` arm
    short-circuits before the arithmetic, so a missing entity yields False. The
    `as_timestamp(s.last_changed, 0)` default would evaluate `now() − 0 ≥ 240` — instantly
    True — **if it were ever reached**, but it cannot be: every *present* state object
    carries a real `last_changed`, and a live sweep on 2026-08-10 found **0 of 519 entities**
    able to produce it. Additionally proven by a real case: a lit room got its full 4 minutes
    across a restart.
  - **T9 — the accepted residual behaves as described, and the escape hatch works.**
    → **(a) UNTESTED-live** — no outage occurred in the window, so "a motion-lit room goes
    dark at 4 min and waving does not bring it back" has not been observed.
    **(b) PASS, from a real outage** — during the 2026-08-09 outages two hand LED presses
    relit the common toilet and armed the override (13:12:15.122 and 20:22:48.015, each
    followed within 3 ms by `timer.ct_shower_hold` → `active`). The wall plate is a real
    escape hatch, not a theoretical one.
- **OPEN DEFECT found by this test suite, NOT introduced by this change and NOT yet fixed —
  a recovering motion sensor lights an empty toilet:** on **2026-08-04 19:40:27.914**
  `binary_sensor.ct_p2_occupancy` went `unavailable → on`, the on-rule `1781709066696` fired
  **4 ms later** (19:40:27.918) and put all three common-toilet lights on (LED 19:40:28.082,
  Down 1 19:40:29.178, Down 2 19:40:29.255) — into a room nobody was in. The P2 dropped back
  to `off` **14.0 s later**, the **shortest of 403 recorded CT on-runs against a median of
  60.0 s**, i.e. a recovery artefact rather than a person. The room then burned until
  19:44:42, 4 min 14 s in total; the 4-minute rule cleaned it up, so the cost is a short
  spurious burn and not a stuck light. **2 of the 12 recorded CT recoveries land on `on`**
  (2026-08-04 19:40:27 and 2026-08-09 20:30:48). The candidate fix — a `from: 'off'` guard on
  the on-rules' state trigger, so a recovery out of `unavailable` cannot count as motion — is
  **unbuilt and unapproved**; **Keith has not yet been asked whether to fix it.** It would
  apply to `1781709066696` and `1781711024405`, both rooms or neither (REQ-HOUSE-022).
- **Status:** **Active** — stated and agreed 2026-08-09, **BUILT and live 2026-08-09
  23:24:44 (`b887e79`)**, prose corrected in config by `91b2c57` (2026-08-10), both rules
  verified enabled on 2026-08-10. The motivating evidence in this entry was **corrected twice
  on 2026-08-10** (see "The problem that prompted it"); the requirement itself was not
  changed and remains as Keith stated it.
- **Open questions:**
  1. **STAYS OPEN — is the off actually delivered by the new trigger, or by the `/5` sweep?**
     The implementation *did* add the `to: [unavailable, unknown] for: '00:04:00'` trigger
     leg, so the intent is 4:00. But **that leg has never fired**: no sensor outage has
     occurred since `b887e79` shipped, and **no other automation in this house uses an
     `unavailable` trigger**, so there is no precedent anywhere to lean on. List-form `to:`
     containing `unavailable` was proven to arm and fire with exact `for:` timing on a
     substitute entity, but **matching on the death transition itself is unproven** — HA's
     state-trigger machinery treats availability transitions specially, and a leg that looks
     armed can still be inert. **If the leg is inert the behaviour degrades gracefully**: the
     `/5` sweep still delivers the off, at 4:00–9:00 after the sensor died (up to 12:59 from
     the occupant's last movement, per question 2). Degraded, not broken.
     **Close-out — one measurement settles it.** Pull the battery from a toilet P2 with that
     room's lights on and the override idle; start a stopwatch the moment HA shows the sensor
     `unavailable`. An off at ~4:00 means the new trigger works. **An off landing on a
     clock minute divisible by 5 means the sweep is doing the work** and the trigger is inert.
     Record the number here.
  2. **CLOSED YES, 2026-08-10 — the clock DOES restart at the moment of death, and Keith has
     been told what that means in real minutes.** The shipped template counts from
     `last_changed`, which updates when the sensor goes `unavailable`, so the rule fires at
     **t_death + 240.00 s**. A room already quiet for 3:59 when the sensor dies therefore
     waits a further 4:00 — **worst case 479.99 s ≈ 8:00 from the sensor's last report**.
     **And from the occupant's last actual movement it is longer still, because the P2 has a
     hard 60.0-second hold.** Measured over **all retained history (2026-07-30 → 2026-08-10)**:
     **270 of 403** CT on-runs and 288 of 592 MT on-runs are *exactly* 60.0 s. Over the
     **7 days to 2026-08-09 23:00** it is **186 of 285** CT runs. (A figure of "268 of 399"
     was circulated and does **not** reproduce in either window; use 270/403 and always name
     the window, because the counts grow as the recorder fills.) So the healthy path is
     **5:00 from the last movement, not 4:00**, and the dead-sensor worst case is **≈ 9:00**.
     That is the SAFE direction and it matches the catch-all's deliberate "fresh 30 min after
     a PIR failure" precedent. **Keith has been told this and it is what he wanted.**
     **Flap caveat, recorded because it compounds:** sub-second `unavailable` blips do occur
     (0.531 s measured on the CT P2 at 2026-08-07 23:23:27, 0.556 s on the MT's at the same
     instant), and **each one restarts the clock, adding up to 4 more minutes**. A flapping
     sensor can therefore hold a room lit indefinitely as far as this rule is concerned —
     that case is caught only by the 30-minute release rule.
     *(Unexplained side observation, not a defect: `number.ct_p2_hold_time` reads **30**
     while the measured hold is 60.0 s. The measurement is what the arithmetic above uses.
     `number.mt_p2_hold_time` does not exist live at all.)*
  3. **RE-POINTED 2026-08-10 — the CT sensor's outages look like a WALL-GANG problem, not a
     device fault. The original entry blamed the device ("battery at 100"); the evidence does
     not support that.** The mechanism is the known one: the toilet downlight drivers are
     Thread routers, so cutting a Common Toilet Down Power gang orphans the room's P2 and the
     motion sensor goes silent. Evidence, all re-verified from the recorder on 2026-08-10:
     **READ THE TIMESTAMPS IN THE RIGHT ORDER — this is where an earlier draft got the
     causality backwards.** The **downlights are the Thread routers**, and in both long
     outages they went `unavailable` **8–9 minutes BEFORE the P2 did** (2026-08-04:
     `light.ct_down_1` at 07:29:40, P2 at 07:38:27 — 8.8 min; 2026-08-09: downlights at
     10:07:29, P2 at 10:15:53 — 8.4 min). The **gang relays' own `off` report LAGS**: on
     2026-08-04 the relays did not report `off` until 07:51:36, **21.9 minutes after** the
     downlights dropped. So **relay timestamps are corroboration, not the instant of the cut**,
     and nothing should be inferred from a relay reading "on".
     - **Two clean onsets, gangs first.** 2026-08-01 both `ct_down_power_*` gangs reported
       off at 22:45:34 → P2 `unavailable` **15.8 s later**. 2026-08-02 gangs off 09:57:20 →
       P2 `unavailable` **24.9 s later**. Both re-parented and recovered within ~35 s without
       the gangs returning.
     - **The 12-hour burn.** 2026-08-04 P2 dead 07:38:26–19:40:27; downlights dropped
       07:29:40, relays reported off 07:51:36, real restores **19:29:11 and 19:29:31** — P2
       recovering **11 min after the gangs returned**. (The `19:38:12` row sometimes quoted as
       a "second restore" is a **duplicate state row**, an attribute refresh, not a switch
       event.)
     - **2026-08-09.** P2 dead 10:15:53–20:30:48; `light.ct_down_power_1` had been off since
       2026-08-08 20:27:53. Gangs both on 20:22:47, P2 recovering **8 min later**.
     - **Three of the 12 windows are sub-minute house-wide restart events**, not CT faults —
       2026-07-31 14:42, 2026-08-02 22:07 and 2026-08-07 23:23 all show both toilets' P2s
       dying within the same millisecond.
     **What is settled and what is not.** The mechanism attribution is **confirmed**: the P2
     is Thread-routed through the downlight drivers, the drivers die first, the P2 follows
     8–9 minutes later, and it returns 8 and 11 minutes after the gangs come back. The
     battery reads **100 on every recovery**, which rules out the flat-cell explanation the
     entry originally carried. What is **not** settled is every onset: the relay's own report
     is too laggy and too unreliable to time a cut from, and there is a stretch on 2026-08-09
     (relays reading on, 11:54–13:12) with no P2 recovery. Do not read that stretch as
     evidence against the mechanism — read it as the relay report being untrustworthy.
     **Close-out diagnostic, agreed 2026-08-10: leave BOTH Common Toilet Down Power gangs on
     continuously for 7 days, then re-measure the unavailable percentage.** If it collapses,
     it is the gangs; if it holds near 16%, the device comes back into suspicion.
     **NEW EVIDENCE 2026-08-11, and it widens the problem beyond the common toilet:**
     `light.ct_down_1`/`_2` were `unavailable` **08:03:18 → 19:47:48 (11.7 h)** — another
     long CT outage on top of the eight already listed — **and `light.mt_down_1/2/3` were
     `unavailable` 20:30:34 → 21:58:16 (88 min)**, all three at once. The master's outage had
     a visible behavioural cost: its on-rule fired at 21:57:56 into three dead nodes, so Keith
     walked into a toilet lit by the LED alone (REQ-HOUSE-025 open question 6). **The
     7-day gangs-on diagnostic above is now overdue rather than optional.**
     *(Related: this is the same mechanism recorded house-wide — cutting a wall gang leaves
     the room's PIR unavailable and its motion lighting silently dead until re-powered.)*
  4. **Does the residual bite in practice?** Keith accepted repeated 4-minute darkenings
     during an outage. **Nothing to report yet — no outage has occurred since the change.**
     Close-out: after the next outage of >1 h, count how many visits went dark mid-visit with
     waving unable to recover, and put the number to him — the lever if he dislikes it is
     decision 1 (a longer blind clock), not the healthy-path 4 minutes.
  5. **The master toilet's sensor is NOT immune, and "insurance only" understates it.** The
     0.0%-over-the-week figure is true for the 7 days to 2026-08-09, but over the full
     retained record `binary_sensor.mt_p2_occupancy` has **5 unavailable windows, including
     one of 56.6 minutes (2026-07-31 16:11:21–17:07:56) and one of 7.3 minutes
     (17:21:35–17:28:55)** — both far past 240 s, and the second of them contains the
     master's only recorded exposure (`light.mt_down_3` rejoining already lit; see "The
     problem that prompted it", point 5). Close-out: no action — both rooms already carry the
     fix — but the register must never state a bare "MT 0.0%" without the window.

---

### REQ-HOUSE-025 — Arming a long visit: the gesture Keith actually uses, and what must happen when it takes — [CONFIRMED 2026-08-11; ARM DEFECT ROOT-CAUSED AND FIXED THE SAME DAY (`4c56e0b` + `ad16485`) — AWAITING ONE PHYSICAL PRESS TO CONFIRM. RELEASE-LEG DEFECT STILL OPEN. TWO DECISIONS OF 2026-08-11 AGREED BUT NOT BUILT: relight suppression after a hand LED-off (reverses the 2026-08-07 deletion) and the release-leg context hatch]

- **Stated:** 2026-08-11, Keith, **verbatim and in full**: *"if the LED is on, the user will
  off it, then on it to trigger the override. If the LED is off due to the timing, the user
  just need to trigger it on, and the override should kick in. In addition to the override,
  once it is triggered, the rest of the toilet lights should come on too, depending on the
  time of the day, it will provide supplementary lighting. as for turning it off, there is a
  physical trigger of turning the LED off. that should turn off all lights, if not, i believe
  we have a catch all automation that turns the lights off after a long period of no motion
  detection."*
- **What set it off, and it matters for how this entry must be read:** he said this while
  **reporting a failure** — on 2026-08-11 the hand LED arm did not take in the **master
  toilet** on two occasions, morning and evening, and he had to arm the override from the
  Home Assistant app instead. So this is a restatement of the requirement *against* a live
  defect, not a change of mind. **The requirement is unchanged; the implementation was not
  honouring it.**
  **RESOLVED THE SAME DAY.** The cause was found, proven at trace level, and fixed in
  `4c56e0b` (2026-08-11 23:01:14 +0800) — **it was not user error, not the gesture, and not
  anything Keith did wrong: the house was structurally discarding the correct gesture.** The
  full account is under **"The defect — root cause, proven"** and **"The fix"** below. The
  original unattributed evidence is kept verbatim in **Open questions item 1** because the
  raw timings are what the diagnosis was built from.
- **Behaviour:** You turn a toilet's wall LED switch on by hand and the room is yours for as
  long as you need it. If the LED is off when you get there, **one press is the whole
  gesture**. If the house has already switched the LED on for you, **you press it off and
  then on again** — two presses — **and that is the intended action, not a workaround**.
  Either way the rest of that room's lights come on with it, at a brightness and warmth that
  suit the time of day, so the room is properly lit rather than merely held. When you have
  finished you press the LED off and every light in the room goes off. If you never press it
  off — or the press does not take — the house switches the lights off by itself after a long
  spell with no movement, giving three warning flashes first.
  **What must NOT happen:**
  - **The first press of a two-press arm must not be taken as "I am leaving".** The release
    leg waits 8 s and aborts outright if the LED is back on by then, so the cost of that
    first press is about a one-second LED blink and the room is not darkened.
  - **Daylight must never block an arm.** A hand press lights the room whatever the lux
    reads — the whole point of the exception (REQ-HOUSE-023).
  - **The LED must not be re-commanded when arming.** It is already on (it is the trigger),
    and a redundant `turn_on` to these onoff-only H1 Pro gangs flipped the LED **off 2 times
    in 25** in the 10-day pull — which would drop the override in the second it was armed.
  - **The house's own lights-off must never masquerade as a hand press**, and no camera or
    motion sensor may ever arm an override. Arming is a human act only.
  - **An armed override must not be left running over a dark room** — a voice, app or hub-side
    room-off cancels it (REQ-HOUSE-023 decision 6).
  - **Both toilets behave identically**, bulb count aside — REQ-HOUSE-022 is a standing
    directive and this requirement governs MT and CT equally.
  - **No mode gate, no gang cut, no `power_on_behaviour` change** (REQ-HOUSE-010,
    REQ-HOUSE-014).
- **What is NEW here, and what merely CONFIRMS what was already recorded — read this before
  citing the entry:**
  1. **NEW, and the most consequential line in this entry: the two-press arm is ACCEPTED AND
     EXPLICIT, stated by Keith as the intended user action.** *"if the LED is on, the user
     will off it, then on it to trigger the override."* Until today the register and the
     config both carried the daytime two-press as **an accepted cost with a discoverability
     doubt attached** — REQ-HOUSE-023 decision 5, REQ-HOUSE-022 open question 1, and the
     rationale block in `automations.yaml` (the "THE COST KEITH ACCEPTED" paragraph in
     `1786320000001` / `1786320000003`). **That doubt is now closed.** He knows the gesture,
     he uses it, and he does not want it changed.
     **The diagnostic consequence, which is why this is recorded so prominently: "he probably
     only pressed once" is no longer an available explanation for a failure report.** Any
     future "the override did not arm" must be diagnosed as a real fault in the arming path,
     not as user error or as a feature nobody knew about.
     **This also resolves the older confusion in the opposite direction** — the one where
     Keith described the latch while naming the deleted anti-relight "override timer"
     (glossary, and REQ-HOUSE-021/REQ-HOUSE-022). He is now describing the surviving
     mechanism by its own behaviour, correctly, unprompted. The two names are no longer
     mixed up in his usage; the remaining problem is mechanical, not linguistic.
  2. **NEW as an explicit user-side requirement (already built): arming must LIGHT THE ROOM,
     as supplementary lighting, varying by time of day.** *"once it is triggered, the rest of
     the toilet lights should come on too… depending on the time of the day, it will provide
     supplementary lighting."* This **confirms** the no-lux-gate hour-ladder arm branch built
     on 2026-08-07 (REQ-HOUSE-023) — it is not a new build and nothing changes. What is new is
     that it is now Keith's stated requirement in his own words, so the ladder is no longer
     merely an implementation detail somebody could "simplify" away. The ladder itself
     (70% / 4000 K by morning down to 12% / 2702 K overnight) is recorded under REQ-MT-001 /
     REQ-CT-001 and is copied verbatim into the arm branch.
  3. **CONFIRMS, unchanged: a physical LED-off press turns ALL of the room's lights off.**
     Built 2026-08-06, unconditional — it darkens the room whether or not an override is
     active; only the `timer.cancel` is conditional (REQ-HOUSE-019 R2, REQ-HOUSE-023).
  4. **CONFIRMS, and upgrades the standing of the catch-all: Keith relies on it deliberately.**
     *"if not, i believe we have a catch all automation that turns the lights off after a long
     period of no motion detection."* He is naming `1786406400001` / `1786406400002` and
     treating them as his safety net for the case where the release press does not happen or
     does not take. **This is a second, independent justification for REQ-HOUSE-023
     decision 3** (the catch-all stays ungated) — one that does not depend on the dead-PIR
     argument that REQ-HOUSE-024 falsified. **It also means the ~20 flash-and-kill events a
     week measured under REQ-HOUSE-023 open question 8 are a feature he asked for**, though
     the frequency number itself still has not been put to him.
     Note for accuracy: with the override **idle** it is the **4-minute** rule that switches
     a quiet toilet off, not the catch-all; the catch-all's "long period" is 30 minutes of
     quiet, and it is what ends a long visit. Keith's sentence covers both without
     distinguishing them, and no distinction is needed for the behaviour he asked for.
  5. **CONFIRMS: both toilets, one behaviour.** REQ-HOUSE-022 remains a standing directive
     and everything above applies to the common toilet identically.
- **Why / trade-offs:**
  1. **The two-press gesture exists because HA keeps driving the LED on short visits** —
     Keith's decision 5 of 2026-08-07, taken with the cost stated. He has now had four days
     of living with it and restated the gesture rather than complained about it. The
     alternative he declined (HA stops switching the LED on) would have made arming a single
     press at all hours and cost the room its automatic LED lighting.
  2. **Accepted cost that survives, and is worth restating:** the latch's solo-press test is
     unfiltered, so **an arm followed by a genuine departure press inside 8 s is blocked** and
     the room stays lit until the release/catch-all rule gets it. That is the right way round
     for this house — *a wrong arm costs a delayed off; a wrong release costs a dark occupied
     toilet, in a room whose PIR cannot see a still person.*
  3. **Accepted cost: arming is the only thing standing between a long visit and the
     4-minute rule.** When the arm does not take there is no partial protection — the room
     reverts to the short-visit clock and goes dark mid-visit. Today's two failures are
     exactly that, and their arithmetic is in Open questions item 1. This is the reason the
     arming path is worth a defect entry rather than a note.
  4. **The fix keeps the asymmetry the house already ran on: ARM-ONLY.** The new escape
     route added on 2026-08-11 is available to the **arm** leg only; the release leg keeps
     the original strict ownership tests untouched. **Rationale, and it is the same one that
     governs the solo-press test:** *a wrong arm costs at most a delayed off* — bounded by
     the 45-minute cap, the 30-minute catch-all and the dark-cancel rule — *while a wrong
     release costs a dark occupied toilet*, in a room whose PIR cannot see a still person.
     All six recorded failures were arms; the release leg is proven working. **A symmetric
     hatch for the release leg is DEFERRED**, pending a clean week on the arm side.
     **DEFERRAL CLOSED THE SAME EVENING — 2026-08-11, Keith approved the release-leg hatch.**
     See **"Decision 2"** below. **The reasoning above is NOT withdrawn and must stay
     visible:** it is why the arm-side hatch was arm-only in the first place, and it is why
     the release-side one needs a harder safety justification than the arm side did. What
     changed is the evidence, not the doctrine — two measured episodes show a hand release
     that **never started a release run at all**, i.e. the strictness was not merely cautious,
     it was losing genuine presses.
  5. **No timing constant was invented, and Keith needs no gesture discipline.** The fix is a
     structural test, not a debounce: nothing in it reads or hard-codes the 5-second window,
     so a future change to HA's internals cannot silently invalidate it. **Keith can press as
     fast as he likes** — see the correction under open question 2, whose premise was wrong.
- **THE DEFECT — root cause, proven at trace level 2026-08-11. Read this before touching any
  ownership guard anywhere in the house; the mechanism is not toilet-specific.**
  1. **Home Assistant stamps its own context onto a state change it did not cause, for five
     seconds.** `Entity._context_recent_time` is **5 s**: for five seconds after *any* service
     call to an entity, every state write for that entity — **including a genuine wall
     press** — carries HA's context. That means a non-null `parent_id`, and a `context.id`
     that is usually still sitting in the commanding automation's own context slot.
  2. **Both of the latch's ownership guards therefore rejected the press, independently.**
     The `parent_id is none` test (L1) and the "context id is not in any automation, script
     or conversation slot" test (L3) each rejected it on their own. **Fixing only L1 would
     have been a NO-OP** — a fact worth recording, because it is the obvious half-fix.
  3. **Keith's gesture is STRUCTURALLY GUARANTEED to land inside that window.** The on-rule
     commands the LED **0.13 s** after the P2 sees him walk in; his off-then-on arrives
     **0.8–2.8 s** later. **The faster he performed the CORRECT gesture, the more certainly
     it was thrown away.** This is the opposite of a flaky device and the opposite of user
     error.
  4. **Evidence — trace level, then measurement, then house-wide corroboration.**
     - **Trace:** the latch run at **14:23:06.920938Z**, `trigger/0` = `arm`, **stopped at
       `condition/0`**, finished **360 µs** later. That is one of the three failed presses in
       open question 1, caught in the act. *(It also settles a long-standing uncertainty: the
       run's conditions were evaluated **at trigger time**, not at dequeue — the L3 comment in
       the config was right.)*
     - **Measurement:** **13 inherited-context device reports at dt 0.29–4.70 s** against
       **131 clean ones at dt ≥ 5.48 s** — **n = 144, perfect separation at 5.00 s, no
       overlap.**
     - **House-wide:** 259 h of recorder shows a maximum command-to-report gap of **4.934 s**
       and **zero** beyond 5 s; and **zero contexts ever issued both a `turn_on` and a
       `turn_off` to the same LED** — which is what makes the fix's test safe.
  5. **Why the master toilet and not the common toilet, when the two rooms are identical.**
     Manifestation was **`light.mt_led` 12 of 68 presses swallowed (18%)** against
     **`light.ct_led` 1 of 76**. The rules are byte-identical; the difference is human —
     **Keith arms the master within ~2 s of walking in, and the common toilet 84 s or more
     after.** A structurally identical pair of rooms can therefore behave completely
     differently, and **the "both toilets identical" directive (REQ-HOUSE-022) does not
     guarantee identical experience.** Worth remembering the next time a fault appears in one
     room only.
- **THE FIX — `4c56e0b`, 2026-08-11 23:01:14 +0800, branch `req-house-025-arm-context-inheritance`, one file (`automations.yaml`), +234/−36.**
  - **What it adds: one alternative route through the ownership guards, open to an ARM
    only.** The two original tests are untouched and now sit inside a nested `and` as the
    second branch of an `or`. The new first branch asks a single structural question:
    **did the LED move twice inside one context** (`to_state.context.id ==
    from_state.context.id`)? **No single service call can produce that** — it writes one state
    row — **and no automation chain can either**, because a rule triggered by another rule
    mints its own context id. In this house that pattern means the physical press being
    echoed back inside the 5-second window.
  - **The one exception, excluded by name:** each room's own release/catch-all rule
    (`1786406400001` / `1786406400002`) *does* drive its LED both ways in a single run — see
    the correction below — so the hatch stands down while that rule is running, selected by
    **`attributes.id`, never `entity_id`** (the slugs are frozen at first alias and would
    silently stop matching if renamed).
  - **What did NOT change:** the actions are byte-identical, the arm branch still does not
    re-command the LED, the release leg keeps the strict original tests, and no timing
    constant was introduced anywhere.
  - **Verified:** 5/5 predicate cases in both rooms against the **loaded** config,
    `check_config` valid, automations reloaded **14:58:28Z**, and all six MT/CT rule pairs
    re-diffed **IDENTICAL** (REQ-HOUSE-022 honoured). Live sweep after the reload: **26
    automations, all enabled**, both latches present with `current: 0`, both timers `idle`.
  - **NOT YET CONFIRMED IN THE REAL WORLD, and this must not be overstated.** **No physical
    press has been performed since the reload.** Everything above is trace, template and
    static evidence. **The real confirmation is Keith's next fast press**, and until it
    happens acceptance tests **A2 and A8 stay open**.
- **THE FIX NEEDED A SECOND COMMIT — `ad16485` (2026-08-11 23:15:14 +0800, `automations.yaml`
  only, +78/−32), and the reason is the most transferable lesson in this entry.**
  - **R1 (MEDIUM) — the hatch had silently disabled the voice guard.** An `or` branch that
    returns True means the other branch is **never evaluated** — so a hatch-admitted arm
    skipped **L1 and L3 entirely**, including **L3's third arm**, the test that keeps a
    `conversation` context out of the override. **Keeping voice out of the override is
    exactly what REQ-HOUSE-022 divergence #3 exists for**, and it is not a theoretical worry:
    **6 of the 8 spurious common-toilet arms in the 10-day pull were Jarvis**, measured in
    that very room.
  - **The bypass was REACHABLE, and that was checked rather than assumed.** One agent turn
    that issues `light.turn_off` then `light.turn_on` on a toilet LED — *"reset the toilet
    light"*, *"cycle it"* — puts both calls in **one conversation context**, producing exactly
    the hatch's fingerprint (`from.ctx == to.ctx`) and arming a 45-minute override. Evidence:
    `Z:\.storage\homeassistant.exposed_entities` has `assistants: {}` and **no override entry
    for `light.mt_led` or `light.ct_led`**, so both fall to the domain default and **ARE
    exposed to conversation**; `conversation.google_ai_conversation` had **81 state rows** in
    the retained pull, and both conversation entities were confirmed present live.
  - **The fix: one term appended to the hatch's and-chain in both rooms** — the arm's context
    id must not be sitting in any `conversation` entity's context slot. **A genuine wall press
    pays nothing for it**, because a device echo carries no conversation context. Verified
    **7/7 cases per room against the LOADED templates**, including two rendered with the
    **live** agent context ids (`conversation.google_ai_conversation`
    `01KZR6R8XPEFHNY2YKQZES5TP8`, `conversation.home_assistant`
    `01KZBRVBRHZQVK7QKSYBKEQWWN`) — both **correctly rejected** — while the real-fast-press
    case still returns True.
  - **THE GENERALISABLE LESSON, and it belongs to the whole house, not just the toilets:
    adding an `or` escape hatch beside an existing guard silently discards every OTHER
    protection that guard was carrying.** Any future widening of an ownership test must
    **re-state** the guards it bypasses; it may never assume they still apply. **This is the
    second time in this one change that a "narrowest possible fix" framing proved wrong** —
    the first was the discovery that amending only the `parent_id` test would have been a
    no-op. Anyone touching an ownership guard anywhere in this house should read both.
  - **R4 (LOW) — a comment that was stale the moment it was written.** `4c56e0b`'s new
    comments cited the LED flash fallback at `:2510-2525` / `:2935-2950`, but **that same
    commit had inserted ~190 lines above them**, so the citations were wrong on arrival (real
    positions `:2711` / `:2715` MT, `:3143` / `:3147` CT). They are now keyed on the **rule
    id** plus the branch name, with an in-file note recording why line numbers were dropped.
    Both latch descriptions were also corrected from "exactly one actor **in the house**" to
    "exactly one actor **in YAML**", naming the conversation agent as a **dynamic** actor
    guarded by the new term rather than by the `current` run-count exclusion.
  - **Verified for `ad16485`:** `check_config` valid; `automation.reload` returned 200 with
    **no restart**; read-back of all four rules `state=on`, `current=0`, aliases unchanged;
    **twin diff IDENTICAL on all six MT/CT pairs** (73 / 69 / 133 / 54 / 284 / 43 lines).
    Independently re-swept live: **26 automations, all enabled**, both latches `current: 0`.
  - **Note for whoever writes the next twin-diff harness, because a CORRECT config will
    otherwise look broken:** the id-normalisation map must now include **`1786406400001` →
    `1786406400002`** alongside `mt_` → `ct_` — each latch now references its own room's
    catch-all id inside its conditions — and **`light.mt_down_3` must be removed
    structurally, not by string substitution.**
- **CORRECTION THIS FIX FORCED, and it corrects an earlier entry in this register.**
  REQ-HOUSE-023 and REQ-HOUSE-020 both record that the three-flash warning "produces no
  `on → off` state transition, so it is not even a trigger match for the latch". **That is
  true of the BRIGHTNESS-DIP branch only.** Both release/catch-all rules also carry an **LED
  on/off FALLBACK branch** (`turn_off` / 600 ms / `turn_on`, three times) plus a terminal
  `turn_off` that includes the LED — **six LED edges, every one of them a trigger match for
  the latch**, three arm-shaped and three release-shaped. They were historically rejected by
  the L1 ownership test and are now **also excluded by name** in the new arm hatch. **In the
  common toilet the LED fallback is the NORMAL branch, not the exception**, because its
  downlights are usually unavailable. Both rules' `description:` blocks were corrected in
  `4c56e0b`; the register entries are annotated in place.
- **ACCEPTED RESIDUALS of the fix — named risks, deliberately NOT defects awaiting a fix.
  Each was put up, measured, and left in place with its reason:**
  1. **A standing constraint on all future config work:** any future rule that drives a
     toilet LED **both ways within a single run** will be able to arm that room's override
     unless it is added to the hatch's exclusion list. **Anyone adding such a rule must
     update the exclusion in both latches.** Note the exclusion covers **YAML** actors by
     `attributes.id`; the **conversation agent is a dynamic actor** and is covered by a
     separate term (R1 above), not by the run-count check.
  2. **R2 — the ~2.8-second tail on the catch-all exclusion.** The exclusion uses the
     catch-all's `current` run count, which covers the **whole** run: measured on real runs at
     **39.71 s (MT, 07:56:02.002 → 07:56:41.710)** and **38.94 s (CT, 20:32:28.002 →
     20:33:06.945)**, spanning the 4.2 s flash and the full 30 s grace — so **the flash itself
     can never arm.** The residual is a **~2.8 s tail after the rule's terminal `turn_off`**
     where `current` is already 0 but the LED's own 5 s context window is still open (up to
     ~4.2 s if a `wait_template` aborts the flash instantly). **Measured occurrences: 0 in
     259 h, across 139 MT and 234 CT `turn_off` calls.** **Explicitly not fixed** — closing it
     would require hard-coding a timing constant, and this design deliberately contains none.
  3. **R3 — a false arm while the house is AWAY is reachable, though never observed** (same
     0 in 373 opportunities). **There is deliberately NO `input_boolean.house_away` gate on
     the hatch:** a stale away flag would then block a genuine wall press, and this house has
     already been bitten by exactly that class of failure. **The blind spot to know about:**
     `1786190000001` (away ghost escalation) guards on `parent_id` / `user_id` only, so it
     will **reject** a hatch-armed relight and never escalate it; cleanup then falls to the
     30-minute catch-all and the 45-minute cap, and **the dark-cancel rule cannot help because
     the LED is on.**
  4. **One measured false arm in 259 hours from a device bounce.** **2026-08-06 20:45:09.656
     `on` → .756 `off` → 20:45:10.348 `on`** — one context, no service call behind it — would
     now arm the override. Bounded by the 45-minute cap, the catch-all and the dark-cancel:
     exactly the house's asymmetry doctrine, *a wrong arm costs a delayed off.*
- **TWO FURTHER DECISIONS BY KEITH, later the same evening (2026-08-11). Neither is built.
  One of them reverses a deliberate deletion of 2026-08-07, and that history is set out in
  full below rather than quietly overwritten.**

  **DECISION 1 — R1b: a hand LED-off must also SUPPRESS motion relighting for a while.
  AGREED IN PRINCIPLE, NOT BUILT, AND EXPLICITLY CONDITIONAL.**
  - **What he was shown.** Once the release actually fires — which, after the hatch work, it
    now will — **walking out of the room re-trips the P2 and the entry on-rule relights the
    room for up to 4 minutes.** Measured: **8 of 51 master-toilet and 12 of 58 common-toilet
    hand presses see the P2 re-trip within 60 s**, and in the episode observed that evening it
    re-fired at **+76 s**. **Roughly one release in five.**
  - **The choice he was offered and what he picked.** (a) suppress motion relight after a
    hand LED-off, (b) leave it, (c) suppress only while away or leaving home. **He chose
    (a)**, and chose it **for every hand LED-off — explicitly including an ordinary "I'm
    done" press, not only a departure from the house.**
  - **THIS RE-ADDS A MECHANISM THAT WAS DELIBERATELY DELETED ON 2026-08-07. Recorded as a
    reversal, with the original reasoning quoted rather than edited away.** REQ-HOUSE-023
    decision 2 said, verbatim: *"**The anti-relight `manual_override` mechanism is DELETED
    ENTIRELY** — one override per room, not two. **Cost he accepted, and it is the largest one
    here:** switching the lights off by hand on a short visit now lets your own exit movement
    switch them back on. That is precisely what REQ-HOUSE-012 and REQ-CT-003 existed to stop,
    and the common toilet's own measured record for that mechanism was **7 saves to 3 hurts**
    — i.e. it was doing more good than harm in that room when it was deleted. He chose
    simplicity over that margin."* **The cost he accepted then is the harm he is now asking to
    fix.** REQ-HOUSE-023 is left exactly as it was written; it is history and it stays true.
  - **Is it the SAME mechanism returning? PARTLY — and this was checked against the deleted
    YAML itself (`git show a2c6152~1:automations.yaml`), not inferred from the register,
    because this area's history has already been misdescribed once.** What the deleted rules
    (`1786025520001` / `1786320000004`, feeding `timer.mt_manual_override` /
    `timer.ct_manual_override`) actually did:
    - **Trigger: ANY of the room's lights going `on → off`** — the LED *and* every downlight —
      not the LED alone.
    - **Ownership guard** (null `parent_id`, context id in no automation / script /
      conversation slot), a **day gate 06:00–23:00**, and a **20-minute** timer (1 h until
      2026-08-07).
    - **AND — the point that matters most here — it deliberately did NOT arm on a release
      press.** Its third condition was `{{ not is_state('timer.mt_shower_hold','active') }}`,
      added 2026-08-06 with this stated reason: *"A hand-pressed LED off during a hold IS the
      latch release, i.e. 'I am done and leaving' … Letting that same press arm a 20 min
      override as well would suppress motion lighting for the NEXT visitor for no stated
      reason."*
    **So: for a short-visit "I'm done" press, R1b is the same mechanism coming back, and
    REQ-HOUSE-023 decision 2 is being reversed. For a press that ENDS A LONG VISIT, R1b is
    NEW — the old design explicitly excluded that case.** The old exclusion's reason was "no
    stated reason"; **Keith has now supplied the reason** (his own exit re-trips the P2 and
    relights the room he just switched off). That is a legitimate change of facts, not a
    contradiction — but the next person to read the deleted rule must not conclude the old
    design already did this.
  - **A CONDITION ON THIS REQUIREMENT, not a formality.** He was told, and accepted, that the
    design must **state why it is safe this time.** ha-architect is producing that
    justification, and **has been instructed to recommend AGAINST despite his choice if the
    original failure mode still applies.** Until that justification exists and is recorded
    here, **R1b is agreed but not approved for build.**
  - **DURATION IS NOT DECIDED.** He gave no number. ha-architect is deriving one from the P2
    re-trip distribution. **What is already known: 60 s is too short** — the observed case
    re-fired at **+76 s**.
  - **Acceptance tests for R1b, written now so the negative cases cannot be skipped:**
    - **R1b-T1 — a DIFFERENT person entering during the suppression window still gets
      light.** Someone who did not press the switch walks in mid-window. **State exactly how
      they get light** (wall press? window expiry? a second motion after N seconds?) and prove
      it. **This is the failure mode the whole mechanism risks re-creating and it must not be
      answered by "they can use the wall plate" without Keith agreeing that in writing.**
    - **R1b-T2 — clean expiry.** After the window ends with no further presses, ordinary
      motion lighting resumes **immediately and in full**, with no residual suppression and no
      stale timer left behind.
    - **R1b-T3 — a restart mid-window.** HA restarts while suppression is active: record
      whether the window survives, and confirm the room is not left permanently suppressed —
      the failure this house has already suffered with stale flags.
    - **R1b-T4 — a hand LED-ON inside the window.** A press-on during suppression must
      **arm a long visit and light the room normally** (REQ-HOUSE-025's core behaviour); the
      suppression must never swallow it.
    - **R1b-T5 — both rooms, one edit, twin diff IDENTICAL** (REQ-HOUSE-022).
  - **Status of R1b: AGREED IN PRINCIPLE 2026-08-11, NOT BUILT, conditional on the safety
    justification.** Ship order given by the architect: **R1 / R1a first, then R1b and the
    release-leg hatch.** *(Note: "R1a" is named in the instruction but is not identified
    anywhere in this register — whoever ships it should say what it was, or the ship order
    cannot be verified after the fact.)*

  **DECISION 2 — the release-leg context hatch: APPROVED 2026-08-11.**
  - **The deferral recorded earlier the same evening (why/trade-offs item 4) is CLOSED**, by
    Keith, on evidence.
  - **What he was shown: 2 of the 7 measured episodes never started a release run at all**,
    because HA's 5-second context inheritance stamped the press — **the same root cause as the
    arm-side defect, on the other leg.**
    - **MT 2026-08-03 22:34:45**, dt **2.46 s** from HA's own command — room stayed lit a
      further **16.0 minutes**.
    - **CT 2026-08-05 08:19:29**, dt **0.49 s** — a further **6.4 minutes**.
  - **He chose "fix it now."**
  - **The original safety reasoning stays on the record and still governs the design:** *a
    wrong arm costs at most a delayed off; a wrong release costs a dark occupied toilet, in a
    room whose PIR cannot see a still person.* The release side therefore needs a **harder**
    justification than the arm side did — approval to proceed is not approval to copy the arm
    hatch across.
  - **Status: APPROVED 2026-08-11, NOT BUILT.**
- **Delivered by — the behaviour has been live since 2026-08-07 (`a2c6152`, `bc17e2e`,
  `8a2ffe7`), unchanged by `b887e79` / `91b2c57`, and its arming path was repaired on
  2026-08-11 by `4c56e0b` and `ad16485`. **R1b and the release-leg hatch are agreed but NOT
  in this table — nothing has been built for either.** Roles below are stated in this
  requirement's terms.**

  | id / entity | alias (current) | role in THIS requirement |
  |---|---|---|
  | `1786320000001` | MT - Long visit override latch (manual LED) | **the arm gesture in both of Keith's cases, and the release press.** Arm branch: `timer.start` 45:00 **then** `light.turn_on` of the three downlights on the hour ladder, no lux gate, LED deliberately not re-commanded. Release branch: 8 s settle → re-arm guard (aborts if the LED is back on, which is what makes the two-press cheap) → unfiltered solo-press test → `timer.cancel` **then** `light.turn_off`. `mode: queued, max: 5`. **`4c56e0b` 2026-08-11: conditions gained the arm-only hatch (`or` wrapper; both original tests preserved verbatim inside a nested `and`); actions byte-unchanged** |
  | `1786320000003` | CT - Long visit override latch (manual LED) | the same, mirrored on two downlights, same hatch in the same edit (REQ-HOUSE-022) |
  | `1781711024405` | MT - Lights on when dark + motion | **why case B exists at all**: it switches the LED on during a short visit, so a long visit started later is a two-press arm. Carries the active-override bypass on its lux gate |
  | `1781709066696` | CT - Lights on when dark + motion | the same, mirrored |
  | `1785902400002` | MT - Lights off after no motion 4 min | **what an unarmed long visit falls back to** — the rule that darkened the master mid-visit twice today, exactly on time |
  | `1785902400001` | CT - Lights off after no motion 4 min | the same, mirrored |
  | `1786406400001` | MT - Long visit release and catch-all (no motion 30 min / override cap) | **Keith's "catch all automation… after a long period of no motion"** — 30 min quiet or the 45-min cap, three flashes then 30 s of grace. **Also the ONE actor the arm hatch must exclude**: its LED on/off fallback branch plus its terminal `turn_off` toggle the LED six times in one context. `4c56e0b` corrected its `description:`; **logic unchanged** |
  | `1786406400002` | CT - Long visit release and catch-all (no motion 30 min / override cap) | the same, mirrored — and in this room the LED fallback is the **normal** branch, because the CT downlights are usually unavailable |
  | `1786320000002` | MT - Relight downlights while long visit override active | keeps the supplementary lighting up when a downlight goes off with no HA-visible cause during a long visit. **Never fired — and correctly idle, not dead code:** it needs an active override AND a parent-less downlight `on → off` inside it, and overrides have been active only **5.6 h of 259 h** (MT) with zero qualifying events. **`4c56e0b` makes it reachable for the first time** by letting arms succeed, so a first-ever firing is expected behaviour, **not a regression** |
  | `1786320000006` | CT - Relight downlights while long visit override active | the same, mirrored — **4.1 h of 259 h** of active override in the CT, zero qualifying events. Same "first firing is expected" note |
  | `1786500000001` | MT - Cancel long visit override when the room goes dark | stops an armed override running on over a room somebody darkened by voice, app or hub |
  | `1786500000002` | CT - Cancel long visit override when the room goes dark | the same, mirrored |
  | `timer.mt_shower_hold` | MT Long Visit Override | the 45-minute cap the arm starts. Object id frozen — see the helpers table |
  | `timer.ct_shower_hold` | CT Long Visit Override | the same, mirrored |

- **Acceptance tests — written 2026-08-11, both rooms, all observable from the recorder or a
  live read. Results updated the same evening after `4c56e0b`. Summary: A2 and A8 were the
  failing tests, the cause is fixed but NEITHER IS CONFIRMED — no physical press has been
  performed since the reload. A5 was itself defective as written and has been rewritten;
  its second half now FAILS against a real, separate defect.**
  - **A1 — arm from a dark LED, one press.** Room's lights all off, override idle, any lux.
    Press the wall LED on by hand. → Within 2 s: `timer.*_shower_hold` = `active` with
    `00:45:00` remaining, **and** every downlight in that room `on` at the hour's ladder
    value. The LED must show exactly **one** state change (`off → on`) — no second command.
  - **A2 — arm from a lit LED, two presses (Keith's case A).** During a short visit with the
    LED already on, press off, then on. → Net effect identical to A1: the override armed, all
    lights on. Additionally: **no downlight may be commanded off at any point**, and the LED
    must be dark for no more than the press interval. **→ WAS FAILING (0 of 3 on 2026-08-11);
    cause found and fixed by `4c56e0b`; STILL OPEN as a live result.** The fix is verified
    against the loaded config on all 5 predicate cases in both rooms, but **template
    evaluation is not a press.** Close-out: Keith performs the gesture fast — within ~2 s of
    walking in, which is the case that used to fail — and the timer goes `active`.
    **Sharpened form, because the old wording would pass too easily:** the test must be run
    **inside 5 s of HA's own command to that LED**; a press ten seconds after entry always
    worked and proves nothing.
  - **A3 — daylight does not block it.** Repeat A1 with room lux > 50. → Same result; the
    on-rule's lux gate must not prevent the arm branch lighting the room.
  - **A4 — supplementary lighting matches the time of day.** Immediately after A1, read
    `brightness` and `color_temp_kelvin` on each downlight. → They match the hour ladder
    (06–12 → 70% / 4000 K; 12–18 → 80% / 4500 K; 18–21 → 55% / 3000 K; 21–23 → 30% / 2702 K;
    else 12% / 2702 K), and are identical in both rooms.
  - **A5 — release by hand kills the room. REWRITTEN 2026-08-11, because the test as first
    written was itself a documentation defect: it pre-excused the very case that fails.** The
    original wording said "with no other light in that room having moved in the previous 8 s",
    which quietly exempted the failure mode below — so the TEST passed while the REQUIREMENT
    failed. Keith's requirement is **unconditional**: *"there is a physical trigger of turning
    the LED off. that should turn off all lights."* The test is now in two parts.
    - **A5(a) — the settled case.** Override active, no other light in the room moved in the
      previous 8 s, press the LED off. → Within ~9 s: timer `idle`, **then** every downlight
      `off`; the `timer.cancel` row must precede the first `light.turn_off` row. **→ PASS,
      proven live 2026-08-11**: press 22:13:50.023 → `timer.cancel` 22:13:58.031 → three
      downlights off within 350 ms.
    - **A5(b) — the first 8 seconds of a visit. → FAILS. This is an open defect, not a
      caveat.** Walk in (the on-rule lights the room), then press the LED off **within 8 s**.
      → Every light in the room must go off. It does not: the room stays lit until the
      4-minute rule or the catch-all gets it. **Numbers CORRECTED 2026-08-11 — see open
      question 5; the earlier "13 of 54 MT / 5 of 63 CT" counted all hand offs blocked, not
      the ones that were WRONGLY blocked.** The user-facing breach is **7 episodes, ~99
      minutes, over 10.8 days.**
  - **A6 — the no-motion catch-all is the safety net.** (a) Override **active**, motion quiet
    30 min → three brightness-dip flashes, 30 s grace, all lights off, timer cancelled first;
    no `off` state row may appear on any light during the flashes. (b) Override **idle**, a
    light left on, motion quiet → the **4-minute** rule takes it first; the catch-all must not
    double-kill.
  - **A7 — both rooms.** A1–A6 pass in MT and CT, and a normalised structural diff of the two
    latch rules stays IDENTICAL apart from the `ct_`/`mt_` prefix and `light.mt_down_3`.
  - **A8 — the arm never silently fails, measured rather than demonstrated.** Over one week,
    count every hand `off → on` pair on `light.mt_led` and `light.ct_led` and every single
    hand `off → on` from a dark room, and compare each against a `timer.*_shower_hold` →
    `active` row within 20 s. **Target: 100%.** **→ OPEN. The pre-fix record is the baseline
    to beat: `light.mt_led` 12 of 68 presses swallowed (18%) and `light.ct_led` 1 of 76 over
    10 days, and 0 of 3 on 2026-08-11 itself.** Close-out: a clean week after `4c56e0b`, or
    the shortfall handed to ha-analyst. **Do not close this on template evidence.**
- **Status:** **Active — restated and confirmed by Keith 2026-08-11; arming path repaired the
  same evening in TWO commits, `4c56e0b` (the hatch, reloaded 14:58:28Z) and `ad16485` (the
  voice guard the hatch had bypassed, review R1).** The behaviour has been built and live
  since 2026-08-07. Live sweep after both reloads: all **26** automations enabled, all twelve
  toilet rules present with unchanged aliases, both latches `current: 0`, both timers `idle`,
  and all six MT/CT pairs diffing IDENTICAL.
  **Two things are deliberately NOT claimed here.** (1) The arm fix is **unconfirmed by a
  physical press** — A2 and A8 remain open. (2) The **release leg has a separate open
  defect** (A5(b), open question 5) which contradicts Keith's stated requirement and is
  **not** addressed by `4c56e0b`.
- **Open questions:**
  1. **CLOSED 2026-08-11, same day — root cause found, proven at trace level, and fixed by
     `4c56e0b`.** It was **HA's 5-second context inheritance**, not the device, not the
     gesture and not Keith: for 5 s after HA's own command to the LED, a genuine wall press
     is stamped with HA's context and was rejected by *both* ownership guards. Full account
     under **"The defect — root cause, proven"** above; the fix and its residuals under
     **"The fix"**. **What is NOT closed is the live confirmation** — no physical press has
     happened since the reload, so acceptance tests A2 and A8 stay open. The original
     evidence is kept below **verbatim and unedited**, because it is what the diagnosis was
     built from and because it shows the failure signature a reader may need to recognise
     again. **Times are local (SGT); it was written before the cause was known, so it
     attributes nothing.**
     - **Morning.** 07:02:05.150 the on-rule lights the LED on motion (short visit).
       **07:02:07.266 `light.mt_led` off, 07:02:07.771 on — a 505 ms hand off-then-on, i.e.
       exactly Keith's case A.** No `timer.mt_shower_hold` row follows. The P2 goes `off`
       07:06:20.386, and the 4-minute rule darkens the room at **07:10:20.5**, 240.15 s later
       — correct for an unarmed room, and the failure Keith felt. The override finally goes
       `active` at **07:11:02.605** with **no `light.mt_led` edge before it** (the next LED
       `on` is 07:11:06.716, 145 ms behind a P2 `on`, i.e. the on-rule) — consistent with his
       account of arming from the app.
     - **Evening, first attempt.** 21:57:56.277 LED on by the on-rule; **21:57:58.481 off,
       21:57:58.925 on — a 444 ms hand off-then-on.** No timer row. P2 `off` 21:59:26.485 →
       lights off **22:03:26.6**, again 240 s on the nose.
     - **Evening, recovery.** The override goes `active` at **22:03:45.797**, again with **no
       LED edge in the preceding 16 s** — the app arm. The rest of that visit worked exactly
       as specified: hand LED off at 22:13:50.023 → timer `idle` 22:13:58.031 → all three
       downlights off 22:13:58.14–.38. **The release leg is not in doubt.**
     - **A third failed gesture the same night, not reported by Keith but in the record.**
       22:23:06.067 off → 22:23:06.920 on (853 ms): no timer row. The latch **did** run its
       actions on the *next* press (`last_triggered` 22:23:12.605, the LED off), so the rule
       was loaded, enabled and reachable at that moment.
     - **Two facts that any diagnosis must fit, stated without interpretation.** (i) The three
       failed gestures had off→on intervals of **0.44 s, 0.51 s and 0.85 s**; no successful
       hand arm was recorded today for comparison. (ii) `1786500000001` (MT dark-cancel) shows
       `last_triggered` **22:23:06.068**, 852 ms before the third failed arm press.
     - **Not yet checked: whether the common toilet shows the same.** Its latch ran at
       21:00:33 local today; no CT arm/no-arm analysis has been done. **REQ-HOUSE-022 means
       any fix lands in both rooms regardless.**
     *(End of the original, unedited evidence. **The later measurement answered the CT
     question:** `light.ct_led` lost only **1 of 76** presses against the master's **12 of
     68** — same rules, different human timing. And the fix did land in both rooms in one
     edit, as the directive requires.)*
     **Close-out — PARTLY MET.** The investigation reported a root cause and it is recorded
     above; **what remains is A2 and A8 passing for a week.**
  2. **CLOSED 2026-08-11 — AND ITS PREMISE WAS WRONG, which is worth more than the answer.**
     This question asked whether the **interval between Keith's two presses** (0.44–0.85 s in
     the failures) was part of the requirement, and warned that no debounce should be designed
     before he answered. **The interval is irrelevant.** The discriminator was never
     press-to-press timing; it was **time since HA's own last command to that LED** — the
     5-second context-inheritance window. **Keith needs no gesture discipline of any kind, and
     no debounce or timing constant was invented** (the fix is purely structural).
     **The lesson this register should keep:** the obvious human-shaped hypothesis — "he
     pressed too fast" — pointed at the user, and it was wrong. The measurement that settled
     it (dt from HA's command, n = 144, clean split at 5.00 s) was not the measurement the
     hypothesis suggested. **Not asking Keith to change how he presses was the correct
     outcome**, and it is why the ambiguity was recorded as a question rather than answered
     by invention.
  3. **The frequency of the catch-all has still not been put to Keith in numbers.** He has now
     said he relies on it, which strengthens REQ-HOUSE-023 decision 3, but the measured
     **~20 flash-and-kill events a week across both toilets** (REQ-HOUSE-023 open question 8)
     has never been stated to him. Close-out: the number is put to him and he accepts it or
     asks for the rule to be gated on an active override.
  4. **Both relight rules have still never fired — and they were NOT dead code, they were
     unreachable.** `last_triggered: None` on `1786320000002` and `1786320000006`, re-verified
     live 2026-08-11. Each needs an **active override** AND a parent-less downlight
     `on → off` inside it, and overrides have been active only **5.6 h of 259 h** in the
     master and **4.1 h of 259 h** in the common toilet, with **zero qualifying events**.
     **`4c56e0b` makes them reachable for the first time**, by letting arms actually succeed.
     **A first-ever firing is therefore expected behaviour and must not be reported as a
     regression.** This restates REQ-HOUSE-023 open question 7, whose "unexplained rather than
     reassuring" wording is now explained. Close-out: an occurrence is observed, or a longer
     run of override time still produces none.
  5. **NEW OPEN DEFECT, 2026-08-11 — a hand LED-off in the FIRST 8 SECONDS of a visit does
     not darken the room, and that contradicts Keith's stated requirement.** He said, without
     qualification: *"there is a physical trigger of turning the LED off. that should turn off
     all lights."* The latch's unfiltered solo-press test compares the downlights'
     `last_changed` against `led_ts − 8` — and on a fresh visit **the on-rule's own entry
     `turn_on` has just moved them**, so the release is blocked and the room stays lit until
     the 4-minute rule or the catch-all gets it.
     **NUMBERS CORRECTED 2026-08-11 — the first version of this entry ("13 of 54 MT, 5 of 63
     CT") counted every hand off the solo test blocked, which is not the same as the ones it
     blocked WRONGLY. Corrected breakdown, of strict-hand LED-off presses:**
     - **Blocked by the solo test: 12 MT and 3 CT.**
     - **Of those, 8 MT + 1 CT were CORRECT rejections** — a genuine `on → off` grouped off,
       i.e. the guard doing its job.
     - **4 MT + 1 CT were the defect** — an `off → on` downlight movement, which is the entry
       rule lighting the room, not a grouped off.
     - **1 CT was an `unavailable → on` Matter recovery** that should also have released.
     - **User-facing breach: 7 episodes, ~99 minutes, in 10.8 days**, including **MT
       2026-08-09 09:17 burning the full 45-minute cap with the override armed**, and **MT
       2026-08-10 08:30 apparently ended by Keith cutting the wall gang** — i.e. he has
       already worked around this by hand.
     **Arithmetic flag, recorded rather than smoothed over:** the component counts above
     (4 MT + 1 CT defect + 1 CT recovery = **6**) do not obviously sum to the **7** episodes
     quoted, and the two never-started-release episodes under Decision 2 would make **8**.
     The figures are recorded exactly as relayed; **the episode list should be attached here
     when it is available** so the count can be reconciled. This register has already been
     burnt once by a headline number that did not survive re-measurement (REQ-HOUSE-024).
     **A FINDING THAT REFRAMES THE HOUSE'S ASYMMETRY DOCTRINE, and it should not be buried.**
     The doctrine quoted all over this register — *"a wrong arm costs at most a delayed off, a
     wrong release costs a dark occupied toilet"* — is what justifies the release leg being
     stricter than the arm leg. Measured against the record: **in 9 of the 9 correct
     rejections the room was ALREADY DARK** (every downlight off within 0–7 s) **and the
     override timer was idle or did not yet exist.** So the strictness has, to date, **avoided
     zero measured harm**, while **costing ~99 minutes of a room staying lit after it was
     told to switch off.** That does not make the doctrine wrong — it is insurance against a
     case that has not happened yet, in a room whose PIR cannot see a still person — but
     **nobody may quote the doctrine as if it were carrying measured weight.**
     **OPEN, and it is a question for Keith, not for an agent:** he accepted this trade in the
     abstract on 2026-08-07 (REQ-HOUSE-023 defect F1) and **has still never been shown these
     numbers.** Close-out: the 9-of-9 result and the ~99 minutes are put to him, and he either
     re-affirms the strict release guard or asks for it to be loosened. **His 2026-08-11
     approval of the release-leg hatch (Decision 2) is a partial answer but not this one** —
     that hatch is about presses the rule never saw, whereas this is about presses it saw and
     deliberately rejected.
     **Three things must be said plainly about it.** (i) **It is not caused by `4c56e0b` and
     is not fixed by it** — the fix was arm-only by design. (ii) **The obvious fix is
     forbidden:** filtering the solo test to downlights that are `off`/`unavailable` was tried
     on 2026-08-07 and reverted the same day because it **fails open** and can black out an
     occupant mid-shower (REQ-HOUSE-023 defect F1). Anyone re-proposing it must read that
     first. (iii) **This register's own acceptance test hid it.** A5 as originally written
     said "with no other light in that room having moved in the previous 8 s" — which
     pre-excused exactly this case, so **the test passed while the requirement failed**. That
     is a documentation defect and it has been corrected: A5 is now A5(a) PASS and A5(b) FAIL.
     **DO NOT CONFUSE THIS WITH DECISION 2.** Two different things break the same leg:
     **this** defect is the **solo-press test** rejecting a press it *did* see (the 8-second
     downlight-movement window), while **Decision 2's release-leg hatch** is about presses the
     rule **never saw at all**, because HA's 5-second context inheritance stamped them.
     **Approving the hatch does not fix A5(b)**, and a reader who assumes it does will close
     an open defect that is still live.
     Close-out: an ha-analyst pass proposes a fix that is not the reverted filter, Keith
     agrees the trade-off, and A5(b) passes in both rooms.
  6. **NEW, OPEN — Matter/Thread degradation is now interfering with this requirement, and
     one interaction is genuinely dangerous.** On 2026-08-11 `light.ct_down_1`/`_2` were
     `unavailable` **08:03:18 → 19:47:48 (11.7 h)** and `light.mt_down_1/2/3` were
     `unavailable` **20:30:34 → 21:58:16 (88 min)**. The consequence for this entry: the
     master's on-rule fired at **21:57:56** into **three dead nodes**, so Keith walked into a
     toilet lit **by the LED alone** — the probable human reason he reached for the switch two
     seconds later. **The interaction to watch, not yet observed but live:** an arm that
     succeeds while the downlights are unavailable leaves the room with an **override armed
     over a dark room**, and the dark-cancel rule will **not** clear it, because the LED is
     on. The room then sits held-and-dark until the 45-minute cap or the catch-all.
     Close-out: the underlying availability problem is diagnosed (REQ-HOUSE-024 open question 3
     — the gang/Thread-router mechanism — and REQ-HOUSE-015), and this interaction is either
     observed and handled or shown to be unreachable.
  7. **R1b IS AGREED BUT UNDER-SPECIFIED — three things Keith has not said, and none of them
     may be invented.**
     a. **How long does the suppression last?** He gave no number. **60 s is already known to
        be too short** (the observed re-trip at +76 s). ha-architect is deriving it from the
        P2 re-trip distribution. Close-out: the number and its derivation are recorded here.
     b. **Does it apply AT NIGHT? — a genuine conflict with a recorded earlier preference,
        and it must be put to him rather than resolved by whoever builds it.** Keith's words
        this time carry no time qualification. But the deleted mechanism was day-gated
        **06:00–23:00**, and the deleted rule's own description gives the reason in his name:
        *"Night manual off does not start the timer — Keith wants motion to always relight at
        night (2026-08-02)."* **A night-time suppression would reverse that too, and he has
        not been asked.** Close-out: he answers, and the answer is recorded here.
     c. **What does a second person do?** R1b-T1 exists precisely because "they can use the
        wall plate" is an answer Keith has to agree to explicitly, not one a design may assume.
     **Until (a) and (b) are answered and the safety justification exists, R1b is agreed but
     NOT approved for build.**
  8. **The release-leg hatch is approved but its design is not written, and it needs a harder
     justification than the arm side did.** Keith approved the direction on 2026-08-11
     (Decision 2); what does not yet exist is the argument that a widened release test cannot
     darken an occupied toilet. **Two constraints already on the record apply to it:** the
     R1 lesson — **a widened ownership test must re-state every guard it bypasses**, voice
     included — and the fact that the release leg, unlike the arm leg, has **no cap, no
     catch-all and no dark-cancel** standing behind it to bound a mistake. Close-out: the
     design and its safety argument are recorded here before any build.

### REQ-HOUSE-026 — Leaving home must never leave the TV switched ON; if the house cannot tell whether the TV is on, the TV comes out of the departure altogether — [STATED 2026-08-11; A FIX SHIPPED 2026-08-12 IN `4aaaa4a` — THE ENTRY BELOW STILL DESCRIBES THE PRE-FIX POSITION AND A SYNC PASS IS OWED]

> **Record-mode note, 2026-08-12 (REQ-HOUSE-028 pass).** Commit `4aaaa4a`
> (2026-08-12 00:21:59 +0800, `scripts.yaml`) gated the departure's TV step behind a strict
> `{{ is_state('media_player.tv', 'on') }}` `if/then`, and its `description:` records the
> mechanism as proven: samsungtv sends Samsung's `KEY_POWER`, **a toggle**, which wakes an
> already-off set — *"proven 7 of 7 against the dlna_dmr twin `media_player.tv_65_oled`"*,
> worst case **58.9 minutes** of TV running after a departure. **Everything below this note
> was written on 2026-08-11 and describes the position before that commit.** It has been
> left untouched rather than rewritten, because reconciling it — re-statusing the entry,
> updating Delivered by, and re-running A1–A5 against the shipped code — is a Sync pass, not
> a Record pass. Do not read the "not implemented" statements below as current.

- **Stated:** 2026-08-11, Keith, **verbatim**: *"there was another thing too, in the leaving
  home protocol, the TV always switches on. Partly because it is on off settings most of the
  time. If HA is unable to tell if the TV is on or off, please leave it out of the leaving
  home protocol."* He asked for the full pipeline, not a note — *"Please check the codes, test
  and review them"* (the same sentence covers REQ-HOUSE-027).
- **Behaviour:** Telling the house you are leaving must never end with the television
  switched on. That is the whole of the requirement's floor and it holds regardless of how it
  is achieved.
  **Above that floor Keith stated a decision RULE, and it is conditional on a question that
  is still open — record the condition, not a presumed answer:**
  - **If Home Assistant CAN reliably tell whether the TV is on or off**, the TV stays in the
    departure and must be switched **off** with the lights — REQ-HOUSE-016 stands unchanged.
  - **If Home Assistant CANNOT reliably tell**, the TV is **removed from the leaving-home
    protocol entirely**. Not made conditional, not retried, not moved to another command —
    removed. That is Keith's instruction in his own words.

  **The trigger for the rule is therefore a capability question about the samsungtv
  integration, and nobody has answered it yet.** Until it is answered, this requirement is
  open and REQ-HOUSE-016 is under review rather than superseded.
  **What must NOT happen:**
  - **The departure must not wake the television.** A TV woken by the leaving-home command in
    an empty flat is worse than a TV left alone: it burns, and it is a bright optical source
    in the living-room camera's field of view, which is the arrival trigger — so a wake can
    also false-fire the coming-home welcome and disarm House Away (REQ-HOUSE-005, and the
    2026-08-04 reviewer note under REQ-HOUSE-016 predicted exactly this class of event).
  - **Nothing may be built that CONDITIONS on `media_player.tv` state** while the reliability
    question is open — that caution has stood since 2026-08-04 (REQ-HOUSE-016 open question 3)
    and this report is a reason to keep it, not to drop it.
  - **The stale twin must not be wired in.** `media_player.tv_65_oled` is a dead `dlna_dmr`
    duplicate of the same set and must never be used as a control target. It may be **read**
    as corroborating evidence during this investigation (see below) — that is not the same as
    wiring it.
  - **The media step must never be able to stall or abort a departure.** It carries
    `continue_on_error: true` today; whatever replaces it must be at least as safe, because
    the steps after it close the living-room blind and arm House Away.
  - **No new "fix" may quietly widen scope.** Adding the TV to the 5-minute away sweep, or to
    the coming-home routine, is still out of scope by design (REQ-HOUSE-016) and would need
    Keith's word, not an implementer's judgement.
- **What was actually measured, 2026-08-11 (evidence, not diagnosis — the mechanism is
  ha-analyst's to establish):**
  - **The defect is real and reproduced three times.** Of the **7 departures since the TV
    joined HA on 2026-08-04**, three were followed by the TV going `on` with no human near it:

    | `script.leaving_home` start (local) | run length | what the TV did |
    |---|---|---|
    | 2026-08-04 21:03:52 | 7 s | **`on` at 21:04:18** — 26 s after the run — and **stayed on 59 minutes**, to 22:02:58. House Away was armed 21:03:59 and disarmed 21:15:52, so the set burned in a flat that HA believed empty |
    | 2026-08-05 08:20:53 | 60 s | no change (TV `off` before and after) |
    | 2026-08-06 08:21:33 + 08:21:47 | 10 s / 3 s | `unavailable` 08:21:50 → **`on` 08:21:55** → `off` 08:22:02 |
    | 2026-08-07 11:39:58 | 22 s | no change |
    | 2026-08-07 17:01:57 + 17:02:10 | 7 s / 2 s | no change |
    | 2026-08-09 10:42:09 + 10:42:28 | 7 s / 7 s | no change |
    | 2026-08-11 08:14:43 | **78 s** | **`on` at 08:16:20**, `off` at 08:17:20 — and it was not alone: the dead twin `media_player.tv_65_oled` came up `unavailable → unknown → idle` at **08:16:02**, and `media_player.jbl_bar_300mk2` went **`playing` at 08:16:10** |

  - **Three independent entities woke in eighteen seconds on 2026-08-11** — the twin, the
    soundbar, then the TV. Whatever happened, it was the set's whole AV chain coming up, not a
    reporting artefact in one integration.
  - **The 2026-08-11 departure took 78 seconds, and about 75 of them are unaccounted for
    between the lights and the blind.** The last light went off at 08:14:46; the next step in
    the script to leave a trace, `script.lr_zip_close`, did not run until **08:16:01**. The
    only step between them is the `media_player.turn_off` on `media_player.tv`. Six other
    departures completed in 2–22 s. **This is an observation with an obvious suspect, and it
    is deliberately not being called a diagnosis here.**
  - **"Always" is Keith's word and HA's record says 3 of 7** — put to him as open question 4
    rather than corrected behind his back. HA only records what the integration reports; a
    wake shorter than a poll interval would leave no row at all, so the record is a floor, not
    a count.
  - Live read 2026-08-11 23:0x: `media_player.tv` = `off` (last changed 22:50:30 local),
    `media_player.tv_65_oled` = `unavailable`, `remote.tv` present and mirrored the TV's `on`
    at 08:16:20.
- **Why / trade-offs:**
  1. **The standing caution of 2026-08-04 was well founded, and this is the same underlying
     problem arriving from the opposite direction.** On day one the entity read `off` from
     20:32 while Keith was believed to be watching — *HA's model said off, the set was on*.
     Today's report is *HA commands off, the set comes on*. Both are one fault: **Home
     Assistant's picture of this television's power state does not match the set's.** The
     2026-08-04 note said not to condition on `media_player.tv` until those reads were
     explained; they never were, and this entry is the bill for that. Anyone tempted to close
     REQ-HOUSE-016 open question 3 as stale should read this paragraph first.
  2. **Keith's own explanation is worth preserving because it is a user-side theory that fits
     the evidence:** *"Partly because it is on off settings most of the time"* — i.e. the set
     spends most of its life in a standby state that HA reads as `off`, and an off command
     aimed at something already off is exactly the situation in which a power command behaves
     as a toggle. He is describing a toggle, in household words.
  3. **The accepted cost of the removal branch, stated plainly so nobody re-litigates it
     later:** if the TV comes out of the leaving-home protocol, a television genuinely left on
     stays on for the whole departure — nothing else sweeps it (REQ-HOUSE-016 kept the TV out
     of the away backstop deliberately, because a kid at home may be watching). Keith has
     chosen "leave it alone" over "wake it by accident", and given that a wake costs 59
     minutes of an empty flat's TV plus a possible false arrival, that is a coherent trade.
  4. **Removing the TV would not roll REQ-HOUSE-016 back to nothing** — the requirement Keith
     stated on 2026-08-04 ("add it to the leaving home automation, to turn it off") would
     become **blocked on hardware/integration capability**, not withdrawn. If the samsungtv
     integration or the TV's settings later give a reliable read, it comes back.
- **Delivered by:** **nothing yet — this requirement is not implemented.** The components in
  play, for the investigation to work against:

  | id / entity | alias | role |
  |---|---|---|
  | `script.leaving_home` | Leaving Home | carries the step under review: `media_player.turn_off` on `media_player.tv`, `continue_on_error: true`, positioned after the 32-light sweep and before `script.lr_zip_close` — REQ-HOUSE-016 |
  | `media_player.tv` | TV | the real set (platform `samsungtv`, `device_class: tv`, supported_features 24509). **The entity whose reliability is the open question** |
  | `remote.tv` | TV | samsungtv companion remote; not used by any requirement today, but it mirrored the 08:16:20 wake and is therefore evidence |
  | `media_player.tv_65_oled` | TV 65" OLED | the stale `dlna_dmr` twin. **Not wired, must not be wired** — but its 08:16:02 wake is independent corroboration |
  | `1786026600001` | House - Coming home welcome (LR camera) | the rule a TV wake can false-fire (REQ-HOUSE-005) |

- **Status:** **Active — OPEN, investigation in flight** (stated 2026-08-11; ha-analyst
  engaged the same evening). No config change has been made. REQ-HOUSE-016 remains Active but
  under review — see its heading.
- **Acceptance tests** (all currently **UNRUN**):
  - **A1 — the negative test, and it is the load-bearing one. Running `script.leaving_home`
    must NEVER result in the TV being ON.** Over **5 consecutive real departures**, in the
    **10 minutes** following each run: `media_player.tv` records **zero** `on` rows,
    `remote.tv` records zero `on` rows, `media_player.tv_65_oled` does not leave
    `unavailable`, and `media_player.jbl_bar_300mk2` does not enter `playing`. Any one of
    those four is a FAIL. (The three companions are in the test because on 2026-08-11 they
    moved first — testing `media_player.tv` alone would have a 14-second blind spot.)
  - **A2 — the capability question the whole rule hangs on: can HA tell whether this TV is on
    or off?** Over **≥5 days of ordinary use**, at **≥10 sampled moments** spread across
    evenings and daytime, `media_player.tv`'s state is compared against ground truth (Keith
    saying so, or the set's own screen). **Any single mismatch = UNRELIABLE = the removal
    branch fires.** Pass requires 10 for 10. The 2026-08-04 day-one read (`off` from 20:32
    while believed watching) already counts as one recorded mismatch and must be re-tested,
    not assumed cured.
  - **A3 — the positive branch, attemptable ONLY if A2 passes.** With the TV genuinely on and
    confirmed on, a departure leaves it `off` within 60 s, and it stays `off` for 10 minutes.
  - **A4 — the removal branch, attemptable only if A2 fails.** `media_player.tv` and
    `remote.tv` appear **nowhere** in `scripts.yaml` or `automations.yaml` (grep, zero hits);
    a departure completes with the TV untouched; REQ-HOUSE-016 is re-statused
    `Superseded by REQ-HOUSE-026` with a standalone restatement of what survives.
  - **A5 — the departure must not be slowed by the TV step.** `script.leaving_home` completes
    within **20 s** of its start, and `input_boolean.house_away` goes `on` in the same run, on
    5 consecutive departures. *(Scribe-derived from the 78 s measurement above, NOT stated by
    Keith — see open question 5.)*
- **Open questions:**
  1. **The rule's own trigger is unanswered: is `media_player.tv` reliable?** That is A2, and
     until it returns a verdict neither branch of Keith's rule can be executed. Close-out: A2
     completes and Keith is told which branch fired.
  2. **Would a narrower fix satisfy him, or did he mean removal literally?** Two candidates
     exist that are not "remove": (a) send the off only when HA reads the TV `on` — but that
     **conditions on the state the caution forbids**, so it is self-defeating unless A2 passes
     first; (b) use a discrete power-off command rather than a power key, if the integration
     or the set exposes one. **Neither is recorded as agreed.** Close-out: Keith is shown the
     options and either picks one or confirms plain removal.
  3. **REQ-HOUSE-016's own two older open questions are now evidence-bearing and must not be
     closed casually.** The stale twin `media_player.tv_65_oled` was going to be offered for
     deletion — **do not delete it while this investigation runs**, it is the independent
     witness that woke at 08:16:02. And the "should the TV join the away sweep?" question now
     has a concrete argument on each side: a sweep would have ended the 59-minute burn of
     2026-08-04, but a sweep that toggles is a sweep that wakes it every five minutes.
     Close-out: both are put to Keith **after** A2 returns.
  4. **"Always" versus 3 of 7.** Keith says the TV *always* switches on; HA's recorder shows
     it on 3 of the last 7 departures. He may be seeing wakes too short for HA to record, or
     wakes on departures made another way. Close-out: the numbers are put to him and he says
     whether it matches what he sees at the set.
  5. **The 78-second departure is unexplained and was never reported by Keith.** Six other
     departures took 2–22 s. If the media step really is blocking for ~75 s, then for that
     whole time the blind is still open and House Away is not armed — a person who walks out
     on the command's completion is fine, but a person who walks out on the *lights going out*
     leaves an unarmed house behind them. Close-out: ha-analyst explains the gap, and Keith is
     asked whether A5's 20 s budget is a requirement or a scribe's invention.

### REQ-HOUSE-027 — Leaving home must switch ALL the fans off — [STATED 2026-08-11; REVERSES THE DELIBERATE FAN EXCLUSION OF 2026-08-02; BUILT 2026-08-12 IN `4aaaa4a` — THE ENTRY BELOW STILL DESCRIBES THE PRE-BUILD POSITION AND A SYNC PASS IS OWED]

> **Record-mode note, 2026-08-12 (REQ-HOUSE-028 pass).** Commit `4aaaa4a`
> (2026-08-12 00:21:59 +0800, `scripts.yaml`) added to `script.leaving_home` a single
> `fan.turn_off` with `continue_on_error: true` over **all seven** fans, and — answering
> open question 2 below — added **six fan light kits** to the light sweep
> (`light.living_room_living_room_fan`, `light.living_room_living_balcony_fan`,
> `light.bedroom_2_bedroom_2_fan`, `light.bedroom_3_bedroom_3_fan`,
> `light.master_bedroom_master_bedroom_fan`, `light.master_bedroom_master_balcony_fan`,
> `light.kitchen_yard_fan` — seven, in fact). Its `description:` records that Keith was shown
> the sleeping-child rationale and the live cases (**BR2 kids' fan at 60%, MBR fan on**) and
> **accepted the risk with no bedroom exemption** — which is the confirmation this entry's
> Why/trade-offs point 2 asked for, obtained before it shipped. One fan call rather than
> seven because they are all Tuya **cloud** devices and each round trip is another chance to
> stall the departure. **Everything below this note was written on 2026-08-11 and describes
> the position before that commit** — reconciling it, and running B1–B5, is a Sync pass.

- **Stated:** 2026-08-11, Keith, **verbatim**: *"another thing about the leaving home protocol
  is that the fans are not triggered to be off-ed. Please check the codes, test and review
  them."* Scope asked and **answered by Keith the same day, verbatim**: *"all fans should turn
  off when the leaving home command is given."*
- **THIS REVERSES A DELIBERATE DECISION, AND THE REVERSAL IS THE POINT OF THIS ENTRY.** The
  fans were not forgotten. They were excluded on purpose on **2026-08-02**, on the day the
  command was written, and the exclusion has been restated in the config and in this register
  every time either was touched since. **The original words, quoted exactly:**
  - `script.leaving_home`'s own `description:`, written in commit `418dd81` (2026-08-02
    22:35:47 +0800) and still present in `scripts.yaml` today, unchanged in this respect:
    *"Deliberately NOT touched: the \*\_power wall gangs (cutting them makes smart devices
    unavailable), every unrenamed aqara_wall_switch_h1_pro_\* gang (the 2026-07-26 rename
    walkaround is unfinished, so their loads are unknown -- add confirmed dumb-load gangs once
    it resumes), **all fans (kids may be sleeping under one)**, the BR2 kids' spots, guest mode
    (a multi-day state that outlives one departure), and camera/voice hardware."*
  - The same commit's message: *"Untouched by design: \*\_power gangs, unrenamed h1_pro gangs
    (loads unknown until the rename walkaround resumes), **fans**, BR2 kids' spots, guest
    mode."*
  - REQ-HOUSE-004's **Why / trade-offs**, unchanged since backfill: *"Away can be armed with
    kids asleep at home — the fan/BR2 exclusions exist exactly for that; the away defences
    (REQ-HOUSE-008/009) carry the same exclusions."*

  **Keith is overriding that decision as of 2026-08-11.** REQ-HOUSE-004 has NOT been rewritten
  to pretend it always said so — it carries a dated amendment pointing here, and its original
  exclusion text stands as written. Whoever wrote the exclusion had a reason, and the next
  person needs to see both the reason and the day it was overruled.
- **Behaviour:** When you tell the house you are leaving, every fan in the house switches off,
  along with the lights. **All of them, unconditionally — no room is exempt and no type of fan
  is exempt.** That is Keith's instruction in his own words and it is deliberately not
  softened here.
  **What must NOT happen:**
  - **No power gang may be cut to achieve this.** Keith reversed the *fan* exclusion; he said
    nothing about the gangs, and the gang exclusion of 2026-08-02 stands for the reason it was
    written — cutting a `*_power` gang makes the smart devices behind it `unavailable`, and in
    several rooms those devices are the Thread routers that keep the motion sensors alive
    (REQ-HOUSE-015, REQ-HOUSE-002). The **study fan has no controllable entity at all** — it
    is a dumb motor behind `light.study_fan_power` — so it is **out of reach of this
    requirement by construction**, not by exemption. Same for anything behind
    `light.br2_fan_power`.
  - **The BR2 kids' spots stay excluded.** They were named separately in the 2026-08-02
    exclusion and Keith reversed the fans only. `light.br2_strip_wardrobe` is already in the
    departure sweep; `light.br2_spot_*` are not, and nothing here changes that.
  - **An unavailable fan must never abort the departure.** `fan.kitchen_yard_fan` has been
    `unavailable` at **every one of the last 8 departures** and is `unavailable` now. The new
    step must carry `continue_on_error: true` — the steps after it close the living-room blind
    and arm House Away, and REQ-HOUSE-004 already records that an aborting step there is the
    worst failure this script has.
  - **This is the leaving direction only.** Nothing here says the fans come back on when you
    arrive — see open question 1.
- **Evidence that he is right, verified in the working tree and the recorder 2026-08-11:**
  - **`script.leaving_home` contains no `fan.` action of any kind.** Its sequence is six
    steps: movie mode off, two timer cancels, a 32-entity `light.turn_off`, the TV
    `media_player.turn_off`, `script.lr_zip_close`, House Away on. There is no fan step to be
    broken — the behaviour has simply never existed. (Contrast `script.good_night`, which has
    had a `fan.turn_off` over four fans since 2026-08-02.)
  - **Fans have measurably been left running through departures.** Across the last 8
    departures: the **living-room fan was `on` at 5 of them** (2026-08-04 08:18, 2026-08-04
    21:03, 2026-08-07 11:40, 2026-08-07 17:02, 2026-08-09 10:42); the **master-bedroom fan was
    `on` at the 2026-08-11 08:16 departure** and was still `on` when this entry was written
    ~15 hours later; the **BR2 fan was `on` at the 2026-08-04 21:03 departure**.
  - **A related gap that Keith did NOT report and that this requirement does not by itself
    close: the fan LIGHT KITS are missing from the departure too.** Four ceiling fans carry a
    light kit exposed as a separate `light.*` entity, and **none of the four appears in
    `script.leaving_home`'s 32-light list** — although `script.good_night` does switch them
    off. `light.master_bedroom_master_bedroom_fan` has been continuously `on` since before
    2026-08-10 00:00, straight through the 2026-08-11 departure and away window. REQ-HOUSE-004
    says the command "switches off every named room light"; for these four lights that has
    never been true. Recorded as open question 2 — it is a light, not a fan, so it is not
    covered by "all fans" and must not be smuggled in as if it were.
- **Why / trade-offs:**
  1. **Keith's reason, as given:** the fans are simply not being switched off and he wants
     them off. He did not argue the 2026-08-02 rationale; he overrode it.
  2. **NAMED RISK, ACCEPTED BY KEITH 2026-08-11 — the original hazard is physical and has not
     gone away.** The exclusion existed because **House Away can be armed with children asleep
     at home** — that is the same reasoning that keeps the BR2 spots and the TV out of the away
     defences, and it is not a stale note: at the 2026-08-11 departure the **master-bedroom
     fan was running**, and at the 2026-08-04 21:03 departure the **BR2 (kids') fan was
     running**. Under this requirement both would have been switched off by a departure.
     Keith's "all fans" is an instruction, and it is recorded as accepted risk rather than
     deleted — but note honestly that it is a general instruction, not evidence that he
     weighed this specific case. **Anyone implementing this should make sure he has heard the
     sentence "this switches the fan off above a sleeping child in BR2 or MBR when you leave"
     before it ships.**
  3. **A second consequence he has not been asked about: the away defences carry the same
     exclusion.** The 5-minute away backstop (REQ-HOUSE-008) sweeps lights only and names fans
     among its deliberate exclusions. So after this change a fan switched on *after* departure
     — by a hub rule, by a person at home, or by a device relighting itself — would not be
     swept. The departure gets tidier; the away period does not. See open question 3.
  4. **`script.good_night` is the design precedent and it is deliberately NARROWER than what
     Keith has just asked for.** Good night switches off four fans (LR, living balcony, BR3,
     yard) and explicitly leaves the bedroom fans alone — *"Bedroom fans and lights (MBR, BR2)
     are untouched - people are sleeping under them."* **Leaving home will now be broader than
     good night.** That asymmetry is correct — you are out of the house in one case and in bed
     in the other — but it will look like an inconsistency to the next reader, so it is
     written down here on purpose.
- **Delivered by:** **nothing yet — this requirement is not implemented.** The components in
  play:

  | id / entity | alias | role |
  |---|---|---|
  | `script.leaving_home` | Leaving Home | the command that must gain a `fan.turn_off` step — REQ-HOUSE-004 |
  | `script.good_night` | Good Night | the existing `fan.turn_off` precedent (4 fans, `continue_on_error: true`) — REQ-HOUSE-006 |
  | `fan.living_room_living_room_fan` | Living Room Fan | in scope |
  | `fan.living_room_living_balcony_fan` | Living Balcony Fan | in scope |
  | `fan.master_bedroom_master_bedroom_fan` | Master Bedroom Fan | in scope — **newly in scope by the 2026-08-11 reversal**; not in `good_night` |
  | `fan.master_bedroom_master_balcony_fan` | Master Balcony Fan | in scope — **newly in scope**; not in `good_night` |
  | `fan.bedroom_2_bedroom_2_fan` | Bedroom 2 Fan | in scope — **newly in scope**; not in `good_night`; the kids' fan the exclusion was written for |
  | `fan.bedroom_3_bedroom_3_fan` | Bedroom 3 Fan | in scope |
  | `fan.kitchen_yard_fan` | Yard Fan | in scope — but `unavailable` at all 8 recent departures and `unavailable` now; see open question 4 |
  | `light.study_fan_power` | Study Fan Power | **NOT a target** — the study fan is a dumb motor behind this gang and has no fan entity; switching it would be a gang cut |
  | `light.br2_fan_power` | Bedroom 2 Fan Power | **NOT a target** — same reason |

- **Status:** **Active — OPEN, not built** (stated 2026-08-11; scope confirmed by Keith
  2026-08-11; ha-analyst engaged the same evening). `script.leaving_home` is unchanged.
- **Acceptance tests** (all currently **UNRUN**; the enumeration IS the test — a fan missing
  from this list is a fan that stays on when Keith leaves):
  - **B1 — exhaustive scope test.** After `script.leaving_home` completes, **every one of these
    seven entities reads `off` or `unavailable`**:
    `fan.living_room_living_room_fan`, `fan.living_room_living_balcony_fan`,
    `fan.master_bedroom_master_bedroom_fan`, `fan.master_bedroom_master_balcony_fan`,
    `fan.bedroom_2_bedroom_2_fan`, `fan.bedroom_3_bedroom_3_fan`, `fan.kitchen_yard_fan`.
    Any `on` is a FAIL. The test must be re-derived from a live `fan.*` enumeration each time
    it is run, and **a fan present live but absent from this list is itself a FAIL** — that is
    how "all fans" is kept true as the house changes.
  - **B2 — an unavailable fan must not break the departure.** With `fan.kitchen_yard_fan`
    `unavailable` (its normal condition), a departure still reaches its end:
    `input_boolean.house_away` goes `on` and `script.lr_zip_close` runs, in the same run.
  - **B3 — no gang is cut.** Across the run, `light.study_fan_power` and `light.br2_fan_power`
    do not change state, and no `*_power` entity changes state. Any change is a FAIL.
  - **B4 — nothing else regresses.** The 32 lights of the existing sweep still go `off`, and
    REQ-HOUSE-026's A1 (the TV must not end up `on`) still holds on the same run.
  - **B5 — the fan light kits are NOT silently included.** Until open question 2 is answered,
    a fan's light kit going off is not a pass condition and not a failure — it is recorded and
    reported, so the decision is Keith's rather than a side effect.
- **Open questions:**
  1. **Do the fans come back ON at coming home? NOT ANSWERED — do not infer it.** Keith
     specified the leaving direction only, and the same is true of every other thing the
     departure switches off: `script.coming_home` restores none of them. Close-out: Keith says
     whether arriving home should restore any fan, and if so which.
  2. **The four fan LIGHT KITS — in or out?** `light.living_room_living_room_fan`,
     `light.living_room_living_balcony_fan`, `light.bedroom_3_bedroom_3_fan`,
     `light.kitchen_yard_fan` (and the MBR/BR2 fan lights) are lights, not fans, so "all fans"
     does not reach them; but they are room lights that a departure claims to switch off and
     does not, and `light.master_bedroom_master_bedroom_fan` has demonstrably burned through a
     departure and an away window. Close-out: Keith says whether the departure's light sweep
     should include the fan light kits (`good_night` already includes four of them).
  3. **Should the 5-minute away backstop sweep the fans too?** It excludes them today for the
     same 2026-08-02 reason Keith has now overruled for the departure. He was not asked.
     Close-out: Keith answers; until then REQ-HOUSE-008 is unchanged and a fan started after
     departure stays on.
  4. **What is the "Yard Fan", and is it something that ought to run continuously?** This is
     the one device the accepted-risk note above cannot cover, because Keith has not been shown
     it: `fan.kitchen_yard_fan` / `light.kitchen_yard_fan` have been `unavailable` across every
     recent departure and the whole audit window, so nobody knows whether it is a comfort fan
     or an extract/ventilation fan — and an extract fan is exactly the kind of thing a blanket
     "all fans off" should not silently stop. In practice the instruction is moot while the
     entity is unavailable. Close-out: the device is identified and Keith confirms it is in
     scope, or it is recorded as an exception with his words.
  5. **Why has the yard fan been unavailable so long?** It is `unavailable` at all 8
     departures examined and now. Whether that is a dead device, a cut gang, or Matter/Thread
     degradation (REQ-HOUSE-015, REQ-HOUSE-024 open question 3) is unknown. Close-out: it is
     diagnosed, or Keith says it is decommissioned and it leaves the B1 enumeration by his
     word.

### REQ-HOUSE-028 — Leaving home must also switch off the wall gangs feeding the DUMB lights, and the Study fan — [STATED 2026-08-12; THE THIRD REVERSAL OF THE 2026-08-02 EXCLUSION BLOCK; OPEN, NOT BUILT — AND ONLY A SLIVER OF IT IS BUILDABLE TODAY]

- **Stated:** 2026-08-12, Keith, **verbatim**: *"can we also add the switches that powers the
  dumb lights, study fan to turn off during the leaving home protocol?"* Said within hours of
  commit `4aaaa4a` (2026-08-12 00:21:59 +0800) shipping the fan sweep and the TV gate — i.e.
  he is still walking the departure and naming what he finds still running.
- **Behaviour (asked for; NOT yet the behaviour of the house):** When you tell the house you
  are leaving, the wall buttons that feed the lights with no smart control of their own are
  switched off too, and so is the Study fan. Today the departure switches off only the things
  Home Assistant can address directly; a lamp whose only switch is on the wall keeps burning,
  and so does the Study fan, because the departure was deliberately built never to touch a
  wall button.
  **What must NOT happen — every one of these is a way this change could make the house
  worse, and they are the reason it is recorded as only partly buildable:**
  - **No gang may be cut whose load is unknown.** 18 of the house's 29 gangs have never been
    identified (enumerated live 2026-08-12, see Evidence). Cutting one to find out what it
    does is exactly the guess REQ-MT-003 forbids.
  - **No gang feeding a SMART fixture may be cut** — not a downlight, not a strip, not a
    spot, not a smart fan. Cutting one takes the fixture `unavailable`, hides it from the
    away defences, and relights it on return.
  - **"HA sees nothing behind this gang" must never be read as "this gang is dumb."** The 13
    living-room downlights are smart, Aqara-app-only, and invisible to HA (REQ-LR-005). A
    gang feeding them looks empty from inside Home Assistant and is not.
  - **The away defences must not lose rooms.** A room whose gang is cut cannot be seen or
    corrected by the 5-minute away backstop (`1786104000001`) or by the ghost-light
    escalation (`1786190000001`). Switching a room off by cutting its power is not the same
    as switching its lights off; it is switching the room out of the protection.
  - **Nothing may be cut that the house cannot prove it can restore.** `script.restore_power`
    is the only way back, and it is currently failing on part of its own list.
  - **The departure must not be able to stall or abort.** Whatever is added carries
    `continue_on_error: true`, like the light, fan and TV steps before it. The steps after it
    close the living-room blind and arm House Away.
- **KEITH IS NOT OVERRULING THE ORIGINAL DECISION HERE — HE IS INVOKING ITS OWN ESCAPE
  CLAUSE, AND THAT IS THE POINT OF THIS ENTRY.** Unlike the fans (REQ-HOUSE-027), where the
  2026-08-02 rationale had to be overruled, the gang exclusion **anticipated this exact
  request and pre-approved it, conditionally**. The original words, quoted exactly from
  `script.leaving_home`'s own `description:` (written in `418dd81`, 2026-08-02 22:35:47 +0800,
  and still present today):
  > *"Deliberately NOT touched: the \*\_power wall gangs (cutting them makes smart devices
  > unavailable) ... every unrenamed aqara_wall_switch_h1_pro_\* gang (the 2026-07-26 rename
  > walkaround is unfinished, so their loads are unknown -- **add confirmed dumb-load gangs
  > once it resumes**)"*

  **So the answer to "can we also add the switches that power the dumb lights?" is: yes, that
  was always the plan — for the gangs confirmed to feed dumb loads. The condition is that the
  rename walkaround resumes, and it has not.** The 2026-07-26 walkaround stopped part-way
  (see the session-state memory note) and no gang has been identified since 2026-08-11, when
  `1313373` mapped the two Common Toilet gangs. **This requirement is therefore recordable in
  full and buildable only in the sliver below.**
- **What is actually buildable today, and what is not — verified live 2026-08-12:**

  | Group | Count | Buildable? |
  |---|---|---|
  | Gangs confirmed to feed a **dumb light** | **0** | **No — there is nothing to add.** Not one gang in the house has been confirmed to feed a dumb light |
  | Gangs confirmed to feed a **dumb load of any kind** | **1** — `light.study_fan_power` | **Yes** — and it is the one Keith named by hand. But see risk 3 and open question (b): `script.restore_power` switches it back **on** at every arrival |
  | Gangs confirmed to feed a **smart** load | 10 named `*_power` gangs | **No — excluded by the hazard, not by the walkaround** |
  | Gangs of **unknown** load | **18** (16 `aqara_wall_switch_h1_pro*`, 2 `aqara_wall_switch_d1*`) | **No — blocked on the 2026-07-26 rename walkaround** |

  **Read that top row twice.** The literal subject of Keith's sentence — *"the switches that
  powers the dumb lights"* — currently resolves to an **empty list**. The Study fan is the
  whole of what can be delivered now, and it is a fan, not a light.
- **Evidence, gathered live and from the recorder 2026-08-12 (GET only):**
  - **The gang population, enumerated from the running system.** 29 gang entities. **11
    named:** `light.mt_down_main_power`, `light.mt_down_shower_power`,
    `light.mbr_down_2_power`, `light.mbr_down_3_power`, `light.ct_down_power_1`,
    `light.ct_down_power_2`, `light.study_fan_power`, `light.study_skylight_power`,
    `light.study_desk_strip_power`, `light.br2_fan_power`, `light.br2_spot_power`. **18
    unnamed**, all still carrying the factory friendly name *"Aqara Wall Switch H1 Pro"* or
    *"Aqara Wall Switch D1"*: `light.aqara_wall_switch_h1_pro`, `_2`, `_3`, `_12`, `_14`,
    `_19`, `_20`, `_21`, `_22`, `_25`, `_26`, `_27`, `_28`, `_29`, `_30`, `_31`,
    `light.aqara_wall_switch_d1`, `light.aqara_wall_switch_d1_2`. Twelve are `on`, four are
    `off`, and **two (`_12`, `_14`) are themselves `unavailable`** — the numbering gaps are
    the gangs that *were* renamed before the walkaround stopped.
  - **The Study fan has no fan entity at all** — a live enumeration returns exactly seven
    `fan.*` entities and none of them is in the Study. Keith's own phrasing ("the switches
    that powers the dumb lights, **study fan**") groups it with the dumb loads, correctly.
  - **RISK 1 IS REAL AND WAS DEMONSTRATED IN THIS HOUSE LAST NIGHT.** `light.br2_spot_power`
    went `off` at **2026-08-11 21:11:21.7 local**; `light.br2_spot_2` did not report
    `unavailable` until **21:27:25.6** and `light.br2_spot_1` until **21:27:51.9** — **16.1
    and 16.5 minutes of Home Assistant believing two dead lights were fine.** Both are still
    `unavailable` now, and the gang is still off. *(The 2026-08-11/12 analysis measured the
    same effect at **4.1 ± 0.3 minutes over 25 onsets**. These BR2 readings are four times
    that. The two figures are not reconciled and this entry does not pretend to reconcile
    them — see open question (e). Either way the answer is "minutes, not seconds".)*
  - **RISK 2 IS REAL AND WAS DEMONSTRATED IN THE SAME HOUR.** The same gang went back `on` at
    **20:18:09.2 local** and both spots reported `on` **5.7 s and 5.4 s later** — they came
    back **lit**, not off. That is `power_on_behaviour`, which is deliberately ON house-wide
    (REQ-HOUSE-010), and it reproduces the 2026-08-01 measurement in REQ-HOUSE-002 ("back as
    `on` within six seconds") to the second. **Cutting a smart-fixture gang on departure
    therefore means lights coming on by themselves when power returns.**
  - **RISK 3: the way back is already broken in places.** `script.restore_power`'s own
    `description:` records that `light.mbr_down_2_power` **has been `unavailable` since
    2026-08-07T15:23:27Z** — the M3 bridge stopped exposing its endpoint and every run since
    logs *"Error for call_service at pos 1: Endpoint 13 does not exist (code 139)"*. Live
    check 2026-08-12: still `unavailable`. The 2026-08-11/12 analysis reports **5 consecutive
    failed runs** for it and failures for `ct_down_power_1/2` on **2 of 3** runs. **That CT
    figure is contradicted by the script's own description**, which records the 2026-08-11
    00:21:43 arrival re-powering *"every gang that was off (mt_down_main, mt_down_shower,
    ct_down_power_1/2, study_fan) ... within 0.5 s"* — see open question (f). Whichever is
    right, the principle stands: **anything cut that `restore_power` cannot restore stays
    dead until Keith walks to the plate.**
  - **RISK 4: a cut gang is invisible to both away defences, and this is structural, not a
    bug.** The backstop `1786104000001` guards on `expand(...)` filtered to lights that are
    `on`; an `unavailable` light is not `on`, so it drops silently out of both the condition
    and the per-room `light.turn_off` blocks. The ghost escalation `1786190000001` is the
    rule that *responds to* power cuts, not one that can see through them. **A departure that
    cuts gangs would remove those rooms from the away protection at the exact moment the
    house is empty.**
  - **RISK 5, and the one with the longest tail: the toilet downlight drivers are Thread
    ROUTERS.** The 2026-08-11/12 analysis reports that last night's apparent **11.7-hour
    Matter outage was entirely a gang being off**. Cutting gangs at every departure would
    make that the house's normal state: routers dropping out of the mesh twice a day, and the
    battery-powered P2s that route through them going `unavailable` with them — which is
    precisely REQ-HOUSE-017's finding (a gang cut leaves a room motion-blind) applied
    deliberately and daily rather than by accident.
  - **`script.restore_power` already switches `light.study_fan_power` back ON at every
    arrival** — it is item 7 of its target list. So the one buildable piece of this
    requirement, on its own, produces: fan off when you leave, **fan on again when you get
    home**, with nobody having asked for that. That is open question (b) in concrete form.
- **Why / trade-offs:**
  1. **Keith's reason, as given:** things he owns are still running when he leaves, and the
     departure does not reach them because it only speaks to smart devices. He is right about
     the gap and he named the mechanism correctly (the switch, not the light).
  2. **This is the third piece of the 2026-08-02 exclusion block to come off in eleven days,
     and the pattern is now the most useful thing in this entry.** Fans reversed 2026-08-11
     (REQ-HOUSE-027, shipped 2026-08-12), gangs challenged 2026-08-12 (here). The three still
     standing are the **BR2 kids' spots**, **Guest Mode**, and **camera/voice hardware** — see
     the dismantling table under REQ-HOUSE-004. **Two of those three should be expected to be
     questioned next**: the BR2 spots rest on the same "kids may be home" reasoning Keith has
     already overruled once for fans, and nobody has asked him about the camera/voice
     hardware since the day it was written. Guest Mode is the only one whose rationale is
     independent of hardware or sleeping children. **Nobody should treat "excluded on
     2026-08-02" as a closed question.**
  3. **The honest cost of doing this properly is a walkaround, not a code change.** The
     implementation is trivial — a `light.turn_off` over a list. **The list is the entire
     problem**, and the list can only be produced by someone standing at each of 18 wall
     plates, pressing a gang, and writing down what went dark. Until then the requirement is
     recorded, agreed in principle by its own 2026-08-02 precondition, and undeliverable.
  4. **The accepted downside of NOT doing it, stated so it is not lost:** every dumb light in
     the house stays on through the entire away window, and so does the Study fan. Nothing
     sweeps them — the away backstop touches only the smart lights it can address. Keith is
     currently paying that cost every departure, which is why he asked.
  5. **A structural asymmetry worth naming: this is the first departure change that would act
     on POWER rather than on a device.** Every other thing the command does is reversible by
     sending the opposite command. A gang cut is only reversible by a second gang command that
     may fail (risk 3), and its side effects — unavailability, relighting, mesh loss — are not
     symmetric with it. The doctrine that a departure is "tidy up, then arm" would become "cut
     mains, then arm", and that is a different kind of act.
- **Delivered by:** **nothing — this requirement is not implemented and `script.leaving_home`
  contains no gang action of any kind.** The components in play:

  | id / entity | alias | role |
  |---|---|---|
  | `script.leaving_home` | Leaving Home | the command that would gain the gang step — REQ-HOUSE-004. Its `description:` already carries the 2026-08-02 precondition this requirement invokes |
  | `light.study_fan_power` | Study Fan Power | **the only confirmed dumb-load gang in the house**, and the one Keith named. `on` at the live check 2026-08-12; last changed 2026-08-11 08:21:43 local by `restore_power` |
  | `script.restore_power` | Restore Power | the only way back from any cut, and **the reason a cut Study-fan gang comes back on at arrival** (it is in the target list). Currently failing on `light.mbr_down_2_power` |
  | `1786104000001` | House - Lights off backstop while away | goes blind on a cut gang — an `unavailable` light is not `on`, so the room drops out of the sweep |
  | `1786190000001` | House - Away ghost light escalation (power cut) | responds to power cuts; cannot act on a room whose power is deliberately off |
  | the 18 unnamed gangs | *"Aqara Wall Switch H1 Pro" / "D1"* | **the blocker.** Loads unknown; none may be cut until the 2026-07-26 rename walkaround resumes |
  | `light.br2_fan_power` | Bedroom 2 Fan Power | **contested.** REQ-HOUSE-027 records it as feeding a dumb load "same as the study fan", but `fan.bedroom_2_bedroom_2_fan` exists as a smart entity and was `on` at the live check — see open question (d). **Not a candidate until that is settled** |

- **Status:** **Active — OPEN, NOT BUILT, and only partly buildable** (stated 2026-08-12;
  ha-analyst investigating). `script.leaving_home` is unchanged with respect to gangs.
  The dumb-**light** half has an empty scope list and is **blocked on the 2026-07-26 rename
  walkaround**; the Study-fan half is buildable but entangled with `script.restore_power`.
- **Acceptance tests** (all **UNRUN**. The enumerated gang list IS the specification — a gang
  that is not on it must not be cut, and the tests are written so that a wrong list fails
  rather than passes):
  - **C1 — scope is an explicit allow-list, and it is empty until someone fills it.** The
    departure's gang step targets **only** entities on a written, dated list of gangs
    **confirmed by physical walkaround** to feed a dumb load. As at 2026-08-12 that list is
    `light.study_fan_power` and nothing else. **A gang appearing in the step that is not on
    the list is a FAIL**, regardless of whether it behaved.
  - **C2 — the negative that protects the smart house. NO gang feeding a smart fixture may be
    cut.** Across a departure, none of `light.mt_down_main_power`,
    `light.mt_down_shower_power`, `light.mbr_down_2_power`, `light.mbr_down_3_power`,
    `light.ct_down_power_1`, `light.ct_down_power_2`, `light.study_skylight_power`,
    `light.study_desk_strip_power`, `light.br2_spot_power`, `light.br2_fan_power` changes
    state. Any change is a FAIL.
  - **C3 — the negative that protects the unknown. NO unnamed gang may be cut.** None of the
    18 `aqara_wall_switch_h1_pro*` / `aqara_wall_switch_d1*` entities changes state across a
    departure. Any change is a FAIL. **This test must be re-derived from a live enumeration
    each run** — as gangs get renamed they leave this list and must arrive on C1's by an
    explicit, dated decision, never by falling off C3.
  - **C4 — the away defences must not lose coverage.** For each of the 32 lights the away
    backstop guards, its state 10 minutes after a departure is `off` — **not `unavailable`**.
    An `unavailable` light in that list is a FAIL even though nothing is lit, because the
    house can no longer see or correct it.
  - **C5 — everything cut must be provably restorable.** Immediately after
    `script.coming_home`, every gang the departure cut reads `on`. Run on **3 consecutive
    arrivals**. A gang that fails to come back even once is a FAIL and comes straight back out
    of C1's list — `light.mbr_down_2_power` is the standing example of a gang that has failed
    this for five days running.
  - **C6 — no uncontrolled relight on return.** Ten minutes after an arrival, no light behind
    any cut gang is `on` unless the arrival routine deliberately switched it on. *(This is the
    test that open question (c) decides the expected result of; until Keith answers, record
    and report rather than pass/fail.)*
  - **C7 — nothing else regresses.** The existing light sweep, the seven-fan sweep and the
    gated TV step (all shipped in `4aaaa4a`) still behave, `script.lr_zip_close` runs, and
    `input_boolean.house_away` goes `on` in the same run.
  - **C8 — the departure does not get slower.** `script.leaving_home` completes within the
    budget REQ-HOUSE-026's A5 sets (20 s), with the gang step carrying
    `continue_on_error: true`.
- **Open questions:**
  1. **(a) Does Keith accept that unknown-load gangs stay OUT until the rename walkaround
     resumes — and does he want that walkaround restarted to unblock this?** This is the
     question that decides whether the requirement is a one-line change or a piece of manual
     work at 18 wall plates. The 2026-08-02 decision already answered the first half in the
     affirmative *on his behalf*; he has never been shown that sentence. Close-out: Keith is
     shown the 18-gang list and either schedules the walkaround or agrees the requirement
     sits open indefinitely.
  2. **(b) Should a cut gang be restored at arrival, or left off?** Today `restore_power`
     would restore it — partially and unreliably (risk 3) — and it already switches
     `light.study_fan_power` on at every arrival, so as things stand "fan off when you leave,
     fan on when you get home" is what he would get without asking for it. Close-out: Keith
     says whether arrival should re-power these gangs, and `restore_power`'s Study-fan line is
     confirmed or removed by his word.
  3. **(c) Given `power_on_behaviour` is ON, does he want the returning-home relight?** Any
     gang restored at arrival lights whatever is behind it within about six seconds
     (measured twice, 2026-08-01 and 2026-08-11). For a dumb light that is arguably the point;
     for anything else it is an empty house lighting itself. Close-out: Keith answers, and the
     answer sets C6's expected result.
  4. **(d) What does `light.br2_fan_power` actually feed?** REQ-HOUSE-027 records it as a dumb
     load "same reason" as the Study fan, but the house has a smart `fan.bedroom_2_bedroom_2_fan`
     entity that was `on` at the live check, and `4aaaa4a` now commands it off by name. **Both
     statements cannot be right.** If the gang feeds that smart fan then cutting it is a
     smart-fixture cut (C2) **and** redundant with the fan sweep. Close-out: the feed is
     established by observation, and REQ-HOUSE-027's Delivered-by note is corrected.
  5. **(e) How long does HA really take to notice a cut gang?** The 2026-08-11/12 analysis
     says 4.1 ± 0.3 min over 25 onsets; last night's BR2 pair took 16.1 and 16.5 min. If the
     longer figure is typical of some device families, the blind window after a cut is much
     worse than assumed and C4 matters more. Close-out: ha-analyst reconciles the two samples.
  6. **(f) Do the CT gangs restore reliably or not?** The analysis reports
     `ct_down_power_1/2` failing 2 of 3 `restore_power` runs; `script.restore_power`'s own
     `description:` records both coming back within 0.5 s at the 2026-08-11 00:21:43 arrival.
     Close-out: the recorder is re-read over all runs and one of the two claims is withdrawn.
     **Until then C5 cannot be judged.**
  7. **(g) Did Keith mean the departure should cut gangs, or did he mean "make sure the dumb
     lights are off"?** He said *"the switches that powers the dumb lights"*, which is the
     mechanism, not just the outcome — recorded as stated. But the two are not the same
     request, and only one of them carries risks 1–5. Close-out: he confirms he means the
     wall gangs are to be switched off, having been told what a cut costs.

---

## Traceability table

All **26** automations verified **enabled** against the live system on **2026-08-11**, with
every alias, friendly name and `last_triggered` re-read from the running system. No
`unavailable` automation entity exists — the two long-standing registry leftovers noted
below were cleaned up on 2026-08-07 (review fixes F6/F7), and the four automations deleted
the same day left no new orphans. The 26 ids in `automations.yaml` and the 26 live
automations match exactly, and **no alias has drifted since the 2026-08-07 sweep** —
re-confirmed on 2026-08-11.

**Record pass, 2026-08-12 (REQ-HOUSE-028): NO config changed by this pass, but TWO things a
reader of this table must know.**
1. **`4aaaa4a` (2026-08-12 00:21:59 +0800, `scripts.yaml` only) BUILT REQ-HOUSE-026 and
   REQ-HOUSE-027 — and this table has not been synced against it.** `script.leaving_home`
   gained a seven-fan `fan.turn_off` (`continue_on_error: true`, one call because they are all
   Tuya cloud), seven fan light kits joined its light sweep (now 39 entities, not 32), and the
   TV step became an `if/then` gated on a strict `{{ is_state('media_player.tv', 'on') }}`.
   **No automation id was added, deleted or re-aliased**, so the automation rows below are
   unaffected — but the script row and the "not built" language in REQ-HOUSE-026/027 are stale
   and **a Sync pass is owed**.
2. **REQ-HOUSE-028 (Keith, 2026-08-12) is stated and NOT built**: the departure should also
   switch off the wall gangs feeding dumb lights, and the Study fan. **It maps to no row here
   because there is almost nothing to map it to** — of the house's **29 gangs**, exactly
   **one** (`light.study_fan_power`) is confirmed to feed a dumb load, **zero** are confirmed
   to feed a dumb *light*, and **18 have unknown loads** because the 2026-07-26 rename
   walkaround was never finished. **That unfinished walkaround is now blocking a stated
   requirement, and it is the single most valuable piece of manual work outstanding on this
   house.**

**Record pass, 2026-08-11 (REQ-HOUSE-026, REQ-HOUSE-027): NO config changed — no automation,
script or helper was touched, and no row in this table gained or lost an id.** Both new
requirements are **stated and unbuilt**, and both land on `script.leaving_home`, which is why
its row below carries them and no automation row does. Two things a reader of this table
should take from that pass, because they are gaps in behaviour rather than in wiring:
- **`script.leaving_home` has no `fan.` action at all** — it never has. Seven fan entities
  exist; the departure touches none of them (REQ-HOUSE-027).
- **The departure's TV step has been observed turning the TV ON** — 3 of the 7 departures
  since 2026-08-04, once for 59 minutes with House Away armed (REQ-HOUSE-026). REQ-HOUSE-016
  is consequently marked under review in its heading.

**Movement in `7d149b9..ad16485` (the 2026-08-11 sync): TWO config commits, both
`automations.yaml` only — `4c56e0b` (23:01:14 +0800, +234/−36) and `ad16485` (23:15:14,
+78/−32), branch `req-house-025-arm-context-inheritance`. Nothing added, nothing deleted, no
alias changed, no `actions:` block touched in either.** Together they repair the arming
defect recorded the same day under REQ-HOUSE-025:
- **`1786320000001` / `1786320000003`** — the two latches' `conditions:` gained an **arm-only
  hatch**. The original two ownership tests are preserved **verbatim** inside a nested `and`
  as the second branch of an `or`; the new first branch admits a state row whose `from` and
  `to` contexts are the same id — a pattern no single service call and no automation chain
  can produce — while **excluding this room's release/catch-all rule by `attributes.id`**
  whenever it is running. **Root cause: HA's `Entity._context_recent_time` is 5 s, so for 5 s
  after HA's own command to an LED a genuine wall press carries HA's context and was rejected
  by BOTH guards.** Fixing only the `parent_id` test would have been a no-op.
- **`1786406400001` / `1786406400002`** — `description:` corrected only, **zero logic
  changed**: their claim that the warning flash "is not even a trigger match for the latch"
  was true of the brightness-dip branch alone. Their **LED on/off fallback branch plus the
  terminal `turn_off` toggle the LED six times**, and in the **common toilet that fallback is
  the normal branch**.
- **`ad16485` — the hatch had to re-state a guard it was bypassing (review R1, MEDIUM).**
  Because the hatch is an `or` branch, admitting an arm meant **L1 and L3 were never
  evaluated** — including L3's `conversation` arm, the guard that keeps voice out of the
  override (REQ-HOUSE-022 divergence #3; **6 of 8 spurious CT arms in the 10-day pull were
  Jarvis**). One agent turn issuing `turn_off` then `turn_on` on a toilet LED shares a single
  conversation context and matches the hatch exactly — and both LEDs **are** exposed to
  conversation (`assistants: {}`, no per-entity override). One term appended to the hatch's
  and-chain in both rooms closes it; **7/7 cases verified per room against the loaded
  templates, including two rendered with the live agent context ids.** The same commit
  re-keyed `4c56e0b`'s own comments from line numbers (**already ~190 lines stale in the
  commit that wrote them**) onto rule ids.
- **Not confirmed by a physical press.** `check_config` valid, reloads at **14:58:28Z** and
  again for `ad16485` (200, no restart), predicate cases verified against the **loaded**
  config in both rooms, all six MT/CT pairs re-diffed IDENTICAL (73/69/133/54/284/43 lines),
  live sweep clean. **But no one has pressed a switch since**, so REQ-HOUSE-025 acceptance
  tests **A2 and A8 remain open** and this table does not claim otherwise.
- **Two standing constraints these commits create.** (1) Any future rule that drives a toilet
  LED **both ways within a single run** will be able to arm that room's override unless it is
  added to the hatch's exclusion in **both** latches. (2) **Any future widening of an
  ownership guard must re-state the protections it bypasses** — an `or` branch discards all
  of them, which is what R1 was.
- **Harness note:** a twin-diff tool must now normalise **`1786406400001` → `1786406400002`**
  as well as `mt_` → `ct_`, or the two latches will false-DIFFER on a correct config; and
  `light.mt_down_3` must be removed structurally, not by string substitution.

**Movement in `c947c2d..91b2c57` (the 2026-08-09/10 sync):** **nothing added, nothing
deleted, no alias changed.** Two commits, both editing existing rules in place:
- **`b887e79`** — `1785902400001` and `1785902400002` each gained a
  `to: [unavailable, unknown] for: '00:04:00'` trigger leg and had their vacancy condition
  replaced with `last_changed` arithmetic at 240 s (REQ-HOUSE-024). Both rows below now
  carry REQ-HOUSE-024.
- **`91b2c57`** — **`description:` blocks only, zero logic changed**, proven by a structural
  diff with descriptions stripped. It corrected seven false statements across the two
  off-rules and the two release rules, including the ungated rationale *"the 4-min rule …
  silently cannot fire [on] an unavailable PIR"*, which appears **twice in each release
  rule** (the "still deliberately ungated" paragraph and the "NOT a tightening" paragraph's
  `(b)` clause) — four occurrences fixed. The two off-rules' twin diff is IDENTICAL before
  and after. **The register and the YAML now agree**; the config-side backlog opened by
  `b887e79` is closed.

**Movement since the 2026-08-06 sweep** (commits `812f582`, `28e02e8`, `a2c6152`,
`bc17e2e`, `8a2ffe7`): **four added** — the two toilet release/catch-all rules
(`1786406400001`/`2`, REQ-HOUSE-020, which the previous sweep had recorded as not built)
and the two new dark-cancel rules (`1786500000001`/`2`, REQ-HOUSE-023); **one added and
then retained** — the CT relight mirror `1786320000006` (REQ-HOUSE-022); **four deleted** —
`1786025520001`, `1786320000004`, `1786300000001`, `1786320000005`, all moved to the
Retired subtable. **Six aliases were re-worded** on 2026-08-07 as "shower hold" became
"long visit override" (`1786320000001`, `1786320000002`, `1786320000003`,
`1786320000006`, `1786406400001`, `1786406400002`) and the two MT/CT off-rules had already
been re-worded to "4 min" on 2026-08-07 by REQ-HOUSE-021.

Entity_ids are frozen legacy slugs and several no longer resemble their alias at all —
`automation.br3_spots_on_when_motion_test` is the live BR3 on-rule;
`automation.mt_shower_hold_latch_manual_led` is the MT **long visit override latch**;
`automation.ct_lights_off_backstop_after_long_visit` is the CT **4-minute off-rule**, which
is emphatically NOT the catch-all despite the slug. **Key on the YAML `id:`.**

| YAML `id:` | Alias (current) | Enabled (as verified 2026-08-11) | Serves |
|---|---|---|---|
| `1781705595272` | Study - Strips on when dark + motion | yes | REQ-STUDY-001 |
| `1781705620945` | Study - Strips off after no motion 1 min | yes | REQ-STUDY-001, REQ-HOUSE-011 |
| `1781705644338` | Study - Strips off when room gets bright | yes | REQ-STUDY-001 |
| `1781709066696` | CT - Lights on when dark + motion | yes | REQ-CT-001, REQ-HOUSE-019 (LED redundancy guard), REQ-HOUSE-022, REQ-HOUSE-023 (override gate DELETED, long-visit lux bypass added, `a2c6152`), REQ-HOUSE-024 (**untouched by `b887e79` — but carries the OPEN DEFECT: a P2 recovering `unavailable → on` fires it into an empty room, 2 of 12 recoveries**), REQ-HOUSE-025 (it is what switches the LED on during a short visit, and therefore why arming a long visit later is a two-press gesture) |
| `1785902400001` | CT - Lights off after no motion 4 min | yes | REQ-CT-002, REQ-HOUSE-011, REQ-HOUSE-019 (R1.9 stand-down), REQ-HOUSE-022 (`continue_on_error`), REQ-HOUSE-023 (the "short visit", logic unchanged), **REQ-HOUSE-024 (`b887e79` 2026-08-09 — `unavailable`/`unknown` now count as vacant; `last_changed` arithmetic at 240 s + a `to: [unavailable, unknown]` trigger leg)**, REQ-HOUSE-025 (what an unarmed long visit falls back to) |
| `1781711024405` | MT - Lights on when dark + motion | yes | REQ-MT-001, REQ-MT-003, REQ-HOUSE-019 (LED redundancy guard), REQ-HOUSE-022, REQ-HOUSE-023 (override gate DELETED, long-visit lux bypass added, `a2c6152`), REQ-HOUSE-024 (**untouched by `b887e79` — same open recovery defect as its CT twin, by REQ-HOUSE-022 pairing**), REQ-HOUSE-025 (same role as its CT twin — the LED it switches on is why the master's arm is a two-press gesture) |
| `1785902400002` | MT - Lights off after no motion 4 min | yes | REQ-MT-002, REQ-MT-003, REQ-HOUSE-011, REQ-HOUSE-019 (R1.9 stand-down), REQ-HOUSE-021 (15 → 4 min), REQ-HOUSE-023 (the "short visit", logic unchanged), **REQ-HOUSE-024 (`b887e79` 2026-08-09 — mirrored, T6 diff IDENTICAL)**, **REQ-HOUSE-025 (it darkened the master mid-visit twice on 2026-08-11, exactly on time, because the arm never took)** |
| `1781712894495` | LR - Strips on when dark + motion | yes | REQ-LR-001, REQ-LR-004, REQ-HOUSE-014 (timer gate removed 2026-08-04 per REQ-HOUSE-012) |
| `1785960000001` | LR - Strips on from camera motion (replica) | yes | REQ-LR-003 |
| `1781712910632` | LR - Strips off after no motion 1 min | yes | REQ-LR-002, REQ-LR-004, REQ-HOUSE-011, REQ-HOUSE-014 |
| `1785960000002` | Kitchen - Downlights warm white on presence (evening) | yes | REQ-KITCHEN-001, REQ-HOUSE-018 (guest gate removed 2026-08-04 per REQ-HOUSE-014) |
| `1785960000003` | Kitchen - Downlights off when kitchen empty | yes | REQ-KITCHEN-001, REQ-KITCHEN-002, REQ-HOUSE-011, REQ-HOUSE-018 (guest gate removed 2026-08-04 per REQ-HOUSE-014) |
| `1781929421495` | BR3 - Spots on when motion + dark | yes | REQ-BR3-001 (timer gate removed 2026-08-04 per REQ-HOUSE-012) |
| `1781929450900` | BR3 - Spots off after no motion 5 min | yes | REQ-BR3-002, REQ-HOUSE-011 |
| `1785952800001` | House - LED driver offline alert | yes | REQ-HOUSE-003, REQ-MT-003 (power-aware both toilets, gangs on + stable 5 min; widened beyond the toilets and day-gated 2026-08-06) |
| `1786026600001` | House - Coming home welcome (LR camera) | yes | REQ-HOUSE-005 |
| `1786104000001` | House - Lights off backstop while away | yes | REQ-HOUSE-008, REQ-MT-003, REQ-HOUSE-019 (R1.9 stand-down on the toilet branches) |
| `1786190000001` | House - Away ghost light escalation (power cut) | yes | REQ-HOUSE-009, REQ-MT-003 (Down 1 repeat-off tier). **The one remaining MT/CT asymmetry** — no CT branch, blocked on the gang walkaround (REQ-HOUSE-022) |
| `1786320000001` | MT - Long visit override latch (manual LED) | yes | REQ-HOUSE-019, REQ-HOUSE-021 (cap 2 h → 45 min), REQ-HOUSE-023 (**re-aliased**; arming now lights the room, `timer.start` first; re-arm guard added), **REQ-HOUSE-025 — the arm gesture in both of Keith's cases and the release press. The 2026-08-11 arming defect (three hand `off → on` gestures produced no `timer.start`; measured 12 of 68 presses swallowed over 10 days) was root-caused to HA's 5 s context inheritance and FIXED in `4c56e0b` by an arm-only hatch in `conditions:`; actions byte-unchanged, release leg untouched. **`ad16485` then appended the conversation-slot term the hatch was bypassing (review R1) — without it one Jarvis "reset the toilet light" turn could arm a 45-min override.** AWAITING one physical press to confirm** |
| `1786320000002` | MT - Relight downlights while long visit override active | yes | REQ-HOUSE-019 (R1.10), REQ-HOUSE-023 (**re-aliased**), REQ-HOUSE-025 (holds the supplementary lighting up during a long visit). **Never fired** — `last_triggered: None`, re-verified 2026-08-11. **Correctly idle, NOT dead code:** it needs an active override plus a parent-less downlight `on → off` inside it, and MT overrides have been active only 5.6 h of 259 h with zero qualifying events. **`4c56e0b` makes it reachable for the first time — a first-ever firing is expected, not a regression** |
| `1786320000003` | CT - Long visit override latch (manual LED) | yes | REQ-HOUSE-019, REQ-HOUSE-022, REQ-HOUSE-023 (**re-aliased**; same changes as the MT's), **REQ-HOUSE-025 (same role, mirrored; same arm hatch in the same edit, `4c56e0b`, and the same conversation-slot term in `ad16485` — this is the room where 6 of 8 spurious Jarvis arms were measured. Its own loss rate was only 1 of 76 presses — identical rules, different human timing: Keith arms the CT 84 s+ after entry and the MT within ~2 s)** |
| `1786320000006` | CT - Relight downlights while long visit override active | yes | REQ-HOUSE-019, REQ-HOUSE-022 (**new 2026-08-07** — mirror of `1786320000002`), REQ-HOUSE-023 (**re-aliased**), REQ-HOUSE-025. **Never fired**, re-verified 2026-08-11 — same "correctly idle, now reachable" note as its MT twin (CT overrides active 4.1 h of 259 h) |
| `1786406400001` | MT - Long visit release and catch-all (no motion 30 min / override cap) | yes | REQ-HOUSE-020 (**new 2026-08-06**, `812f582`), REQ-HOUSE-021 (E7 race note), REQ-HOUSE-023 (**re-aliased**; cap `timer.finished` trigger, `cap_run`, `grace_from`/`led_from`, `mode: queued max: 2`, F8 quiet-clock guard), REQ-HOUSE-024 (**logic untouched; its ungated dead-PIR rationale became FALSE at `b887e79` and that branch is now unreachable with the override idle — `description:` corrected in both places by `91b2c57`**), **REQ-HOUSE-025 — this is the "catch all automation that turns the lights off after a long period of no motion detection" Keith says he relies on, which is a second and independent justification for leaving it ungated. `4c56e0b` corrected its `description:` (the flash-is-not-a-trigger-match claim holds for the dip branch ONLY — its LED fallback plus terminal `turn_off` toggle the LED six times), and it is now the one rule the latch's arm hatch excludes by `attributes.id`. LOGIC UNCHANGED** |
| `1786406400002` | CT - Long visit release and catch-all (no motion 30 min / override cap) | yes | REQ-HOUSE-020 (**new 2026-08-06**), REQ-HOUSE-022, REQ-HOUSE-023 (same changes as the MT's), REQ-HOUSE-024 (**same, corrected by `91b2c57`**), REQ-HOUSE-025 (**same, mirrored, and in THIS room the LED on/off fallback is the normal branch rather than the exception, because its downlights are usually unavailable**) |
| `1786500000001` | MT - Cancel long visit override when the room goes dark | yes | REQ-HOUSE-023 (**new 2026-08-07**, `a2c6152`; Keith's decision 6 — a voice/app/hub off cancels the override), REQ-HOUSE-025 (stops an armed override running on over a dark room). **Observation, no inference: `last_triggered` 2026-08-11 22:23:06.068 local, 852 ms before one of the three failed arm presses** |
| `1786500000002` | CT - Cancel long visit override when the room goes dark | yes | REQ-HOUSE-023, REQ-HOUSE-022 (**new 2026-08-07**; mirror of `1786500000001`), REQ-HOUSE-025 |

Unmapped automations: **none** — every automation id above serves at least one
requirement.

**Toilet rule count, as at 2026-08-07:** six per room, paired one for one — on-rule,
4-minute off-rule, long-visit override latch, relight-while-override, release + catch-all,
and dark-cancel. Down from seven each on the morning of 2026-08-07 (REQ-HOUSE-022's audit)
because the override starter and the vacancy cancel were both deleted.

**REQ-HOUSE-024 is now BUILT** (commit `b887e79`, 2026-08-09 23:24:44 +0800) and both
off-rule rows above carry it. Two caveats a reader of this table must not miss:
- **The new `to: [unavailable, unknown]` trigger leg has never fired**, because no sensor
  outage has occurred since the change. Whether it fires at all is REQ-HOUSE-024 open
  question 1, and it is the only unproven part of the change. If it is inert, the off is
  still delivered — by the `/5` sweep, at 4:00–9:00 after the sensor dies.
- **The change is worth much less than `b887e79`'s commit-message headline claims.** That
  message says "the 4-min off-rules were dead for 16.1% of the week". The 16.1% is a correct
  *sensor-reliability* figure but is **not** the size of the hole: the measured exposure
  (sensor dead AND a light on AND the override idle) is **12.3 minutes over the same 7 days**,
  all of it in the common toilet, and the change would actually have altered the outcome in
  **two incidents totalling about 7.7 minutes**. Worth having; not a rescue. The rules' own
  `description:` blocks were corrected to say so in `91b2c57`; the commit message of
  `b887e79` cannot be, and stands as the misleading artefact. See REQ-HOUSE-024, "The problem
  that prompted it", corrected 2026-08-10.

**Agreed but NOT BUILT (REQ-HOUSE-025, both decided 2026-08-11 evening, no implementing
commit exists): (1) R1b — a hand LED-off suppresses motion relighting for a period yet to be
decided, which RE-ADDS anti-relight suppression that REQ-HOUSE-023 deliberately deleted on
2026-08-07 and is conditional on ha-architect justifying why it is safe this time; (2) the
release-leg context hatch, approved after two measured presses that never started a release
run at all.** No row in the table above carries either yet, and both will change the toilet
rules when they ship. Ship order given: R1 / R1a first, then R1b and the hatch.

Agreed but NOT BUILT (REQ-LR-006): the two bridged feature-wall downlights
(`light.living_room_lr_down_fw_1`/`_2`) were recorded on 2026-08-04 as being wired
into `script.leaving_home`, `script.good_night`, `1785960000001` and `1786026600001`.
No implementing commit was ever made — a live and config check on 2026-08-05 found no
reference to either light anywhere in HA, so no row above carries REQ-LR-006. The
rows will be updated when the wiring actually ships.

**THE TOILETS, AS AT 2026-08-07 — the one thing a reader of this table most needs.** Both
toilets now run **one override mechanism, not two** (REQ-HOUSE-023, commits `a2c6152`,
`bc17e2e`, `8a2ffe7`). Four consequences:
- **A hand-pressed LED ON now LIGHTS the room** at the hour's brightness, with **no lux
  gate**, and holds it for up to 45 minutes. It no longer merely arms a timer.
  **UPDATE 2026-08-11 (REQ-HOUSE-025) — it was NOT reliably happening, and the cause is now
  known and fixed.** Fast hand presses were being discarded: for **5 seconds** after HA's own
  command to an LED, a genuine wall press inherits HA's context, and both of the latch's
  ownership guards rejected it. Because the on-rule lights the LED 0.13 s after you walk in,
  **the faster you performed the correct gesture the more certainly it was thrown away** —
  measured at **12 of 68 master-toilet presses (18%)** against **1 of 76** in the common
  toilet, which is the same rule with a slower human in front of it. Fixed by `4c56e0b`
  (2026-08-11) with an **arm-only** escape route; the release leg was deliberately left
  strict. A follow-up commit `ad16485` closed the one thing the escape route had opened —
  **a voice command could otherwise have armed a 45-minute override** — so arming remains a
  wall-press-only act. **Not yet confirmed by a physical press** — the first fast arm after
  2026-08-11 23:15 is the real test.
  **Three things in this area are still OPEN and a reader must not assume otherwise:**
  (a) **a hand LED-off in the first 8 seconds of a visit still does not darken the room** —
  **7 episodes, ~99 minutes over 10.8 days**, one of them burning the full 45-minute cap —
  which contradicts Keith's stated requirement (open question 5); (b) an arm that succeeds
  **while the downlights are unavailable** leaves an override armed over a dark room that the
  dark-cancel rule will not clear (open question 6); and (c) **two decisions taken on
  2026-08-11 are agreed but NOT BUILT** — suppression of motion relighting after a hand
  LED-off (which re-adds a mechanism deleted on 2026-08-07) and the release-leg context hatch.
- **A hand-pressed LED OFF switches every light in that room off immediately** (this has
  been true since 2026-08-06) and cancels the override.
- **Nothing anywhere in the house now suppresses a turn-ON.** `timer.mt_manual_override`
  and `timer.ct_manual_override` are deleted along with the four automations that armed and
  cancelled them. A manual off is undone by the next movement, in every room. That is
  Keith's decision, taken with the cost stated (REQ-HOUSE-023, decision 2).
  **REVERSED IN PRINCIPLE ON 2026-08-11 — but still true of the running system.** Keith
  chose that a hand LED-off should suppress motion relighting again, in both toilets, having
  been shown that his own exit re-trips the sensor and relights the room roughly one release
  in five (REQ-HOUSE-025, Decision 1). **Nothing has been built**, the decision is conditional
  on a safety justification, and the duration is undecided — so the sentence above remains an
  accurate description of the house **today**.
- **While a room's override is active, that room's off-rule stands down completely**, `/5`
  sweep and away backstop included, bounded only by the 45-minute hard cap and the
  30-minute catch-all — both of which now end with three warning flashes and 30 s of grace
  rather than a silent release.

BUILT 2026-08-06 (REQ-HOUSE-020, commit `812f582`) — the previous sweep recorded this as
"stated but NOT built" and that is now **out of date**. The 30-minute catch-all exists in
both rooms as `1786406400001` / `1786406400002`, and since 2026-08-07 it is also how a long
visit ends. The three things the previous sweep warned the implementation must not get
wrong were all handled and two of them are proven live: the warning flash is a brightness
dip that produces no `off` state row (so the latch rules cannot see it), the timer is
cancelled strictly before the `turn_off` (so the relight rules cannot fight it), and the
"must not arm either manual-override timer" concern is moot because those timers no longer
exist.

Not independently verified: neither `441ebf6` nor `812f582` has a recorded ha-reviewer or
ha-tester pass. `a2c6152` does — three review rounds and a live exercise, all recorded under
REQ-HOUSE-023, including a correction to an over-stated pass (T12) and a list of what
remains unproven. **`b887e79` has an ha-tester pass recorded under REQ-HOUSE-024 (T1–T9,
2026-08-10): seven pass, two untested-live for want of an outage, and one — T5 — FAILS on a
pre-existing defect the suite caught, namely a recovering motion sensor lighting an empty
toilet. That defect is open, unfixed, and Keith has not yet been asked whether to fix it.**
**`4c56e0b` (2026-08-11) has trace-level root-cause evidence and full predicate verification
against the loaded config (5/5 cases, both rooms), but NO live press and no ha-tester run —
REQ-HOUSE-025 A2 and A8 stay open, and A5(b) is a NEW failing test against a separate,
unfixed release-leg defect.**

Config-side `description:` corrections — **all outstanding items CLOSED as at 2026-08-10 by
`91b2c57`.** It fixed seven false statements in the toilet rules: the withdrawn motivating
example, the ~130× overstated hole, the "fresh 4 min after a failure" claim (true for 1.7%
of outage time, not all of it), the understated 5:00 / ~9:00 timings and the flap caveat, the
wrong CT-radio diagnosis, the now-false ungated rationale in **both** release rules **in two
places each**, and a stale CT-only `continue_on_error` sentence that was also a twin
asymmetry. No logic changed and the twin diff is IDENTICAL before and after.

Previously outstanding items are **CLOSED** —
(a) `1786025520001`'s misleading description was fixed on 2026-08-06 in `4500cf6` and the
rule was then deleted on 2026-08-07; (b) `1785902400002`'s description no longer offers
"restore 25 min or add a second presence signal", and was rewritten again on 2026-08-07 for
the 4-minute value (REQ-HOUSE-021). Every toilet rule's `description:` was rewritten in
`a2c6152` so none still argues for the deleted two-mechanism world.

Agent-process deliveries (no HA config): REQ-HOUSE-015 and REQ-HOUSE-017 are
delivered by the ha-watchdog agent (brief `Z:\.claude\agents\ha-watchdog.md`,
ledger `Z:\.claude\watchdog\incidents.csv`), not by any automation above.

### Retired automations

| YAML `id:` | Last alias | Fate | Date |
|---|---|---|---|
| `1781929932408` | House - Start override timer on manual off (LR, day only) | deleted — house-wide override timer dismantled (REQ-HOUSE-001 → REQ-HOUSE-012), commits `d4ea15a`/`b36365c` | 2026-08-04 |
| `1781964706164` | House - Start override timer on manual off (BR3, day only) | deleted — same dismantling | 2026-08-04 |
| `1786025520001` | MT - Start override timer on manual off (day only) | deleted — the anti-relight override mechanism dismantled house-wide (REQ-HOUSE-012 → REQ-HOUSE-023), commit `a2c6152`. Lived 2026-08-04 → 2026-08-07 | 2026-08-07 |
| `1786320000004` | CT - Start override timer on manual off (day only) | deleted — same dismantling (REQ-CT-003 → REQ-HOUSE-023), commit `a2c6152`. Lived 2026-08-06 → 2026-08-07, about one day | 2026-08-07 |
| `1786300000001` | MT - Cancel override and shower-hold timers on vacancy | deleted, **both halves** (REQ-HOUSE-012 + REQ-HOUSE-019 → REQ-HOUSE-023), commit `a2c6152`. Its override half had nothing left to cancel; its long-visit vacancy release was removed deliberately, replaced by the catch-all's warn-and-kill so a held room is never released silently | 2026-08-07 |
| `1786320000005` | CT - Cancel override and shower-hold timers on vacancy | deleted, both halves — same reasoning, commit `a2c6152` | 2026-08-07 |

Registry leftovers: **the two 2026-08-04 leftovers are now CLEANED UP.** The orphaned
`unavailable` entities `automation.house_start_override_timer_on_manual_off_br3` (which was
the **LR** starter, id `1781929932408`, despite the `br3` slug) and
`automation.house_start_override_timer_on_manual_off_br3_day_only` (the BR3 starter, id
`1781964706164`) were removed on 2026-08-07 as review fixes F6/F7. **The four deletions of
2026-08-07 left no new orphans** — a live sweep the same day found **26 automation entities,
all `on`, and none `unavailable`**. Two `timer:` helpers were also removed from
`configuration.yaml` (`timer.mt_manual_override`, `timer.ct_manual_override`); neither
appears in the live state list, so nothing is orphaned there either.

### Scripts and helpers with behavioural weight

| Entity | Alias | Serves |
|---|---|---|
| `script.leaving_home` | Leaving Home | REQ-HOUSE-004, REQ-LR-004 (clears movie mode), REQ-HOUSE-019 + REQ-HOUSE-023 (**cancels the TWO surviving toilet overrides since `a2c6152`** — it cancelled four from `441ebf6` to 2026-08-07), REQ-MT-003 (Down 1 in the cut), REQ-HOUSE-016 (TV off). **NEW 2026-08-11, both OPEN and NEITHER BUILT — the script is unchanged: REQ-HOUSE-026** (its `media_player.turn_off` step has been observed **waking** the TV — 3 of 7 departures, once for 59 min in an away flat — and Keith has ruled the TV comes out of the departure if HA cannot tell whether it is on) and **REQ-HOUSE-027** (it must gain a `fan.turn_off` over **all seven** fans; it has no `fan.` action of any kind today, and the living-room fan was left running through 5 of the last 8 departures). **Its `timer.cancel` is step 2 of 6 and carries no `continue_on_error`, so a stale timer reference here aborts the whole departure — this script must be edited BEFORE any timer helper is deleted**. **A second sequencing caution for the two new changes: the fan step must carry `continue_on_error: true` (the yard fan is permanently `unavailable`), and the 2026-08-11 departure took 78 s with ~75 s unaccounted for around the TV step — a slow or blocking step here delays closing the blind and arming House Away**. **UPDATE 2026-08-12: both of those shipped in `4aaaa4a` and the "the script is unchanged" text above is now STALE — a Sync pass is owed. The sequence is now 8 steps: movie mode off, timer cancels, a 39-entity light sweep (the seven fan light kits joined it), a single 7-fan `fan.turn_off`, the TV `if/then` gated on a strict `is_state('media_player.tv', 'on')`, `script.lr_zip_close`, House Away on.** **NEW 2026-08-12 and NOT built — REQ-HOUSE-028**: it should also switch off the wall gangs feeding dumb lights and the Study fan. It contains **no gang action of any kind**, deliberately since 2026-08-02, and the 2026-08-02 exclusion's own escape clause ("add confirmed dumb-load gangs once [the rename walkaround] resumes") is the precondition that is still unmet |
| `script.coming_home` | Coming Home | REQ-HOUSE-005, REQ-HOUSE-007 (60% cap), REQ-HOUSE-009/010 (re-power + cleanup), REQ-HOUSE-019 + REQ-HOUSE-023 (**cancels the TWO surviving toilet overrides since `a2c6152`**), REQ-MT-003 (pair-feeds-pair Down 1 cleanup). Same `continue_on_error` caveat |
| `script.good_night` | Good Night | REQ-HOUSE-006, REQ-LR-004, REQ-HOUSE-027 (**reference only, not a target of the change**: it is the existing `fan.turn_off` precedent — 4 fans + 4 fan light kits, `continue_on_error: true` — and it is deliberately NARROWER than the departure will be, because it leaves the MBR/BR2 bedroom fans running over sleepers) |
| `script.restore_power` | Restore Power | REQ-HOUSE-002 (incl. CT gangs since `389fe7a`), REQ-HOUSE-009, REQ-HOUSE-010, REQ-MT-003, **REQ-HOUSE-028 — it is the ONLY way back from any gang cut, and it is currently only partly succeeding: `light.mbr_down_2_power` has been `unavailable` since 2026-08-07T15:23:27Z ("Endpoint 13 does not exist (code 139)") and every run since has failed on it. It also switches `light.study_fan_power` back ON at every arrival, so cutting the Study fan gang at departure gives "fan off when you leave, fan on when you get home" unless Keith says otherwise (REQ-HOUSE-028 open question (b))** |
| `script.power_cycle_mt_downs` | Power Cycle MT Downlights | REQ-HOUSE-009, REQ-MT-003 (all-three-downs rejoin wait) |
| `script.power_cycle_mbr_downs` | Power Cycle MBR Downlights | REQ-HOUSE-009 |
| `script.zip_set_position` | Zip Set Position | REQ-HOUSE-007 |
| `script.lr_zip_open` / `lr_zip_close` / `lr_zip_pause` | LR Zip Open/Close/Pause | REQ-HOUSE-007 |
| `script.mbr_zip_open` / `mbr_zip_close` / `mbr_zip_pause` | MBR Zip Open/Close/Pause | REQ-HOUSE-007 |
| `timer.mt_shower_hold` | **MT Long Visit Override** (configuration.yaml, restore: true) | REQ-HOUSE-019 (created 2026-08-06), REQ-HOUSE-021 (cap 2 h → **45 min**, 2026-08-07), REQ-HOUSE-023 (**friendly name changed 2026-08-07**; now the master toilet's ONLY override). Armed by a hand LED press, which also lights the room; while active it stands the MT off-rule down entirely, `/5` sweep and away backstop included, and bypasses the on-rule's lux gate. **The object id is deliberately FROZEN at `mt_shower_hold`** — renaming it would mint a new entity_id and orphan the `restore: true` records. Do not "tidy" it. **REQ-HOUSE-025: this timer going `active` is the observable proof that an arm took — and on 2026-08-11 it did so only twice, both times with no LED edge before it (07:11:02.605 and 22:03:45.797 local), never on a hand press** |
| `timer.ct_shower_hold` | **CT Long Visit Override** (configuration.yaml, restore: true) | REQ-HOUSE-019 — created 2026-08-06, 45 min hard cap; identical role for the common toilet, same frozen object id; REQ-HOUSE-025 (same arm/release role, mirrored) |
| ~~`timer.mt_manual_override`~~ | MT Manual Override | **DELETED 2026-08-07** (`a2c6152`, REQ-HOUSE-023). Was REQ-HOUSE-012's 1 h (20 min from 2026-08-07) anti-relight suppression. Note for the `.storage` history: it had replaced the deleted `timer.house_manual_override`, the last `.storage` TIMER helper — the three `input_boolean`s below remain `.storage` helpers |
| ~~`timer.ct_manual_override`~~ | CT Manual Override | **DELETED 2026-08-07** (`a2c6152`, REQ-HOUSE-023). Was REQ-CT-003's 20 min anti-relight suppression, created 2026-08-06 |
| `input_boolean.house_away` | House Away | REQ-HOUSE-004, REQ-HOUSE-005, REQ-HOUSE-008, REQ-HOUSE-009 |
| `input_boolean.lr_movie_mode` | LR Movie Mode | REQ-LR-004, REQ-HOUSE-014 |
| `input_boolean.house_guest_mode` | House Guest Mode | REQ-HOUSE-014 (formerly REQ-HOUSE-013) |
| `binary_sensor.house_activity` | House Activity (template, configuration.yaml) | REQ-HOUSE-009 |
| `light.kitchen_strip_1`, `light.kitchen_strip_2` | Kitchen Strip 1 / 2 | REQ-HOUSE-018 — presence proxy for the out-of-HA kitchen FP2; behavioural weight as a SIGNAL, read by REQ-KITCHEN-001/002 |
| `light.pl_strip` | Private Lift Strip | REQ-HOUSE-018 — presence proxy for the out-of-HA PL FP2; **consumed by nothing today** (no automation or script reads it; it is only a target of the leaving-home/good-night/away-sweep off-lists) |
| `fan.living_room_living_room_fan`, `fan.living_room_living_balcony_fan`, `fan.master_bedroom_master_bedroom_fan`, `fan.master_bedroom_master_balcony_fan`, `fan.bedroom_2_bedroom_2_fan`, `fan.bedroom_3_bedroom_3_fan`, `fan.kitchen_yard_fan` | Living Room / Living Balcony / Master Bedroom / Master Balcony / Bedroom 2 / Bedroom 3 / Yard Fan | REQ-HOUSE-027 (**the complete in-scope list for "all fans", enumerated as at 2026-08-11 — a fan that appears live and not here is a defect in this row**), REQ-HOUSE-006 (four of them, via `good_night`). `fan.kitchen_yard_fan` is `unavailable` and has been at all 8 recent departures. **NOT fans and NOT targets:** the study fan (dumb motor behind `light.study_fan_power`) and anything behind `light.br2_fan_power` — reaching them means cutting a gang, which REQ-HOUSE-004 forbids. **UPDATE 2026-08-12: Keith has now asked for exactly that gang cut for the Study fan — REQ-HOUSE-028 — so "out of reach by construction" is no longer a closed answer, it is an open requirement. The `br2_fan_power` half of this sentence is contested: `fan.bedroom_2_bedroom_2_fan` exists as a smart entity and `4aaaa4a` commands it off by name (REQ-HOUSE-028 open question (d)).** |
| `light.mt_down_main_power`, `light.mt_down_shower_power`, `light.mbr_down_2_power`, `light.mbr_down_3_power`, `light.ct_down_power_1`, `light.ct_down_power_2`, `light.study_skylight_power`, `light.study_desk_strip_power`, `light.br2_spot_power`, `light.br2_fan_power` | Master Toilet Down Main/Shower Power, Master Bedroom Down 2/3 Power, Common Toilet Down Power 1/2, Study Skylight/Desk Strip Power, Bedroom 2 Spot/Fan Power | **The 10 named gangs believed to feed SMART loads.** REQ-HOUSE-002 (9 of them are `restore_power`'s target list), REQ-HOUSE-010, REQ-HOUSE-015, REQ-HOUSE-017, **REQ-HOUSE-028 (these are the gangs that must NOT be cut — acceptance test C2)**. CT feed map PROVEN 2026-08-11 (`1313373`): `ct_down_power_2` feeds both CT downs, `ct_down_power_1` feeds neither and its real load is unknown. **Live demonstration of the hazard, 2026-08-11: `br2_spot_power` off at 21:11:21.7 local → the two BR2 spots did not report `unavailable` until 21:27:25.6 / 21:27:51.9 (16+ min blind), and when the gang went back on at 20:18:09.2 both spots came back `on` — lit — 5.4–5.7 s later.** `light.br2_fan_power` is **contested**: REQ-HOUSE-027 calls it a dumb load, but `fan.bedroom_2_bedroom_2_fan` exists and is commanded by name (REQ-HOUSE-028 open question (d)) |
| `light.study_fan_power` | Study Fan Power | **The ONLY gang in the house confirmed to feed a DUMB load** — the Study fan has no `fan.*` entity (verified live 2026-08-12: seven fans exist, none in the Study). REQ-HOUSE-002 (in `restore_power`'s list, so it comes back on at every arrival), REQ-HOUSE-027 (recorded there as out of reach "by construction"), **REQ-HOUSE-028 — Keith named it by hand on 2026-08-12 and it is the entire buildable scope of that requirement today** |
| 18 unnamed gangs: `light.aqara_wall_switch_h1_pro`, `_2`, `_3`, `_12`, `_14`, `_19`, `_20`, `_21`, `_22`, `_25`, `_26`, `_27`, `_28`, `_29`, `_30`, `_31`, `light.aqara_wall_switch_d1`, `light.aqara_wall_switch_d1_2` | *"Aqara Wall Switch H1 Pro"* / *"Aqara Wall Switch D1"* (factory names — never renamed) | **(unmapped — and that is the finding.)** Their loads are unknown because the **2026-07-26 rename walkaround was never finished**. Enumerated live 2026-08-12: 12 `on`, 4 `off`, **2 (`_12`, `_14`) `unavailable`**. No requirement can name them and none may be cut — **REQ-HOUSE-028 acceptance test C3**. They are the direct blocker on the dumb-light half of REQ-HOUSE-028, whose scope list is consequently **empty**. **"HA sees no smart device behind it" is NOT evidence a gang is dumb** — the 13 LR downlights are smart and invisible to HA (REQ-LR-005) |
| `media_player.tv` (+ `remote.tv`, and the dead twin `media_player.tv_65_oled`) | TV / TV / TV 65" OLED | REQ-HOUSE-016 (the departure's `media_player.turn_off` target), **REQ-HOUSE-026 — the entity whose state reliability is now a stated decision trigger. Do NOT condition anything on `media_player.tv`, and do NOT delete the twin while the investigation runs: its 2026-08-11 08:16:02 wake is the independent witness.** `remote.tv` is wired to nothing but mirrored the same wake |
| `sensor.bukit_merah_2hr_forecast`, `sensor.singapore_rain_status` | NEA weather sensors (configuration.yaml) | REQ-BR3-001 (darkness gate) |
| `sensor.singapore_psi_central` | Singapore PSI Central (REST sensor, configuration.yaml) | (unmapped — informational only; no automation, script, or requirement reads it. Open question for Keith: was PSI meant to gate anything — e.g. closing the zips or a haze alert — or is dashboard display the whole intent?) |
