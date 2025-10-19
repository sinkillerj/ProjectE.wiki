<table>
<tr>
<td><img width=48 src="https://github.com/sinkillerj/ProjectE/blob/master/src/main/resources/assets/projecte/textures/items/rings/time_watch_on.png?raw=true" alt="Activated Watch of Flowing Time" /></td>
<td>Activated Watch of Flowing Time</td>
</tr>
<tr>
<td><img width=48 src="https://github.com/sinkillerj/ProjectE/blob/master/src/main/resources/assets/projecte/textures/items/rings/time_watch_off.png?raw=true" alt="Disabled Watch of Flowing Time" /></td>
<td>Disabled Watch of Flowing Time</td>
</tr>
</table>

**Vanilla EMC = 568,512**

## Crafting Recipe

<table>
<tr>
<td><a href="Dark-Matter"><img width=32 src="https://github.com/sinkillerj/ProjectE/blob/master/src/main/resources/assets/projecte/textures/items/matter/dark.png?raw=true" alt="Dark Matter" /></a></td>
<td><a href="https://minecraft.wiki/w/Glowstone"><img width=32 src="https://minecraft.wiki/images/Invicon_Glowstone.png?9f8f1" alt="Glowstone" /></a></td>
<td><a href="Dark-Matter"><img width=32 src="https://github.com/sinkillerj/ProjectE/blob/master/src/main/resources/assets/projecte/textures/items/matter/dark.png?raw=true" alt="Dark Matter" /></a></td>
</tr>
<tr>
<td><a href="https://minecraft.wiki/w/Obsidian"><img width=32 src="https://minecraft.wiki/images/Invicon_Obsidian.png?51174" alt="Obsidian" /></a></td>
<td><a href="https://minecraft.wiki/w/Clock"><img width=32 src="https://minecraft.wiki/images/Invicon_Clock.gif?9f1bd" alt="Clock" /></a></td>
<td><a href="https://minecraft.wiki/w/Obsidian"><img width=32 src="https://minecraft.wiki/images/Invicon_Obsidian.png?51174" alt="Obsidian" /></a></td>
</tr>
<tr>
<td><a href="Dark-Matter"><img width=32 src="https://github.com/sinkillerj/ProjectE/blob/master/src/main/resources/assets/projecte/textures/items/matter/dark.png?raw=true" alt="Dark Matter" /></a></td>
<td><a href="https://minecraft.wiki/w/Glowstone"><img width=32 src="https://minecraft.wiki/images/Invicon_Glowstone.png?9f8f1" alt="Glowstone" /></a></td>
<td><a href="Dark-Matter"><img width=32 src="https://github.com/sinkillerj/ProjectE/blob/master/src/main/resources/assets/projecte/textures/items/matter/dark.png?raw=true" alt="Dark Matter" /></a></td>
</tr>
</table>

## What it does

Fusing some dark matter to a watch allows you to affect the flow of time in an area! It can turn night into day or vice versa. When activated or combined with a [[Dark Matter Pedestal]] it will speed up machines and slow down mobs.

## Blacklisting Machines (Mod Configuration; 1.18+)

If you want to disable the watch from providing extra ticks to certain devices, either for gameplay or bug-related reasons, the block itself can be added to a blacklist to prevent it from getting extra ticks (what speeds up machines). `block_entity_type`'s (aka tile entities; blocks that tick) added to the 'projecte:blacklist/time_watch' tag will not recive extra ticks from both an active watch in a players inventory and ones activated on Dark Matter Pedestals.

[Editor Note: There is also a tag with the name in `blocks`. I am unsure if this is a bug, but **using this to blacklist tile entities WILL NOT WORK**. use the one in `block_entity_type`, not the one in `blocks`]