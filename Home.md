Welcome to the ps3_vsh_menu wiki!
<pre>
author (first proof of concept), contributor : 3141card
contributor: masterzorag

source build ps3_vsh_menu.sprx only, no installer
we are not envolved into packaging or redistribuite binary, as "you have to build it your own".
we are interested in add _new_ stuff.
we are testing and implementing exported vsh_exports, leading minimal added code.

features
---------

multi view:
 switch view entering selection
 custom background color setup per view

custom font:
 use font from included font.png, or
 use your defined one in x-bitmap C header form, or
 use sys_font from flash;
 last two have shadows and fades between two customizable colours.

classic _retro_ demo effect:
 starfield, animate playground
 sinusscroller

dump data:
 hexdump first 32 pad button
 read system memory usage
 read temperatures updating data every 3.5 sec

extras/next additions:
 browse hdd0/GAMES folder,
 parse PARAM.SFO for TITLE,
 send wm_requests
</pre>