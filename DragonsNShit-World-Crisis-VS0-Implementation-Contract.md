Cool. Here’s the **VS0 implementation contract** you can hand to whoever’s coding it (or to Future You at 3am). It’s designed to make “rich guild can’t solo” a **mechanical property** of the system, not a vibes promise.

# DragonsNShit World Crisis VS0 Implementation Contract

## 0) Hard invariants

These are the “if these aren’t true, VS0 fails” rules baked into code:

1. **Server-authoritative crisis state**: phases, meters, objectives, scoring computed server-side only.
2. **Concurrency gate**: final vulnerability requires **N objectives in distinct regions** completed **within the same window**.
3. **Geo separation**: objectives are physically separated and cannot be “one zerg rotates.”
4. **Diminishing returns**: repeated contribution from the same identity group saturates progress.
5. **Multi-role requirement**: at least one objective is **non-combat** and required.

---

## 1) Data model (server)

Add this to `protocol.h` or a server-only header (preferred).

```c
typedef enum {
  CRISIS_OFF=0,
  CRISIS_OMENS,
  CRISIS_BURROW,
  CRISIS_EMERGENCE,
  CRISIS_SPLIT_WAR,
  CRISIS_FINAL_WINDOW,
  CRISIS_RESOLUTION
} CrisisPhase;

typedef enum {
  OBJ_ANCHOR=0,
  OBJ_RITUAL,
  OBJ_INTERCEPT,
  OBJ_COUNT
} CrisisObjType;

typedef enum {
  OBJ_INACTIVE=0,
  OBJ_ACTIVE,
  OBJ_COMPLETE,
  OBJ_FAILED
} CrisisObjState;

typedef struct {
  int id;
  CrisisObjType type;
  CrisisObjState state;

  // location/region identity
  int region_id;
  float x, y, z;

  // progress
  float progress;        // 0..1
  float progress_rate;   // tuning
  unsigned int last_tick;

  // gating & timing
  unsigned int activated_ms;
  unsigned int completed_ms;
  unsigned int fail_deadline_ms;

  // anti-solo: contributions by cohort
  // small fixed ring map: last K cohorts that contributed.
  // cohort_id = hash(guild_id or party_id or player_id fallback)
  unsigned int cohort_id[16];
  float cohort_contrib[16];    // normalized 0..1
} CrisisObjective;

typedef struct {
  int active;
  int seed;
  CrisisPhase phase;

  // global meter
  float ley_integrity; // 0..100
  float decay_per_sec;

  // phase timers
  unsigned int phase_started_ms;
  unsigned int next_escalation_ms;

  // objectives
  CrisisObjective obj[OBJ_COUNT];

  // concurrency gate
  int required_concurrent;       // e.g. 3
  unsigned int concurrency_window_ms; // e.g. 300000 (5 min)
  unsigned int last_gate_open_ms;
  int gate_open;                 // whether final window is open

  // heads/subbosses minimal
  int head_alive[2];             // VS0: 2 heads
  int head_region[2];

  // merit
  // VS0: just per-client totals + per-category totals
  float merit_total[MAX_CLIENTS];
  float merit_cat[MAX_CLIENTS][8]; // dmg/heal/build/ritual/scout/defense/etc

  // outcome persistence
  int last_outcome;              // 0 none, 1 win, 2 fail
  unsigned int cooldown_until_ms;
  int scar_region_id;
} CrisisState;
```

**Where it lives:** add `CrisisState crisis;` to `ServerState` *server-side only* (best), or in a new `server_crisis.h` owned by server.

---

## 2) Identity / “Rich guild can’t solo” anti-bruteforce

You need a stable cohort key. VS0 rule:

* If you have guilds: `cohort_id = guild_id`
* Else parties: `cohort_id = party_id`
* Else fallback: `cohort_id = client_id`

### Diminishing returns function

When a cohort contributes to an objective, scale their progress delta:

```c
float cohort_scale(float c) {
  // c = cohort_contrib for this objective, 0..inf
  // fast saturation so one cohort can’t do 100% alone
  // example: first 20% at full, then drop hard
  if (c < 0.2f) return 1.0f;
  if (c < 0.5f) return 0.35f;
  return 0.10f;
}
```

This is the “rich guild can still help a ton, but cannot complete everything alone” lever.

---

## 3) Objective types (VS0 minimal mechanics)

### OBJ_ANCHOR (Builder + defenders)

* World has an “Anchor Pylon” object with **HP** and **repair interaction**.
* Progress is “anchors stabilized” (0..1) based on:

  * pylon alive + repaired above threshold
  * time held under pressure

Mechanic:

* Every tick, if pylon HP > 70%: progress += rate * dt
* Add waves attack it (simple spawn near objective)
* Builders can repair with delivered kits (or just hold-interact in VS0)

**Non-combat requirement:** if repair kits exist, only Builders can meaningfully keep it alive.

### OBJ_RITUAL (Ritualists + defenders)

* A channel interaction with “runes” (VS0: 3 nodes).
* Players must hold E on 3 runes **simultaneously** for 10 seconds total.

Implementation:

* Track `rune_active_count` each tick
* If `>= 3`: progress += rate * dt else decay slightly
* Damage/knockback interrupts channel

This is pure “coordination over DPS”.

### OBJ_INTERCEPT (Strike + scouts)

* A roaming “Convoy/Head Spawn” target in a different region.
* Progress increases when:

  * “intercept boss” takes armor segments down
  * or convoy reaches 0 HP before a timer

This forces distribution: you can’t keep everyone on pylons.

---

## 4) Crisis phase flow (server tick state machine)

Runs inside server main loop at ~60Hz.

### Phase transitions

**OMENS**

* Telemetry + UI only, meter stable or slow decay
* After `T_omens` -> BURROW

**BURROW**

* start meter decay
* spawn objective markers, but objectives not active yet
* after `T_burrow` -> EMERGENCE

**EMERGENCE**

* activate objectives: Anchor + Ritual + Intercept in distinct regions
* require players to start progress
* if any objective fails hard: meter decay increases
* when enough objectives complete at least once -> SPLIT_WAR

**SPLIT_WAR**

* activate 2 heads in different regions (VS0)
* each head modifies final window if ignored:

  * head A alive reduces final window duration
  * head B alive increases add pressure
* when heads are “weakened” (HP below threshold) AND objectives are completable -> allow gate checks

**FINAL_WINDOW**

* opens only if concurrency condition is met
* worm/boss becomes damageable for limited time
* if boss dies -> RESOLUTION WIN
* if timer runs out -> fallback to SPLIT_WAR (harder) or FAIL depending on ley_integrity

**RESOLUTION**

* apply outcome world change + cooldown
* reset active combat spawns, keep scar/monument state

### Concurrency gate check

Every tick (or once per second), compute:

* Count objectives that are `OBJ_COMPLETE` with `completed_ms >= now - concurrency_window_ms`
* Ensure they are in **distinct regions** (or at least 2 distinct regions in VS0)

If `count >= required_concurrent`:

* `gate_open = 1`
* `last_gate_open_ms = now`
* transition to `CRISIS_FINAL_WINDOW`

---

## 5) Boss vulnerability model (VS0)

You don’t need a real boss AI yet. You need *invulnerability + window*.

* Boss has `invuln=1` until FINAL_WINDOW.
* In FINAL_WINDOW:

  * `invuln=0`
  * boss HP drains from combat
  * anchor/ritual/intercept add pressure continues

**Fail condition:** if boss HP not reduced to 0 before `final_window_ms`, revert to SPLIT_WAR and reduce `ley_integrity`.

---

## 6) Merit scoring (multi-axis)

VS0: keep it dead simple, but multi-axis.

### Categories (suggested indices)

0 dmg_to_boss
1 dmg_to_objective_threats (adds/heads)
2 healing_or_support (if exists; else “defense time near objective”)
3 building/repairs/deliveries
4 ritual_time
5 scouting/interaction completions
6 pvp_defense (optional)
7 misc

### Award rules

* Damage merit: `+ damage * k1`
* Ritual: `+ dt_held * k2`
* Build: `+ repair_amount * k3` or `+ delivery_count * k4`
* Intercept: `+ armor_breaks * k5`
* Defense: `+ seconds_in_objective_radius_while_objective_active * k6`

**Bracket rewards** (server computed):

* Bronze: merit_total >= X
* Silver >= Y
* Gold >= Z

---

## 7) Persistence (VS0 minimum)

Write a tiny file `crisis_state.dat` (binary or JSON-ish) that stores:

* `cooldown_until_ms` (or remaining seconds)
* `last_outcome`
* `scar_region_id` and any “scar flags”
* optional `seed` so event reproducible

Load at server boot, apply immediately.

---

## 8) Client UX (VS0 minimum)

Client must show within 30 seconds:

* Current phase name
* Global meter (`LEY INTEGRITY: 72%`)
* Objective list with location labels:

  * `ANCHOR: BONEYARD EAST (42%)`
  * `RITUAL: SKYRIDGE (ACTIVE)`
  * `INTERCEPT: DUST ROAD (COMPLETE)`
* If FINAL_WINDOW open: **big banner** `VULNERABLE: 02:34`

No fancy UI needed; draw text in HUD.

---

## 9) Test checklist (the “prove Avengers” list)

1. **One guild zerg**: stack everyone on Anchor → progress slows after 20% and can’t finish without Ritual+Intercept simultaneously.
2. **Sequential cheese**: complete Anchor, then run to Ritual, then Intercept → gate never opens (concurrency window expires).
3. **Non-combat necessity**: remove all fighters, keep builders/ritualists → objectives progress but can’t defend (fails). Remove builders/ritualists, keep fighters → cannot reach FINAL_WINDOW (fails).
4. **Recovery from sabotage**: griefers kill pylons → defenders can rebuild and continue (not hard-locked).
5. **Persistence**: restart server mid-event → comes up in safe state (either resumes with timers clamped or resets phase conservatively), scar/outcome persists.

---

## Next immediate step (no fluff)

Pick the VS0 “map layout” for objectives:

* Region A: Anchor (central)
* Region B: Ritual (far)
* Region C: Intercept path (moving across)

If you give me **3 region names** and rough distances (“2 minutes run”, “5 minutes run”), I’ll output:

* concrete tuning values (timers, rates, decay)
* exact concurrency requirements
* the minimal HUD strings + server log lines
* and the smallest patch plan for where to put this in your existing `server/main.c` loop.
