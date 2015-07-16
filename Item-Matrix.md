<table>
  <tr><th rowspan=2>Item Name</th><th rowspan=2>Description</th>
    <th colspan=6>Functions in</th>
    <th colspan=6>Functions</th><th>EMC Consumption</th></tr>
  <tr><th>Hotbar</th><th>Inventory</th><th>Alch Bag</th><th>Alch Chest</th><th>Bauble</th><th>Pedestal</th>
  <th>Right Click</th><th>Sneak Right Click</th><th>Change Mode</th><th>Charge Up/Down</th><th>Extra Function</th><th>Fire Projectile</th></tr>
  <tr><td>DummyEntryTODO</td>
    <td>Description</td>
    <td>Hotbar</td><td>Inventory</td><td>AlchBag</td><td>AlchChest</td><td>Bauble</td><td>Pedestal</td>
    <td>RightClick</td><td>SneakRightClick</td><td>ChangeMode</td><td>ChargeUpDown</td><td>ExtraFunction</td><td>FireProjectile</td>
  </tr>
  <tr><td>Repair Talisman</td>
    <td>Repairs Items in Inventory</td>
    <td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Nearby Players</td>
    <td></td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>Black Hole Band</td>
    <td>Sucks items into Inventory</td>
    <td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes, adjacent Inventory</td>
    <td colspan=2>Calls `changeMode`</td><td>Activates/Deactivates the Item</td><td> </td><td> </td><td> </td></tr>
  <tr><td>Archangel's Smite</td>
    <td>Fires Homing Arrows</td>
    <td> </td><td> </td><td> </td><td> </td><td> </td><td>Fires at nearby mobs every 5.0 seconds</td>
    <td colspan=2>Fire a single homing arrow</td><td> </td><td> </td><td> </td><td> </td></tr>
  <tr><td>Harvest Goddess Band</td>
    <td>Accelerates Growth of Crops. Harvests them when activates</td>
    <td>Yes</td><td> </td><td> </td><td> </td><td> </td><td>Accelerates Growth and harvests grown nearby crops</td>
    <td>Plant all `IPlantable`s from the Inventory in a 16x16 area.</td>
    <td>Consume Bone Meal from the Inventory to increase plant growth for a single plant???</td>
    <td>Enables harvesting of crops when item in Hotbar</td><td> </td><td> </td><td> </td></tr>
  <tr><td>Ignition Ring</td>
    <td>Ignites Fires(16x10x16) when activated, extinguishes fires(3x3x3) when deactivated. FireImmunity</td>
    <td>Yes</td><td> </td><td> </td><td> </td><td>Simulates Hotbar</td><td>Ignite nearby Entitys</td>
    <td colspan=2>Ignite TNT</td><td>Activate the Band</td><td> </td><td> </td><td>Fires a Projectile that creates a 3x3 fire</td><td>Consumes EMC when activated</tr>
 <tr><td>Zero Ring</td>
    <td>Adds snow and freezes water(6x6x6)</td>
    <td>Yes</td><td></td><td></td><td></td><td>Simulates Hotbar</td><td>Extinguishes Entities. Freezes the world</td><td></td><td></td><td>Activate/Deactivate the Band</td>
    <td></td><td></td><td></td><td></td></tr>
<tr><td>Gem of Eternal Density</td>
    <td>Condenses EMC in Inventory into Iron/Gold/Diamond/Dark or RedMatter. Has White/Blacklist</td>
    <td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Simulates Hotbar</td><td></td><td>Show Black/Whitelist GUI</td>
    <td>Enable Band or Disable Band and drop unconsumed items.</td><td>Change Target Item</td><td></td><td></td><td></td><td></td></tr>
<tr><td>Void Ring</td>
    <td>Combines Gem Of Eternal Density and Black Hole Band</td>
    <td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Inherited from GED</td><td>Same as Black Hole Band</td>
    <td></td><td></td><td></td><td></td><td>Teleport to block you are looking at</td><td></td><td></td></tr>
<tr><td>Swiftwolf's Rending Gale</td>
    <td>4 Modes: Off, Flight, Shield, Flight + Shield</td>
    <td>Yes</td><td></td><td></td><td></td><td>Copy Paste Code?</td><td>Shoots lightning at mobs</td>
    <td colspan=3>WAY TOO COMPLICATED</td><td></td><td></td><td></td><td>Consumes Fuel based on which mode is active</td></tr>
<tr><td>Watch of Flowing Time</td>
    <td>Speeds up tile entities and slows mobs when activated</td>
    <td>Yes</td><td></td><td></td><td></td><td>Yes</td><td>Extra ticks and mob slowdown</td>
    <td colspan=2>Change Daytime-Boost-Mode</td><td>Activate/Deactivate the extraticks and mob slowdown</td><td>Charge level changes amount of bonus ticks and mob slowdown</td>
    <td></td><td></td><td>Consumes fuel for extra ticks</td></tr>
<tr><td>Body Stone</td>
    <td>Feeds Players</td>
    <td>Yes</td><td></td><td></td><td></td><td>Simulates Hotbar</td><td>Nearby Players</td>
    <td></td><td></td><td>Activate/Deactivate the Band</td><td></td><td></td><td></td><td>Consumes Fuel to feed players</td></tr>
<tr><td>Soul Stone</td>
    <td>Heals Players</td>
    <td>Yes</td><td></td><td></td><td></td><td>Simulates Hotbar</td><td>Nearby Players</td>
    <td></td><td></td><td>Activate/Deactivate the Band</td><td></td><td></td><td></td><td>Consumes Fuel to heal players</td></tr>
<tr><td>Life Stone</td>
    <td>Combines Body and Soulstone. Heals and Feeds. Copy Pasted</td>
    <td>Yes</td><td></td><td></td><td></td><td>Simulates Hotbar</td><td>Nearby Players</td>
    <td></td><td></td><td>Activate/Deactivate the Band</td><td></td><td></td><td></td><td>Consumes Fuel to heal and feed players</td></tr>
<tr><td>Evertide Amulet</td>
    <td>Acts as a FluidContainer-Item. Allows walking on water when not sneaking. Increases Travelspeed on water and underwater. Prevents drowning</td>
    <td>Yes</td><td></td><td></td><td></td><td>Simulates Hotbar</td><td>Tries to summon rain and thunder</td>
    <td>Tries to fill tanks and Cauldrons. Places Water source block in world.</td><td></td><td></td><td></td><td></td><td>Shoots Projectile that creates a water source block.</td><td></td></tr>
<tr><td>Volcanite Amulet</td>
    <td>Acts as a FluidContainer-Item for Lava. Allows walking on lava. Increases walkspeed and preents it from being decresed(?). Fire Immunity</td>
    <td>Yes</td><td></td><td></td><td></td><td>Copy Paste Code?</td><td>Stops rain and thunder</td>
    <td>Tries to fill Tanks. Places Lava source block in world</td><td></td><td></td><td></td><td></td><td>Shoots Projectile that creates a lava source block.</td><td>Consumes (NOT ENOUGH! 32 instead of 64=emc of lava) fuel to place lava</td></tr>
<tr><td>Ring of Arcana</td>
</tr>
<tr><td>Mind Stone</td>
</tr>
<tr><td>Divining Rod</td>
</tr>
<tr><td>Philosophers Stone</td>
</tr>
<tr><td>Mercurial Eye</td>
</tr>
<tr><td>Dark/Red Matter Pickaxe</td>
</tr>
<tr><td>Dark/Red Matter Axe</td>
</tr>
<tr><td>Dark/Red Matter Shovel</td>
</tr>
<tr><td>Dark/Red Matter Sword</td>
</tr>
<tr><td>Dark/Red Matter Hoe</td>
</tr>
<tr><td>Dark/Red Matter Shears</td>
</tr>
<tr><td>Dark/Red Matter Hammer</td>
</tr>
<tr><td>Red Katar</td>
</tr>
<tr><td>Red Morningstar</td>
</tr>
</table>