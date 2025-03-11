Active Effects are a powerful tool in Foundry that can be used to apply bonuses, penalties, and other changes to a creature's base attributes (see the <a href="https://foundryvtt.com/article/active-effects/">Foundry Documentation</a> for a detailed explanation). In simple terms, an Active Effect lets you create a list of modifications, which include a key (a text string referring to one of the character's attributes) and a value the system should apply to that attribute.

You _can_ create a Active Effect directly on a character in the Effects tab, but most often you will want to create them on a character "item" (Foundry's collective term for game elements like feats, features, and magic items). This allows you to have a permanent/passive bonus that is automatically granted to a character when the item is added to their sheet, and removed when the item is removed. (For gear, it can also be suppressed while the item is unequipped.)

* <strong>Example:</strong> Steve, The Example Character has a whole set of example effects adding bonuses to account for his class, race and feat selection.

You can also create Active Effects on powers, allowing them to be applied when the power is used. When you do this, you can also select which creatures should be affected, and set a duration so the effect is removed automatically based on turns passing, or on a saving throw. Using Active Effects in this way you can create a wide range of temporary bonuses and penalties that are so common in 4e powers.

If you're mostly interested in permanent/passive bonuses, **it is entirely possible to ignore Active Effects entirely.** The sheet has ways you can manually enter bonuses with full text descriptions for all of your character's attributes, and power/weapon effects can be replaced by adding the relevant bonus to the power or weapon formula.

Active Effects are a powerful tool, but are quite technical and are not always obvious; once you start getting into them, you may be in for a lot of work. And by virtue of 4e system licensing, we can't provide the vast majority of game elements, including their pre-programmed effects. Active Effects give most of their benefit in automating common bonuses, and temporary bonuses/penalties that are used frequently during play, so if you have little use for these things you may wish to keep it simple by avoiding the entire subsystem.

<h2>Values and Variables</h2>

Modifiers in an Active Effect can use formulae to calculate their value, including some JavaScript math functions like floor and min/max. They can also use <code>@variables</code> that refer to the actor for their values (see <a href="https://github.com/EndlesNights/dnd4eBeta/wiki/Character-Variables-for-Use-in-Formulae">Character Variables for Use in Formulae</a> for a list).

* <strong>Example:</strong> Steve's fighter class features uses <code>@level</code> to calculate his hit points (among others)

<h2>"Standard" Versus "Custom 4E" Modifiers</h2>

Active Effects in Foundry core let you target most values that are stored in a character's data; things like hit points, defences, damage resistances, and so forth. Referred to here as "standard" or "core", these are also available in 4e, and function exactly as they would in any other Foundry game.

However, the 4e system also has unique code that lets you target properties in attacks/powers as you use them. This allows for many common 4e effects—e.g. +2 dmg on melee attacks, +1 hit with light blades, +2 fire damage—that would not be possible under Foundry Core. We refer to these as "custom 4e" modifiers.

You use the Active Effects interface to configure both types of modifiers, and you can mix and match both types of modifiers in one Active Effect if you wish. However, the two types are applied in very different ways, so they have their own behaviours. They also have different sets of "keys"—the text strings you need to enter to target the desired property to be modified. Details and common keys for each type are provided below.

⚠️<em>We highly recommended you install Autocomplete Inline Properties (with integration support from Drac's Foundry 4e Tools) if using Active Effects; it supports all of the attributes on the actors, and all of the possible weapon and damage properties. See <a href="https://github.com/EndlesNights/dnd4eBeta/wiki/Module-Integrations">Module Integrations</a> for details.</em>

<h2>Standard Foundry Modifiers</h2>
<p>The basics of standard modifiers are:</p>
<ul>
    <li>
        <p>They apply to values in the character's permanent data, <em>not</em> values that only exist in the context of a power/attack.</p>
    </li>
    <li>
        <p>They <em>do</em> respect the "change mode" setting.</p>
    </li>
    <li>
        <p>They <em>do not</em> inherently understand 4e stacking rules.</p>
    </li>
    <li>
        <p>They <em>cannot</em> use custom variables.</p>
    </li>
</ul>
<p>Standard modifiers can affect most of the attributes of your character, and you can use the "change mode" setting to determine how they should (or should not) stack. However, they have no inherent awareness of 4e's bonus typing; they just apply according to their change mode. To compensate for this, the 4e system provides bonus types appended to most available attribute keys, denoted by <code>​[bonustype]</code> in the table. @UUID[.qboflcoMlcNMI5mo]{Bonus Types} and @UUID[.klbcINOnroASWmT0]{Change Mode and Priority} are discussed in more detail below.</p>
<p>Note that keys are case-sensitive; if a key is not working as expected, check that your capitalisation matches the table.</p>
<h3>Valid Attributes and Keys</h3>
<table>
    <caption>Attributes for Standard Foundry Effects</caption>
    <thead>
        <tr>
            <th style="width:8em"><strong>Roughly What</strong></th>
            <th><strong>Key</strong></th>
            <th><strong>Details</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Hit points</td>
            <td><code>system.attributes.hp.starting</code></td>
            <td>
                <p>Starting hit points (CON added automatically).<br>Change mode for this should be Override</p>
            </td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.attributes.hp.perlevel</code></td>
            <td>
                <p>Hit points gained per level<br>Change mode for this should be Override</p>
            </td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.attributes.hp.autototal</code></td>
            <td>
                <p>Auto Calculate Hit points using starting, per level and bonus.<br>Change mode for this should be Override</p>
            </td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.attributes.hp.[bonustype]</code></td>
            <td>Bonus Hit points, e.g. from a feat. <strong>(WARNING*)</strong></td>
        </tr>
        <tr>
            <td>Healing Surges</td>
            <td><code>system.details.surges.[bonustype]</code></td>
            <td>Surges per day</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.details.surgeBon.[bonustype]</code></td>
            <td>Healing surge value</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.details.secondwindbon.[bonustype]</code></td>
            <td>Bonus HP recovered when using Second Wind</td>
        </tr>
        <tr>
            <td>Defences</td>
            <td><code>system.defences.fort.[bonustype]</code></td>
            <td>Fortitude Defence</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.defences.ref.[bonustype]</code></td>
            <td>Reflex Defence</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.defences.wil.​[bonustype]</code></td>
            <td>Will Defence</td>
        </tr>
        <tr>
            <td>Saving Throws</td>
            <td><code>system.details.saves.[bonustype]</code></td>
            <td>Normal Saving Throws</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.details.deathsavebon.[bonustype]</code></td>
            <td>Death Saves</td>
        </tr>
        <tr>
            <td>Movement</td>
            <td><code>system.movement.base.[bonustype]</code></td>
            <td>Base movement speed (all others are derived based on this value)</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.movement.walk.[bonustype]</code></td>
            <td>Walk (default) speed</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.movement.run.​[bonustype]</code></td>
            <td>Run Speed</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.movement.charge.[bonustype]</code></td>
            <td>Charge Speed</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.movement.climb.​[bonustype]</code></td>
            <td>Climb Speed</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.movement.swim.​[bonustype]</code></td>
            <td>Swim Speed</td>
        </tr>
        <tr>
            <td>Skill Checks</td>
            <td><code>system.skills.acr.​[bonustype]</code></td>
            <td>Acrobatics</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.arc.​[bonustype]</code></td>
            <td>Arcana</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.ath.[bonustype]</code></td>
            <td>Athletics</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.blu.[bonustype]</code></td>
            <td>Bluff</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.dip.[bonustype]</code></td>
            <td>Diplomacy</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.dun.​[bonustype]</code></td>
            <td>Dungeoneering</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.end.[bonustype]</code></td>
            <td>Endurance</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.hea.[bonustype]</code></td>
            <td>Heal</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.his.​[bonustype]</code></td>
            <td>History</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.ins.​[bonustype]</code></td>
            <td>Insight</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.itm.​[bonustype]</code></td>
            <td>Intimidate</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.nat.​[bonustype]</code></td>
            <td>Nature</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.prc.​[bonustype]</code></td>
            <td>Perception</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.rel.[bonustype]</code></td>
            <td>Religion</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.stl.​[bonustype]</code></td>
            <td>Stealth</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.stw.[bonustype]</code></td>
            <td>Streetwise</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.skills.thi.[bonustype]</code></td>
            <td>Thievery</td>
        </tr>
        <tr>
            <td>Resistances</td>
            <td><code>system.resistances.[type].res</code></td>
            <td>Resistance to the specified damage type**</td>
        </tr>
        <tr>
            <td>Vulnerabilities</td>
            <td><code>system.resistances.[type].vuln</code></td>
            <td>Vulnerability to the specified damage type**</td>
        </tr>
        <tr>
            <td>Initiative</td>
            <td><code>system.attributes.init.​[bonustype]</code></td>
            <td>Initiative modifier</td>
        </tr>
        <tr>
            <td>Global Modifiers</td>
            <td><code>system.modifiers.attack.[bonustype]</code></td>
            <td>Global attack bonus</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.modifiers.damage.[bonustype]</code></td>
            <td>Global damage bonus</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.modifiers.skills.[bonustype]</code></td>
            <td>Global skill check bonus</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.modifiers.defences.[bonustype]</code></td>
            <td>Global defence bonus</td>
        </tr>
        <tr>
            <td></td>
            <td><code>system.details.saves.[bonustype]</code></td>
            <td>Global saving throw bonus</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="3"><strong>*Bonus HP Warning:</strong> If you have an effect that modifies these with an ADD, it will repeatedly apply itself if you open and edit the misc bonus hit points via the Hit points Dialog on the sheet. We suggest you either process your hit point bonus using an effect, or by manually entering in the sheet, not both!</td>
        </tr>
        <tr>
            <td colspan="3"><strong>**Damage types:</strong> See below for @UUID[.pBOVHiKQnqbm6xMx]{a list of damage type keys}. You can also enter <code>ongoing</code> for ongoing damage, a special "type" that applies specifically to damage using the ongoing damage automation feature.</td>
        </tr>
    </tfoot>
</table>

<h3>Bonus Typing</h3>

<p>Keys including ​<code>[bonustype]</code> above can specify 4e bonus types. You can use this to target a specific bonus type for that attribute (for example, <code>feat</code>) and combine it with the right change mode (<code>upgrade</code> for most bonus types, or <code>add</code> for untyped bonuses) to create effects that stack correctly by 4e rules.</p>
<p>Valid bonus keys for all properties are:</p>
<ul style="columns:3">
    <li>
        <p>​<code>feat</code></p>
    </li>
    <li>
        <p><code>​race</code></p>
    </li>
    <li>
        <p>​<code>item</code></p>
    </li>
    <li>
        <p><code>​class</code></p>
    </li>
    <li>
        <p>​<code>power</code></p>
    </li>
    <li>
        <p><code>​​enhance</code></p>
    </li>
    <li>
        <p>​<code>untyped</code></p>
    </li>
</ul>
<p>Defences can also use:</p>
<ul style="columns:3">
    <li>
        <p><code>armour</code></p>
    </li>
    <li>
        <p><code>shield</code></p>
    </li>
</ul>
<p>Unrecognised bonus types should not cause errors, but will be ignored by the target property. Keys without ​<code>[bonustype]</code> cannot use bonus type keys.</p>
<h4>Special "Types"</h4>
<p>Sometimes you might wish to apply a modifier to the final value after all bonus types are applied—common for untyped effects that override a value entirely or reduce/increase it to a specific value. For example, the Immobilised condition setting speed to 0, or the Slowed condition capping all movement speeds at 2.</p>
<p>In this case, there are a few special keys you can use in place of bonus type, that will create the correct behaviour.</p>
<table>
    <caption>Special keys for Standard Foundry Effects</caption>
    <thead>
        <tr>
            <th style="min-width:6em"><strong>Key</strong></th>
            <th><strong>Behaviour</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>floor</code></td>
            <td>Sets the minimum possible final value for the parent property; after normal bonus calculation, the final value will be set to <code>floor</code> if it would have been lower than <code>floor</code>.</td>
        </tr>
        <tr>
            <td><code>ceil</code></td>
            <td>
                <p>Sets the maximum possible final value for the parent property; after normal bonus calculation, the final value will be set to <code>ceil</code> if it would have been higher than <code>ceil</code>.<br><code>ceil</code> takes precedence over <code>floor</code>, because something has to have priority, and in 4e penalties <em>tend</em> to beat bonuses.</p>
            </td>
        </tr>
        <tr>
            <td><code>absolute</code></td>
            <td>Overrides the final value for the parent property; ignores <em>all</em> other modifiers, including effects, manually entered bonuses, and <code>ceil</code>/<code>floor</code>.</td>
        </tr>
    </tbody>
</table>
<p>These special keys are available for most actor values that can use 4e bonus types—so defences, inititiative, speed, skills, HP and surges, global modifiers, and so forth.</p>
<p><strong>Damage Resistance/Vulnerability:</strong> Resistances and vulnerabilities do not use typed bonuses, instead using their own <code>res</code> and <code>vuln</code> keys; this means <code>ceil</code> and <code>floor</code> have no effect. However, as a special case, you <em>can</em> use the <code>absolute</code> key in place of <code>res</code>/<code>vuln</code> to set a single absolute value for a given damage type. This will result in vulnerability if the value is negative, or resistance if the value is positive.</p>

<h3>Change Mode and Priority</h3>

Standard Foundry modifiers don't understand 4e bonus stacking rules, but you <em>can</em> use the "change mode" setting to create the correct behaviour for many bonuses/penalties. For example, using the "upgrade" mode allows you to create the correct "highest only" behaviour for most typed bonuses, and for damage resistance values.

However, sometimes you will need one modifier to take precedence over another. For example, if you have a "reduce resistance by 5" effect, you will need it to be applied <em>after</em> any effects using the "upgrade" mode. In this case, you can enter a value in the "Priority" field for the modifier.

The higher the priority value, the later the modifier will be processed. A modifier which doesn't have a priority specified is ordered based on its change mode, as below. You can use these defaults to position your effect between others as required.

<table>
    <thead>
        <tr>
            <th>Change mode</th>
            <th>Default priority</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Custom</td>
            <td>0</td>
        </tr>
        <tr>
            <td>Multiply</td>
            <td>10</td>
        </tr>
        <tr>
            <td>Add</td>
            <td>20</td>
        </tr>
        <tr>
            <td>Downgrade</td>
            <td>30</td>
        </tr>
        <tr>
            <td>Upgrade</td>
            <td>40</td>
        </tr>
        <tr>
            <td>Override</td>
            <td>50</td>
        </tr>
    </tbody>
</table>

<strong>Example:</strong> Our "reduce resistance by 5" effect uses "add" mode, which would normally have priority 20—too low to interact correctly with upgrade effects. Instead, you would assign it a priority higher than 40 (so it applies after any upgrades) but lower than 50 (so an override will still, well, <em>override</em> it).

The "custom" change mode allows for bespoke system-based processing of specific effects. Currently, this does nothing in the 4e system, though it may be used at a later date for the most unusual temporary effects. For now, you can ignore it!

<h2>Custom 4E Modifiers</h2>
The basics of custom 4e modifiers are:

* They apply only to the properties of powers/attacks only.
* They *do not* respect the "change mode" setting.
* They *do* understand 4e stacking rules.
* They *can* use custom variables.

Custom 4e effects let you apply conditional modifiers to attack and/or damage based on the keywords, damage type, power source, weapon/implement and other properties included each time you use an attack or power.

<strong>THESE ONLY APPLY TO POWER ATTACK AND DAMAGE ROLLS.</strong> This style of modifier cannot alter any other part of a creature.

They <em>do not</em> respect "change mode", and treat all changes as "add" (while applying 4e bonus type stacking appropriately). However, they <em>do</em> respect whether an effect is set to "enabled" or "disabled"; only enabled effects will be counted.

<h3 data-anchor="bonus-types">Valid attribute keys</h3>

Attribute keys for custom 4e effects must fit one of four patterns:

* <code>power.attack.[Property].[BonusType]</code>
* <code>power.damage.[Property].[BonusType]</code>
* <code>weapon.attack.[Property].[BonusType]</code>
* <code>weapon.damage.[Property].[BonusType]</code>

<code>power.attack</code> will add to the attack roll of matching powers.
<code>weapon.attack</code> will add to the attack roll of any power that uses the matching weapon/implement.

<code>power.damage</code> will add to all damage rolls of matching powers.
<code>weapon.damage</code> will add to all damage rolls of any power that uses the matching weapon/implements.

<code>[Property]</code> is the filter property that the power/weapon must have in order to qualify for this boost. It is the sheet's internal key, not the localised name. (See list below.)

<code>[BonusType]</code> is the 4e bonus type, so that stacking rules between multiple types can be correctly applied.

<h3 data-anchor="bonus-types">Bonus Types</h3>

All bonuses must have a type here. Untyped bonuses should use the type “<code>untyped</code>” and they will stack, while all others will only take the highest bonus.(This is due to an internal implemental detail of effects. I wanted to make it so you did not have to put a type on untyped bonuses, but that is not possible in Foundry).

If using Auto-completer, autocomplete has been populated with a selection of the most common bonus types, but there is nothing stopping you using your own. Only <code>untyped</code> is treated any differently.

<h3 data-anchor="power-vs-weapon-attributes">Power Attributes vs Weapon Attributes</h3>

Note that power-based keys look at the power's keywords and properties, not those of the equipped weapon/implement. For example, while the "imp" key given in the Weapon Properties table will only apply if the equipped weapon has the implement keyword, the "usesImplement" key in the Power Required Tool table will only apply if the power itself has the implement keyword.

For these keys, the equipped weapon's values are checked only for powers with "melee or ranged weapon" tool usage, where the power determines its keywords based on the actual weapon used.

<h3 data-anchor="variables">Variables</h3>

Unlike standard Foundry modifiers, custome 4e modifiers can use custom <code>@variables</code> (see <a href="https://github.com/EndlesNights/dnd4eBeta/wiki/Character-Variables-for-Use-in-Formulae">Character Variables for Use in Formulae</a>) in addition to normal variables. 

Similarly, because these effects are only applied to attacks and damage rolls, they have access to all the Power and Weapon <code>@variables</code> as well as the actor ones, though I would caution using them as it will probably get confusing.

<h3 data-anchor="examples">Examples</h3>

* Weapon Focus (Heavy Blade):<br /><code>weapon.damage.bladeh.feat = @tier</code>
* Feat that gives untyped bonus to attack and damage rolls with fire powers:<br /><code>power.attack.fire.untyped = 1</code> and <code>power.damage.fire.untyped = 1</code>
* Item that gives a scaling damage bonus on melee weapon attacks:<br /><code>power.damage.meleeWeapon.item = @tier</code>
* Trait that gives a racial bonus to implement attack rolls:<br /><code>power.damage.usesImplement.racial = 1</code>

They will show in formula when rolls are made as <code>@[BonusType]EffectBonus</code> e.g. <code>@FeatEffectBonus</code>. If you do not see one of these in the formula of a roll when you make it, then the effect has not been applied.

<h3>Debugging</h3>

There is a system configuration option that you can enable where the effect application will log a lot of information to the console whenever you roll attack or damage so you can debug why a value is being applied (or not).

<h3>Suitable Properties - Weapon/Implement</h3>

The properties below are used for modifiers targeting <code>weapon</code>-based keys.

<table>
    <caption>Weapon Group</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Weapon Group</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>axe</code></td>
            <td>Axe</td>
        </tr>
        <tr>
            <td><code>blowgun</code></td>
            <td>Blowgun</td>
        </tr>
        <tr>
            <td><code>bow</code></td>
            <td>Bow</td>
        </tr>
        <tr>
            <td><code>cbow</code></td>
            <td>Cross Bow</td>
        </tr>
        <tr>
            <td><code>dragon</code></td>
            <td>Dragon Shard</td>
        </tr>
        <tr>
            <td><code>flail</code></td>
            <td>Flail</td>
        </tr>
        <tr>
            <td><code>garrote</code></td>
            <td>Garrote</td>
        </tr>
        <tr>
            <td><code>ham</code></td>
            <td>Hammer</td>
        </tr>
        <tr>
            <td><code>bladeH</code></td>
            <td>Heavy Blade</td>
        </tr>
        <tr>
            <td><code>bladeL</code></td>
            <td>Light Blade</td>
        </tr>
        <tr>
            <td><code>mace</code></td>
            <td>Mace</td>
        </tr>
        <tr>
            <td><code>pik</code></td>
            <td>Pick</td>
        </tr>
        <tr>
            <td><code>pole</code></td>
            <td>Polearm</td>
        </tr>
        <tr>
            <td><code>sling</code></td>
            <td>Sling</td>
        </tr>
        <tr>
            <td><code>spear</code></td>
            <td>Spear</td>
        </tr>
        <tr>
            <td><code>staff</code></td>
            <td>Staff</td>
        </tr>
        <tr>
            <td><code>unarm</code></td>
            <td>Unarmed</td>
        </tr>
        <tr>
            <td><code>whip</code></td>
            <td>Whip</td>
        </tr>
    </tbody>
</table>

<table>
    <caption>Implement Type</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Implement Type</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>holyS</code></td>
            <td>Holy Symbol</td>
        </tr>
        <tr>
            <td><code>ki</code></td>
            <td>Ki Focus</td>
        </tr>
        <tr>
            <td><code>orb</code></td>
            <td>Orb</td>
        </tr>
        <tr>
            <td><code>rod</code></td>
            <td>Rod</td>
        </tr>
        <tr>
            <td><code>staff</code></td>
            <td>Staff</td>
        </tr>
        <tr>
            <td><code>tome</code></td>
            <td>Tome</td>
        </tr>
        <tr>
            <td><code>totem</code></td>
            <td>Totem</td>
        </tr>
        <tr>
            <td><code>wand</code></td>
            <td>Wand</td>
        </tr>
    </tbody>
</table>

<table>
    <caption>Weapon Properties</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Weapon Property</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>amm</code></td>
            <td>Ammunition</td>
        </tr>
        <tr>
            <td><code>bru</code></td>
            <td>Brutal</td>
        </tr>
        <tr>
            <td><code>def</code></td>
            <td>Defensive</td>
        </tr>
        <tr>
            <td><code>hic</code></td>
            <td>High Crit</td>
        </tr>
        <tr>
            <td><code>imp</code></td>
            <td>Implement</td>
        </tr>
        <tr>
            <td><code>lof</code></td>
            <td>Load Free</td>
        </tr>
        <tr>
            <td><code>lom</code></td>
            <td>Load Minor</td>
        </tr>
        <tr>
            <td><code>off</code></td>
            <td>Offhand</td>
        </tr>
        <tr>
            <td><code>one</code></td>
            <td>One-handed</td>
        </tr>
        <tr>
            <td><code>rch</code></td>
            <td>Reach</td>
        </tr>
        <tr>
            <td><code>rel</code></td>
            <td>Reload</td>
        </tr>
        <tr>
            <td><code>sml</code></td>
            <td>Small</td>
        </tr>
        <tr>
            <td><code>spc</code></td>
            <td>Special</td>
        </tr>
        <tr>
            <td><code>thv</code></td>
            <td>Heavy Thrown</td>
        </tr>
        <tr>
            <td><code>tlg</code></td>
            <td>Light Thrown</td>
        </tr>
        <tr>
            <td><code>two</code></td>
            <td>Two-Handed</td>
        </tr>
        <tr>
            <td><code>ver</code></td>
            <td>Versatile</td>
        </tr>
    </tbody>
</table>

<table>
    <caption>Other Attributes</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Attribute</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>imp</code></td>
            <td>Implement</td>
            <td>Matches anything that has the primary type of implement OR has the implement tag</td>
        </tr>
        <tr>
            <td><code>one</code></td>
            <td>One-handed</td>
            <td>Matches any weapon (does not have the primary type of implement) that lacks the two-handed property. This includes versatile weapons, regardless of grip.</td>
        </tr>
        <tr>
            <td><code>proficient</code></td>
            <td>Proficient use</td>
            <td>Matches any weapon (for weapon powers) or implement (for implement powers) with which the user is proficient</td>
        </tr>
        <tr>
            <td><code>spc</code></td>
            <td>Special</td>
            <td>Matches anything with the "special" tag</td>
        </tr>
    </tbody>
</table>

<h3>Suitable Properties - Power</h3>

The properties below are used for modifiers targeting <code>power</code>-based keys.

<table>
<caption>Power Sources</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Power Source</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>arcane</code></td>
            <td>Arcane</td>
        </tr>
        <tr>
            <td><code>divine</code></td>
            <td>Divine</td>
        </tr>
        <tr>
            <td><code>elemental</code></td>
            <td>Elemental</td>
        </tr>
        <tr>
            <td><code>ki</code></td>
            <td>Ki</td>
        </tr>
        <tr>
            <td><code>martial</code></td>
            <td>Martial</td>
        </tr>
        <tr>
            <td><code>primal</code></td>
            <td>Primal</td>
        </tr>
        <tr>
            <td><code>psionic</code></td>
            <td>Psionic</td>
        </tr>
        <tr>
            <td><code>shadow</code></td>
            <td>Shadow</td>
        </tr>
    </tbody>
</table>

<table>
<caption>General Power Keywords</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Power Keyword</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>augmentable</code></td>
            <td>Augmentable</td>
        </tr>
        <tr>
            <td><code>aura</code></td>
            <td>Aura</td>
        </tr>
        <tr>
            <td><code>beast</code></td>
            <td>Beast</td>
        </tr>
        <tr>
            <td><code>beastForm</code></td>
            <td>Beast Form</td>
        </tr>
        <tr>
            <td><code>channelDiv</code></td>
            <td>Channel Divinity</td>
        </tr>
        <tr>
            <td><code>charm</code></td>
            <td>Charm</td>
        </tr>
        <tr>
            <td><code>conjuration</code></td>
            <td>Conjuration</td>
        </tr>
        <tr>
            <td><code>disease</code></td>
            <td>Disease</td>
        </tr>
        <tr>
            <td><code>elemental</code></td>
            <td>Elemental</td>
        </tr>
        <tr>
            <td><code>enchantment</code></td>
            <td>Enchantment</td>
        </tr>
        <tr>
            <td><code>evocation</code></td>
            <td>Evocation</td>
        </tr>
        <tr>
            <td><code>fear</code></td>
            <td>Fear</td>
        </tr>
        <tr>
            <td><code>fullDis</code></td>
            <td>Full Discipline</td>
        </tr>
        <tr>
            <td><code>gaze</code></td>
            <td>Gaze</td>
        </tr>
        <tr>
            <td><code>healing</code></td>
            <td>Healing</td>
        </tr>
        <tr>
            <td><code>illusion</code></td>
            <td>Illusion</td>
        </tr>
        <tr>
            <td><code>invigorating</code></td>
            <td>Invigorating</td>
        </tr>
        <tr>
            <td><code>mount</code></td>
            <td>Mount</td>
        </tr>
        <tr>
            <td><code>necro</code></td>
            <td>Necromancy</td>
        </tr>
        <tr>
            <td><code>nether</code></td>
            <td>Nethermancy</td>
        </tr>
        <tr>
            <td><code>poison</code></td>
            <td>Poison</td>
        </tr>
        <tr>
            <td><code>polymorph</code></td>
            <td>Polymorph</td>
        </tr>
        <tr>
            <td><code>rage</code></td>
            <td>Rage</td>
        </tr>
        <tr>
            <td><code>rattling</code></td>
            <td>Rattling</td>
        </tr>
        <tr>
            <td><code>reliable</code></td>
            <td>Reliable</td>
        </tr>
        <tr>
            <td><code>runic</code></td>
            <td>Runic</td>
        </tr>
        <tr>
            <td><code>sleep</code></td>
            <td>Sleep</td>
        </tr>
        <tr>
            <td><code>spirit</code></td>
            <td>Spirit</td>
        </tr>
        <tr>
            <td><code>stance</code></td>
            <td>Stance</td>
        </tr>
        <tr>
            <td><code>summoning</code></td>
            <td>Summoning</td>
        </tr>
        <tr>
            <td><code>teleportation</code></td>
            <td>Teleportation</td>
        </tr>
        <tr>
            <td><code>transmutation</code></td>
            <td>Transmutation</td>
        </tr>
        <tr>
            <td><code>zone</code></td>
            <td>Zone</td>
        </tr>
    </tbody>
</table>

<table>
	<caption>Required Tool</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Power Tool</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>meleeWeapon</code></td>
            <td>Melee Weapon</td>
        </tr>
        <tr>
            <td><code>rangedWeapon</code></td>
            <td>Ranged Weapon</td>
        </tr>
        <tr>
            <td><code>usesImplement</code></td>
            <td>Implement</td>
        </tr>
        <tr>
            <td><code>weapon</code></td>
            <td>Melee Weapon or Ranged Weapon</td>
        </tr>
    </tbody>
</table>

<table>
    <caption>Range and Area</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Power Range/Area</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>area</code></td>
            <td>Area Burst, Area Blast, or Area Wall</td>
        </tr>
        <tr>
            <td><code>areaBlast</code></td>
            <td>Area Blast</td>
        </tr>
        <tr>
            <td><code>areaBurst</code></td>
            <td>Area Burst</td>
        </tr>
        <tr>
            <td><code>blast</code></td>
            <td>Close Blast or Area Blast</td>
        </tr>
        <tr>
            <td><code>burst</code></td>
            <td>Close Burst or Area Burst</td>
        </tr>
        <tr>
            <td><code>close</code></td>
            <td>Close Burst or Close Blast</td>
        </tr>
        <tr>
            <td><code>closeBlast</code></td>
            <td>Close Blast</td>
        </tr>
        <tr>
            <td><code>closeBurst</code></td>
            <td>Close Burst</td>
        </tr>
        <tr>
            <td><code>melee</code></td>
            <td>Melee, Melee Weapon, Reach, or Touch</td>
        </tr>
        <tr>
            <td><code>ranged</code></td>
            <td>Ranged or Ranged Weapon</td>
        </tr>
    </tbody>
</table>

<table>
    <caption>Other Attributes</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Attribute</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>basic</code></td>
            <td>Basic Attack</td>
        </tr>
        <tr>
            <td><code>mBasic</code></td>
            <td>Melee Basic Attack</td>
        </tr>
        <tr>
            <td><code>rBasic</code></td>
            <td>Ranged Basic Attack</td>
        </tr>
    </tbody>
</table>

<h2>Damage Type Keys</h2>

These damage type keys are suitable for both <code>weapon</code> and <code>power</code> custom modifiers, as well as resistance/vulnerability in standard Foundry modifiers.

Note that the <code>damage</code> key has very specific behaviour. When used in resistances it corresponds to Resist All, so it will override any typed resistance/vulnerability with a less significant value. When used as a damage type it counts as "super" damage, that can only be resisted by Resist All. In either case, it <strong>does not</strong> correspond to 4e untyped damage, which should instead be classified as "physical".

<table>
	<caption>Damage Type</caption>
    <thead>
        <tr>
            <th>Modifier Key</th>
            <th>Damage Type</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>damage</code></td>
            <td>Damage (resist all damage for resistances, irresistible damage for powers)</td>
        </tr>
        <tr>
            <td><code>acid</code></td>
            <td>Acid</td>
        </tr>
        <tr>
            <td><code>cold</code></td>
            <td>Cold</td>
        </tr>
        <tr>
            <td><code>fire</code></td>
            <td>Fire</td>
        </tr>
        <tr>
            <td><code>force</code></td>
            <td>Force</td>
        </tr>
        <tr>
            <td><code>lightning</code></td>
            <td>Lightning</td>
        </tr>
        <tr>
            <td><code>necrotic</code></td>
            <td>Necrotic</td>
        </tr>
        <tr>
            <td><code>physical</code></td>
            <td>Physical</td>
        </tr>
        <tr>
            <td><code>poison</code></td>
            <td>Poison</td>
        </tr>
        <tr>
            <td><code>psychic</code></td>
            <td>Psychic</td>
        </tr>
        <tr>
            <td><code>radiant</code></td>
            <td>Radiant</td>
        </tr>
        <tr>
            <td><code>thunder</code></td>
            <td>Thunder</td>
        </tr>
    </tbody>
</table>

<h2>Ongoing Damage and Regeneration</h2>

Another customisation to Active Effects in the 4e system is the inclusion of ongoing damage and regeneration. By adding one or more ongoing damage entries to your effect, and setting an appropriate duration, you can model (and automate!) most cases of ongoing damage found in 4e content.

<h3>Adding Damage instances</h3>

The new "Ongoing Damage/Regeneration" section is found on the Effects tab while you are configuring your Active Effect, below the list of modifiers. You can add instances of ongoing damage in the same way as modifiers, but you don't need to know any attribute names—just the amount of damage, and the damage type.

As with modifiers, you can add as many different damage instances as you need to. You can also put both modifiers <em>and</em> ongoing damage/regen on the same Active Effect. That means you can create a "save ends both" or "save ends all" type effect by adding multiple modifiers and/or damage instances to a single Active Effect.

If you want to create a regeneration effect, just select <code>[Regeneration]</code> as the damage type. This is incompatible with other damage types; if you select multiple types including Regeneration, Regen will take precedence.

<h4>Config Tips</h4>

* The "value" field accepts <code>@variables</code>, the same as modifier effects (see <a href="https://github.com/EndlesNights/dnd4eBeta/wiki/Character-Variables-for-Use-in-Formulae">Character Variables for Use in Formulae</a>). <strong>However—</strong>Keep in mind that variables reference values on the actor who<em> receives</em> the effect, not the actor who <em>inflicts</em> the effect. If you're making a power that applies ongoing damage/regen to another creature, you will probably still need to enter the actual number.
* You can select multiple damage types from the list using <strong>ctrl+click</strong> or <strong>cmd+click</strong> (depending on your computer/OS).
* Note that this creates <em>one</em> ongoing damage instance with <em>multiple damage types</em>. If you need two ongoing damage instances, each with a different type, you should instead add a second damage entry to the list.

<h3>Automation</h3>

If you're using effects to model ongoing damage/regeneration, you also have the option to automate it at the beginning of each creature's turn.

By changing your system settings, you can choose whether ongoing damage from effects should be applied automatically, or should instead pop up a reminder card in chat. (You can also turn it off entirely if you don't use automation.) This is a client-level setting, so each player can choose how it's handled for creatures they control.

When automation is on, the system will collect all the instances of ongoing damage attached to a creature's currently-enabled active effects at the beginning of its turn, and apply only the highest of each unique type combination. If you have the system apply damage automatically, the creature's resistances/vulnerabilities will be factored into the resulting HP change.

<h4>Automation Visibility</h4>

For groups who prefer to obfuscate game information, the game can also be configured to make ongoing damage reports/reminders private for the controlling player. This is a game-wide setting (for obvious reasons!) but the GM can choose between making it public for all creatures, private for all creatures, or public for PCs only (private for NPCs).