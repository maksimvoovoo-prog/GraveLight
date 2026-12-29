# Gravelight

**Realistic light, water, weather and wind for Minecraft, without a shader pack.**

Gravelight is a client-side NeoForge mod for Minecraft 1.21.1. It adds a custom lighting and atmosphere renderer on top of the normal game: soft sun shadows, real light shafts through windows and trees, sun-lit fog, water that looks right from every angle, storm skies, wet ground and wind in the foliage. It has a grim, desaturated look by default, and every effect can be tuned or switched off.
---

## Features

### Light and shadows
- **Soft sun and moon shadows.** Edges get wider the further they are from the object casting them, like a real penumbra. Surfaces turning away from the sun fade into shade smoothly. Shade is slightly cooler than sunlight.
- **Light shafts.** Real 3D sunbeams through windows, doors and gaps between leaves. Open air carries a faint patchy mist, covered air is dusty, so the beams show up where the light gets in.
- **Light through leaves** turns green-gold, and leaf shadows on the ground flicker in the wind.
- **Sun-lit fog.** Fog glows warm towards the sun, and the sky has a wide halo around it.
- **God rays**, **contact shadows** (ambient occlusion), **firelight bloom** and a color grade.

### Water
- Animated waves, refraction, screen-space reflections, depth murk and shore scum.
- Looks the same from the top, from the side, on waterfalls and at long distance.
- **Under water, looking up:** the surface above you is a window to the sky inside a mirror of the underwater world (Snell's window).

### Weather
- **Storm sky.** The sky turns into a fast, slate-grey cloud deck in rain and darker in thunder.
- **Wet ground.** Surfaces darken in the rain and dry slowly afterwards. Puddles form and mirror the sky, and raindrops make ripples on puddles and water.
- Thicker air and rougher water in storms. The rain particles themselves are vanilla.

### Wind
- Grass, flowers, vines and leaves sway and flicker. A light breeze on clear days, hard gusts in rain and thunder.

---

## Requirements

- Minecraft **1.21.1**
- **NeoForge** 21.1.x
- Client side only. It does nothing on a server and is not needed there.

Gravelight switches itself off when an Iris shader pack is active.

## Install

1. Download the jar from curseforge page(may sill be uploading no link rn sadly)
2. Put it in your instance's `mods` folder.
3. Start the game.

## Controls

| Key | Action |
| --- | --- |
| `F8` | Turn Gravelight on or off |
| `F9` | Load the next preset (replaces your color settings, so use "Save my look" first) |
| `F10` | Open the settings screen with live preview (also under Mods > Gravelight > Config) |

The settings screen has pages for General, Air, Sun, Water, Weather, Color, Tints and Debug. The General page has **Low, Medium and High** profiles. The Debug page shows whether each hook is working and has views for water, shadows, rays, block data and light shafts.

## Performance

Every effect costs GPU time. Shadows, water and light shafts cost the most. If your frame rate drops:

- Use the **Low** profile on the General page.
- Lower the shadow reach or turn off Window light shafts on the Sun page.
- Turn off Wet ground and puddles on the Weather page.

Compare with `F3` open and `F8` on and off on your own PC.

## Building from source

**Windows 10/11**

1. Clone or unzip the repository into a short path such as `C:\mods\gravelight`.
2. Double-click `build.bat`. Java 21 and Gradle are downloaded once into `.tools`.
3. The jar appears in `build\libs`.

**Other systems:** use Java 21 and run the Gradle build (`gradle build`) with the included `build.gradle`.

## Known limits

- **Wind is a screen-space effect.** Foliage textures slide along the wind and flicker, but the block models do not bend. This lets it work without touching the terrain renderer. Real vertex sway needs a hook into the terrain shader of one specific renderer (vanilla, Sodium or Embeddium).
- Block shadows and light shafts use a 128 x 64 x 128 area of blocks around you.
- Blocks lower than half a block (snow layers, carpets) cast no shadow. Stairs and slabs cast a lighter block-shaped shadow.
- Reflections only show things that are on screen.
- Rain streaks are vanilla, so they do not follow the wind.

## Changelog

### 1.3.0 - Light scattering
- Soft sun shadows with growing penumbrae and a smooth fade on surfaces facing away from the sun (new Shadow softness setting).
- Edge-aware blur on the shadow and light shaft maps for smooth gradients.
- Sun-lit fog and a wider sky halo around the sun.
- Light shafts follow the ground mist, change smoothly between open and covered air, and are tinted by leaves.
- Cooler tint in shade.

### 1.2.1
- Snow layers, carpets and other thin blocks no longer cast shadows, which fixes dark ground in snowy biomes.
- Removed the rain streak overlay. Rain is vanilla again.

### 1.2.0
- Water detected from block data, so it looks right from the side and from below.
- Storm sky in rain and thunder.
- Window light shafts.
- Wet ground, puddles and rain ripples.
- Wind sway for foliage, scaled by the weather.

## License

MIT. See [LICENSE](LICENSE).
