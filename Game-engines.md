## Requirements

TODO: List requirements

*basically, needs to: work on Linux, be free/libre, open-source, at least semi-actively maintained, support a Steam game, use Git repo, and work in 64-bit only environment; there might be exceptions*

### On agenda (WIP and supported engines)

**P** - Engine packaged already    
**R** - Requires only Steam Runtime (no additional dependencies)

<table>
<thead>
<tr><th>P</th><th>R</th><th>Engine</th><th>App IDs</th><th>License</th><th>Comments</th></tr>
</thead>
<tbody>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://github.com/dhewm/dhewm3">dhewm3</a></td>
<td>
<a href="https://steamdb.info/app/9050/">9050</a>,
<a href="https://steamdb.info/app/9070/">9070</a>,
<a href="https://steamdb.info/app/9100/">9100</a>
</td>
<td>GPLv3</td>
<td>9100 TBD</td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://github.com/ioquake/ioq3">ioquake3</a></td>
<td><a href="https://steamdb.info/app/2200/">2200</a>, <a href="https://steamdb.info/app/2350/">2350</a>, <a href="https://steamdb.info/app/9080/">9080</a>, <a href="https://steamdb.info/app/9090/">9090</a></td>
<td>GPLv2</td>
<td>Only 2200 supported so far; <a href="https://discourse.ioquake.org/t/what-does-pak0-contain/1097/5">demo version has some caveats</a></td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://github.com/JACoders/OpenJK">OpenJK</a></td>
<td><a href="https://steamdb.info/app/6020/">6020</a>, <a href="https://steamdb.info/app/6030/">6030</a></td>
<td>GPLv2</td>
<td>Project seems to be inactive with communities split to: jk2mv and EternalJK.</td>
</tr>

<tr>
<td></td>
<td>?</td>
<td><a href="https://github.com/eternalcodes/EternalJK">EternalJK</a></td>
<td><a href="https://steamdb.info/app/6020/">6020</a></td>
<td>GPLv2</td>
<td>To be used for MP only</td>
</tr>

<tr>
<td></td>
<td>?</td>
<td><a href="https://jk2mv.org/">jk2mv</a></td>
<td><a href="https://steamdb.info/app/6030/">6030</a></td>
<td>GPLv2</td>
<td>To be used for MP only</td>
</tr>

<tr>
<td></td>
<td>❌</td>
<td><a href="https://github.com/OpenMW/openmw">OpenMW</a></td>
<td><a href="https://steamdb.info/app/22320/">22320</a></td>
<td><a href="https://github.com/OpenMW/openmw/blob/master/LICENSE">GPLv3</a></td>
<td><a href="https://github.com/dreamer/luxtorpeda/issues/6">#6</a></td>
</tr>

<tr>
<td>✅</td>
<td>❌</td>
<td><a href="https://github.com/OpenXcom/OpenXcom">OpenXcom</a></td>
<td><a href="https://steamdb.info/app/7650/">7650</a>, <a href="https://steamdb.info/app/7760/">7760</a></td>
<td>GPLv3</td>
<td>Needs <a href="https://github.com/jbeder/yaml-cpp">yaml-cpp</a> and <code>SDL_gfx</code> (1.2).</td>
</tr>

<tr>
<td></td>
<td>❌</td>
<td><a href="https://arx-libertatis.org/">Arx Libertatis</a></td>
<td><a href="https://steamdb.info/app/1700/">1700</a></td>
<td>GPLv3</td>
<td><a href="https://github.com/dreamer/luxtorpeda/issues/3">#3</a></td>
</tr>

<tr>
<td>✅</td>
<td>✅</td> 
<td><a href="https://github.com/iortcw/iortcw">iorctw</a></td>
<td><a href="https://steamdb.info/app/9010/">9010</a></td>
<td>GPLv3</td>
<td></td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://zdoom.org/">GZDoom</a></td>
<td>
<a href="https://steamdb.info/app/2280">2280</a>,
<a href="https://steamdb.info/app/2290">2290</a>,
<a href="https://steamdb.info/app/2300">2300</a>,
<a href="https://steamdb.info/app/2360">2360</a>,
<a href="https://steamdb.info/app/2370">2370</a>,
<a href="https://steamdb.info/app/2390">2390</a>,
<a href="https://steamdb.info/app/9160">9160</a>,
<a href="https://steamdb.info/app/317040">317040</a>
</td>
<td>GPLv3</td>
<td>
<a href="https://zdoom.org/wiki/Category:Supported_games">Full list of supported games</a>;
2370 broken (broken wad AND gzdoom bug); 9160 does not work out of the box; 317040 TBD.
</td>
</tr>

<tr>
<td></td>
<td>❌</td>
<td><a href="https://github.com/scp-fs2open/fs2open.github.com">FS2Open</a></td>
<td><a href="https://steamdb.info/app/273620">273620</a></td>
<td>Volition</td>
<td>Non-libre, non-commercial license. Probably ok to be distributed, but needs to be investigated; <a href="https://github.com/dreamer/luxtorpeda/issues/7">#7</a></td>
</tr>

<!--
<tr>
<td></td> ← packaged?
<td></td> ← steam runtime is enough? use ✅, ❌ or ?
<td><a href="">engine name</a></td>
<td><a href="https://steamdb.info/app/0000">0000</a></td>
<td>license</td>
<td>comments</td>
</tr>
-->

</tbody>
</table>

### List of candidates

Great list of potential candidates: https://osgameclones.com/    
List of old closed source ports: https://www.liflg.org/?catid=6

| Engine | App IDs | License | Comments
|---     |---      |---      |---          |
[Cortex Command](https://github.com/DataRealms/CCOSS) | [209670](https://store.steampowered.com/app/209670) | AGPLv3 |
[dxx-rebirth](https://github.com/dxx-rebirth/dxx-rebirth/) | [273570](https://steamdb.info/app/273570/), [273580](https://steamdb.info/app/273580/) | GPLv3 |
[Falltergeist](https://github.com/falltergeist/falltergeist) | [38410](https://steamdb.info/app/38410) | GPLv3 | Fallout 1 is planned after release. Fallout 2 doesn't work completely yet. 
[q3e](https://github.com/ec-/Quake3e) | [2200](https://steamdb.info/app/2200/), [2350](https://steamdb.info/app/2350/) | GPLv2 |
[JA2 Stracciatella](https://github.com/ja2-stracciatella/ja2-stracciatella) | [12370](https://steamdb.info/app/12370/), [545210](https://steamdb.info/app/545210/) | [Public Domain/SFI-SCLA](https://github.com/ja2-stracciatella/ja2-stracciatella#license) | JA2: UB doesn't work.
[openage](https://github.com/SFTtech/openage) | [221380](https://store.steampowered.com/app/221380) [356500](https://store.steampowered.com/app/356500) | GPLv3 | 
[OpenRCT2](https://github.com/OpenRCT2/OpenRCT2) | [285330](https://steamdb.info/app/285330/) | [GPLv3](https://github.com/OpenRCT2/OpenRCT2/blob/develop/licence.txt) |
[RBDOOM-3-BFG](https://github.com/RobertBeckebans/RBDOOM-3-BFG) | [208200](https://store.steampowered.com/app/208200/) | GPLv3 |
[REGoth](https://github.com/REGoth-project/REGoth-bs) | [65540](https://store.steampowered.com/app/65540/) [39510](https://store.steampowered.com/app/39510/) | MIT |
[DarkPlaces](http://www.icculus.org/twilight/darkplaces/index.html) | [2310](https://steamdb.info/app/2310/) | GPLv2 |
[vkQuake](https://github.com/Novum/vkQuake) | [2310](https://steamdb.info/app/2310/) | GPLv2 |
[Whispers of a Machine AGS engine](https://github.com/josthas/WoaMAGS) | [631570](https://steamdb.info/app/631570/) | Artistic License 2.0 + mixed |
[xoreos](https://github.com/xoreos/xoreos) | [2760](https://steamdb.info/app/2760/), [7110](https://steamdb.info/app/7110/), [17450](https://steamdb.info/app/17450/), [20900](https://steamdb.info/app/20900/), [32370](https://steamdb.info/app/32370/), [47810](https://steamdb.info/app/47810/), [47900](https://steamdb.info/app/47900/), [208580](https://steamdb.info/app/208580/) | GPLv3 | Games doesn't work completely yet. Neverwinter Nights 2 and Dragon Age II is no longer available to buy from Steam. Not sure about Nevewinter Nights: Enhanced Edition support.
[ECWolf](https://maniacsvault.net/ecwolf/) | [2270](https://steamdb.info/app/2270/), [9000](https://steamdb.info/app/9000/), [371180](https://steamdb.info/app/371180/) | [GPL](https://maniacsvault.net/ecwolf/wiki/Source_code) | Uses mercurial.
[Wolf4SDL](https://github.com/mozzwald/wolf4sdl) | [2270](https://steamdb.info/app/2270/), [9000](https://steamdb.info/app/9000/) | ? | Not sure if this is maintained repo; original code was released on several licenses, GPL included but the license in this repo is not GPL. TODO Debian packages GPL-compatible version - check that.
[Shockolate](https://github.com/Interrupt/systemshock) | [410700](https://steamdb.info/app/410700/) | GPLv3 |
SWF| ------ | ----- | Some steam games are made with Flash, and are bundled with a flash player
Java| ------ | ----- | Some steam games are made with Java, and are bundled with java
[Hexen II: Hammer of Thyrion ](http://uhexen2.sourceforge.net/) | [9060](https://steamdb.info/app/9060/) | [GPL](https://sourceforge.net/p/uhexen2/code/HEAD/tree/trunk/docs/COPYING) | Uses SVN :(