| ℹ️ | You don't need to ask for permission to edit this page. Hit that "[edit](/dreamer/luxtorpeda/wiki/Game-engines/_edit)" button!
|--- |---

1. [Requirements and priorities](#requirements-and-priorities)
2. [Packages on agenda and WIP](#on-agenda-wip-and-supported-engines)
3. [List of candidates](#list-of-candidates)
    1. [Open source](#open-source)
    2. [Closed source](#closed-source)
    3. [Games not published on Steam](#games-not-published-on-steam)
    4. [Adobe Air](#adobe-air)
    5. [Adobe Flash](#adobe-flash)
    6. [Java](#java)
4. [Other](#other)

# Requirements and priorities

*There might be exceptions to any rule listed below. The fastest way to see the game you want supported is to [package it yourself](https://github.com/dreamer/luxtorpeda/wiki/Packaging-tutorial)*.

**If you need help with porting your game to Linux (including closed source or in development games), [hit us on Discord](https://discord.gg/8mFhUPX).**

Games/engines/projects need to:

* work on Linux natively (VMs and emulators are more appropriate in separate compatibility tool, like Boxtron)
* support `x86_64` (we do not support 32-bit, perhaps ever)
* be at least semi-actively maintained

Rough priorities:

* preferring Libre/Free before others
* games missing native Linux support on Steam before others
* preferring Open source before Closed source
* preferring Git hosted projects before others

# On agenda (WIP and supported engines)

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
  <a href="https://steamdb.info/app/9050/">9050</a>
  <a href="https://steamdb.info/app/9070/">9070</a>
  <a href="https://steamdb.info/app/9100/">9100</a>
</td>
<td>GPLv3</td>
<td>9100 TBD</td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://github.com/ioquake/ioq3">ioquake3</a></td>
<td>
  <a href="https://steamdb.info/app/2200/">2200</a>
  <a href="https://steamdb.info/app/2350/">2350</a>
  <a href="https://steamdb.info/app/9080/">9080</a>
  <a href="https://steamdb.info/app/9090/">9090</a>
</td>
<td>GPLv2</td>
<td>
<ul>
  <li>Q3A: supported
  <li>Q3A Demo: <a href="https://discourse.ioquake.org/t/what-does-pak0-contain/1097/5">has problems</a>
  <li>Q3TA: supported
  <li>Q3TA: Demo - not checked
</ul>
</td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://github.com/JACoders/OpenJK">OpenJK</a></td>
<td>
  <a href="https://steamdb.info/app/6020/">6020</a>
  <a href="https://steamdb.info/app/6030/">6030</a>
</td>
<td>GPLv2</td>
<td>Project seems to be inactive with communities split to: jk2mv and EternalJK.</td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://github.com/eternalcodes/EternalJK">EternalJK</a></td>
<td>
  <a href="https://steamdb.info/app/6020/">6020</a>
</td>
<td>GPLv2</td>
<td>To be used for MP only; no extra runtime dependencies; <code>7za</code> is a build-time dependency (patched out for now)</td>
</tr>

<tr>
<td></td>
<td>?</td>
<td><a href="https://jk2mv.org/">jk2mv</a></td>
<td>
  <a href="https://steamdb.info/app/6030/">6030</a>
</td>
<td>GPLv2</td>
<td>To be used for MP only</td>
</tr>

<tr>
<td>✅</td>
<td>❌</td>
<td><a href="https://github.com/OpenMW/openmw">OpenMW</a></td>
<td>
  <a href="https://steamdb.info/app/22320/">22320</a>
</td>
<td><a href="https://github.com/OpenMW/openmw/blob/master/LICENSE">GPLv3</a></td>
<td>
<a href="https://github.com/dreamer/luxtorpeda/issues/13">#13</a>; Game works, but some things need to be fixed before being "officially" supported - e.g. we're missing GUI launcher, some binaries are unstripped, initial configuration needs to be generated using OpenMW tools, etc.
</td>
</tr>

<tr>
<td>✅</td>
<td>❌</td>
<td><a href="https://github.com/OpenXcom/OpenXcom">OpenXcom</a></td>
<td>
  <a href="https://steamdb.info/app/7650/">7650</a>
  <a href="https://steamdb.info/app/7760/">7760</a>
</td>
<td>GPLv3</td>
<td>Needs <a href="https://github.com/jbeder/yaml-cpp">yaml-cpp</a> and <code>SDL_gfx</code> (1.2).</td>
</tr>

<tr>
<td>✅</td>
<td>❌</td>
<td><a href="https://arx-libertatis.org/">Arx Libertatis</a></td>
<td>
  <a href="https://steamdb.info/app/1700/">1700</a>
</td>
<td>GPLv3</td>
<td>Packaged, but requires manual steps to run.</td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://github.com/iortcw/iortcw">iorctw</a></td>
<td>
  <a href="https://steamdb.info/app/9010/">9010</a>
</td>
<td>GPLv3</td>
<td></td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://zdoom.org/">GZDoom</a></td>
<td>
  <a href="https://steamdb.info/app/2280">2280</a>
  <a href="https://steamdb.info/app/2290">2290</a>
  <a href="https://steamdb.info/app/2300">2300</a>
  <a href="https://steamdb.info/app/2360">2360</a>
  <a href="https://steamdb.info/app/2370">2370</a>
  <a href="https://steamdb.info/app/2390">2390</a>
  <a href="https://steamdb.info/app/9160">9160</a>
  <a href="https://steamdb.info/app/317040">317040</a>
</td>
<td>GPLv3</td>
<td>
<a href="https://zdoom.org/wiki/Category:Supported_games">Full list of supported games</a>;
9160 does not work out of the box; 317040 TBD; Vulkan renderer crashes on exit;
<a href="https://github.com/dreamer/luxtorpeda/issues?q=is%3Aissue+is%3Aopen+label%3Agzdoom">other gzdoom issues</a>
</td>
</tr>

<tr>
<td></td>
<td>❌</td>
<td><a href="https://github.com/scp-fs2open/fs2open.github.com">FS2Open</a></td>
<td>
  <a href="https://steamdb.info/app/273620">273620</a>
</td>
<td><a href="https://github.com/scp-fs2open/fs2open.github.com/blob/master/COPYING">Volition</a></td>
<td>
  <a href="https://github.com/dreamer/luxtorpeda/issues/7">#7</a>;
  Non-libre, non-commercial license. Probably ok to be distributed, but needs to be investigated;
</td>
</tr>

<tr>
<td></td>
<td>❌</td>
<td><a href="https://openrct2.io/">Open RCT2</a></td>
<td>
<a href="https://steamdb.info/app/285330">285330</a>
</td>
<td>GPLv3</td>
<td>
<a href="https://github.com/dreamer/luxtorpeda/issues/18">#18</a>;
needs <code>jansson</code>, <code>libzip</code>, and <code>libicu</code>
</td>
</tr>

<tr>
<td></td>
<td>❌</td>
<td><a href="https://github.com/REGoth-project/REGoth-bs">REGoth</a></td>
<td>
  <a href="https://store.steampowered.com/app/39510/">39510</a>
  <a href="https://store.steampowered.com/app/65540/">65540</a>
</td>
<td>MIT</td>
<td>
<a href="https://github.com/dreamer/luxtorpeda/issues/1">#1</a>;
Not playable yet. Needs <code>libicu</code> and several other libraries.
</td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://github.com/Novum/vkQuake">vkQuake</a></td>
<td>
<a href="https://steamdb.info/app/2310">2310</a>
<a href="https://steamdb.info/app/9040">9040</a>
<a href="https://steamdb.info/app/9030">9030</a>
</td>
<td>GPLv2</td>
<td>
<ul>
  <li>Quake (Single-player): supported
  <li>Quake Mission Pack 1: TBD
  <li>Quake Mission Pack 2: TBD
</ul>
</td>
</tr>

<tr>
<td>✅</td>
<td>❌</td>
<td><a href="https://github.com/adventuregamestudio/ags">AGS</a></td>
<td>
  <a href="https://steamdb.info/app/307580">307580</a>
  <a href="https://steamdb.info/app/371800">371800</a>
  <a href="https://steamdb.info/app/212050">212050</a>
  <a href="https://steamdb.info/app/336130">336130</a>
  <a href="https://steamdb.info/app/307570">307570</a>
</td>
<td>
  <a href="https://github.com/adventuregamestudio/ags/blob/master/License.txt">Artistic License 2.0</a>
</td>
<td>
  <a href="https://github.com/dreamer/luxtorpeda/issues/8">#8</a>;
  Initial version packaged, but was not proved to work with any game yet;
  TODO: add more app ids to the list, but only once confirmed that vanilla engine works with the game.
</td>
</tr>

<tr>
<td>✅</td>
<td>✅</td>
<td><a href="https://github.com/yquake2/yquake2">yquake2</a></td>
<td>
  <a href="https://steamdb.info/app/2320/">2320</a>
  <a href="https://steamdb.info/app/2330/">2330</a>
  <a href="https://steamdb.info/app/2340/">2340</a>
  <a href="https://steamdb.info/app/9130/">9130</a>
</td>
<td>GPLv2</td>
<td>Only demo (9130) was not tested yet.</td>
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

# List of candidates

## Open Source

Great list of potential candidates: https://osgameclones.com/ and https://en.wikipedia.org/wiki/List_of_open-source_video_games

If an engine already has a [package request issue](https://github.com/dreamer/luxtorpeda/issues?q=is%3Aissue+is%3Aopen+label%3A%22package+request%22), then add a link in "Comments" column.

*Append new entries at the end of the table; links to source code and steamdb are essential.*

<table>
<thead>
<tr><th>Engine</th><th>App IDs</th><th>License</th><th>Comments</th></tr>
</thead>
<tbody>

<tr>
<td><a href="https://github.com/bibendovsky/bstone">BStone</a></td>
<td>
  <a href="https://steamdb.info/app/358190/">358190</a>
  <a href="https://steamdb.info/app/358310/">358310</a>
</td>
<td>GPLv2</td>
<td>Requires C++14 compiler, CMake 3.1.3, and  SDL v2.0.4</td>
</tr>

<tr>
<td><a href="http://clonekeenplus.sourceforge.net/compat.php">Commander Genius</a> (<a href="https://gitlab.com/Dringgstein/Commander-Genius">GitLab</a>)</td>
<td>
  <a href="https://steamdb.info/app/9180/">9180</a>
  <a href="https://steamdb.info/app/2220/">2220</a>
  <a href="https://steamdb.info/app/2230/">2230</a>
  <a href="https://steamdb.info/app/2240/">2240</a>
  <a href="https://steamdb.info/app/2250/">2250</a>
  <a href="https://steamdb.info/app/2260/">2260</a>
  <a href="https://steamdb.info/app/356200/">356200</a>
</td>
<td>GPLv2</td>
<td>
Commander Keen. <a href="https://davidgow.net/keen/omnispeak.html">Omnispeak</a> is also available for episodes 4-6. Keen Dreams (delisted) already have native Linux port on Steam.
</td>
</tr>

<tr>
<td><a href="https://github.com/DataRealms/CCOSS">Cortex Command</a></td>
<td>
  <a href="https://store.steampowered.com/app/209670">209670</a>
</td>
<td>AGPLv3</td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/skyjake/Doomsday-Engine">Doomsday</a></td>
<td>
    <a href="https://steamdb.info/app/2290/">2290</a>
    <a href="https://steamdb.info/app/2290/">9160</a>
    <a href="https://steamdb.info/app/2290/">2300</a>
    <a href="https://steamdb.info/app/2290/">2280</a>
    <a href="https://steamdb.info/app/2290/">2360</a>
    <a href="https://steamdb.info/app/2290/">2370</a>
    <a href="https://steamdb.info/app/2290/">2390</a>
</td>
<td>GPLv3/LGPLv3</td>
<td><a href="https://github.com/dreamer/luxtorpeda/issues/59">#59</a></td>
</tr>

<tr>
<td><a href="https://github.com/dxx-rebirth/dxx-rebirth/">dxx-rebirth</a></td>
<td>
  <a href="https://steamdb.info/app/273570/">273570</a>
  <a href="https://steamdb.info/app/273580/">273580</a>
</td>
<td>GPLv3</td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/falltergeist/falltergeist">Falltergeist</a></td>
<td>
  <a href="https://steamdb.info/app/38410">38410</a>
</td>
<td>GPLv3</td>
<td>Fallout 2 doesn't work completely yet. Fallout 1 is planned after release.</td>
</tr>


<tr>
<td><a href="https://wiki.eduke32.com/wiki/Main_Page">eduke32</a></td>
<td>
  <a href="https://steamdb.info/app/359850/">359850</a>
</td>
<td>GPLv2</td>
<td>Uses SVN, but SVN Git is avialable. Other games may be lurking that use this engine.</td>
</tr>


<tr>
<td><a href="https://github.com/ec-/Quake3e">q3e</a></td>
<td>
  <a href="https://steamdb.info/app/2200/">2200</a>
  <a href="https://steamdb.info/app/2350/">2350</a>
</td>
<td>GPLv2</td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/ja2-stracciatella/ja2-stracciatella">JA2 Stracciatella</a></td>
<td>
  <a href="https://steamdb.info/app/12370/">12370</a>
  <a href="https://steamdb.info/app/545210/">545210</a>
</td>
<td><a href="https://github.com/ja2-stracciatella/ja2-stracciatella#license">Public Domain/SFI-SCLA</a></td>
<td>JA2: UB (and WF?) doesn't work.</td>
</tr>

<tr>
<td><a href="https://github.com/SFTtech/openage">openage</a></td>
<td>
  <a href="https://store.steampowered.com/app/221380">221380</a>
  <a href="https://store.steampowered.com/app/356500">356500</a>
</td>
<td>GPLv3</td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/RobertBeckebans/RBDOOM-3-BFG">RBDOOM-3-BFG</a></td>
<td>
  <a href="https://store.steampowered.com/app/208200/">208200</a>
</td>
<td>GPLv3</td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/MafiaHub/MafiaUnity">MafiaUnity</a>, <a href="https://github.com/MafiaHub/OpenMF-Archived">OpenMF-Archived</a></td>
<td>
  <a href="https://store.steampowered.com/app/40990/">40990</a>
</td>
<td>GPLv3</td>
<td>MafiaUnity is Unity-based port, OpenMF was C++</td>
</tr>

<tr>
<td><a href="http://www.icculus.org/twilight/darkplaces/index.html">DarkPlaces</a></td>
<td>
  <a href="https://steamdb.info/app/2310/">2310</a>
</td>
<td>GPLv2</td>
<td>For SP. <s>Uses SVN :(</s>. Darkplaces moved to <a href="https://github.com/DarkPlacesEngine/darkplaces">github</a> on 2021-10-02</td>
</tr>

<tr>
<td><a href="https://github.com/ezQuake/ezquake-source">ezQuake</a></td>
<td>
  <a href="https://steamdb.info/app/2310/">2310</a>
</td>
<td>GPLv2</td>
<td>For MP. This is THE client used by QuakeWorld / Quake MP community. nQuake is an installer for ezQuake.</td>
</tr>

<tr>
<td><a href="https://github.com/josthas/WoaMAGS">Whispers of a Machine AGS engine</a></td>
<td>
  <a href="https://steamdb.info/app/631570/">631570</a>
</td>
<td>Artistic License 2.0 + mixed</td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/xoreos/xoreos">xoreos</a></td>
<td>
  <a href="https://steamdb.info/app/2760/">2760</a>
  <a href="https://steamdb.info/app/7110/">7110</a>
  <a href="https://steamdb.info/app/17450/">17450</a>
  <a href="https://steamdb.info/app/20900/">20900</a>
  <a href="https://steamdb.info/app/32370/">32370</a>
  <a href="https://steamdb.info/app/47810/">47810</a>
  <a href="https://steamdb.info/app/47900/">47900</a>
  <a href="https://steamdb.info/app/704450/">704450</a
  <a href="https://steamdb.info/app/208580/">208580</a>
  <a href="https://steamdb.info/app/1238040/">1238040</a>
</td>
<td>GPLv3</td>
<td>
Games don't work completely yet. Neverwinter Nights 2 is longer available to buy from Steam.
</td>
</tr>

<tr>
<td><a href="https://maniacsvault.net/ecwolf/">ECWolf</a></td>
<td>
  <a href="https://steamdb.info/app/2270/">2270</a>
  <a href="https://steamdb.info/app/9000/">9000</a>
  <a href="https://steamdb.info/app/371180/">371180</a>
</td>
<td><a href="https://maniacsvault.net/ecwolf/wiki/Source_code">GPL</a></td>
<td>
  <a href="https://github.com/dreamer/luxtorpeda/issues/19">#19</a>;
  Uses mercurial.
</td>
</tr>

<tr>
<td><a href="https://github.com/mozzwald/wolf4sdl">Wolf4SDL</a></td>
<td>
  <a href="https://steamdb.info/app/2270/">2270</a>
  <a href="https://steamdb.info/app/9000/">9000</a>
</td>
<td>?</td>
<td>Not sure if this is maintained repo; original code was released on several licenses, GPL included but the license in this repo is not GPL. TODO Debian packages GPL-compatible version - check that.</td>
</tr>

<tr>
<td><a href="https://github.com/Interrupt/systemshock">Shockolate</a></td>
<td>
  <a href="https://steamdb.info/app/410700/">410700</a>
</td>
<td>GPLv3</td>
<td></td>
</tr>

<tr>
<td><a href="http://uhexen2.sourceforge.net/">Hexen II: Hammer of Thyrion </a></td>
<td>
  <a href="https://steamdb.info/app/9060/">9060</a>
</td>
<td><a href="https://sourceforge.net/p/uhexen2/code/HEAD/tree/trunk/docs/COPYING">GPL</a></td>
<td>Uses SVN :(</td>
</tr>

<tr>
<td><a href="http://icculus.org/avp/">AVP</a>, <a href="https://github.com/gwattsforever/avp_GLES">avp_GLES</a></td>
<td>
  <a href="https://steamdb.info/app/3730/">3730</a>
</td>
<td>Rebellion; non-commercial</td>
<td>Git repo disappeared, but code dumps are still available.</td>
</tr>

<tr>
<td><a href="https://github.com/kondrak/vkQuake2">vkQuake2</a></td>
<td>
  <a href="https://steamdb.info/app/2320/">2320</a>
  <a href="https://steamdb.info/app/2330/">2330</a>
  <a href="https://steamdb.info/app/2340/">2340</a>
  <a href="https://steamdb.info/app/9130/">9130</a>
</td>
<td>GPLv2</td>
<td>"Q2 code v3.21 with additional Vulkan renderer"</td>
</tr>

<tr>
<td><a href="https://openrw.org/">OpenRW</a></td>
<td>
  <a href="https://steamdb.info/app/12100/">12100</a>
</td>
<td>GPLv3</td>
<td>GTA III, GTA: Vice City potentially planned later</td>
</tr>

<tr>
<td><a href="https://github.com/OpenXRay/xray-16">OpenXRay</a></td>
<td>
  <a href="https://steamdb.info/app/41700/">41700</a>
  <a href="https://steamdb.info/app/20510/">20510</a>
</td>
<td>BSD-like</td>
<td>S.T.A.L.K.E.R.: Call of Pripyat works, Clear Sky is in Beta, Shadow of Chernobyl not yet launches. Requires at least GCC 8.0 to compile.</td>
</tr>

<tr>
<td><a href="https://github.com/OpenApoc/OpenApoc">OpenApoc</a></td>
<td><a href="https://steamdb.info/app/7660/">7660</a></td>
<td>MIT</td>
<td>X-COM: Apocalypse</td>
</tr>

<tr>
<td><a href="https://gitlab.com/BlackPhrase/sugarbombengine">sugarbombengine</a></td>
<td>
  <a href="https://steamdb.info/app/22300/">22300</a>
  <a href="https://steamdb.info/app/22370/">22370</a>
  <a href="https://steamdb.info/app/22380/">22380</a>
  <a href="https://steamdb.info/app/22490/">22490</a>
</td>
<td>GPLv3</td>
<td>
<a href="https://www.moddb.com/games/f3bfg">Fallout 3 + NV</a>.
</td>
</tr>

<tr>
<td><a href="https://github.com/bvschaik/julius">Julius</a></td>
<td>
  <a href="https://steamdb.info/app/517790/">517790</a>
</td>
<td>AGPLv3</td>
<td>
Caesar III. <a href="https://github.com/dalerank/caesaria-game">CaesarIA</a> is also available, last updated in 2016.
</td>
</tr>

<tr>
<td><a href="http://1amstudios.com/projects/openc1/">OpenC1</a></td>
<td>
  <a href="https://steamdb.info/app/282010/">282010</a>
</td>
<td><a href="https://github.com/jeff-1amstudios/OpenC1/blob/master/license.txt">Custom</a></td>
<td>
Carmageddon 1, last update in Dec 2014 (working? finished?).
</td>
</tr>

<tr>
<td><a href="https://github.com/FGRE/steins-gate">FGRE</a></td>
<td>
  <a href="https://steamdb.info/app/412830/">412830</a>
</td>
<td>GPLv3</td>
<td>
Steins;Gate.
</td>
</tr>

<tr>
<td><a href="https://github.com/urxp/drally">dRally</a></td>
<td>
  <a href="https://steamdb.info/app/358270/">358270</a>
</td>
<td>MIT</td>
<td>
Death Really. <a href=https://github.com/enriquesomolinos/DreeRally>DreeRally</a> (Public Domain) also available (compiles on Linux?)
</td>
</tr>

<tr>
<td><a href="http://opentomb.github.io/">OpenTomb</a></td>
<td>
  <a href="https://steamdb.info/app/224960/">224960</a>
  <a href="https://steamdb.info/app/225300/">225300</a>
  <a href="https://steamdb.info/app/225320/">225320</a>
  <a href="https://steamdb.info/app/224980/">224980</a>
  <a href="https://steamdb.info/app/225000/">225000</a>
</td>
<td>GPLv3</td>
<td>Tomb Raider 1-5; seems close to being playable</td>
</tr>

<tr>
<td><a href="https://github.com/XProger/OpenLara">OpenLara</a></td>
<td>
  <a href="https://steamdb.info/app/224960/">224960</a>
</td>
<td>BSD 2-Clause</td>
<td>Tomb Raider 1; maybe others as well; if it uses code from OpenTomb</td>
</tr>

<tr>
<td><a href="https://github.com/lethal-guitar/RigelEngine">Rigel Engine</a></td>
<td>
  <a href="https://steamdb.info/app/240180/">240180</a>
</td>
<td>GPLv2</td>
<td>Duke Nukem II, delisted from Steam.</td>
</tr>

<tr>
<td><a href="https://github.com/cyxx/rawgl">cyxx/rawgl</a></td>
<td>
  <a href="https://steamdb.info/app/233550/">233550</a>
</td>
<td>None</td>
<td>Another World/Out of This World engine reimplementation</td>
</tr>

<tr>
<td><a href="https://github.com/nukeykt/NBlood">NBlood</a></td>
<td>
  <a href="https://steamdb.info/app/1010750/">1010750</a>
</td>
<td>???</td>
<td>
  <a href="https://github.com/dreamer/luxtorpeda/issues/20">#20</a>;
  Blood port based on EDuke32; Unknown license
</td>
</tr>

<tr>
<td><a href="https://github.com/dkodnik/homeworld">dkodnik/homeworld</a></td>
<td>
  <a href="https://steamdb.info/app/244160/">244160</a>
</td>
<td>Relic</td>
<td>
Homeworld (Classic); initial Linux SDL port based on old RDN code release
</td>
</tr>

<tr>
<td><a href="https://github.com/OpenSWE1R/openswe1r">OpenSWE1R</a></td>
<td>
  <a href="https://steamdb.info/app/808910/">808910</a>
</td>
<td>GPLv2</td>
<td>Star Wars Episode 1: Racer; reimplementation in progress</td>
</tr>

<tr>
<td><a href="">Raze</a></td>
<td>
  <a href="https://steamdb.info/app/359850/" >359850</a>
<a href="https://steamdb.info/app/225140/" >225140</a>
<a href="https://steamdb.info/app/1010750/" >1010750</a>
<a href="https://steamdb.info/app/238070/" >238070</a>
<a href="https://steamdb.info/app/225160/" >225160</a>
<a href="https://steamdb.info/app/562860/" >562860</a>
<a href="https://steamdb.info/app/565550/" >565550</a>
</td>
<td>GPL2</td>
<td><a href='https://github.com/dreamer/luxtorpeda/issues/48'>#48</a>;
Fork of eDuke32 by people behind GZDoom, combining many Build engine games</td>
</tr>

<tr>
<td><a href="https://github.com/MaKiPL/OpenVIII-monogame">OpenVIII</a></td>
<td>
  <a href="https://steamdb.info/app/39150/">639150</a>
</td>
<td>MIT</td>
<td><a href="https://github.com/dreamer/luxtorpeda/issues/40">#40</a>; Final Fantasy VIII.</td>
</tr>

<tr>
<td><a href="https://github.com/jtrfp/terminal-recall">terminal-recall</a></td>
<td>
  <a href="https://steamdb.info/app/358370/">358370</a>
</td>
<td>Apache 2.0</td>
<td><a href="https://github.com/dreamer/luxtorpeda/issues/25">#25</a>; Terminal Velocity (available on Steam) and Fury3 (not available on Steam). </td>
</tr>

<tr>
<td><a href="https://gitlab.com/users/m210/projects">BuildGDX</a></td>
<td>
  <a href="https://steamdb.info/app/225140/">225140</a>
  <a href="https://steamdb.info/app/225160/">225160</a>
  <a href="https://steamdb.info/app/238070/">238070</a>
  <a href="https://steamdb.info/app/299030/">299030</a>
  <a href="https://steamdb.info/app/359850/">359850</a>
  <a href="https://steamdb.info/app/434050/">434050</a>
  <a href="https://steamdb.info/app/565550/">565550</a>
  <a href="https://steamdb.info/app/580940/">580940</a>
  <a href="https://steamdb.info/app/1010750/">1010750</a>
  <a href="https://steamdb.info/app/1260020/">1260020</a>
  <a href="https://steamdb.info/app/1655410/">1655410</a>
  <a href="https://steamdb.info/app/1655430/">1655430</a>
</td>
<td>???</td>
<td><a href="https://github.com/dreamer/luxtorpeda/issues/75">#75</a>; Blood, Duke Nukem 3D, Shadow Warrior, Powerslave/Exhumed, Redneck Rampage, Redneck Rampage Rides Again, Witchaven, Witchaven II, TekWar, Legend of the Seven Paladins. <a href="https://m210.duke4.net/">Homepage</a>.</td>
</tr>


<!--
<tr>
<td><a href="">Name of the project</a></td>
<td>
  <a href="https://steamdb.info/app/666/">666</a>
</td>
<td>License</td>
<td>Comments</td>
</tr>
-->

</tbody>
</table>

## Closed Source

Lists of installers for closed source ports:

* https://www.liflg.org/
* https://icculus.org/~ravage/
* http://zerowing.idsoftware.com/

<table>
<thead>
<tr><th>Game</th><th>App IDs</th><th>Comments, links, etc…</th></tr>
</thead>
<tbody>

<tr>
<td>Unreal Gold</td>
<td><a href="https://steamdb.info/app/13250/">13250</a></td>
<td>
<a href="https://icculus.org/~ravage/unreal/unrealgold/">[icculus]</a>
</td>
</tr>

<tr>
<td>Unreal Tournament</td>
<td><a href="https://steamdb.info/app/13240/">13240</a></td>
<td>
<a href="https://www.liflg.org/?catid=6&gameid=51">[liflg]</a>
</td>
</tr>

<tr>
<td>Unreal Tournament 2004</td>
<td><a href="https://steamdb.info/app/13230/">13230</a></td>
<td>
<a href="https://www.liflg.org/?catid=6&gameid=17">[liflg]</a>
</td>
</tr>

</tbody>
</table>

## Games not published on Steam

- [Heavy Metal: F.A.K.K. 2](https://github.com/Sporesirius/fakk2)
- [Jazz Jackrabbit 2](https://github.com/deathkiller/jazz2)
- [Prince of Persia](https://github.com/NagyD/SDLPoP)
- [The Elder Scrolls: Arena](https://github.com/afritz1/OpenTESArena/)
- [The Elder Scrolls II: Daggerfall](https://github.com/Interkarma/daggerfall-unity)

- [Bioware's Infinity Engine games](https://github.com/gemrb/gemrb)
- [Early Westwood games](https://github.com/TheAssemblyArmada/Vanilla-Conquer) - Might get support for the C&C Remastered Collection (available on Steam) in the future.
- [EA Pacific 3D RTS games](https://github.com/OpenSAGE/OpenSAGE)

## Adobe Air

Some Steam games based on Adobe AIR https://pcgamingwiki.com/wiki/Engine:Adobe_AIR

<table>
<thead>
<tr><th>Game</th><th>App IDs</th><th>Comments, links, etc…</th></tr>
</thead>
<tbody>

<tr>
<td>Bardbarian
</td>
<td><a href="https://steamdb.info/app/269490/">269490</a></td>
<td>
Runs terribly slow on Proton.
</td>
</tr>

</tbody>
</table>

## Adobe Flash

Some Steam games are made with Flash, and are bundled with a Flash Player. Adobe still has [Adobe Flash Player Projector (64-bit)](https://fpdownload.macromedia.com/pub/flashplayer/updaters/32/flash_player_sa_linux.x86_64.tar.gz) available, so it might be used. A FOSS re-implementation <a href="https://github.com/ruffle-rs/ruffle">like Ruffle</a> could also be used. TODO: list the Steam AppIds of games that could be run this way. https://pcgamingwiki.com/wiki/Engine:Flash

<table>
<thead>
<tr><th>Game</th><th>App IDs</th><th>Comments, links, etc…</th></tr>
</thead>
<tbody>

<tr>
<td>Samorost 2
</td>
<td><a href="https://steamdb.info/app/40721/">40721</a></td>
<td>
</td>
</tr>

</tbody>
</table>

## Java

Some Steam games are made with Java, and are bundled with Java. TODO: list the AppIds of games that could be run this way. https://pcgamingwiki.com/wiki/Engine:LWJGL https://pcgamingwiki.com/wiki/Engine:LibGDX

<table>
<thead>
<tr><th>Game</th><th>App IDs</th><th>Comments, links, etc…</th></tr>
</thead>
<tbody>

<tr>
<td>Slipstream
</td>
<td><a href="https://steamdb.info/app/732810/">732810</a></td>
<td>
</td>
</tr>

</tbody>
</table>

# Other

List other suggestions here.

* Some Unity Games, especially Unity 4 when in comes to Windows, most notably [My Summer Car](https://steamcommunity.com/app/516750/discussions/2/154644705028276893/) and [Jalopy](https://steamcommunity.com/app/446020/discussions/0/135510669593970925/). More info on this [GamingOnLinux](https://www.gamingonlinux.com/wiki/Unity_Games_Working_On_Linux_(User_Ported)) and [PCGW](https://pcgamingwiki.com/wiki/Engine:Unity#Manually_port_the_game_to_other_platform_or_architecture). More technical description of this, along with results and versions for some 50 games on [Windows Unity-Games on Linux](https://seegras.discordia.ch/Blog/windows-unity-games-on-linux/) and also on [Engine:Unity/Porting](https://www.pcgamingwiki.com/wiki/Engine:Unity/Porting)
64-bit executables could potentially be used even for 32-bit games, as long as OpenGL and/or Vulkan (or OpenGL ES?) are supported. "Porting" from Mac depots could be option too. https://www.pcgamingwiki.com/wiki/Engine:Unity 

* More Ren'Py games (other than DDLC) with missing Linux build on Steam: https://pcgamingwiki.com/wiki/Engine:Ren%27Py

* Some more candidates can be found by scouring through this list: https://steam.fandom.com/wiki/List_of_DRM-free_games and https://pcgamingwiki.com/wiki/The_Big_List_of_DRM-Free_Games_on_Steam

* Steam games missing Linux ports with data from those other sources? https://www.gamingonlinux.com/wiki/Steam_Games_Missing_Linux_Ports

* Other emulators for games that are bundling ROMs? E.g. https://steamdb.info/app/34270/depots/ (has Linux version)