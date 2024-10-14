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
* 3 [Settings](#settings)

## General<a name="general"></a>

General Homunculus behaviour settings.

### Attack & Evade<a name="gattackevade"></a>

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

### Kindness<a name="gkindness"></a>

Basically kill-steal settings, might remove them to hardcode kill steal prevention (fuck killstealers anyway).

`Checkbox | default: true | "Don't attack moving monsters"`
`Checkbox | default: true | "Try to detect area spells and frozen monsters"`

### Skills<a name="gskills"></a>

General skill usage Settings

**Tabs**

`Amistr | Filir | Lif | Vanilmirth`

**Skill-Setting**

Each skill has a number input to set the absolute minum SP required to use skills as well as an input to set the skill level to use.

### Other<a name="gother"></a>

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

## Tactics<a name="tactics"></a>
TBD

### Solo<a name="tsolo"></a>
TBD

### Group<a name="tgroup"></a>
TBD

## Settings<a name="settings"></a>
TBD