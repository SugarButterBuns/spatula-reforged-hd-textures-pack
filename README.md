# Spatula Reforged HD Textures Pack

**This is a texture pack. It is not the game, and it is not the bfbbdecomp decompilation.**

HD versions of every texture in *SpongeBob SquarePants: Battle for Bikini Bottom* and in the mod
**BFBB Deluxe 1.2.2**, at four times the width and height. 2,652 textures in all: 1,617 from the base
game and 1,035 that only Deluxe has.

Version 1.0 by SugarButterBuns, with Joey Ballentine's HD Texture Pack as the base.

### Download version 1.0

There are two editions with the same pictures. Pick one:

**For the highest quality, get the PNG edition.** Its textures are stored exactly as they were made. The DDS
edition is compressed to save memory: the difference is very hard to see, but it is not lossless.

- **[PNG edition, highest quality (about 670 MB)](https://github.com/SugarButterBuns/spatula-reforged-hd-textures-pack/releases/latest/download/Spatula-Reforged-HD-Textures-Pack.zip)**: works with every
  version of Spatula Reforged. This is the one the port's launcher installs.
- **[DDS edition (about 710 MB)](https://github.com/SugarButterBuns/spatula-reforged-hd-textures-pack/releases/latest/download/Spatula-Reforged-HD-Textures-Pack-DDS.zip)**: the same textures
  as BC7 DDS files with their mipmaps. They stay compressed on the graphics card, so they use about a
  quarter of the video memory, with almost no visible difference. Needs a Spatula Reforged build
  newer than Alpha 0.5.0.

![Downtown Bikini Bottom with the pack](images/scene-stock-downtown.jpg)

## Only upscaled

Nothing is redrawn and no new detail is made up. Edges, outlines and lettering are sharper; paint, sand
and grain are only made bigger, so every texture keeps the look the artists gave it. Where the Xbox
version of the game has a cleaner copy of a texture, that copy was used.

## Before and after: Battle for Bikini Bottom

Close-ups taken in the game, enlarged. Same spot, same settings, pack off and on.

**Goo Lagoon, taxi sign**
![Taxi sign before and after](images/stock-taxi.jpg)

**Goo Lagoon, caution tape**
![Caution tape before and after](images/stock-tape.jpg)

**Flying Dutchman's Graveyard, warning sign**
![Warning sign before and after](images/stock-beware.jpg)

**Sand Mountain, rock wall**
![Rock wall before and after](images/stock-rock.jpg)

**Bikini Bottom, SpongeBob's pineapple**
![Pineapple before and after](images/stock-pineapple.jpg)

**Downtown Bikini Bottom, crossing**
![Crossing before and after](images/stock-crossing.jpg)

![Flying Dutchman's Graveyard with the pack](images/scene-stock-graveyard.jpg)

## Before and after: BFBB Deluxe's own textures

Everything below is art the Deluxe mod added.

**Notebook drawing**
![Notebook drawing before and after](images/deluxe-drawing.jpg)

![Notebook drawing, closer, before and after](images/deluxe-sketch.jpg)

**Friendship book**
![Friendship book before and after](images/deluxe-book.jpg)

**The moon**
![Moon surface before and after](images/deluxe-moon.jpg)

**Theater poster**
![Theater poster before and after](images/deluxe-poster.jpg)

**Kelp Quiz robot**
![Quiz robot before and after](images/deluxe-quizbot.jpg)

![Deluxe's candy world with the pack](images/scene-deluxe-candy.jpg)

![Deluxe's highway with the pack](images/scene-deluxe-highway.jpg)

## How to use it

The pack is made for **Spatula Reforged**, a PC port that is still in testing, and has only been tested
there. You need your own copy of the game. For Deluxe's textures you also need the Deluxe mod; it is not
included here.

1. Download one of the two zips from the [releases page](https://github.com/SugarButterBuns/spatula-reforged-hd-textures-pack/releases/latest).
2. Unzip it and put its folder inside the port's `mods` folder: `spatula-hd` for the PNG edition,
   `spatula-hd-dds` for the DDS edition.
3. Turn on **Spatula Reforged HD** (or **Spatula Reforged HD (DDS)**) on the Mods page, then restart the
   game. Turn on one edition, not both. It works alongside other mods.

### Which edition?

Both have the same 2,652 textures at the same size.

- **The PNG edition is the highest quality.** Every pixel is exactly as it was made, and it works with any
  version of the port.
- **The DDS edition saves memory.** It uses BC7 compression, which loses a tiny amount of detail; you would
  have to look very closely to see it. In Jellyfish Fields, at 4K, the game used about 310 MB instead of
  730 MB with D3D11, 430 MB instead of 810 MB with Vulkan, and 250 MB instead of 570 MB with D3D9. On D3D11,
  Vulkan and OpenGL 4.2 the textures stay in BC7; on D3D9 the game converts them to DXT as it loads them,
  which keeps the saving but loses a little more detail. Pick it for a graphics card with little video
  memory.

The next version of the port's launcher can install the PNG edition for you: **Browse mods**, then **HD texture packs**.

## Credits

- **Joey Ballentine**, whose [BFBB HD Texture Pack](https://github.com/JoeyBallentine/bfbb-hd-texture-pack)
  (2021) is the base this pack follows. None of its files are in this one.
- **Upscaling models by joey**, from [OpenModelDB](https://openmodeldb.info): Spongebob v6, Spongebob v6
  Deblur and Spongebob De-Quantize (CC BY-NC 4.0), and SpongeBC1 Lite (CC BY-NC-SA 4.0).
- **BFBB Deluxe** by Gravity and its team. This pack is not made or endorsed by them.
- **The original art** by Heavy Iron Studios, THQ and Nickelodeon.

## Please note

This is a free, non-commercial fan project. Please don't sell it or use it in anything sold. SpongeBob
SquarePants and all related art belong to their owners, and this project is not affiliated with
Nickelodeon, Paramount, THQ, Heavy Iron Studios or the bfbbdecomp project. If you own something here and
want it removed, please open an issue.
