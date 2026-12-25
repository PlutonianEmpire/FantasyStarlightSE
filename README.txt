FANTASY STARLIGHT, version 16 (SpaceEngine add-on)

The type of star sets the sky color: violet under red dwarfs, lavender under
orange stars. A low star keeps its normal red glow. Under Sun-like stars, Earth's
sky gets an ozone layer, so twilight turns blue instead of yellow.
This is a mod of its own. It is not part of TPE+RMR.

NEEDS
Improved Atmospheric Rendering by donatelo200 (Steam Workshop item 3754627390).
Without it, planets will not draw correctly.

OPTIONAL
3D Water by Lujo0707 and donatelo200, TPE+RMR, Human Eye Auto Exposure.

INSTALL BY HAND
1. Install Improved Atmospheric Rendering first, and let Steam finish the
   download. The file with the newest date is used, so this mod's files must be
   newer than that download (see CONFLICTS).
2. Copy the fantasy_starlight folder into SpaceEngine's addons folder, so that
   you get addons\fantasy_starlight\shaders\atmo_common.glh
3. Close the game. Delete the shader cache: the "shaders" folder inside
   %LOCALAPPDATA%\Cosmographic\SpaceEngine
   Delete it only there, never in an addons folder.
4. Start the game.

CHECK THAT IT WORKS
Go to a planet with an Earth-like atmosphere and clouds around an M5 star.
- Violet sky, muted mauve clouds: both files are in use.
- Violet sky, tan or orange clouds: another mod's planet.glsl is in use.
- Normal sky: another mod's atmo_common.glh is in use, or the shader cache is
  old.

CONFLICTS
This mod holds only two files: atmo_common.glh (sky, haze) and planet.glsl
(clouds). It conflicts only with mods that hold a file of the same name.
SpaceEngine's manual says that among add-ons the file with the newest date is
used. It does not say how Steam Workshop items are ordered.
If the check above shows another mod's file in use: open this mod's file in
Notepad, save it so that it gets today's date, then delete the shader cache.
- Improved Atmospheric Rendering: has both files. This mod's must be the ones
  in use. They are the same files with the fantasy colors added.
- TPE+RMR: has planet.glsl. This mod's copy keeps TPE+RMR's gas giant limb
  darkening. If TPE+RMR's copy is used instead, only the cloud tint is lost.
- 3D Water: no shared files with this mod. But 3D Water and Improved
  Atmospheric Rendering may both hold a file named ringshine.glh, and the one
  from 3D Water can be a nearly empty stand-in. If planets with rings do not
  draw correctly, the stand-in is in use. That happens without this mod too.
  Give the one from Improved Atmospheric Rendering the newest date.
- Any other mod that changes atmo_common.glh or planet.glsl: use one or the
  other.
Any mix of this mod's two files with the originals still works, so losing one
file only costs its colors.

IF DONATELO'S MOD GETS UPDATED
Both files here are based on the Workshop version of November 1, 2026. If
planets stop drawing correctly after an update, delete planet.glsl from this mod. The sky
colors should keep working and the clouds go back to normal.

REMOVE
Delete the fantasy_starlight folder (or unsubscribe), delete the shader cache
as in step 3, and restart. Nothing else was changed.

OTHER ATMOSPHERES
The Earth model with default Hue gets the full fantasy colors.
The further a planet's own daylight color is from Earth's, the weaker they get,
down to half at the opposite color. The rest is the planet's normal color under
its star. Moving Hue in the planet editor counts too.
Saturation in the planet editor works on the finished sky: 0 is gray, 1 is
normal, and more is stronger, up to the purest color the sky can have. Clouds
and the sky's light on the ground follow it. Clouds follow both sliders softly,
because FS_CLOUD_SATURATION mutes them.

SETTINGS (first lines of shaders\atmo_common.glh)
All but FS_OZONE act on planets with air around stars hotter or cooler than the
Sun.
FS_BRIGHTNESS  sky and haze brightness: 2 = twice as bright, 0.5 = half.
               Auto exposure (Dn and so on) evens most of this out.
               Best seen: M or K star, exposure fixed.
FS_STRENGTH    0 = no fantasy colors or clouds, 0.5 = halfway, 1 = full.
               FS_OZONE has its own switch.
               Best seen: M5 star, Earth model, daytime sky.
FS_SUNSET      1 = normal red sunset glow, 0 = fantasy color there too.
               Best seen: K or M star just above the horizon.
FS_TWILIGHT    0 = natural dusk, right for Dn, Dv, Dexposure and Dreset.
               Raise it toward 1 only if you use the default HDR mode.
               Best seen: star a few degrees below the horizon.
FS_FAR         fantasy strength on the skies least like Earth's: 0.5 = half,
               1 = full on every planet, 0 = none. No effect on the Earth model
               with default Hue.
               Best seen: M5 star, Earth model, Hue moved to 0.5.
FS_CLOUDS      cloud tint: 0 = normal clouds, and the next two settings do
               nothing; 1 = full fantasy color.
               Best seen: M5 star, thick clouds, from orbit by day.
FS_CLOUD_HUE   daytime cloud color: 0 = rose, 1 = violet (as seen at M5),
               0.5 = halfway. Subtle while FS_CLOUD_SATURATION is low; set that
               to 1 to compare. Same place as FS_CLOUDS.
FS_CLOUD_SATURATION  daytime cloud saturation: 1 = vivid, 0.375 = default,
               0 = gray. Stars cooler than M5.7 are muted a little more. The
               clear sky is not affected. Same place as FS_CLOUDS.
FS_OZONE       ozone in the normal sky: 1 = like the real Earth, 0 = the game's
               normal sky, 2 = twice the effect. Only on planets whose sky color
               is close to Earth's. The fantasy colors are not affected. With
               FS_STRENGTH 0 it works under every star.
               Best seen: Sun-like star about 5 degrees below the horizon.
To get the game's normal sky back completely, set FS_STRENGTH and FS_OZONE to 0.
Save the file, then in the game enter edit mode and press Ctrl+F5.
If a change does not show, close the game completely and start it again.

LAG WHEN PLANETS LOAD
The game compiles shaders the first time a planet needs them. If you have the
shader binary cache turned off, that happens again after every start. Turn it
back on when you are done changing settings.

KNOWN LIMITS
- The blue twilight was seen in the game on one Earth-like planet. A yellow band stays low on the horizon
  while the star is still up. More than 10 degrees below the horizon the color
  is less exact.
- The blend for other atmosphere models was tuned outside the game, with made-up
  models.
- Star types measured in the game: B5, Sun, K5.6, M0.3, M5.7, M9, L5.2.
  Other types are interpolated or estimated.
- Applies to every planet with air, not only Earth-like ones.

CREDITS
Both files are based on Improved Atmospheric Rendering by Donatelo200, with
work by JustNoetic, and on SpaceEngine's own shaders.
Atmosphere model and ozone data: Eric Bruneton. See LICENSE-Bruneton.txt.
