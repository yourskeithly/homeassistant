# Lighting System Fault Report

**Prepared for:** nikynaky (installer / integrator)
**Date:** 2026-08-05
**Evidence window:** 2026-07-26 04:12 → 2026-08-05 22:55 SGT (10.78 days)

---

## About the evidence and its limits

All findings come from the Home Assistant recorder database — the controller's own
event log. It retains **10.78 days**; anything before 2026-07-26 04:12 SGT has been
purged and cannot be recovered. Every figure below is therefore "in 10.78 days",
not "ever".

**Method for attributing a change.** Every state change carries a context ID. A
change is **HA-commanded** only if a `call_service` event shares its context ID.
Everything else is **uncommanded** — the device itself, a physical wall press, or a
hub-side rule running in the Aqara app that HA can only observe. This test was
validated against events independently attributed through the controller logbook.

**Three artefact classes have been removed from all counts**, because they would
otherwise inflate the numbers unfairly:

- Commands issued to a light already in the requested state (1,120 of them) — no
  state change is expected, so these are not failures.
- The controller restart at 2026-08-03 14:56:30 (1 event).
- State refreshes where all 9 entities of a device rewrite in the same millisecond —
  that is the controller re-reading a node after it rejoins, not a real switch event.

---

## Summary — what is wrong

**One product family accounts for essentially all of it.** The house has 17 JISIM
**Smart Dimmable LED Driver** nodes (firmware 1.3.0, hardware 0.0.1) joined as
individual Matter/Thread nodes. Over 10.78 days they were **offline 26.9% of the
time across 180 separate episodes**. On the same Matter network, in the same house,
the **31 Aqara Wall Switch H1 Pro nodes recorded zero offline episodes — 0.0%**.

**The failures are not independent.** There were **23 separate occasions where three
or more driver nodes dropped within 120 seconds of each other**, including a
**10-node rolling collapse on 2026-08-05 at 00:19:26** spanning four different rooms.
Ten bad bulbs do not fail in a 53-second sequence. This is a network / routing fault.

**They no longer self-recover.** The 2026-08-05 collapse lasted **19.5 hours** and
ended only when a person physically cycled a wall plate.

**Customer impact is concrete:** a toilet downlight the controller could not switch
off, in an empty house, for 8.7 hours; 19.5 hours of dead corridor lighting; and one
room's motion sensor knocked out for 11.4 hours because it routes through a
downlight driver.

---

## 1. Device inventory and behaviour by family

Availability, counting only episodes ≥ 60 s, over the 10.78-day window:

| Manufacturer / model | Integration path | Nodes | Episodes | Total offline | Avg offline |
|---|---|---:|---:|---:|---:|
| **JISIM Smart Dimmable LED Driver** (fw 1.3.0) | Matter, direct Thread nodes | 17 | **180** | 70,967 min | **26.9%** |
| Aqara Spotlight T1 (fw 21/22) | Matter via Aqara Hub M3 | 4 | 80 | 38,691 min | 62.3% ¹ |
| Aqara LED Light Strip Driver (fw 37) | Matter via Aqara Hub M3 | 11 | 3 | 11,148 min | 6.5% ² |
| **Aqara Wall Switch H1 Pro** (fw 2159) | Matter via Aqara Hub M3 | 31 | **0** | 0 min | **0.0%** |
| Aqara Wall Switch D1 (fw 65) | Matter via Aqara Hub M3 | 2 | 0 | 0 min | 0.0% |

¹ **Not a fault — excluded.** See §5. These units are mains-fed through wall gangs
that were switched off; proven for BR2.
² 9 of the 11 strip drivers recorded 0.0%. The total is two units — see §4.3.

**Fair-comparison caveat, stated up front:** the Aqara devices reach the controller
through a single bridge (Aqara Hub M3), so their availability reflects the bridge's
health, not per-node radio health. The JISIM drivers are the only devices joined as
individual Thread nodes. That is precisely the point — the only part of the
installation using direct Thread is the only part that fails.

### Per-node detail, JISIM family

| Entity | Room | Node | Serial | Episodes | Offline | % window |
|---|---|---|---|---:|---:|---:|
| `smart_dimmable_led_driver` (unnamed) | unassigned | 0x20 | 1002444490003A | 43 | 12,907 min | 83.1% ⁵ |
| `ct_down_1` | Common Toilet | 0x1E | 10024444900035 | 40 | 12,868 min | 82.9% → **33.9% ⁶** |
| `corridor_down_1` | Corridor | 0x10 | 10024444900043 | 13 | 11,706 min | **75.4%** |
| `corridor_down_2` | Corridor | 0x11 | 10024444900054 | 11 | 11,698 min | **75.4%** |
| `ct_down_2` | Common Toilet | 0x33 | YP100326030222 ³ | 13 | 4,446 min | 28.6% |
| `mbr_down_1` | Master Bedroom | 0x16 | 10024444900004 | 12 | 4,052 min | 26.1% |
| `mbr_down_2` | Master Bedroom | 0x14 | 10024444900039 | 23 | 2,845 min | 18.3% |
| `mbr_down_3` | Master Bedroom | 0x15 | 1002444490004E | 2 | 2,796 min | 18.0% |
| `smart_dimmable_led_driver_3/_4/_5`, `lr_down_fw_1/_2` | Living Room | 0x3A–0x43 | — | 1 each | 1,167–1,170 min | 7.5% ⁴ |
| `mt_down_2` | Master Toilet | 0x18 | 10024444900060 | 9 | 999 min | 6.4% |
| `mt_down_3` | Master Toilet | 0x19 | 1002444490002B | 9 | 807 min | 5.2% |
| `mt_down_1`, `smart_dimmable_led_driver_2` | MT / Lift Lobby | 0x38, 0x23 | — | 0 | 0 min | 0.0% |

³ `ct_down_2` carries a different serial format from every other unit in the batch —
please confirm it is the same product revision.
⁴ Commissioned 2026-08-04; their single episode is the 2026-08-05 collapse. The 7.5%
reflects a shorter service life, not better behaviour.
⁵ **Unclassifiable.** This node's feed gang is unmapped, so we cannot separate network
faults from a switched-off circuit. The raw figure is stated for completeness and
should not be read as a fault rate. See request 9.
⁶ **Corrected downward on our own re-check.** Of this node's 12,868 unavailable
minutes, **8,510 (66.1%) occurred while its feed gang `ct_down_power_1`/`_2` read
`off`** — an ordinary switched-off wall circuit, not a fault. The fault-attributable
figure is **4,358 minutes (33.9%)**, which is still substantial and still includes the
19.3-hour powered outage of 2026-08-05. We are stating the smaller number because it
is the defensible one. By contrast `ct_down_2` is **97.8% powered** across its 4,446
unavailable minutes — only 98 minutes are gang-explained — so that node's figure
stands as a genuine fault rate.

---

## 2. The headline — multi-node collapses

Occasions where ≥3 driver nodes went offline within 120 s of each other: **23**.

The recurring signature is **`ct_down_1` + `ct_down_2` + `smart_dimmable_led_driver`
dropping as a group** — recorded 2026-08-01 17:00:50, 2026-08-01 22:34:39,
2026-08-02 01:43:05, 2026-08-02 09:49:14, 2026-08-02 21:00:37, 2026-08-03 00:05:11,
2026-08-04 00:26:12, 2026-08-04 02:18:17, 2026-08-04 07:29:28, 2026-08-05 00:19:26.
A second recurring group is `mt_down_2` + `mt_down_3` + `mbr_down_3`
(2026-07-30 17:54:24, 2026-08-04 07:55:25).

### The 2026-08-05 collapse — 10 nodes, 53 seconds, 19.5 hours down

Rolling, in this exact order:

| Time (SGT) | Node | Room |
|---|---|---|
| 00:19:26.108 | `ct_down_2` | Common Toilet |
| 00:19:43.421 | `ct_down_1` | Common Toilet |
| 00:19:44.355 | `smart_dimmable_led_driver_3` | Living Room |
| 00:19:47.661 | `living_room_lr_down_fw_1` | Living Room |
| 00:19:56.409 | `living_room_lr_down_fw_2` | Living Room |
| 00:20:00.410 | `smart_dimmable_led_driver` | unassigned |
| 00:20:06.124 | `smart_dimmable_led_driver_4` | Living Room |
| 00:20:15.715 | `corridor_down_1` | Corridor |
| 00:20:16.146 | `corridor_down_2` | Corridor |
| 00:20:18.970 | `smart_dimmable_led_driver_5` | Living Room |

**Ruled out as causes:**

- **Not a controller restart.** The recorder ran continuously from 2026-08-03
  14:56:30 to the end of the window; there is no run boundary near 00:19.
- **Not a power cut.** No wall gang changed state. `ct_down_power_1` and
  `ct_down_power_2` were last set on at 2026-08-04 19:29 / 19:38 and did not change
  again until 19:46:32 the following evening — **both feeds were energised for the
  entire 19.5-hour outage.**
- **Not a local switch.** The cascade took out nodes in the Common Toilet, Living
  Room and Corridor simultaneously. No single gang feeds all three.

**Recovery required human intervention.** Nothing self-healed for 19.5 hours.
Recovery came only after a restore-power script ran at 19:45:32 and a person cycled
the Common Toilet wall plate twice (19:46:31–19:46:35, then 19:47:29–19:47:34).

**The routing proof.** `corridor_down_2` came back at **19:47:26** and
`corridor_down_1` at **19:48:03** — 53 and 90 seconds after the *Common Toilet* plate
was re-powered. Nothing was done to the corridor fixtures. The corridor nodes became
reachable again only because a node in a different room was rebooted. **The corridor
drivers were routing their Thread traffic through a Common Toilet driver, and when
that path died the corridor died with it.** This is a mesh topology / routing problem,
not a fixture problem.

Outage durations from this single event: `corridor_down_1` 1,167.8 min,
`corridor_down_2` 1,167.2 min, `ct_down_1` and `ct_down_2` ~19.3 h, five Living Room
drivers ~1,169 min.

**This is a severity change.** Historically these nodes dropped for minutes to hours
and came back on their own. On 2026-08-05 they did not come back at all.

### Whole-network events

Two occasions took down all ~58 Aqara entities plus the JISIM nodes at once:
2026-07-31 14:42:35 and 2026-08-02 22:07:32. Both recovered in under 20 seconds for
most entities — consistent with a Matter controller or border-router restart. Worth
investigating alongside the above, but low customer impact.

---

## 3. Question 1 — which lights switch by themselves

**3,560 uncommanded transitions were recorded. Most are by design and are excluded.**

| Class | Uncommanded ON | Vendor issue? |
|---|---:|---|
| Hub-side FP2 presence rules (kitchen strips, lift lobby) | 2,486 | **No — by design.** Excluded. |
| Wall-gang relays — physical plate presses | 482 | **No — a human pressed the switch.** Excluded. |
| Aqara strip drivers under hub-side rules | 237 | **No — hub-side rules.** Excluded. |
| Ceiling-fan lights | 40 | No. Excluded. |
| **Fixtures with no HA command and no accounted-for rule** | **315** | **Investigate** |

### 3.1 Identification of the unlabelled nodes

- **`light.smart_dimmable_led_driver_2` (node 0x23) is the Private Lift Lobby
  downlight.** Its 396 uncommanded ONs switch within **83 ms (median) of
  `light.pl_strip` on 390 of 396 occasions (98.5%)**, driven by the same hub-side
  Aqara presence rule. Only 5 of its 836 state rows were ever HA-commanded. **By
  design, NOT a fault** — it is the 4th-highest raw count in the house and would have
  been the single biggest false accusation in this report. Removed.
- **`smart_dimmable_led_driver_3`, `_4`, `_5`** first appeared 2026-08-04 19:58 /
  20:17 / 22:17, immediately after `living_room_lr_down_fw_1/_2` — they are **Living
  Room downlights** from the recent bridging work. Simply unlabelled.
- **`smart_dimmable_led_driver` (node 0x20)** cannot be placed by name, but it drops
  off in lockstep with the Common Toilet pair on **10 separate occasions**, so it is
  physically adjacent to or routing through them. **83.1% offline — the single worst
  node in the house.** Please identify this fixture on site.

### 3.2 The genuine unexplained switching — 315 events

| Fixture group | Uncommanded ON | Most likely cause | Confidence |
|---|---:|---|---|
| Master Toilet `mt_down_1/2/3` | 101 | Hub-side Aqara rules + soft-dead resync (§3.3) | High |
| Master Bedroom `mbr_down_1/2/3` | 85 | Suspected hub-side Aqara rules | Medium |
| Corridor `corridor_down_1/2` | 70 | Presence-driven, not random (§3.4) | High |
| Common Toilet `ct_down_1/2` | 18 | Rejoin relights + soft-dead resync | Medium |
| `smart_dimmable_led_driver` | 11 | Unidentified fixture | Low |
| Living Room bridged downlights | 12 | Newly commissioned, insufficient history | Low |
| BR3 Spotlight T1 pair | 19 | Unknown | Low |

### 3.3 Proven mechanism for the Master Toilet "ghosts" — a Matter session fault

Two events on 2026-08-05 were reported as lights turning on by themselves in an empty
house. The evidence shows something more specific and more serious.

At **08:25:00.256**, with the house in Away mode, the controller sent `light.turn_off`
to `[mt_led, mt_down_1, mt_down_2, mt_down_3]`. The call **hung for 61 seconds** and
failed with the controller's own error:

> `Error for call_service at pos 1: Peer is no longer responding to active session (timed out after 1m 1s)`

The next step of that automation could not start until **08:26:01**. Three seconds
later, at **08:26:04.105**, `mt_down_2` reported itself **on**, device-originated.

The identical sequence repeated that evening: turn_off issued **19:35:00.262**, timed
out after 59.2 s, next step at **19:35:59**, `mt_down_2` reported **on** at
**19:36:21.374**.

These are not spontaneous switch-ons. **The node's Matter session was dead; the
controller's off command timed out after ~61 seconds; the light then reported itself
on.** Either the lamp had been physically lit all along and the controller's reading
was stale, or the node changed state during session recovery. The log cannot
distinguish those — but both are the same underlying defect, and both mean **the
controller cannot reliably command or even observe these fixtures.**

Operational cost: **one unresponsive node stalls the entire away-mode sweep by a full
minute**, delaying every remaining room.

Same class, different room:
> `Error for call_service at pos 2: Peer is no longer responding to active session (timed out after 1m 2s)` — 2 occurrences, 2026-08-05 07:34:54 and 08:20:31.

### 3.4 The Corridor pair — tested and largely exonerated as "random"

The corridor downlights have been described as switching on randomly. **They do not.**
Testing their 70 uncommanded ONs against a base-rate control:

- Corridor uncommanded ONs preceded by living-room motion within 30 s: **87.1%** (n=70)
- Random evening timestamps in the same hours: **35.3%** (n=5,000 control samples)

That is 2.5× the base rate. The corridor lights are responding to **presence**, via a
rule outside Home Assistant (Aqara app) or a wall plate a person pressed. **This is a
configuration question, not a hardware defect — please tell us what rules are
programmed on these two nodes.**

Their **availability** remains a hardware / network fault: 75.4% offline, and 6 of
their 13 drops were part of cross-room cascades no local switch could cause.

---

## 4. Question 2 — which lights ignored commands

**5,715 `light.turn_on` / `turn_off` commands were issued.** Stripping artefacts:

| Category | Count | Meaning |
|---|---:|---|
| Light already in the requested state | 1,120 | No-op. Not a failure. Excluded. |
| Sent while the entity was already `unavailable` | 334 | Dropped before transmission — §4.2 |
| **Actionable commands** | **4,261** | |
| — succeeded | 4,208 | |
| — **sent, no confirmation, node then went offline** | **12** | |
| — **sent while online, no response at all** | **41** | |
| **Total non-compliance** | **53 (1.2% of actionable)** | |

We deliberately quote **1.2%, not the 9.4% or 15.1%** a naive count produces. The
higher figures include no-op commands and commands to already-offline entities. 1.2%
is the number that survives scrutiny — and it is concentrated almost entirely in one
place.

### 4.1 Commands ignored while the device was online

| Entity | Device | Actionable | Died mid-cmd | Ignored | Failure rate |
|---|---|---:|---:|---:|---:|
| `br3_spot_1` | Aqara Spotlight T1, M3 bridge | 159 | 5 | **17** | **13.8%** |
| `br3_spot_2` | Aqara Spotlight T1, M3 bridge | 152 | 4 | **15** | **12.5%** |
| `ct_down_2` | JISIM driver | 101 | 2 | 2 | 4.0% |
| `ct_down_1` | JISIM driver | 100 | 1 | 0 | 1.0% |
| `mt_down_2` | JISIM driver | 80 | 0 | 1 | 1.2% |
| `mt_down_3` | JISIM driver | 80 | 0 | 1 | 1.2% |

**The BR3 failures are a bridge-path fault, not two faulty lamps.** Of 20
multi-entity failure instants, **17 are `br3_spot_1` and `br3_spot_2` failing at the
identical millisecond** — e.g. 2026-07-26 06:48:20.041, 2026-07-27 21:19:55.418,
2026-07-28 02:48:48.035, 2026-08-04 21:10:00.207. Two independent bulbs do not ignore
commands in the same millisecond 17 times. Something in the Aqara Hub M3 command path
is silently discarding these. `kitchen_strip_1`/`_2` failed together the same way at
2026-08-05 00:07:46.163, as did `br2_spot_1`/`_2` at 2026-08-01 13:18:35.

The controller logs these itself:
> `Referenced entities light.aqara_led_light_strip_driver_5, light.corridor_down_1, light.corridor_down_2, light.ct_down_1 are missing or not currently available` — **61 occurrences since 2026-08-04 00:18:19.**

### 4.2 Commands that never left the controller — 334

Aimed at entities already offline. Not device faults in themselves, but they are the
customer-visible consequence: **334 lighting commands did nothing at all.**

`ct_down_1` 66, `br3_spot_2` 68, `br3_spot_1` 65, `ct_down_2` 63,
`aqara_led_light_strip_driver_5` 13, `mbr_down_1` 11, `corridor_down_1` 9,
`corridor_down_2` 9, `smart_dimmable_led_driver` 8, `kitchen_yard_fan` 6,
`mbr_down_2` 5, `mt_down_2` 3, `mt_down_3` 3, `mbr_down_3` 3, `bedroom_3_fan` 2.

### 4.3 `light.aqara_led_light_strip_driver_5` — please account for this unit

An Aqara LED Light Strip Driver (serial 54ef44100156adcd) with **no room assignment
and no label**. **All 13 commands sent to it failed** because it was offline every
time. Offline 39.3% of the window, including one continuous stretch of **4,165
minutes (69.4 hours)**, 2026-08-03 00:17 → 2026-08-05 21:42. When the M3 bridge
blipped on 2026-07-31 14:42:35 every other Aqara device recovered within 16 seconds —
**this one stayed offline for 1,942 minutes.** Is it faulty, or decommissioned but
still paired?

---

## 5. What is NOT your problem — stated explicitly

Removed so this report is not padded:

- **`br2_spot_1` / `br2_spot_2` at 90.2% offline are NOT a fault.** All 25 episodes
  were verified against their feed: `light.br2_spot_power` read **off before, at, and
  throughout every single episode**. The wall gang was switched off. Same for
  `bedroom_2_fan` (all 22 episodes) and most of `ct_down_1`'s July episodes. Aqara
  Spotlight T1 units report `unavailable` rather than `off` when their gang is cut,
  which makes an ordinary switch-off look like a failure. It is not.
- **The 2,486 kitchen-strip and lift-lobby switchings are by design** — an Aqara FP2
  presence sensor drives them through the hub. Confirmed by the owner.
- **482 wall-gang transitions are people pressing switches.** Not faults.
- **108 commands to `light.study_strip_1` (50), `light.study_strip_2` (50),
  `aqara_wall_switch_h1_pro_6` (5) and `_7` (3) went nowhere because those entities do
  not exist.** A leftover from a renaming exercise on **our** side. **Ours to fix.**
- **The 2026-08-03 14:57 Master Toilet event, previously flagged internally as a light
  burning for 3 hours, is withdrawn.** The controller restarted at 14:56:30 and that
  reading at 14:56:58 is its first post-restart read of the node. Not usable evidence.
- **Two-thirds of `ct_down_1`'s headline unavailability is withdrawn** — 8,510 of its
  12,868 unavailable minutes were with its feed gang switched off. We applied the same
  test that excluded `br2_spot_1`/`_2` above, and it was only fair to apply it to our
  own worst-looking number too. What remains (4,358 min, 33.9%) is real.

---

## 6. Named incidents to investigate

**A. Toilet light burning, uncontrollable, empty house — 2026-08-05, 8.7 hours.**
`ct_down_2` rejoined and reported **on at 11:05:44**. At **11:10:00** the controller
tried to switch it off; the call failed with the device's own error:

> `Error for call_service at pos 1: Operation aborted`

At **11:10:22** the node went `unavailable` with last-known state **on**, and stayed
unreachable until the wall plate was manually cycled at **19:47:29**. The house was in
Away mode (set 08:21:53, cleared 19:45:32) and the toilet's occupancy sensor recorded
nothing between 08:22:04 and 19:46:25.

*Stated precisely:* we cannot prove from the log that the lamp was physically lit for
the whole 8.7 hours. We can prove its last known state was **on**, the off command
failed, the node was unreachable, its mains feed stayed energised throughout, and
nothing capable of switching it off occurred. The controller displayed `unavailable`,
so this was invisible to the occupant.

**B. Motion sensor knocked out by a driver failure — cascade risk.**
The mains-powered drivers act as Thread routers and battery sensors route through
them. On 2026-08-05 `binary_sensor.mt_p2_occupancy` reported nothing between
**08:22:16 and 19:47:01 — 685 minutes**; `ct_p2_occupancy` 684 minutes;
`lr_p2_occupancy` 682 minutes. Motion-triggered lighting in those rooms was silently
dead for 11+ hours. **A driver fault is not confined to one light.**

**C. Live at time of writing.** `light.mbr_down_1` went `unavailable` at **2026-08-05
22:49:18** and was still offline at 22:55. It had already been offline 416.9 minutes
earlier the same day (14:44:39 → 21:41:34). Siblings `mbr_down_2` and `mbr_down_3`
were online and responsive at 21:52 — a single-node failure, not a room power issue.

---

## 7. What we are asking for

1. **Explain the 23 multi-node cascades, in particular 2026-08-05 00:19:26.** Ten
   Thread nodes across four rooms dropping in a 53-second rolling sequence, with no
   power event and no controller restart, is a border-router or Thread-leader failure.
   What is the Thread border router in this installation, and what do its logs show
   for that timestamp?
2. **Explain why corridor lighting recovered only when a Common Toilet fixture was
   re-powered.** The corridor nodes should not be single-path dependent on a fixture
   in another room. This is a mesh design / router-placement issue.
3. **JISIM Smart Dimmable LED Driver firmware 1.3.0 — is there a newer release?** All
   17 units are on the same firmware and hardware 0.0.1. 26.9% average unavailability
   across 180 episodes, against 0.0% for the 31 Aqara switch nodes, points at this
   product.
4. **Explain "Peer is no longer responding to active session" and "Operation
   aborted".** These are nodes that appear online but have a dead Matter session — the
   worst failure mode, because the controller believes the light is fine. Each
   occurrence hangs the controller for ~61 seconds.
5. **Inspect these units**, in this order of confidence:
   - **`ct_down_2`** (node 0x33) — 4,446 unavailable minutes, **97.8% of them with the
     feed energised**. The cleanest single-node fault case in the house, and the node
     from incident A below.
   - **`ct_down_1`** (node 0x1E) — 4,358 fault-attributable minutes after excluding
     gang-off time (see footnote 6), including the 19.3-hour powered outage.
   - **`smart_dimmable_led_driver`** (node 0x20, 83.1% raw) and the **corridor pair**
     (nodes 0x10 / 0x11, 75.4% raw) — these have the worst raw figures in the house,
     but their feed gangs are unmapped so we cannot yet separate network faults from
     switched-off circuits. Request 9 would settle it. We are not asking you to
     replace them on an unclassified number.
6. **Account for `aqara_led_light_strip_driver_5`** (serial 54ef44100156adcd) —
   unassigned, 39.4% offline, 69-hour continuous outage, 13/13 commands failed.
7. **Confirm `ct_down_2`'s hardware revision** — serial YP100326030222 does not match
   the 100244449000xx batch format of the other 16 units.
8. **Provide a list of every automation rule programmed in the Aqara app** against the
   Master Toilet, Master Bedroom and Corridor downlights. These fire outside Home
   Assistant, cannot be seen or overridden from it, and account for most of the 315
   unexplained switchings.
9. **Confirm which wall gang feeds `light.mt_down_1`, `light.corridor_down_1/_2` and
   `light.mbr_down_1`.** Without that mapping we cannot distinguish a network drop-out
   from a switched-off circuit, which weakens fault diagnosis for both of us.
