<p>The following values can be used in various rolls, most are applicable to the various formula fields in powers and apply based on the power itself, or refer to the weapon that the power is using.</p>
<p>Those related directly to an actor can also be used in effects.</p>
<table>
    <thead>
        <tr>
            <th>Variable</th>
            <th>What is it?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>@powerMod</code></td>
            <td>The modifier of the selected attribute for a power (on valid in Power rolls).</td>
        </tr>
        <tr>
            <td><code>@attribute</code></td>
            <td>The check modifier for the selected attribute or skill in a tool or ritual roll. (Only valid in tool and ritual rolls)</td>
        </tr>
        <tr>
            <td><code>@strMod</code></td>
            <td>Actor's strength modifier</td>
        </tr>
        <tr>
            <td><code>@dexMod</code></td>
            <td>Actor's dexterity modifier</td>
        </tr>
        <tr>
            <td><code>@intMod</code></td>
            <td>Actor's intelligence modifier</td>
        </tr>
        <tr>
            <td><code>@wisMod</code></td>
            <td>Actor's wisdom modifier</td>
        </tr>
        <tr>
            <td><code>@chaMod</code></td>
            <td>Actor's charisma modifier</td>
        </tr>
        <tr>
            <td><code>@lv</code></td>
            <td>Actor's level</td>
        </tr>
        <tr>
            <td><code>@lvhalf</code></td>
            <td>Actor's level/2</td>
        </tr>
        <tr>
            <td><code>@tier</code></td>
            <td>Actor's tier expressed as a number (heroic = 1, paragon = 2, epic = 3)</td>
        </tr>
        <tr>
            <td><code>@heroic</code></td>
            <td>1 if the actor is in the heroic tier, 0 otherwise.</td>
        </tr>
        <tr>
            <td><code>@paragon</code></td>
            <td>1 if the actor is in the paragon tier, 0 otherwise.</td>
        </tr>
        <tr>
            <td><code>@epic</code></td>
            <td>1 if the actor is in the epic tier, 0 otherwise.</td>
        </tr>
        <tr>
            <td><code>@heroicOrParagon</code></td>
            <td>1 if the actor is in the heroic tier or paragon tier (e.g. level &lt;21), 0 otherwise.</td>
        </tr>
        <tr>
            <td><code>@paragonOrEpic</code></td>
            <td>1 if the character is in the paragon or epic tiers (e.g. level &gt; 10), 0 otherwise</td>
        </tr>
        <tr>
            <td><code>@bloodied</code></td>
            <td>1 if the character's current hit points are at or below half of their total hit points, 0 otherwise</td>
        </tr>
        <tr>
            <td><code>@scale</code></td>
            <td>
                <p>The common scale of 1 per five character levels.<br>To start the scale at a level higher than 1, add a number value to the end. (eg. <code>@scale4</code> returns 1 at level 4, 2 at level 9, etc)</p>
            </td>
        </tr>
        <tr>
            <td><code>@sneak</code></td>
            <td>The unique tier-based scale used for sneak attack dice (since it's so difficult to formulate manually).</td>
        </tr>
        <tr>
            <td><code>@enhArmour</code></td>
            <td>
                <p>Actor's current enhancement bonus to AC. Useful to scale something based on magic armour.<br>(Will check inherent enhancement bonuses if those are enabled, not just items.)</p>
            </td>
        </tr>
        <tr>
            <td><code>@enhNAD</code></td>
            <td>
                <p>Actor's current enhancement bonus to Non-AC Defences. Useful to scale something based on a magical neck item.<br>(The bonus should always be the same for all NADs, but if it isn't for some reason, the lowest value will be used.)<br>(Will check inherent enhancement bonuses if those are enabled, not just items)</p>
            </td>
        </tr>
        <tr>
            <td><code>@atkMod</code></td>
            <td>Actor's global attack modifier, specified in the Modifiers section at the top of the Effects tab.</td>
        </tr>
        <tr>
            <td><code>@dmgMod</code></td>
            <td>Actor's global damage modifier, specified in the Modifiers section at the top of the Effects tab.</td>
        </tr>
        <tr>
            <td><code>@powerMod</code></td>
            <td>The ability modifier of whatever ability has been selected in the Attack dropdown.</td>
        </tr>
        <tr>
            <td><code>@wepAttack</code></td>
            <td>
                <p>If the power's “Weapon Required” field is set to Implement: the “Implement Attack Formula” entry of the Weapon.<br>If the power's “Weapon Required” field is set to anything else: the “Bonus to Attack Formula” entry of the Weapon.</p>
            </td>
        </tr>
        <tr>
            <td><code>@wepDamage</code></td>
            <td>
                <p>If the power's “Weapon Required” field is set to Implement: the “Bonus to Implement Damage Formula” entry of the Weapon.<br>If the power's “Weapon Required” field is set to anything else: the “Bonus to Primary Damage Formula” entry of the Weapon</p>
            </td>
        </tr>
        <tr>
            <td><code>@wepCritBonus</code></td>
            <td>
                <p>If the power's “Weapon Required” field is set to Implement: the “Bonus to Implement Critical Damage Formula” entry of the Weapon<br>If the power's “Weapon Required” field is set to anything else: the “Bonus to Critical Damage Formula” entry of the Weapon.</p>
            </td>
        </tr>
        <tr>
            <td><code>@impAttackO</code></td>
            <td>“Implement Attack Formula” entry in a Weapon</td>
        </tr>
        <tr>
            <td><code>@impDamageO</code></td>
            <td>“Bonus to Implement Damage Formula” entry in a Weapon</td>
        </tr>
        <tr>
            <td><code>@impAttack</code></td>
            <td>If the user is proficient in the implement (“Implement Proficient” checkbox in the Weapon Details section of the weapon) then “Implement Attack Formula” entry in a Weapon, otherwise 0</td>
        </tr>
        <tr>
            <td><code>@impDamage</code></td>
            <td>If the user is proficient in the implement (“Implement Proficient” checkbox in the Weapon Details section of the weapon) then “Bonus to Implement Damage Formula” entry in a Weapon, otherwise 0</td>
        </tr>
        <tr>
            <td><code>@impCritBonus</code></td>
            <td>The weapon's “Bonus to Implement Critical Damage Formula”</td>
        </tr>
        <tr>
            <td><code>@profBonusO</code></td>
            <td>The weapon's “Proficiency Bonus”</td>
        </tr>
        <tr>
            <td><code>@profImpBonusO</code></td>
            <td>The weapon's “Implement Proficiency Bonus”</td>
        </tr>
        <tr>
            <td><code>@profImpBonus</code></td>
            <td>If the user is proficient in the implement (“Implement Proficient” checkbox in the Weapon Details section of the weapon) then the weapon's “Implement Proficiency Bonus”, otherwise 0</td>
        </tr>
        <tr>
            <td><code>@profBonus</code></td>
            <td>If the user is proficient in the weapon (“Weapon Proficient” checkbox in the Weapon Details section of the weapon) then the weapon's “Proficiency Bonus”, otherwise 0</td>
        </tr>
        <tr>
            <td><code>@enhanceImp</code></td>
            <td>If the user is proficient in the implement (“Implement Proficient” checkbox in the Weapon Details section of the weapon) then the weapon's “Enhancement Bonus”, otherwise 0</td>
        </tr>
        <tr>
            <td><code>@enhance</code></td>
            <td>The weapon's “Enhancement Bonus”</td>
        </tr>
        <tr>
            <td><code>@powBase</code></td>
            <td>The “Base Damage” specified by a power. (May be a multiplier around @wepDamage)</td>
        </tr>
        <tr>
            <td><code>@wepMax</code></td>
            <td>A value for if a weapon's “Damage Dice” entry had rolled maximum.</td>
        </tr>
        <tr>
            <td><code>@powMax</code></td>
            <td>A value for if a powers “Base Damage” entry had rolled maximum</td>
        </tr>
        <tr>
            <td><code>@damageFormula</code></td>
            <td>
                <p>Only valid in Miss Damage formula. The entire primary damage of the power.<br>(Mostly redundant as you can easily apply half damage by clicking on the damage output and selecting half damage from the resulting menu)</p>
            </td>
        </tr>
        <tr>
            <td><code>@halfDamageFormula</code></td>
            <td>
                <p>Only valid in Miss Damage formula. The entire primary damage of the power divided by 2.<br>(Mostly redundant as you can easily apply half damage by clicking on the damage output and selecting half damage from the resulting menu)</p>
            </td>
        </tr>
        <tr>
            <td><code>@attr.attr.attr</code></td>
            <td>
                <p>Any attribute in the Actor’s inner data object, referenced from that object as root. (e.g. referenced from <code>actor.system</code>, so the actors current hp could be referenced as <code>@attributes.hp.value</code>).<br>Using these is recommended only for power users</p>
            </td>
        </tr>
    </tbody>
</table>

<h2>Custom Variables</h2>
<p>It is possible to create a custom <code>@variable</code> that can be referenced in powers attack and damage rolls and other roll formula.</p>
<p>To do this create an effect with a change that begins with @, so <code>@MyCoolBonus</code></p>
<p>Note if using auto complete for inline properties you will need to close the auto-complete dialog.</p>
<p>You can then reference <code>@MyCoolBonus</code> in powers and in custom power/weapon effects (see @UUID[Compendium.dnd4e.manual.JournalEntry.VLRhDKYMBtS0MrJa]{Effects}). Not that you *cannot* reference these variables in standard effects that modify an actor's stats, because they are only recognised in the 4e-specific handler code used for power/weapon effects.</p>