Elite for the Cambridge Z88
===========================

The ZX Spectrum Elite (Torus / Firebird, 1985) running its own Z80 code on an
expanded Z88, with a Z88 front end: 3D view, scanner and charts in a 256 x 64
map, instruments and all text in OZ windows, keyboard read
directly in flight, and the game's own sound on the Z88 speaker.

Card: elite.epr, 128K (works in OZvm and KLive). Needs an expanded Z88 with
48K of free RAM (three free 16K banks), OZ 3.0 or later (tested on OZ 3.0,
4.7 and 5). The application is "Elite" in the Index (#E). On a non-expanded
Z88 it says so and returns to the Index.
RAM application (no card needed): copy elite.app with elite.ap0-elite.ap3 into one
directory on the Z88 (OZ 4.6 or later, or the Installer popdown), mark elite.app in
the Filer and press INDEX; on OZ 5 elite-oz5.app alone does the same (compressed).
Installed, Elite takes 64K of RAM for itself and still copies the game into three
more banks to run (112K in all; the card version needs only the 48K).  It finds its
game banks wherever the install put them.
Start-up: the Spectrum's loading picture, still in the game image (the Spectrum's
screen memory), scrolls up the map and off the top before the title, about six
seconds; the Torus and Firebird logos are left out (src/app.asm, intro).

Faces: which faces of a ship can be seen is worked out the BBC Micro's way (the
ship's position turned into the ship's own frame once, then one dot product a
face), in place of the Spectrum's routine (src/faces.asm, at BCD4).  About 40%
less time for that step, about 10% more frames with a big ship in view.  It
agrees with the original on 99.6% of faces in tests; the rest are within a few
percent of edge-on, where exact maths sides with the new routine more often.

Stardust (the ] key in flight): 8 specks (the default), or 16 as on the Spectrum.  The dust is about 15% of a flight frame on a real Z88; 8 specks make empty
space noticeably smoother (about a quarter more frames there), less in combat.

Docking (the = key in flight: normal, strict, BBC; BBC by default).  Strict
adds the BBC Micro's cone check to the Spectrum's docking rules.  The Spectrum docks you anywhere on the
station's face once its slot faces you; strict docking also needs the station
within about 21 degrees of straight ahead, or you bounce off and take damage, as
the Spectrum does for a bad angle (src/dock.asm).  BBC adds the BBC's roll
check as well: the slot within 33.6 degrees of level (the Spectrum's vectors are
127 long, so |roofv_x_hi| at least 106; the BBC's 80 of 96).  At a real Z88's
frame rate matching the slot's spin is hard; on a fast emulator it plays like
the BBC.
Sound: the Spectrum's own sound code (the launch, laser, hits, explosions, the
missile-lock and freeze-menu beeps), running where the Spectrum has it; each OUT to
the beeper is patched into a call that sets the Z88's speaker bit (src/snd.asm).
The chart code that used to sit there moved into the Spectrum's dashboard-drawing
code, which the Z88 doesn't use.  Pitch is a little lower than the Spectrum's
(3.28 MHz against 3.5 MHz, plus the calls) apart from the two ROM beeps, which are
timed to match.
The expanded check and the map routine (opengraphics, in src/glue.asm) are
Gunther Strube's, from Cosmic Payback, kept as he wrote them.

Keys (the Spectrum's; LEFT SHIFT = CAPS SHIFT, RIGHT SHIFT = SYMBOL SHIFT)
  Flight      S/X climb/dive, N/M roll, SPACE faster, RIGHT SHIFT slower
              1-4 front/rear/left/right view (docked: 1 launches)
  Weapons     A or 0 laser, T target missile, F fire it, U unarm,
              E ECM, W energy bomb, Q escape pod, C docking computer
              TAB forces an encounter (added for this version)
  Options     the OZ MENU's Options topic sets the docking rules (BBC, the
              default; strict; the Spectrum's), the stars (8, the default;
              16 as on the Spectrum) and the frame cap (off, the default; 6,
              8 or 12.5 frames a second).  In flight - (minus), = and ] step
              the same settings.  Nothing is shown on the game screen.
              A stock Z88 plays at the Spectrum's pace (near the station
              both turn it in 11 seconds); on a fast emulator a cap of 6-8
              comes closest to that in busy scenes.  The cap keeps combat at
              an even speed on a fast emulator (OZvm at x5) while each frame
              is drawn cleanly - added for this version
  Condition   in flight, the box under the compass: G nothing about,
              A other ships about, R danger (hostile ship, or 2 energy
              banks empty) - added for this version
  Jumps       H hyperspace to the chart's selected system,
              G+H galactic hyperdrive
  Screens     I galactic chart, O short-range chart, P data on system,
              K market prices, L status, ENTER inventory
              docked: 2 buy, 3 sell, 4 equip
  Charts      N/M/S/X cursor, B home, D nearest system, R find by name;
              short-range chart: numbered systems, names listed on the left
              (under the cursor highlighted, * = within jump range)
  Freeze      LEFT SHIFT, then SPACE continue, 1 new game,
              S sound on, Q sound off (B D R Y K: control options)
  Commanders  docked, RIGHT SHIFT: 1 load, 2 save (<name>.elt), 3 back
  Leaving     INDEX suspends; ESC does not quit (KILL from the Index)

The same text is in the application's MENU/HELP.

Building: ./build.sh (mpm 2.2+, z88card 2.1+, Python 3, and the elite-skoolkit
elite.skool; paths at the top of build.sh).


Playing on real hardware:

Ive tested this against a wide range of ROMs and it should work on Oz3, Oz4, Oz4.7, Oz5 - pretty much everything :D

you needed an 'expanded machine' ie, 128k in slot one, or slot 0

Use easy link2 to transfer files to the z88. Or the terminal of your choice. 

https://gitlab.com/b4works/eazylink2  
or https://sourceforge.net/projects/z88/files/EazyLink%20Desktop%20Client/Eazylink2_1.0.4-Windows10x64.exe/download

Transfer Elite.app, Elite.ap0, Elite.ap1, Elite.ap2,Elite.ap3,  


Once you have the files on your computer...

On Oz 3-4.0: You need ram installer. https://worldofspectrum.org/z88forever/basic-basinstaller.html

You that to install the game.

On Oz 4.5 onwards - in filer, select the elite.app, press enter to select it. The press escape - you will get a choice to install the game. Say yes!

Then elite will appear in the software index and you can play the game.


