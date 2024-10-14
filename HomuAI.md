Inspired by MirAI & AzzyAI

## Features
* 1 [General](#general)
* 1.1 [Attack & Evade](#gattackevade)
* 1.2 [Kindness](#gkindness)
* 1.3 [Skills](#gskills)
* 1.4 [Other](#gother)
* 2 [Tactics](#tactics)
* 2.1 [Solo](#tsolo)
* 2.2 [Group](#tgroup)
* 3 [Patrol](#patrol)
* 4 [Hotkeys](#hotkeys)
* 5 [Friendlist](#friendlist)
* 6 [Settings](#settings)

## 1 General<a name="general"></a>

General Homunculus behaviour settings.

### 1.1 Attack & Evade<a name="gattackevade"></a>

**Attack Min-HP**

Set the minimum amount of HP% the Homunculus should have before attacking.

`Slider | min: 1, max: 100 | "Attack when HP >="`

**Prevent Chase**

An option that prevents the Homunculus from chasing an attacked target if it trys to escape.

`Checkbox | default: false | "don't chase"`

**Evade Min-HP**

Set the amount of rest HP% the Homunculus should have before evading targets.

`Slider | min: 1, max: 100 | "Evade when HP <="`

**Be Cautious**

??? need to analyze MirAI on that.

`Checkbox | default: false | "cautious"`

### 1.2 Kindness<a name="gkindness"></a>

Basically kill-steal settings, might remove them to hardcode kill steal prevention (fuck killstealers anyway).

`Checkbox | default: true | "Don't attack moving monsters"`
`Checkbox | default: true | "Try to detect area spells and frozen monsters"`

### 1.3 Skills<a name="gskills"></a>

General skill usage Settings

**Tabs**

`Amistr | Filir | Lif | Vanilmirth`

**Skill-Setting**

Each skill has a number input to set the absolute minum SP required to use skills as well as an input to set the skill level to use.

### 1.4 Other<a name="gother"></a>

Misc. settings.

**Max Enemy Distance**

Set the maximum distance of an enemy to the Homunculus' owner to be recognised by the Homunculus.

`Input | type: number, min: 1, max: 20 | "Max enemy distance from the alchemist"`

**Max Skill Time**

??? need to analyze MirAI

`Input | type: number, min: 0, max: 999999 | "Max time for skills (ms)"`

**OWNER_CLOSE_DISTANCE**

??? need to analyze MirAI

`Input | type: number, min: 0, max: 999999 | "OWNER_CLOSE_DISTANCE"`

**OLD_HOMUN_TYPE**

??? need to analyze MirAI
Is this even needed anymore?

`Select | options: Amir,Filir,Lif,Vanilmirth | "OLD_HOMUN_TYPE"`

## 2 Tactics<a name="tactics"></a>

This is were the fun begins...
Tactics are splitted into two sections (tabs).

There will also be pre-made tactics for specific maps, dungeons, monster types (plants/shrooms) etc.

### 2.1 Solo<a name="tsolo"></a>

Combat tactics for the Homunculus.

- Monster (Autocomplete)
- Behaviour (avoid, coward, react_1st, react, react_last, attack_1st, attack, attack_last, attack_weak)
- NEW: Dual play tactics (smarter battle tactics involving the Homunculus owner, see [Group Tactics](#tgroup) for details)
- Skill usage (no_skill, two_skills, max_skills, full_power, slow_power)
- NEW: Skill usage condition override (will override [General Skill settings](#gskills))
- (Obsolete: Level (Skill level to use, will be handled on condition override))

### 2.2 Group<a name="tgroup"></a>

Tactics system involving 2 or more Homunculi.

- Register Homunculus (requires the ID, maybe it's the one exposed at the CP, we'll see)
- Monster Tactics (same options as [Solo Tactics](#tsolo))
- Conditional behaviour depending on state of homunculus in group
- Smart tactics like "tank", "kite", "wait for <homu> to attack"

Example use case:
Imagine beeing logged on to three alchemists.
One owns an Amistr, one a Filir and one owns a Vanilmirth.
You want to level that group on Mi Gaos.
The goal of group tactics would be that...
- The Amistr kites x Mi Gao, ignores Manits while in Kite mode but will help to kill them while OnPatrol.
- The Vanilmirth Full Power Skill attacks the kited Mi Gao(s), attacks Mantis only if Amistr is not kiting.
- The Filir autoattacks kited Mi Gaos, will Full Power Skill attack Mantis as soon as they harm the group.

## 3 Patrol<a name="patrol"></a>

Simple patrol creator with a bunch of pre-sets.

Image something like this:
```
🟥 = Homunculus Owner
🟩 = Cell to move to (will have numbers for order)

⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜🟩⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜🟩⬜⬜⬜🟩⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜🟩⬜⬜⬜🟥⬜⬜⬜🟩⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜🟩⬜⬜⬜🟩⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜🟩⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
```

(Also add checks to prevent Hakenkreuze. Not just at the UI but also on runtime. fallback to middlefinger if possible).

## 4 Hotkeys<a name="hotkeys"></a>

Tweak tactics on the fly by binding "hotkeys" relative to the Homunculus' Owner position.

Take the friendlist feature for example:

If the Homunculus is moved to the right/left of another player one can add/remove the player to the friendlist.

This can be extendend to something like this:

```
🟥 = Homunculus Owner
🟧 = unknown Player
🟨 = befriended Player
etc.

-- -- --
🟫 = switch to next patrol pattern
🟪 = switch to prev patrol pattern

🟦 = add fren

⬛ = remove fren

etc.

⬜⬜⬜⬜⬜  ⬜⬜⬜⬜⬜
⬜⬜🟫⬜⬜  ⬜⬜⬜⬜⬜
⬜⬜🟥⬜⬜  ⬜⬜🟧🟦⬜
⬜⬜🟪⬜⬜  ⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜  ⬜⬜⬜⬜⬜

⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜
⬜⬛🟨⬜⬜
⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜
```

## 5 Friendlist<a name="friendlist"></a>

Simple handling of friendlist entries.

Maybe add possibility to add names / notes.

## 6 Settings<a name="settings"></a>

**Language**

- Simple language picker

**Display**

- Light/Dark mode switch.
- Font-Size setting