# What was tested

All on a Mac (macOS, OpenGL), in a copy of the game made for it, with Kopernicus release-251, ModularFlightIntegrator
1.2.10.0, KSPTextureLoader 1.0.36, Scatterer, EVE and the other mods of this workspace. Nothing on Windows or Linux yet.

## The worlds

* Every world's radius, gravity, spin and orbit, read back from the game (AI Bridge's `bodies`) against the configs.
* At time nought the Sun stood overhead within 0.1 degree of where it truly was at noon on 1 January 2000.
* A new game made on 18 October 2026 at 09:52 UTC began at that date and time. Read from the game that evening, seen from
  Earth: the Moon 91.5 degrees east of the Sun (the real sky, worked out from Meeus: 91.8; 158.5 the other way before
  each moon was given its real period), Saturn 164.6 (at opposition on 4 October), Neptune 156.9 (26 September), Uranus
  140.4 west (opposition on 25 November), Venus 11.2 (inferior conjunction about 24 October), Mercury 24.0, the Sun's
  declination -9.7.
* The terrain's heights at known places, read back from the game: Tibet 4,985 m, Orlando 33 m, the Mariana Trench
  -10,180 m, the Apollo 11 site -1,878 m (LOLA: about -1,880), Olympus Mons near 20 km, Hellas -6 km; places mirrored
  east to west came out wrong, as they should.
* The space centre's ground at LC-39A: 4.8 m; the pad and both ends of the runway read from the game (the runway lies on
  heading 84.4, turned six degrees by the move from Kerbin).
* Making History's sites, read from the game after the move and each photographed with a rocket on it: every pad and
  building stands on the ground (Baikonur 103 m, Kourou 10 m, Woomera 150 m, Plesetsk 103 m, Mahia on its flat at 32 m,
  Vandenberg on its terrace at 15 m), the spawn points where the pads are, Yubileyniy's runway level for 2 km and lying
  064/244; the five dishes on the ground at their stations; the sites and stations shown by their real names; Kerbin's
  landmarks gone from Earth.

## The biomes

Read back at known places: LC-39A Shores, the Sahara and central Australia Deserts, the Himalaya Mountains, the Mariana
Trench Trenches, the Amazon Rainforests, Greenland Ice Sheets, Kansas Grasslands; the Apollo 11 site Mare
Tranquillitatis, Apollo 15's Mare Imbrium, the far side's South Pole-Aitken Basin; Olympus Mons and Hellas Planitia.

## The far pictures

Every world looked at in the map view and the tracking station, from the sunward side. Found and mended on the way:
every compressed texture black on the Mac (KSPTextureLoader; see How it works), Jupiter's green edge (Jool's own
material pieces), Venus purple (EVE's and Scatterer's stock Eve), Titan blue (Scatterer's stock sea and sky for
Laythe), EVE's stock layers never taken off (a patch that matched nothing).

On 19 October, the sun over Namibia's coast: from 9,000 km the sun glints on the Atlantic between Brazil and Africa, and
with the glint put on the coast it lights the sea and stops at the shore; looking straight down on Angola it does not
show (land). Then the veil over the land from 30 to 150 km up, over Botswana by day, things switched off in the game one
at a time and together: Scatterer's sky sphere, its far air, its scattering on the ground and its sky node, the game's
air glow, the terrain's distance fog, Natural Weather's clouds and the rest of its weather, Natural Light's veil and its
other parts, Natural Ocean, EVE's shadows. The terrain's own fade (Kerbin's template's) turned the land toward Kerbin's
blue-lilac sky ramp from below 30 km and kept it drawn at 150 km; that is mended, and the rest of the veil stays with all
of those off. The skies from the ground at Huygens' site on Titan and Venera 13's on Venus: see [Limits](Limits).
Earth's lights at night, with the clock put on to midnight over Europe: from 9,000, 2,000 and 400 km, Britain, the Benelux
and the Ruhr, Paris, the Po valley and Italy's length, Iberia, each where it is, none on the sea; at Europe's dawn the lights
on the night side only, up to the line of dawn. From 100 km over Paris, none (the terrain's, see Limits). On the way: EVE
refused a flat map, then a cube not named to it, then DDS faces (it read nothing from them), and its material's copy of the
planet's picture was empty as the scene started, which it reads as all sea.
Then Titan's sky set again: from the ground at Huygens' site, with the sun 30 degrees up, the sky orange all over (green
away from the sun before); from 3,000 km a red-orange ball (olive-brown before).

On 20 October (the copy, with every mod of the workspace's refreshed): **Earth's veil from afar.** From 15,000 km the whole
planet lay under a lilac-white haze, its seas a pale blue and Australia lilac. Not TUFX's post-processing (switched off: the
same), not the far picture's own rim (its blend at 0 on every material drawing it: the same), not EVE's city lights nor
Scatterer's eclipse pass (each taken off the far picture: the same). With Scatterer taken out of the game for one start the
haze went with it: the Blue Marble's dark seas and red Australia. (Switching Scatterer's objects off from the probe had
changed nothing because Scatterer switches them on again each frame: the earlier search, which found the veil "with
everything off", had met the same.) Its scattering exposure set to fall to a third from 60 to 300 km: from 15,000 km over
Australia and over Africa, deep blue seas, a tan Sahara and a green Congo under a thin haze, the sun's glint in the Gulf of
Guinea. Slanting views over Botswana from 50 and 150 km by day are as hazed as before; starting the fall at 25 km left them
so and put a magenta band on the horizon. **Natural Weather's real worlds:** at Venera 13's site, "overcast, altostratus
from 48,000 to 70,000 m", calm, 455 °C; on Titan and Mars, clear at the moments looked at. **Venus's sky** from the ground
with the sun 20 and 25 degrees up: yellow-ochre, golden toward the sun (an even grey before); with the blue taken out three
times as strongly, Venus from 15,000 km was a dull mustard, and halfway, the setting kept, a pale beige-cream.

## Flight

* **Re-entry from low Earth orbit** with a stock capsule (Mk1-3 pod, 2.5 m heat shield, Mk16-XL parachute), from an orbit
  of 200 by 40 km: into the air at 7,396 m/s, a peak of 12.3 g, parachutes out at 20.7 km, splashed down in the South
  Atlantic at 9.7 m/s; nothing lost to heat.
* **A launch from LC-39A** with the stock Kerbal X on AI Bridge's ascent program: it flew its stages as planned and,
  on its last stage, reached 5.7 km/s (orbital, Earth's own turn included) 140 km up, about three quarters of the 7.8
  km/s an orbit takes there: a rocket made for Kerbin falls short, as it should.

## Saves made without it

A save made in the stock game, with 7 craft, loaded with Real Worlds: the warning came up and a copy of the save as it
was was kept beside it. Without the copy, the first load lost the craft that now lay inside a world (the save shrank
from 321 KB to 261 KB). Found on the way: AI Bridge's `load_save` added a newly installed mod's scenarios without writing
the save before the game started, as the game's own menu does, so they were lost; it now does as the menu does.
