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
  devices, so cutting it makes them vanish from the system.
- **lux** — measured brightness; "below 50 lux" means the room reads dark.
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
- **override timer** — the opposite of a latch, and the two must never be confused. A
  *latch* (LED pressed ON) says "do not switch my lights OFF"; an *override timer*
  (lights switched OFF by hand) says "do not switch my lights back ON". Each toilet is
  to end up with one of each — see REQ-HOUSE-012 and REQ-CT-003 for the override
  timers, REQ-HOUSE-019 for the latches.
- **status quo (of a room)** — the room's ordinary automatic behaviour: motion lights it
  when dark, the room's own timeout switches it off. "Return the room to status quo"
  means every hold and every suppression is cleared, not just the one the house happens
  to be thinking about (REQ-HOUSE-019 refinement R2).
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
  Pending change, not yet built (REQ-HOUSE-019, decided 2026-08-05): this rule gains one
  extra term, `states('light.ct_led') != 'on'`, ANDed in front of its existing LED
  condition, so it never sends a redundant `turn_on` to an already-on LED (an 8%
  toggle-off risk on these gangs). Everything above survives verbatim — including the
  unavailable-downlights escape, which is what keeps this room lit when its downlights
  drop off the network.
  Second pending change, also not built (REQ-CT-003, stated 2026-08-06): this rule is the
  one that would gate on the common toilet's new manual-override timer, the way the MT
  on-rule gates on `timer.mt_manual_override` — a fail-open `!= 'active'` test, so an
  unknown or unavailable timer never blocks relighting. Nothing above is removed by it,
  and the 06:00–23:00 LED boundary in this rule is one half of the boundary
  inconsistency flagged in REQ-CT-003 open question 3.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781709066696` | CT - Lights on when dark + motion | on-rule, ladder, night LED gate |

- **Status:** Active (verified enabled 2026-08-04).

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
  2–12 s from the ceiling mount on 2026-08-05 (19:57:27 and 20:27:00). The MT
  deliberately uses 15 min instead; do not copy this value there.
  This 4-minute value is UNCHANGED by Keith's 2026-08-05 decision to put the
  human-asserted occupancy latch in this room too (REQ-HOUSE-019): the latch holds the
  off-rule back while it is held, it does not alter the timeout.
  Pending change, not yet built and now MANDATORY (REQ-HOUSE-019 Revision R1,
  2026-08-05/06): this rule gains the condition
  `{{ states('timer.ct_shower_hold') != 'active' }}`. Without it, this rule's own `/5`
  sweep is the thing that cancels the CT latch — measured doing exactly that on
  2026-08-04 07:10:00, when both CT downlights were `unavailable` so the sweep's LED-off
  was indistinguishable from a hand press. The 4-minute timeout and everything else
  above survive verbatim. Note the scope change: this rule had been out of scope for
  config changes since Keith dropped its `continue_on_error` fix; it is back in scope
  for this different reason.
  The 4 minutes are likewise UNCHANGED by REQ-CT-003 (Keith 2026-08-06, the common
  toilet's own manual-override timer): an override suppresses turn-ONs, it does not
  lengthen a timeout. This rule's own `/5` sweep offs are, however, a source of
  context-less CT light-offs that the new override starter must not mistake for a hand
  press — REQ-CT-003 open question 4.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1785902400001` | CT - Lights off after no motion 4 min | sole off-rule + sweep |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-CT-003 — The common toilet gets its own manual-off override timer — [STATED 2026-08-06, BEING DESIGNED — NOT BUILT]

- **Stated:** 2026-08-06 (~00:30), Keith, verbatim: *"please apply the similar treatment
  for `timer.mt_manual_override` on the CT, with it's own override."* Said immediately
  after his release-semantics statement (REQ-HOUSE-019 refinement R2) and in the same
  sitting.
- **Behaviour (REQUESTED — nothing is built):** Switching the common toilet's lights off
  by hand is to mean "I meant that — leave them off", so the room's motion lighting
  stands down for a while instead of relighting the moment somebody moves. It is the
  same mechanism the master toilet already has, given to the common toilet with its own
  separate timer, so one room's manual off never affects the other. The common toilet
  therefore ends up with **two complementary timers**, mirroring the master toilet:
  - a **shower hold** (`timer.ct_shower_hold`, REQ-HOUSE-019) — "do not switch my lights
    OFF";
  - an **override** (this requirement, a CT counterpart of `timer.mt_manual_override`) —
    "do not switch my lights back ON".
  What must NOT happen, so a reader does not over-read the request:
  - It does **not** reopen the living room or bedroom 3 overrides. Those were
    deliberately deleted on 2026-08-04 and stay deleted (REQ-HOUSE-012). The scope of
    this request is **the common toilet only**.
  - It does **not** change the CT's 4-minute timeout (REQ-CT-002) or anything the CT
    on-rule does today, including its unavailable-downlights escape (REQ-CT-001).
  - It must **not** be able to combine with the shower hold into a state where the room
    cannot light at all — the hold says "don't switch off", the override says "don't
    switch on"; both held at once, with the lights already off, is a dark toilet that
    motion cannot rescue. Naming the forbidden combination is part of the design
    (open question 5).
  - It must **not** ship on the pre-`4500cf6` "no parent context = a human did it" test
    (open question 4).
  **No numbers are agreed.** The MT's 1-hour cap, its 06:00–21:00 day gate and its
  15-minute vacancy cancel are the MT's, not the CT's, and are explicitly not inherited
  by default — see Open questions.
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
- **Delivered by:** **NOTHING YET.** No timer helper, automation or script implements any
  part of this as of 2026-08-06. The table lists the existing components it bears on and
  the new ones the request implies, so a reader can find them — nothing in it has been
  changed or created.

  | id / entity | alias | relationship (NOTHING BUILT) |
  |---|---|---|
  | *(new)* `timer.ct_manual_override` (name not yet stated) | — | **NOT CREATED.** The CT's own override timer. Lives in `Z:\configuration.yaml` like its MT counterpart, so it needs a **full HA restart**, not an `automation.reload` |
  | *(new)* CT override starter | — | **NOT CREATED.** The CT counterpart of `1786025520001`. Must ship with the context-ownership guard from the start (open question 4) |
  | *(new)* CT override vacancy cancel | — | **NOT CREATED.** The CT counterpart of `1786300000001` (open question 2) |
  | `1781709066696` | CT - Lights on when dark + motion | the only rule that would gate on the new timer, mirroring how `1781711024405` gates on the MT's. Gains a fail-open `!= 'active'` test; nothing removed |
  | `1785902400001` | CT - Lights off after no motion 4 min | unchanged BY THIS requirement (its `/5` sweep is a source of context-less CT offs the starter must not mistake for a hand press — open question 4). It separately gains the R1.9 shower-hold condition under REQ-HOUSE-019 |
  | `1786104000001` | House - Lights off backstop while away | its `/5` away sweep switches `light.ct_led` off routinely, with no automation parent — the second source of look-alike offs (open question 4) |
  | `timer.mt_manual_override` | MT Manual Override | the pattern being copied (REQ-HOUSE-012). Its measured defects are the specification of what NOT to repeat |
  | `script.leaving_home`, `script.coming_home` | Leaving Home / Coming Home | both explicitly cancel `timer.mt_manual_override` so it can never block the welcome lights. A CT override needs the same treatment or arrival can find the common toilet suppressed (open question 4) |
  | `timer.ct_shower_hold` *(also NOT CREATED)* | — | the CT's other timer (REQ-HOUSE-019). The pair's interaction is open question 5 |

- **Status:** **Stated 2026-08-06 and being designed — NOT IMPLEMENTED.** ha-architect is
  folding this and REQ-HOUSE-019's R2 refinement into one revision; ha-developer is
  applying ha-reviewer's corrections to `4500cf6` and has not started either. No house
  behaviour has changed. This entry moves to `Active` when the timer helper and its
  automations actually ship.
- **Open questions:** all six are design points handed to ha-architect, none is Keith's
  to answer unless marked.
  1. **Duration — to be derived, not inherited.** The MT's 1-hour cap is very likely
     wrong for a room the whole household uses ~18 times a day. It should come from the
     CT's own visit-interval history. Close-out: ha-architect states a figure with its
     basis and it is recorded in Behaviour.
  2. **Vacancy cancel.** Presumably matched to the CT's own 4-minute vacancy definition,
     the way the MT's cancel is matched to its 15 minutes (REQ-HOUSE-012). But note:
     **a 4-minute cancel may make the override so short-lived as to be pointless**, and
     if so, that is itself a finding to record rather than a number to pick. Close-out:
     ha-architect states the cancel rule and whether the override survives it.
  3. **Day-only gate and night bypass — and a pre-existing inconsistency to settle
     first.** The MT starter is gated 06:00–21:00 and the MT on-rule bypasses the timer
     21:00–06:00. Two things follow.
     (a) The **same** MT automation `1781711024405` treats **23:00–06:00** as night for
     its LED tier but **21:00–06:00** for the override bypass (both verified in the YAML,
     2026-08-06); ha-architect's reading is that the boundaries were probably meant to
     match. **That is a question for Keith, not something to fix silently**, and it
     affects the MT as much as the CT. Close-out: Keith states which boundary he means.
     (b) Measured consequence for this requirement, found by the scribe: the motivating
     incident happened at **22:24 SGT**, which is **outside** a 06:00–21:00 starter gate
     *and* inside a 21:00–06:00 on-rule bypass. **A straight port of the MT's gating would
     not have prevented the 22:32:50 relight that prompted the request.** Whatever gate
     the CT gets has to cover the case that caused it, or the requirement is delivered in
     name only.
  4. **It must ship with the context-ownership guard from day one** — the one just fixed
     on the MT in commit `4500cf6`. A CT copy built on the old `parent_id is none` shape
     would reproduce the six-spurious-arms bug immediately, and **the CT is more exposed
     than the MT was**: the CT off-rule's `/5` sweep and the away backstop both switch
     `light.ct_led` off routinely with no parent, and the CT downlights are `unavailable`
     83.9% / 71.0% of the window, so those offs frequently arrive looking "solo".
     `script.leaving_home` and `script.coming_home` are the third source, and they cancel
     the MT timer explicitly today. Close-out: the shipped starter carries the ownership
     test and this note is replaced by the delivered rows.
  5. **Interaction between the CT's two timers.** The hold says "do not switch off", the
     override says "do not switch on". The combination that must not be reachable is one
     that leaves the room unable to light at all. Close-out: ha-architect states the
     precedence rule (which timer wins, and what cancels what) and it is recorded here.
     Related: REQ-HOUSE-019 R2 leaves open whether a hand-pressed LED-off should ARM this
     override as well as releasing the hold — the answer decides half of this question.
  6. **Scope is the common toilet only.** The LR and BR3 overrides were deliberately
     removed on 2026-08-04 and this does not reopen them (REQ-HOUSE-012). Recorded as an
     open question only so an implementer cannot read "similar treatment" as "restore the
     old house-wide behaviour". Close-out: none needed — it closes when the CT-only
     implementation ships.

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
  unreachable. Additionally, during day hours (06:00–21:00) the rule stands down
  while `timer.mt_manual_override` is running (REQ-HOUSE-012 — a fail-open gate, so
  a broken timer never blocks relighting); at night motion always relights.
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
  Pending change, not yet built (REQ-HOUSE-019, decided 2026-08-05): this rule gains one
  extra term, `states('light.mt_led') != 'on'`, ANDed in front of its existing LED
  condition, so it never sends a redundant `turn_on` to an already-on LED. Nothing else
  changes — the LED keeps being switched on automatically.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781711024405` | MT - Lights on when dark + motion | on-rule, ladder, night LED gate, override gate |

- **Status:** Active (verified enabled 2026-08-04).
- **Open questions:**
  - **Is there a hub-side Aqara rule on the master toilet after all?** The timing
    evidence above says yes and contradicts Keith's 2026-08-02 statement. Close-out:
    Keith looks in the Aqara app, and either deletes the rule (which is also the only
    real fix for the mid-shower blackouts, REQ-HOUSE-019) or reports that none exists,
    in which case the ~30 s all-three offs need another explanation.

### REQ-MT-002 — Master-toilet lights off after 15 minutes empty

- **Stated:** 25 min on 2026-08-01 (commit `ad4b42d`, replacing a 2-min/10-min pair
  after eight days of history showed 80 wrongful turn-offs); cut to 15 min on
  2026-08-03 at Keith's request — "25 minutes seems really long" (commit `bf8fe74`).
- **Behaviour:** All four master-toilet lights (the LED and all three downlights —
  Down 1 since 2026-08-04, REQ-MT-003) turn off after the motion sensor has
  been quiet 15 minutes. Sole off-rule for the room. The off action carries
  `continue_on_error` (since 2026-08-04, reviewer fix D4, commit `ca3c6dd`) so one
  unavailable downlight cannot abort the rest of the sweep. Carries the 5-min sweep (REQ-HOUSE-011) — the
  2026-08-03 14:57 ghost (a downlight turning itself on in an empty room) burned 3
  hours because an edge-triggered rule never catches a light that comes on with
  nobody there. Offs fired by the P2 vacancy EDGE carry a parent context and so do not
  start the override timer; offs fired by this rule's `/5` sweep carry NO context and
  DO start it — corrected 2026-08-05, see REQ-HOUSE-012.
- **Why / trade-offs:** The PIR cannot see the shower or a seated person and went
  quiet up to 19.5 min during real visits; at 15 min occasional lights-off on a long
  shower is explicitly accepted (restated to Keith at the change).
  **The timeout question is CLOSED at 15 minutes as of 2026-08-05.** The tester's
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
  | `1785902400002` | MT - Lights off after no motion 15 min | sole off-rule + sweep |

- **Status:** Active (verified enabled 2026-08-04). Value fixed at 15 min, closed
  2026-08-05.
- **Open questions:**
  - **The rule's own `description:` in `automations.yaml` is now out of date** — it
    still says "restore 25 min or add a second presence signal (humidity sensor or
    mmWave) before shortening again", all of which the 2026-08-05 closure supersedes.
    This document does not edit config. Close-out: whoever owns config (ha-developer,
    via the orchestrator) rewrites that description to say 15 min is the measured knee
    and the latch is the lever, and the change is noted here.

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
  | `1785902400002` | MT - Lights off after no motion 15 min | Down 1 in the off set; the `light.turn_off` gained `continue_on_error: true` (reviewer D4 — one unavailable down must not abort the rest of the sweep) |
  | `1785952800001` | House - Toilet downlight offline alert | watches Down 1 (fifth node); MT branch suppressed unless BOTH MT gangs on and stable 5+ min (feed unproven; reviewer D1 — see REQ-HOUSE-003) |
  | `1786104000001` | House - Lights off backstop while away | Down 1 in the sweep set |
  | `1786190000001` | House - Away ghost light escalation (power cut) | watches Down 1, repeat-off tier only — deliberately NOT in the gang map while the feed is unproven |
  | `1786025520001` | MT - Start override timer on manual off (day only) | watches Down 1 for context-less daytime offs (REQ-HOUSE-012 — omitted from the Record-time prediction) |
  | `script.leaving_home` | Leaving Home | Down 1 in the departure light cut |
  | `script.coming_home` | Coming Home | pair-feeds-pair cleanup: Down 1 listed under BOTH MT gangs in `cut_downs`, so either cut gang's arrival cleanup also switches Down 1 off (omitted from the prediction) |
  | `script.power_cycle_mt_downs` | Power Cycle MT Downlights | cycling both gangs covers Down 1 whichever feeds it; the rejoin wait now requires all three downs back; end-dark cleanup includes Down 1 |
  | `script.restore_power` | Restore Power | no gang change needed (both MT gangs already listed); description records `select.mt_down_1_power_on_behaviour` verified `on` 2026-08-04 (omitted from the prediction) |

- **Status:** Active (delivered 2026-08-04, commits `97b3932` + `ca3c6dd`; live
  first-fire captured by the tester at 20:41:19 local — all four MT lights off in
  4.2 s including Down 1; the override-timer starter correctly did NOT start on
  those automation-context offs, and the vacancy-cancel fired the same instant.
  Note added 2026-08-05: that fire was the P2 vacancy EDGE, which does carry a
  context — it does NOT generalise. The same rule's `/5` sweep offs carry none and DO
  start the timer; see the correction under REQ-HOUSE-012).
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
  it clears Movie Mode and the master-toilet override timer, switches off every named
  room light (and, since 2026-08-04, the TV — REQ-HOUSE-016), closes the
  living-room ziptrack, then marks the house away. Concretely:
  `script.leaving_home` cancels `timer.mt_manual_override` (since 2026-08-04,
  REQ-HOUSE-012 — previously the house-wide timer; so nothing blocks the coming-home
  welcome. That cancel is currently self-defeating: the script's own MT light-offs run
  immediately after it and re-start the timer — measured 2026-08-05, four starts at
  08:20:53; see the correction under REQ-HOUSE-012) and arms `input_boolean.house_away` — which is what makes the LR G3 the
  coming-home trigger (REQ-HOUSE-005). Leave the flat within the
  welcome's dead window. Deliberately NOT touched: the `*_power` wall gangs (cutting
  them makes smart devices unavailable), every unrenamed `aqara_wall_switch_h1_pro_*`
  gang (loads unknown — 2026-07-26 walkaround unfinished), ALL fans (kids may be
  sleeping under one), the BR2 kids' spots, Guest Mode (a multi-day state that
  outlives one departure), and camera/voice hardware.
- **Why / trade-offs:** Away can be armed with kids asleep at home — the fan/BR2
  exclusions exist exactly for that; the away defences (REQ-HOUSE-008/009) carry the
  same exclusions.
- **Delivered by:**

  | entity | alias | role |
  |---|---|---|
  | `script.leaving_home` | Leaving Home | the command |
  | `input_boolean.house_away` | House Away | the away flag it arms |

- **Status:** Active (verified 2026-08-04).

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
  cut — REQ-HOUSE-009), cancels the MT override timer (`timer.mt_manual_override`
  since 2026-08-04, REQ-HOUSE-012), fires the LR on-automation with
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
- **Why / trade-offs:** Edge-triggered off-rules never catch a light that comes on in
  an already-empty room. Keith chose lights-off house-wide over cutting power gangs.
  Known tension, recorded 2026-08-05 and NOT yet resolved: two of the
  unconditionally-swept rooms — kitchen and PL — do have a presence signal after all,
  the hub-driven presence-proxy lights of REQ-HOUSE-018, and the swept lights ARE
  those proxy lights (`light.kitchen_strip_1`/`_2` and `light.pl_strip`). So while
  away is armed with people at home, this sweep both ignores their presence and
  destroys the signal every five minutes. See the open question under REQ-HOUSE-018.
  Pending change, not yet built and MANDATORY when the toilet latch ships
  (REQ-HOUSE-019 Revision R1, 2026-08-05/06): this sweep's CT branch gains
  `{{ states('timer.ct_shower_hold') != 'active' }}`. This sweep produced a measured
  false release of the (not-yet-built) latch on 2026-08-05 08:26:01 — it switched
  `light.ct_led` off while both CT downlights were already not `on`, so nothing grouped
  and the off looked like a hand press. The same event is the evidence for R1's
  placement rule: this automation rewrote its own state with a fresh context **0.31 s**
  after issuing the off, which is why an ownership test must run in `conditions:` and
  never after a delay.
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

- **Status:** Active (verified enabled 2026-08-04).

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
  Interaction recorded 2026-08-05/06 (REQ-HOUSE-019 Revision R1), not yet built: the
  `/5` sweep leg is exactly what a held occupancy latch has to stand down, and — because
  a sweep moves only the lights that are actually on — a sweep in a room whose other
  lights are already off or unavailable is indistinguishable from a hand press. Two such
  sweeps were measured cancelling the (unbuilt) CT latch. When the latch ships, the CT
  off-rule and the away backstop's CT branch must both check the latch timer; see
  REQ-HOUSE-019 R1.9.
- **Delivered by:**

  | id | alias | role |
  |---|---|---|
  | `1781705620945` | Study - Strips off after no motion 1 min | sweep + 1-min hold |
  | `1785902400001` | CT - Lights off after no motion 4 min | sweep + 4-min hold |
  | `1785902400002` | MT - Lights off after no motion 15 min | sweep + 15-min hold |
  | `1781712910632` | LR - Strips off after no motion 1 min | sweep + P2/camera holds |
  | `1781929450900` | BR3 - Spots off after no motion 5 min | sweep + 5-min camera hold |
  | `1785960000003` | Kitchen - Downlights off when kitchen empty | sweep + 2-min/5-min strip hold (REQ-KITCHEN-002) |

- **Status:** Active (verified enabled 2026-08-04).

### REQ-HOUSE-012 — Manual-off override timer: master toilet keeps it, LR and BR3 dismantled — [MT-ONLY SCOPE REVERSED FOR THE COMMON TOILET 2026-08-06 → REQ-CT-003]

- **Stated:** 2026-08-04, Keith — stated in two steps the same morning. First, after
  the cross-room incident: "the master toilet override timer should only apply to the
  master toilet lights" (per-room scoping). Then, after the evidence pull, narrowed
  further the same day: "only apply the override timer to the master toilet for now,
  there is no need for the rest to have the override timer." The MT-only form is the
  final decision; the intermediate per-room-everywhere form was never built.
- **Behaviour:** Switching any master-toilet light off by hand during the day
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
  A fix has been DESIGNED but is NOT approved and NOT implemented; nothing about the
  behaviour above has changed. The automation's own `description:` still asserts the
  false claim — correcting it is a config change, outside this document's remit
  (see Open questions).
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
  **SCOPE REVERSED FOR THE COMMON TOILET, 2026-08-06 — REQ-CT-003.** Keith asked that
  the common toilet get "its own override" too, after ha-reviewer flagged the gap with a
  measured case (2026-08-05 22:24:08 hand press, undone by a motion relight 8 m 42 s
  later). So the "MASTER TOILET ONLY" scope in this entry's original heading is no longer
  true and the heading now says so. **What has NOT changed:** the LR and BR3 overrides
  stay deleted, and the 4:1 evidence that killed them stands untouched — that pull
  measured the LR and BR3, and the CT was never separately evaluated because it had no
  override to measure. Nothing about the CT is built: REQ-CT-003 is stated and being
  designed, and its numbers are explicitly NOT inherited from the MT's.
  Also related, 2026-08-06: REQ-HOUSE-019's R2 refinement makes a hand-pressed toilet
  LED-off mean "I am done and leaving" — it must cancel **this** timer as well as the
  shower hold, and switch the room's downlights off. Note the tension a reader will hit
  in the config: `1786025520001` triggers on `light.mt_led` going off (it watches all
  four MT lights), so in day hours the very press that is meant to release the room also
  arms this timer. Which side wins is REQ-HOUSE-019's open question, not a settled fact.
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
- **Delivered by:**

  | id / entity | alias | role |
  |---|---|---|
  | `timer.mt_manual_override` | MT Manual Override | the 1 h timer (`configuration.yaml`, `restore: true` so an active suppression survives a restart) |
  | `1786025520001` | MT - Start override timer on manual off (day only) | starter — watches all four MT lights (Down 1 since 2026-08-04, REQ-MT-003) for context-less daytime offs |
  | `1786300000001` | MT - Cancel override timer on vacancy | early cancel after 15-min PIR vacancy, /5 sweep |
  | `1781711024405` | MT - Lights on when dark + motion | the only automation that gates on the timer (fail-open `!= 'active'` OR night bypass) |
  | `script.leaving_home`, `script.coming_home` | Leaving Home / Coming Home | both cancel the timer so it can never block the welcome lights |

- **Status:** Active (implemented 2026-08-04, commits `d4ea15a` + `b36365c`; all
  three automations verified enabled and the timer entity live, 2026-08-04).
  Supersedes REQ-HOUSE-001. Its MT-only scope is superseded for the common toilet as of
  2026-08-06 by REQ-CT-003 (stated, not built); the LR/BR3 dismantling stands unchanged.
  The adversarial review of the implementing diff
  completed 2026-08-04 — clean, no config fixes required (it did not catch the
  context defect corrected above, found 2026-08-05).
- **Open questions:**
  - The starter automation `1786025520001`'s `description:` still states the false
    "automation offs never start the timer" claim, and so does nothing in the config
    warn the next reader. Close-out: the orchestrator has the description corrected
    (config change — not this document's remit) and this note is removed.
  - The spurious-start defect has a designed fix that is NOT approved and NOT
    implemented. Until it ships, every `/5` sweep off, every `leaving_home`, and every
    away-backstop sweep that finds an MT light on starts a 1-hour suppression of MT
    motion lighting in day hours. Close-out: Keith approves a fix and it ships, or he
    accepts the behaviour explicitly.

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

### REQ-HOUSE-016 — Leaving home also switches the TV off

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

- **Status:** Active (delivered 2026-08-04, commit `3b603e2`; config loaded and
  smoke-tested — the full step has not yet run in a real departure, see the
  pending-checks note under REQ-MT-003).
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

### REQ-HOUSE-019 — A hand-pressed toilet LED means "I am still in here" (occupancy latch, both toilets) — [DESIGN REVISED (R1, then R2 release semantics) 2026-08-05/06 — NOT BUILT]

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
- **Delivered by:** NOTHING YET. The design is decided; no automation, script, or
  helper implements any part of it and no config has changed as of 2026-08-05 ~23:59.
  The table below lists the EXISTING components the requirement bears on plus the NEW
  components the agreed design needs, so a reader can find them — nothing in it has
  been changed or created.

  | id / entity | alias | relationship (NOTHING BUILT) |
  |---|---|---|
  | `light.mt_led` | Master Toilet LED | the MT latch switch (on/off-only device) |
  | `light.ct_led` | Common Toilet LED | the CT latch switch (on/off-only device) |
  | `1785902400002` | MT - Lights off after no motion 15 min | the off-rule the latch must hold back (REQ-MT-002); stays at 15 min |
  | `1785902400001` | CT - Lights off after no motion 4 min | the off-rule the latch must hold back (REQ-CT-002); stays at 4 min. **R1.9 — MANDATORY: gains `{{ states('timer.ct_shower_hold') != 'active' }}`.** Its own `/5` sweep is otherwise the thing that releases the CT latch (it did exactly that on 2026-08-04 07:10:00). Back IN scope for config changes, having been out of scope since Keith dropped its `continue_on_error` fix |
  | `1786104000001` | House - Lights off backstop while away | **R1.9 — its CT branch gains the same latch condition.** Its `/5` sweep produced the second measured false release, 2026-08-05 08:26:01, and is the automation whose 0.31 s context rewrite (R1.4) proves the ownership test must sit in `conditions:` (REQ-HOUSE-008) |
  | `1781711024405` | MT - Lights on when dark + motion | KEEPS switching the LED on automatically; gains one term, `states('light.mt_led') != 'on'`, ANDed in front of its existing LED `if` (source of the Finding 1 redundant-`turn_on` bug). Nothing removed |
  | `1781709066696` | CT - Lights on when dark + motion | same guard for the CT (`states('light.ct_led') != 'on'`); its day branch and its unavailable-downlights escape survive verbatim — this rule was the only reason the CT had any light during the 2026-08-05 19.3 h downlight outage |
  | `timer.mt_manual_override` | MT Manual Override | the DIFFERENT, existing override (REQ-HOUSE-012) — complementary, must not be conflated. **R2.1: the release leg must CANCEL this too, not only the shower hold** |
  | *(new, NOT CREATED)* `timer.ct_manual_override` (name not yet stated) | — | the CT's own override timer, requested 2026-08-06 — **REQ-CT-003.** The CT release leg must cancel it for the same reason (R2.1) |
  | *(new)* `timer:` helper(s) in `Z:\configuration.yaml`, incl. `timer.ct_shower_hold` and `timer.mt_shower_hold` | — | **NOT CREATED.** The latch is held by a timer helper, which lives in `configuration.yaml`, which means the change needs a **full Home Assistant restart — an `automation.reload` will NOT pick it up.** Plan the implementation window accordingly. R1.9 named the CT helper `timer.ct_shower_hold`; the MT counterpart is named `timer.mt_shower_hold` in the R2 design as relayed 2026-08-06 — so **one hold helper per toilet**, plus one override helper per toilet, four timers in total once REQ-CT-003 ships |
  | *(design constraint, no component)* release = full status quo | — | **R2.1/R2.3 — a hand-pressed LED-off cancels every timer holding the room away from normal behaviour AND switches that room's downlights off immediately.** An implementation that cancels only its own hold timer reproduces the defect Keith's 2026-08-06 statement was aimed at |
  | *(design constraint, no component)* ownership test placement | — | **R1.4 — the context-ownership test lives in `conditions:` on every leg (arm, release, relight); the solo test lives in `actions:` after the delay. Never the other way round.** It fails OPEN if moved: a miss becomes a false release. Any reviewer or refactor that "tidies" the two tests together is reintroducing the defect |

- **Status:** **Decided and designed 2026-08-05; design REVISED (R1) 2026-08-05/06 and
  REFINED (R2) 2026-08-06 — NOT IMPLEMENTED.** Keith chose the both-toilets option with
  the full design including the relight leg; the parameters above are agreed and
  unchanged by R1 and R2. R1 changed how a hand press is recognised, added a mandatory CT
  off-rule condition, and dropped the CT relight leg. R2 changed what a release does: it
  clears every hold and suppression on the room and switches that room's downlights off.
  Nothing is built and no house behaviour has changed. Implementation is QUEUED:
  ha-architect is folding R2 and REQ-CT-003 into one revision, and ha-developer is
  currently applying ha-reviewer's corrections to `4500cf6` and has not started the
  latch. This entry moves to `Active` only when the automations and the timer helpers
  actually ship.
- **Open questions:** (the auto-on, CT-dark, CT-scope, backstop, toggle-hazard,
  timeout and lights-off-on-release questions are all CLOSED — see the closed list at
  the end)
  - **Is ownership-plus-solo strong enough now that a false release blacks out a room?**
    (R2.5.) Under R1 a misclassified release cost a re-armed timeout; under R2 it darkens
    an occupied toilet on the spot, and both measured false-release cases were in the CT,
    where the solo test is weakest. With ha-architect. Close-out: ha-architect either
    strengthens the guard or states on the record that the existing two tests carry the
    heavier consequence.
  - **Should a hand-pressed LED-off also ARM the room's manual override?** Two readings,
    both defensible: "done, lights off, and stay off" (arm it), versus leave motion free
    to relight, which is self-correcting if he is still in the room. Under the second, the
    room may relight as he towels off; under the first, a daytime press buys up to an hour
    of a toilet that will not light on motion — the exact failure this night's work was
    spent removing. With ha-architect. Close-out: stated, and recorded here and in
    REQ-CT-003.
  - **Does R2 stay coherent on the CT when the downlights are `unavailable`?** They were
    unavailable 83.9% / 71.0% of the recorded window, so on the common toilet "switch the
    LED off and take the downlights with it" often means the LED *was* the room's light
    and there is nothing else to switch. With ha-architect. Close-out: ha-architect states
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
  - **~~One timer helper or two?~~ — SETTLED 2026-08-06, kept for the trail.** One hold
    helper per toilet: `timer.ct_shower_hold` (named in R1.9) and `timer.mt_shower_hold`
    (named in the R2 design relayed 2026-08-06). With REQ-CT-003's override timer that
    makes **four timer helpers** in total once both ship, all in
    `Z:\configuration.yaml`, so the implementation needs a **full HA restart**, not an
    `automation.reload`. Remaining close-out: the CT override helper's name is stated at
    implementation and recorded in REQ-CT-003's Delivered by.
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

---

## Traceability table

All 20 automations verified **enabled** against the live system on 2026-08-05
(full live sweep at the `6f307b8..HEAD` Sync pass, after the kitchen off-delay commit
`acbf8df`; every alias below re-read from the running system and unchanged — the only
non-`on` automation entities are the two known registry leftovers below). The 20 ids
in `automations.yaml` and the 20 live automations match exactly: none added, none
removed. Entity_ids are frozen legacy slugs —
several no longer match the alias (e.g. `automation.br3_spots_on_when_motion_test`
is the live BR3 on-rule). Key on the YAML `id:`.

| YAML `id:` | Alias (current) | Enabled (as verified 2026-08-05) | Serves |
|---|---|---|---|
| `1781705595272` | Study - Strips on when dark + motion | yes | REQ-STUDY-001 |
| `1781705620945` | Study - Strips off after no motion 1 min | yes | REQ-STUDY-001, REQ-HOUSE-011 |
| `1781705644338` | Study - Strips off when room gets bright | yes | REQ-STUDY-001 |
| `1781709066696` | CT - Lights on when dark + motion | yes | REQ-CT-001 |
| `1785902400001` | CT - Lights off after no motion 4 min | yes | REQ-CT-002, REQ-HOUSE-011 |
| `1781711024405` | MT - Lights on when dark + motion | yes | REQ-MT-001, REQ-MT-003, REQ-HOUSE-012 |
| `1785902400002` | MT - Lights off after no motion 15 min | yes | REQ-MT-002, REQ-MT-003, REQ-HOUSE-011 |
| `1781712894495` | LR - Strips on when dark + motion | yes | REQ-LR-001, REQ-LR-004, REQ-HOUSE-014 (timer gate removed 2026-08-04 per REQ-HOUSE-012) |
| `1785960000001` | LR - Strips on from camera motion (replica) | yes | REQ-LR-003 |
| `1781712910632` | LR - Strips off after no motion 1 min | yes | REQ-LR-002, REQ-LR-004, REQ-HOUSE-011, REQ-HOUSE-014 |
| `1785960000002` | Kitchen - Downlights warm white on presence (evening) | yes | REQ-KITCHEN-001, REQ-HOUSE-018 (guest gate removed 2026-08-04 per REQ-HOUSE-014) |
| `1785960000003` | Kitchen - Downlights off when kitchen empty | yes | REQ-KITCHEN-001, REQ-KITCHEN-002, REQ-HOUSE-011, REQ-HOUSE-018 (guest gate removed 2026-08-04 per REQ-HOUSE-014) |
| `1781929421495` | BR3 - Spots on when motion + dark | yes | REQ-BR3-001 (timer gate removed 2026-08-04 per REQ-HOUSE-012) |
| `1781929450900` | BR3 - Spots off after no motion 5 min | yes | REQ-BR3-002, REQ-HOUSE-011 |
| `1786025520001` | MT - Start override timer on manual off (day only) | yes | REQ-HOUSE-012, REQ-MT-003 (watches Down 1) |
| `1786300000001` | MT - Cancel override timer on vacancy | yes | REQ-HOUSE-012 |
| `1785952800001` | House - Toilet downlight offline alert | yes | REQ-HOUSE-003, REQ-MT-003 (five nodes; power-aware both toilets, gangs on + stable 5 min, since 2026-08-04 — `389fe7a`/`97b3932`/`ca3c6dd`) |
| `1786026600001` | House - Coming home welcome (LR camera) | yes | REQ-HOUSE-005 |
| `1786104000001` | House - Lights off backstop while away | yes | REQ-HOUSE-008, REQ-MT-003 |
| `1786190000001` | House - Away ghost light escalation (power cut) | yes | REQ-HOUSE-009, REQ-MT-003 (Down 1 repeat-off tier) |

Unmapped automations: **none** — every automation id above serves at least one
requirement.

Agreed but NOT BUILT (REQ-LR-006): the two bridged feature-wall downlights
(`light.living_room_lr_down_fw_1`/`_2`) were recorded on 2026-08-04 as being wired
into `script.leaving_home`, `script.good_night`, `1785960000001` and `1786026600001`.
No implementing commit was ever made — a live and config check on 2026-08-05 found no
reference to either light anywhere in HA, so no row above carries REQ-LR-006. The
rows will be updated when the wiring actually ships.

Decided, designed, and REVISED (R1) but still NOT BUILT (REQ-HOUSE-019): Keith's
human-asserted occupancy latch — a hand-pressed toilet LED meaning "I am still in here"
— was decided in full on 2026-08-05 (~23:59) for BOTH toilets, with agreed hard caps and
vacancy releases and a relight leg, chosen against ha-architect's MT-only recommendation
(a dissent that still stands, and is still overridden). **Revision R1, 2026-08-05/06,
fixed a defect in the release leg** (a lights-off sweep is indistinguishable from a hand
press whenever the room's other lights are already off or unavailable — two measured
false releases, both on `light.ct_led`). **Refinement R2, 2026-08-06, changed what a
release does:** a hand-pressed LED-off means "I am done and leaving" — it cancels every
hold and suppression on the room (including the manual-override timer, not just the
shower hold) and switches that room's downlights off immediately, on both toilets. That
also raises the price of a false release from a re-armed timeout to an instantly dark
occupied room, which is an open question with ha-architect. As of this document no
automation, script, or helper implements any part of it, so no row above carries
REQ-HOUSE-019, deliberately.
When it ships:
- the two on-rules `1781711024405` and `1781709066696` will also serve REQ-HOUSE-019
  (each gains an LED redundancy guard; they keep every behaviour they have today,
  including the CT's unavailable-downlights escape);
- `1785902400001` (CT off-rule) and `1786104000001` (away backstop, CT branch) will also
  serve it — each **must** gain `{{ states('timer.ct_shower_hold') != 'active' }}` per
  R1.9. This is mandatory, not optional: without it those two rules' own `/5` sweeps are
  what cancel the CT latch. `1785902400001` is thereby back IN scope for config changes.
Implementation also needs new `timer:` helper(s) in `Z:\configuration.yaml` — R1 names
`timer.ct_shower_hold`, implying one per toilet — and therefore a **full HA restart**,
not an `automation.reload`. It queues behind ha-reviewer and ha-tester clearing commit
range `cbae4b4..4500cf6`.

Stated but NOT BUILT (REQ-CT-003, Keith 2026-08-06 ~00:30): the common toilet's own
manual-override timer — "I switched the CT lights off by hand, do not relight me" — the
counterpart of `timer.mt_manual_override`. Nothing exists: no timer helper, no starter,
no vacancy cancel, and no row above carries REQ-CT-003. When it ships it needs a new
`timer:` helper in `Z:\configuration.yaml` (hence a **full HA restart**), a CT starter
and a CT vacancy cancel mirroring `1786025520001` / `1786300000001`, and a fail-open
`!= 'active'` gate added to `1781709066696`. It reverses REQ-HOUSE-012's MT-only scope
**for the common toilet only** — the LR and BR3 overrides stay retired. Two things the
implementation must not get wrong, both recorded in full under REQ-CT-003: it ships with
the `4500cf6` context-ownership guard from day one (the CT off-rule's `/5` sweep, the
away backstop `1786104000001` and both home/away scripts all produce parent-less CT
light-offs), and its duration/gating are derived for the CT rather than inherited from
the MT — the incident that prompted it happened at 22:24, outside the MT's 06:00–21:00
starter gate.

Config-side `description:` corrections outstanding (this document must not edit
config): (a) `1786025520001` — its description still claims it can tell manual offs
from the house's own offs, which is false (its `/5`-sweep, `leaving_home` and
away-backstop offs all start the override timer, REQ-HOUSE-012); (b) `1785902400002` —
its description still offers "restore 25 min or add a second presence signal before
shortening again", superseded 2026-08-05 when the MT timeout was closed at 15 min
(REQ-MT-002).

Agent-process deliveries (no HA config): REQ-HOUSE-015 and REQ-HOUSE-017 are
delivered by the ha-watchdog agent (brief `Z:\.claude\agents\ha-watchdog.md`,
ledger `Z:\.claude\watchdog\incidents.csv`), not by any automation above.

### Retired automations

| YAML `id:` | Last alias | Fate | Date |
|---|---|---|---|
| `1781929932408` | House - Start override timer on manual off (LR, day only) | deleted — house-wide override timer dismantled (REQ-HOUSE-001 → REQ-HOUSE-012), commits `d4ea15a`/`b36365c` | 2026-08-04 |
| `1781964706164` | House - Start override timer on manual off (BR3, day only) | deleted — same dismantling | 2026-08-04 |

Registry leftovers (cosmetic, verified live 2026-08-04): the two deleted timer
starters left orphaned `unavailable` automation entities in the entity registry —
`automation.house_start_override_timer_on_manual_off_br3` (was the **LR** starter,
id `1781929932408`, despite the `br3` slug) and
`automation.house_start_override_timer_on_manual_off_br3_day_only` (the BR3 starter,
id `1781964706164`). They run nothing; removing them is a UI/registry cleanup for
Keith or a config agent, noted here so the misleading slugs don't send anyone
hunting for live automations that no longer exist.

### Scripts and helpers with behavioural weight

| Entity | Alias | Serves |
|---|---|---|
| `script.leaving_home` | Leaving Home | REQ-HOUSE-004, REQ-LR-004 (clears movie mode), REQ-HOUSE-012 (cancels MT timer), REQ-MT-003 (Down 1 in the cut), REQ-HOUSE-016 (TV off) |
| `script.coming_home` | Coming Home | REQ-HOUSE-005, REQ-HOUSE-007 (60% cap), REQ-HOUSE-009/010 (re-power + cleanup), REQ-HOUSE-012 (cancels MT timer), REQ-MT-003 (pair-feeds-pair Down 1 cleanup) |
| `script.good_night` | Good Night | REQ-HOUSE-006, REQ-LR-004 |
| `script.restore_power` | Restore Power | REQ-HOUSE-002 (incl. CT gangs since `389fe7a`), REQ-HOUSE-009, REQ-HOUSE-010, REQ-MT-003 |
| `script.power_cycle_mt_downs` | Power Cycle MT Downlights | REQ-HOUSE-009, REQ-MT-003 (all-three-downs rejoin wait) |
| `script.power_cycle_mbr_downs` | Power Cycle MBR Downlights | REQ-HOUSE-009 |
| `script.zip_set_position` | Zip Set Position | REQ-HOUSE-007 |
| `script.lr_zip_open` / `lr_zip_close` / `lr_zip_pause` | LR Zip Open/Close/Pause | REQ-HOUSE-007 |
| `script.mbr_zip_open` / `mbr_zip_close` / `mbr_zip_pause` | MBR Zip Open/Close/Pause | REQ-HOUSE-007 |
| `timer.mt_manual_override` | MT Manual Override (configuration.yaml, restore: true) | REQ-HOUSE-012 (replaced the deleted `timer.house_manual_override`, which was the last `.storage` TIMER helper — the three input_booleans below remain `.storage` helpers). **Still the ONLY timer entity in the house, verified live 2026-08-06 ~00:55** — the CT counterpart (REQ-CT-003) and the two shower-hold helpers (REQ-HOUSE-019) do not exist yet |
| `input_boolean.house_away` | House Away | REQ-HOUSE-004, REQ-HOUSE-005, REQ-HOUSE-008, REQ-HOUSE-009 |
| `input_boolean.lr_movie_mode` | LR Movie Mode | REQ-LR-004, REQ-HOUSE-014 |
| `input_boolean.house_guest_mode` | House Guest Mode | REQ-HOUSE-014 (formerly REQ-HOUSE-013) |
| `binary_sensor.house_activity` | House Activity (template, configuration.yaml) | REQ-HOUSE-009 |
| `light.kitchen_strip_1`, `light.kitchen_strip_2` | Kitchen Strip 1 / 2 | REQ-HOUSE-018 — presence proxy for the out-of-HA kitchen FP2; behavioural weight as a SIGNAL, read by REQ-KITCHEN-001/002 |
| `light.pl_strip` | Private Lift Strip | REQ-HOUSE-018 — presence proxy for the out-of-HA PL FP2; **consumed by nothing today** (no automation or script reads it; it is only a target of the leaving-home/good-night/away-sweep off-lists) |
| `sensor.bukit_merah_2hr_forecast`, `sensor.singapore_rain_status` | NEA weather sensors (configuration.yaml) | REQ-BR3-001 (darkness gate) |
| `sensor.singapore_psi_central` | Singapore PSI Central (REST sensor, configuration.yaml) | (unmapped — informational only; no automation, script, or requirement reads it. Open question for Keith: was PSI meant to gate anything — e.g. closing the zips or a haze alert — or is dashboard display the whole intent?) |
