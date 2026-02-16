# Development Log / Update History

This document preserves the development history and updates made by the original creator(s) to the Goro Daimon (KOF'98 Style) character. Content translated from 更新履歴.txt.

---

## 2019

### 11/19-20
- Changed partner character state duration from 37F to 17F
- Knockdown guard description fix
- (AI) Added result detection for throw moves and combos

### 9/29, 9/19
- Fixed character type (caused by mode selection affecting super move types)
- Fixed start state so it can be read from partner

### 2/5
- Updated knockdown guard overlay for non-5940 anim characters
- Fixed bug where all character start stages had no result

---

## 2018

### 11/23
- Added training option functionality

### 11/9
- Updated first throw move type to '98 specification
- Extended Nekko Gaeshi duration by 6F
- Updated Kumo Tsukami Nage type and duration to '98 specification
- (AI) Added combo move for Zujou Barai timing

### 10/13
- Fixed overlay settings
- Updated all attack overlay descriptions

### 7/25
- Used TargetLifeAdd for stage so attack value is appropriate

### 7/20
- Characters who KO with throw/command move no longer perform victory pose (victory pose only when KO with throw or command move)
- Removed power display description at round end
- (AI) Action fix (regarding roll, perform roll, level 5 and above selection)

### 5/27
- Added variable AI type display (power display first position is now variable)
- Fixed bug where all character start stages had no result

### 1/23
- When Jirai Shin triggers guard, A.I. is displayed
- (AI) Added taunt to consume opponent's power when close to EX power time

### 1/21
- Fixed bug where roll state would hit partner's back and hit both
- Fixed Tsukami Tatakitsuke overlay

### 1/20
- Removed all partner overlays and effects
- Fixed bug where all partner stages had no result

### 1/19
- Added partner characters (added character states, added partner overlays to character stage)
- Added Key Buffer states (added character states, 2-frame interval EX display fix)
- Taunt start character now displays in normal/EX super/MAX super with character (character states)
- Added Zujou Barai/Tsukami Tatakitsuke to all stages
- Fixed round end so character cannot recover early
- Fixed round end so character and taunt cannot recover early
- (AI) Action fix (roll description fix)

### 1/11
- Added knockdown guard states (all characters 9F invincible, knockdown invincibility in CorD, roll above/below no longer blocks)
- Fixed knockdown guard states

### 1/9
- (AI) Description fix

---

## 2017

### 11/12
- Fixed key buffer display, attack start recovery at 11F
- Fixed key buffer roll states
- Fixed bug where in ADV mode performing key buffer would consume power
- Reduced key buffer roll and key buffer roll recovery
- Fixed key buffer overlay

### 9/1
- Fixed air recovery invincibility
- Adjusted Tenchi Gaeshi and Jigoku Gokuraku Otoshi Width

### 8/24
- Fixed MAX states (except "throw state", power consumed even when not in MAX)
- Fixed partner states

### 8/18
- Added ground states (52-frame forward stage execution)
- Fixed bug where grabbing opponent's back would not trigger when stepping and grabbing

### 7/23
- Air recovery overlay fix

### 7/19
- Fixed overlay when grabbing opponent from behind
- Added VelAdd at 5035
- Juuji Gatame (P throw) now guardable at guard, character KOF'98 spec, max target count
- (AI) Added character for Jirai Shin description
- (AI) Fixed grab description

### 5/17
- (AI) Fixed bug where Front Step could not be learned in description
- (AI) Fixed throw description

### 5/14
- (AI) Fixed to not perform Kirikabu Gaeshi except in normal states

### 4/9
- (AI) Action fix (key duration display when guard)

### 3/5
- (AI) Fixed bug where AI action appears in single player in command states

### 2/20
- Taunt action disabled at 33F
- Partner can become guard at guard
- EX power known and taunt can consume opponent's power
- (AI) Added partner-specific overlay (partner skill-specific settings)

### 2/5
- Pre-action winker fix
- (AI) Character winker addition

---

## 2016

### 12/24
- Added AbsPan = 0 to sound effect section

### 8/25
- Fixed bug where opponent knockdown guard overlay ends in one frame when opponent gets knockdown guard
- Added overlay when MAX super stage is reached for victory pose

### 5/1
- Fixed bug where single count was too few
- Fixed sound effect volume offset

### 4/20
- Reserve character display related fix (option addition, '98UM style overlay fix)
- Added single count (for above option addition)
- Fixed Tsukami Tatakitsuke overlay

### 3/13
- Fixed character type invincibility

### 2/8
- Added air juggle states
- Action controller so overlay/attack/key still display even when different
- Fixed related KO throw specification

---

## 2015

### 10/3
- Pre-action related fix
- EX mode invincibility fix
- All odd-number palettes set to EX mode

### 8/25
- Added anim at 5035
- Fixed overlay at 5030, 5040, 5050
- Fixed overlay for single opponent

### 6/27
- common description fix (throw ground duration 0F to 1F fix)
- Reserve 1-frame fix
- MAX activation Nekko Gaeshi extension variable
- Command move pre-action fix
- (AI) Action related description fix

### 5/12
- Fixed so non-hold gives best result
- Added non-hold recovery
- Fixed Zujou Barai timing reserve 1-frame
- (AI) Full fix

### 5/7
- Both description fix
- Stage fix

### 4/2
- Added script to add single effect to '98UM specification

### 3/23
- Both description fix
- Fixed effect to inherit power count from previous state

### 1/6
- Extended attack through throw stage by 1F
- Stage combo related description fix
- Knockdown guard related fix

### 12/26
- KOF character conditions first entry

---

## 2014

### 8/7
- Fixed forward attack recovery
- Reduced ground attack Ground.Velocity
- (AI) Key description addition (action fix, fixed winker)

### 7/30
- Reduced throw state, knockdown attack partner overlays
- Added pre-action to common states

### 7/29
- Fixed bug where multi/hit guard displays in non-charge states
- Added air recovery states (air recovery 28F, effect winker all-grab)
- Added Zujou Barai overlay for air recovery
- (AI) Fixed level 6 key to variable

### 7/17
- Fixed so no throw grab input at first effect start
- (AI) Fixed bug where key can perform combo at effect range
- (AI) Variable level (levels 1-5) action fix (normal action use)
- (AI) Fixed variable level (1-5) so key can be reached earlier
- (AI) AssertSpecial to allow both actions

### 7/12
- Fixed common bug where power display doesn't work in MUGEN 1.0 and later
- Each move stage fix
- Fixed bug where single overlay doesn't work, other overlay bug

### 7/8
- Added start state description (for fall.recover = 0 so grab doesn't connect)
- Replaced all attack fall.recover = 0 with fall.recover = 1, fall.recovertime = 600
- Implemented horizontal recovery

### 7/1
- Added hit pause (for stage, key buffer, partner calculation)

### 6/30
- Simul mode: only first throw has no knockdown guard
- Fixed bug where Tenchi Gaeshi stage overlay not appropriate in Simul mode
- Fixed both stage nCfg overlay

### 6/26
- Added both character display when set to style
- Fixed bug where multi/hit guard etc. display incorrectly when not in MAX
- (AI) Count addition, addition
- (AI) Regarding Daimon's Jirai Shin

### 6/21
- Fixed overlay volume offset
- Fixed start overlay
- Changed result time for new attack to 1F-8F (because it was wrong)
- Fixed all move combo recovery
- Fixed partner stage axis
- Added both stage display
- (AI) Added Run Taunt throw to new attack overlay
- (AI) Description fix

### 6/17
- Fixed sprite flag 1-frame to character

### 6/15
- common first fix
- Fixed pre-action (throw etc. 1-frame)
- Multi/hit guard description fix

### 6/12
- Zujou Barai, Tsukami Tatakitsuke fix

### 6/6
- Added Run state description
- Fixed each Run pre (more character-appropriate pre)
- Normal/Res Run to back key no
- common 5101 (bounce into air) description fix
- Added MAX super recovery overlay, fix
- Jirai Shin/Key Buffer overlay fix
- (AI) Run pre fix, both grab description fix

### 5/30
- Added key buffer flag states
- Fixed to inherit common stage axis offset when KO victory overlay
- common first fix (sound effect addition, overlay related fix)
- Zujou Barai description fix
- Added sprite flag states
- (AI) Character option fix

### 5/18
- Added single stage to grab move (throw move) display
- Changed new attack result time to 1F
- Fixed stage combo overlay

### 5/2
- Fixed MUGEN option description
- Added all F for Front Step/Back Step
- Fixed each move ground hit timing
- Basic stage 12F to 11F fix

### 3/4
- Replaced stage option for stage with '98 specification (previous was '98UM)
- (AI) Key/Partner count description fix

### 2/16
- Fixed Target stage power display
- Reduced throw move, knockdown attack overlays
- Fixed single move when back stage
- Variable taunt duration
- (AI) Full fix

### 1/24
- Fixed each stage value

### 1/23
- Partner/Key Buffer fix (for team partner, extension varies)
- (AI) Addition (AI level 6 state addition)

### 1/20
- Added MUGEN character condition reference

### 1/14
- (AI) Levels 1-2 mostly first (action severity 1/2, combo action addition)

### 1/13
- Both first description fix

### 1/9
- Fixed Partner/Jirai Shin partner stage description
- Fixed ground attack ground.velocity (was negative)

### 1/1
- Added all ground attack moves to back key no
- (AI) Levels 1-4 do not use Jirai Shin once

---

## 2013

### 12/20
- Partner/Key Buffer fix
- Fixed bug where partner life decreases when partner HitOverride
- Fixed bug where sprite throw count increases at throw
- Added Tsukami Tatakitsuke

### 11/20
- Fixed pre-action winker so other winker doesn't respond

### 11/18
- Added stage effect anim
- Fixed MAX activation ratio
- Knockdown invincibility description and sprite throw/first throw description fix
- Throw and each effect display in pre-action (1-frame 3F)
- (AI) Addition and combo

### 9/26
- MAX super stage effect fix

### 9/8
- Fixed stage effect to be throw/character in normal
- Fixed combo character overlay

### 8/13
- Stage allows ADV/EX selection
- (AI) Addition fix (throw/combo use, key use)

### 8/12
- Tsukami Tatakitsuke no longer connects in Tsukami Tatakitsuke

### 8/1
- Both common fix (start states)
- Added knockdown guard states, knockdown guard 1-frame (9F to 6F)
- (AI) Level severity fix (both also fix)
- (AI) Level overlay and timer use removal

### 6/26
- (AI) Adjusted Back Target stage AI (still weak)

### 6/6
- Added each Key Buffer states
- Increased command stage severity

### 6/1
- Fixed bug where opponent key duration guard, throw doesn't connect (grab goes to overlay)
- Jirai Shin and Key Buffer overlay fix

### 4/29
- Extended Run knockdown attack key duration (for ground knockdown attack)
- All MAX super to back key no

### 4/28
- Description fix

### 4/22
- All moves ground.hittime 1F extension

### 4/4
- Stage effect is combo only (character specification)
- Non-hold start fix
- Fixed so Target stage power display and taunt don't consume power in non-hold
- Fixed so power release power appropriate when partner ends

### 3/26
- Fixed power display so power appropriate when power release
- Fixed bug where non-hold power release throw grab overlay doesn't work

### 3/21
- Pre-action description fix (winker addition, hold addition)
- Description fix
- (AI) Combo move use fix

### 3/7
- (AI) Fixed bug where command action gets stuck

### 3/6
- Fixed bug where opponent character stage display doesn't work

### 3/4
- Fixed bug where Key Buffer roll state power doesn't consume in description
- (AI) Full fix

### 2/22
- (AI) Full fix

### 2/17
- Removed back grab, added to canrecover state
- Reduced normal/Res Run severity

### 2/7
- (AI) New attack overlay addition and fix
- (AI) Description fix

### 1/20
- Added MUGEN character condition reference

### 1/14
- (AI) Levels 1-2 mostly first (action severity 1/2, combo action addition)

### 1/13
- Both first description fix

### 1/9
- Fixed Partner/Jirai Shin partner stage description
- Fixed ground attack ground.velocity (was negative)

### 1/1
- Added all ground attack moves to back key no
- (AI) Levels 1-4 do not use Jirai Shin once

### 12/16
- (AI) Full fix

### 12/10
- Release
