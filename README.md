# Jodi's Sky - Weather Overhaul 5.1

**Day, night, weather and a city that is still out there, for Jodi's Office, the Abandoned Hangar, Testing Grounds and the Fast Food Restaurant in *The Killing Antidote*. Rain, snow, wind, storms and sky moods. All set from AltUI.**

> **Which version do I need?**
> - **Jodi's Sky 5.1 (this one) = the weather only.** For the water on Jodi (wet skin, beads, drips, wet hair and clothes), add **[Jodi's Skin](https://github.com/BenenG47/JodisSkin)** - a separate mod that works with it or on its own.
> - **Jodi's Sky 4.2 - ALL IN ONE** (weather + water on Jodi, no Jodi's Skin needed) stays available as an optional download. **Don't combine 4.2 with Jodi's Skin.**

A grey storm rolling over the towers, rain slanting past the windows in the gusts, thunder a few seconds after the flash. Or a quiet night under a red moon, the room lit only by her lamps, the street muffled far below. Or snow drifting past her windows all night, settling on the roofs below. With Jodi's Skin, she gets soaked in the rain: rain beading on her skin, dripping from her chin and fingertips, her hair darkening as it soaks.

![Jodi curled up by her office window with a hot drink, snow falling over the city at night](images/v5_1_thumbnail.png)

---

## What's new in 5.1

- **A fourth map: the Fast Food Restaurant.** Rain, storms, night, wind and fog over the whole map, also on and under the elevated highways.
- **The green hazard fog stays**, day and night, under our weather. A slider can fade its look; **its damage stays the same.**
- **At night the fog lies low**, so you can see the moon and the skyline.
- **One settings tab per map:** Abandoned Hangar, Testing Grounds and Fast Food each get their own night brightness, moonlight, fog and lightning. 100 % looks like 5.0.
- **Snow, on all four maps.** Tick **Snow instead of rain** (Sky & weather > Rain & storm). Rain strength picks Light, Normal or Heavy snow. With Random weather on, its rain comes down as snow, and heavy snow brings a blizzard now and then: strong wind and thick haze for a few minutes, then calm again.
- **Snow settles.** On the ground of the Abandoned Hangar, Testing Grounds and the Fast Food Restaurant, it builds up over a few minutes of heavy snow, glitters, ripples in the wind and stays out from under roofs. In Jodi's Office it covers the roofs you see from her windows. It melts away after the snow stops. Footsteps crunch in it.
- **Flakes on Jodi's hair.** They gather while she's out in the snow and melt off after a minute or two, faster once she's under a roof. Snow never makes her wet.
- **Snow settings:** Rain outside > **Snow** (amount, flake size, haze, snow on the ground and its thickness, snow on Jodi's hair); Wind > **Snow wind**.

<details>
<summary>What was new in 5.0, 4.2, 4.1 and 4.0</summary>

**5.0:**

- **One job each: Jodi's Sky is the weather, [Jodi's Skin](https://github.com/BenenG47/JodisSkin) is the water on Jodi.** The water moved to its own mod, which can also make her wet without any rain, on any map. Together they work exactly like 4.2 did.
- **Lighter:** Jodi's Sky alone carries no water code or textures at all.
- **The two talk to each other:** Jodi's Sky tells Jodi's Skin about the rain on her and the wind, so she gets wet in the rain and the drips sway in the gusts, as before.
- **Your 4.2 settings come along:** 5.0 keeps your weather settings, and the first time Jodi's Skin starts next to it, your 4.2 water settings move over to Jodi's Skin (once).
- **Alone, she stays dry** but still catches a cold after a long soak, and the splashes still bounce off her (Jodi tab, *Splashes on Jodi*).
- The first tab starts with a line telling you whether the water is drawn by Jodi's Skin, or that you can install it.

**4.2:** much lighter on your PC (only what you switch on is loaded); drips only up close; rain washes blood & dirt off her skin; wet clothes that move; hair drips remembered per hairstyle; puddles dry slowly after the rain; fixes (see-through stockings, photo mode's depth of field, AltUI's *Clothes follow the body shape*, oil and the shower); new defaults. *Screen drops* gone for now.

**4.1:** a third map, Testing Grounds; wind you can see and hear, with a new "Wind" tab; Jodi reacts to what you can actually hear; quick wheel actions **Night on / off**, **Rain on / off**, **Fog on / off**; *Jodi's Office* first.

**4.0:** a second map, the Abandoned Hangar, with real 3D rain you can walk through; the same rain in Jodi's Office; random weather; sky moods (Blood moon, Freezing blue, Cold grey day); water on Jodi (now Jodi's Skin); she can catch a cold; the "Jodi" tab (reactions, sneezing, flashlight while aiming); tabs and folding sections.

</details>

![Jodi in the storm under a red moon, rain slanting past her](images/v4_banner.png)

---

## Requirements

1. **[Blueprint Loader](https://www.nexusmods.com/thekillingantidote/mods/994)**: starts the mod in the game.
2. **[AltUI](https://www.nexusmods.com/thekillingantidote/mods/988) 3.0 or newer**: the settings page (tabs and sections) and the quick wheel.
   Without AltUI the mod still applies your last saved settings; you just can't change them.

No UE4SS needed. **Recommended:** [Jodi's Skin](https://github.com/BenenG47/JodisSkin) for the water on Jodi. **Optional:** the *VoiceTranslation* mod turns the loudspeaker's Chinese announcements into English.

---

## Installation

Download **`JodisSky_5.1_WeatherOnly.zip`** from the [latest release](https://github.com/BenenG47/JodisSky/releases/latest) and copy the `JodisSky.pak` inside it into the game's `TheKillingAntidote\Mods\` folder (the game must be closed). For the water on Jodi, also install **Jodi's Skin** (`JodisSkin.pak`, same folder).

**Updating from 5.0?** Replace `JodisSky.pak`. Your settings are kept; the new snow and per-map settings start at their defaults.

**Updating from 4.2 (or older)?** Replace `JodisSky.pak` and add Jodi's Skin. Your weather settings are kept; your water settings move to Jodi's Skin the first time both run (the hair drip spots per hairstyle don't: place them again once). 5.0 saves to its own file, `JodisSky5.sav`, and never changes 4.2's `JodisSky.sav` - going back to 4.2 finds your old settings as they were.

**Going back to 4.2:** remove Jodi's Skin too. With 4.2, Jodi's Skin switches its water off and its *Now* line asks you to update.

**Uninstall:** delete `JodisSky.pak`. Its settings live in `%LOCALAPPDATA%\TheKillingAntidote\Saved\SaveGames\JodisSky5.sav` (and `JodisSky.sav` from 4.x) and can be deleted too.

---

## The settings page

Open AltUI's **Mods** tab, then **Jodi's Sky**. Every tab ends with three buttons: **Reset this tab's sliders**, **Reset this tab (sliders and switches)**, and on the first tab **Reset ALL tabs**. With AltUI's "+" at the top of the page you can save any combination as your own preset tile. The mod also comes with three: *Crimson Deluge*, *Pale Moon Plague* and *Silent Chill*.

**Settings guide (PDF):** every tab explained, group by group - [JodisSky_5.1_Settings_Guide.pdf](JodisSky_5.1_Settings_Guide.pdf).

**Quick wheel:** in AltUI's *Actions* tab, tick *Night on / off*, *Rain on / off* and *Fog on / off* (with icons) to put them in the wheel. *Fog on / off* remembers your fog and brings it back.

### Jodi's Office

- **Water on Jodi:** one line - "drawn by Jodi's Skin" when it's there, otherwise how to get it.
- **Room & windows:** your lamps (down to 0 %, the moon and the screens only), where the city haze starts, *Raindrop visibility, office* (the office's own: the drops through the windows are seen from far, so they need more), the drops and the water film on the panes.
- **Street:** the city below, muffled by the glass, from the side of the street it happens in. *Calm ↔ Chaos* from long uneasy silences to a city still fighting all around you. *City* (glass, crashes, doors in the building; crows by day), *Zombies* (the Weeper, a Devourer's roar, the Nurse's laughter at night, someone running past…), *Screams*, *Gunfire*, the *Loudspeaker*. Sounds answer each other, and day and night feel different. On by default.
- **Surprises:** *Occasional surprises* and *Uninvited*. What they do is in the spoiler section at the end.

### Abandoned Hangar, Testing Grounds, Fast Food

One tab per map, **Only on this map:** *Night brightness here*, *Moonlight here*, *Fog here* and *Lightning brightness here*, on top of the settings for every map (100 % = as on the other maps). If a foggy preset is too thick on one map, turn its *Fog here* down. Fast Food also has *Green hazard fog, look only*: it fades the hazard fog's look, never its damage.

### Sky & weather

- **Clock:** *Follow the clock* switches day and night with your PC's time, at the hours you choose.
- **Weather:** *Random weather* on, and the weather takes care of itself. *Heaviest random rain* and *Thickest random fog* cap it; *How long the weather lasts* slows or speeds the changes; *Sky moods* and their chance.
- **Night & sky:** *Night*, *Night brightness*, *Sky colour* (cold blue ↔ red dusk), *Moonlight*, the moon's size, brightness and halo.
- **Fog** and **Rain & storm:** *Rain*, *Snow instead of rain*, *Rain strength* (without random weather; with snow: Light, Normal or Heavy snow), *Rain sound*, *Lightning*, *Thunder volume*. *Storm grows with the rain*: thunder only once the rain is heavy enough, and close only in the heaviest rain.

### Rain outside

The 3D rain's and snow's look and sound.

- **On every map:** *Drops* (amount, size, streaks; *Raindrop visibility* is for the maps outside - the office has its own), *Veil & air* (the far rain veil, mist, haze around lights), *Sound* (rain heard indoors, drumming on roofs).
- **Only where Jodi can walk outside (the hangar, Testing Grounds and Fast Food):** *Splashes* and ripples, *Ground spray*, *Puddles*, wet footsteps.
- **Snow:** *Snow amount*, *Flake size*, *Snow haze*; *Snow on the ground* and its *Snow thickness* (on the ground outside, on the roofs seen from the office); *Snow on Jodi's hair*.

### Wind

- **Hair & clothes:** *Hair and clothes wind*, *Hair freedom* and *Clothes freedom* (how far they may move; clothes clip above 200 %), *Gust size*, *Light-wind gusts*.
- **Rain & drips:** *Wind slant* (without random weather), *Wind strength* (tones the wind down or up everywhere), *Gusts on rain*. (The wind on the drips is in Jodi's Skin.)
- **Snow:** *Snow wind*, the wind while snow falls (without random weather; random weather brings its own blizzards).
- **Wind sound:** its volume, how much is heard indoors, how muffled, how much the gusts swell it. *Wind sound layers* (folded): trees, lake, blowing and howling, and the wind speeds they start at.

### Jodi

- **Jodi reacts:** she gasps when something happens close to her (a scream right below, a burst, a crash, a close thunder crack) and catches her breath; after an announcement she sighs. She reacts to what you can hear: the lower *Street volume* or *Thunder volume*, the rarer; muted, never.
- **Sneezing:** soaked for a few minutes (*Catches a cold after*), she gets cold: first a cough, then sneezes now and then until she warms up again. *Sneeze now* lets you hear and pick your favourite sneeze, its look and its sound in *Sneeze look & sound*. *Zombies hear her sneeze* (and how far).
- **Flashlight:** *Flashlight while aiming* - with the Glock or the Revolver she holds the flashlight under the gun; the flashlight key switches it on and off while she aims.
- **Splashes on Jodi:** the rain bouncing off her body, with its amount, size and brightness (*Splashes on Jodi extras*, folded).

---

## Good to know

- It works in **Jodi's Office**, the **Abandoned Hangar**, **Testing Grounds** and the **Fast Food Restaurant**. Everywhere else it stays idle (Jodi's Skin works on every map).
- On the Fast Food map, the green hazard fog looks thin from the highway at night, but its damage is the same there.
- **Light on your PC:** whatever you switch off is not even loaded. The rain costs about 1 ms on a mid-range PC.
- The street, the zombies and Jodi's gasps are **the game's own sounds**, straight from your game: a mod that replaces one of them is heard here too.
- Another mod that changes the office's or the hangar's lights at the same time will fight with it; use one at a time.
- The wardrobe mirror may show a few raindrops in the doorway toward the office, at some angles. It's the mirror's own short view distance; the rain itself is outside.

---

## Credits

- **BenenG47**: the mod.
- **Zyiakk**: [AltUI](https://github.com/Zyiakk/AltUI), whose Mods tab, tabs and quick wheel give Jodi's Sky its page.
- **The Blueprint Loader's author**: [Blueprint Loader](https://www.nexusmods.com/thekillingantidote/mods/994).
- **[Pixabay](https://pixabay.com)**: the thunder and wind recordings, the footsteps in the snow and Jodi's three sneezes (Pixabay Content License).
- **[Claude](https://claude.ai)** (Anthropic's AI): for doing most of the work.

---

## Surprises (spoilers)

**⚠ Spoilers.** Read on only if you want to know what *Occasional surprises* and *Uninvited* do. It's more fun not to.

<details>
<summary>Show the spoilers</summary>

Very rarely, about once every 15–30 minutes in Jodi's Office, a door that has been left open for a while closes by itself behind Jodi's back. It's the game's own door, with its own swing and sound, and never while she's looking at it or standing next to it. Sometimes it slams too hard and bounces back open. Jodi may catch her breath softly.

Untick **Occasional surprises** to stop it.

**Uninvited**: about once for every hour Jodi spends in her office (the time adds up across visits), a window breaks somewhere in the flat, muffled through the walls like one more sound from the street, and glass falls under it. Something got in: a **Weeper** crying in the bathroom until she hears Jodi, a **Bloodworm** in the bathroom, or a **Crawler** in the gym. They're the game's own zombies and fight like anywhere else. It never happens in the first two minutes after the office loads, never where Jodi can see, and only one at a time. Untick **Uninvited** and it's gone at once. AltUI followers set to "Attackable" are fair game too.

</details>
