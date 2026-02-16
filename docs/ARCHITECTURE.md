# System Architecture Analysis

This document provides a detailed analysis of the Goro Daimon (KOF'98 Style) character's system architecture, including fight mode mechanics, skills, animations, and counter-party interactions.

---

## 1. File Structure Overview

| File | Purpose |
|------|---------|
| `Daimon-KOF98.def` | Character definition; links all CNS, CMD, SFF, AIR, SND files |
| `Constants.cns` | Base stats, size, velocity, movement, victory quotes |
| `Daimon.cns` | Main state machine: taunt, win poses, match flow |
| `Daimon-N.cns` | Normal attacks (standing, crouching, jumping) |
| `Daimon-S.cns` | Super moves (Jirai Shin, etc.) |
| `Daimon-H.cns` | MAX/DM super moves |
| `Daimon-2-3.cns` | Team mode / 2–3 player states |
| `common_kof.cns` | KOF-style common states (stand, crouch, walk, run, jump, guard, hit) |
| `Config.cns` | Mode selection (ADV/EX), AI, reserve member display |
| `Helper.cns` | Helper states for effects, power display, DM overlays |
| `Member.cns` | Reserve member / team mode configuration |
| `Daimon.cmd` | Command definitions for all moves |
| `Daimon.air` | Animation definitions with collision boxes |
| `Daimon.sff` | Sprite graphics |
| `Daimon.snd` | Sound effects |

---

## 2. Fight Mode Architecture

### 2.1 ADV vs EX Mode

- **ADV (Advanced)**: KOF'98-style with Run, Roll, Maximum Mode (x+a+y, 1 power bar)
- **EX (Extra)**: Power Charge (x+a+y), Front Step, Back Step, Evade
- Mode selection: `Config.cns` → `var(1)` (time in seconds), `var(9)` (ADV=0, EX=1)
- `var(10)` controls reserve member display (0=hidden, 1=shown)

### 2.2 Power System

- **Power gauge**: 3000 max (default)
- **var(40)**: MAX power state (1=in MAX)
- **fvar(8)**: Power ratio modifier
- **fvar(9)**: Target stage power (for EX mode)
- DM/SDM usage: ADV requires power bars; EX uses MAX or low life (≤25%)

### 2.3 Movement States (common_kof.cns)

| State | Type | Description |
|-------|------|-------------|
| 0 | Stand | Idle |
| 10–12 | Crouch | Stand→Crouch→Stand |
| 20–21 | Walk | Forward/back |
| 40–45 | Jump | Neutral, forward, back, air jump |
| 100–155 | Guard | Standing, crouching, air guard, roll |
| 200+ | Attacks | From Daimon-N, Daimon-S, Daimon-H |

### 2.4 State Type Mapping

- **S** (Stand): Standing
- **C** (Crouch): Crouching
- **A** (Air): Airborne
- **L** (Liedown): Knocked down
- **U** (Unused): Inherits previous

### 2.5 Physics

- **N** (None): No gravity (during specials)
- **S** (Stand): Ground physics
- **C** (Crouch): Crouch physics
- **A** (Air): Air physics

---

## 3. Skill Architecture

### 3.1 Normal Attacks (Daimon-N.cns)

| Statedef | Move | Input | Notes |
|----------|------|-------|-------|
| 200 | Standing Light Punch | x | attr S,NA |
| 205 | Standing Hard Punch | y | |
| 215 | Standing Knockdown | y+b / z | |
| 230 | Crouching Light Punch | D+x | |
| 235 | Crouching Hard Punch | D+y | |
| 245 | Crouching Knockdown | D,y+b | |
| 400 | Jump Light Punch | (air) x | |
| 440 | Jump Hard Punch | (air) y | |

HitDef uses `var(12)` for option overrides, `var(21)` for hit pause, `fvar(7)` for stage value, `fvar(8)` for power ratio.

### 3.2 Command Moves (Daimon-N.cns)

| Move | Input | Statedef | Description |
|------|-------|----------|-------------|
| Tama Tsubushi (Ball Crusher) | F,x | ~310 | Overhead strike |
| Zujou Barai (Overhead Sweep) | DF,y | ~320 | Down-forward sweep |

### 3.3 Throws

| Move | Input | Notes |
|------|-------|-------|
| Juuji Gatame (Cross Arm Lock) | (close) F/B,y | Near throw, no knockdown guard |
| Tsukami Tatakitsuke (Grab and Slam) | (far) F/B,y | Far throw |
| Okuri Ashibarai (Leg Sweep) | F/B,b | Trip throw |

Throw invincibility: `var(17)`, `var(18)`.

### 3.4 Super Moves (Daimon-S.cns)

| Move | Input | Statedef | Power |
|------|-------|----------|-------|
| Jirai Shin (Earth Quake) | F,D,DF,x/y | 1000 | Projectile, floor shockwave |
| Chou Ukemi (Super Fall Recovery) | D,DB,B,a/b | 1100 | Recovery move |
| Kumo Tsukami Nage (Cloud Grab Throw) | B,DB,D,DF,F,x | 1200 | Command throw |
| Kirikabu Gaeshi (Dead Wood Reversal) | B,DB,D,DF,F,y | 1300 | Command throw |
| Tenchi Gaeshi (Heaven and Earth Reversal) | F,DF,D,DB,B,F,x/y | 1400 | Command throw |
| Chou Ohsoto Gari (Super Major Outer Reap) | F,D,DF,a/b | 1500 | Reap |
| Nekko Gaeshi (Root Reversal) | D,DF,F,a/b | 1600 | Reap |
| Ura Nage (Back Throw) | F,DF,D,DB,B,F,a/b | 1700 | Command throw |

### 3.5 DM (Desperation Move) – Daimon-H.cns

| Move | Input | Statedef | Conditions |
|------|-------|----------|------------|
| Jigoku Gokuraku Otoshi | F,DF,D,DB,B,F,DF,D,DB,B,x/y | 3000 | ADV: 1 bar; EX: MAX or low life |
| Arashi no Yama | B,DB,D,DF,F,B,DB,D,DF,F,a/b | 3100 | Same |
| → Zoku: Kirikabu Gaeshi | B,DB,D,DF,F,a/b | Follow-up | |
| → Zoku: Tenchi Gaeshi | F,D,DF,a/b | Follow-up | SDM only |
| → Bukkonuki Uranage | F,D,DF,a/b | Follow-up | |

### 3.6 Helper/Effect States (Helper.cns)

| Statedef | Purpose |
|----------|---------|
| 6500 | Character/name display (win pose) |
| 6510 | Guard buffer display |
| 7000 | DM activation overlay (Jigoku Gokuraku Otoshi) |
| 7010 | DM activation overlay (Arashi no Yama) |
| 7500 | Power bar display (1P/2P, ADV/EX) |
| 7510 | Power bar (EX mode) |
| 7530 | Round transition |
| 7540 | Effect display |
| 7600 | AI level display |

---

## 4. Animation & Counter-Party Mapping

### 4.1 AIR File Structure

- `[Begin Action N]`: Animation block N
- Format: `group,image,x,y,tick,V,H`
- `Clsn2`: collision boxes (Clsn2[0], Clsn2[1] for hit/throw)
- Animations reference sprites from `Daimon.sff`

### 4.2 Key Animation Ranges

| Range | Purpose |
|-------|---------|
| 0–6 | Stand, turn |
| 10–12 | Crouch |
| 20–21 | Walk |
| 40–52 | Jump |
| 100–170 | Guard, roll |
| 200–250 | Normal attacks |
| 300–400 | Command moves |
| 1000–1700 | Super moves |
| 3000–3200 | DM |
| 5000–6000 | Hit, knockdown, recovery |
| 6500–7600 | Helpers, effects |

### 4.3 Counter-Party / Partner Detection

Config.cns and Member.cns implement partner-specific logic:

- **fvar(3)**: Jirai Shin detection (Goro Daimon by Ikaruga, Ahuron, Sander71113; Chang Koehan by Noobic Cube; Arima_Miyako by hork)
- **fvar(1)**: Action detection (stand grab, air grab, etc.)
- **fvar(4)**: Opponent state (p2movetype = A for attack)

### 4.4 Hit Override & Combo

- `var(1)`: Combo state (0/1/2)
- `var(12)`: Option override for HitDef
- `movecontact`, `movereversed`: HitDef activation
- `HitOverride`: Override opponent’s hit reaction

---

## 5. AI System

### 5.1 AI Level (var(57))

- 1–8, default 6
- Level 1–5: Standard CPU behavior
- Level 6: Stronger, uses all moves
- Level 7: No recovery invincibility
- Level 8: Highest difficulty

### 5.2 Response Level (var(56))

- 1–10, default 6
- Response time: 50F (level 0) + 5F per level; 10 = instant

### 5.3 AI Triggers (Member.cns)

- `var(59)=1`: AI active
- Combo detection: `var(1)` from specific states (200, 205, 215, 230, 235, 245, 250, 310, 400, 440, 650, 721)
- Jirai Shin usage: Levels 1–4 do not use; Level 6 uses heavily

---

## 6. Palette / Team Configuration

From `Daimon-KOF98.def`:

| Palette | Source | Game |
|---------|--------|------|
| 1–4 | act02, act04, act06, act01 | KOF'98 |
| 5–6 | act03, act05 | KOF'98 |
| 7–10 | act08, act10, act12, act07 | KOF'98 |
| 11–12 | act09, act11 | KOF'98UM |

---

## 7. Variable Reference Summary

See [TRANSLATION.md](TRANSLATION.md) for full var/fvar tables.

Key variables:

- **var(9)**: ADV(0) / EX(1)
- **var(10)**: Reserve display
- **var(37)**: Power bar display
- **var(39)**: Training mode
- **var(40)**: MAX power
- **var(56)**: AI response
- **var(57)**: AI level
- **var(59)**: AI active
