# How Graphics are Drawn

Before jumping into the code for rendering graphics onto the display of gameBadge3, it's important to first run through a few key concepts. Please don't skip over this information - you will eventually get lost if you don't know it.

## The NameTable

The first concept to understand is the NameTable. If you're familiar with the NameTable in the NES (Nintendo), you'll find the NameTable implementation in gameBadge3 to be similar, but with a few differences. In short, the NameTable acts as an in-memory display buffer for the screen. 

The physical LCD screen used by gameBadge3 is 240 x 240 pixels, with a 1.3" display. Because the display size is small, gameBadge3 doubles up the size of each pixel it draws  (also referred to as 'chunky' or 'packed' pixels). Therefore, the gameBadge3 screen can display 120 x 120 pixels on the LCD.

gameBadge3 uses tiles that are 8 pixels wide and 8 pixels high. So, with a 120 x 120 pixel display, 15 tiles can be displayed horizontally and 15 tiles can be displayed vertically (120 / 8 = 15). For example, here's the title screen for Grevious, with an 8-pixel grid overlayed on top. Each square in the grid represents one tile.

![](images/screen-tiles.png)

The NameTable is allocated in memory as an array of 32 x 32 words (1 word = 2 bytes). This means that you can buffer 32 tiles (256 pixels) horizontally and vertically in the NameTable. Because the screen displays 15 x 15 tiles and the NameTable stores 32 x 32 tiles, there's enough room in the NameTable for four full screens of tiles (2 full screens horizontally, and 2 full screens vertically), with 2 rows and columns left over in the buffer.

![](images/nametable-screens.png)

> **Note**: You might be wondering why the NameTable is 32 x 32 tiles. Wouldn't it make more sense for it to be 30 x 30 tiles, instead, so it's aligned to 2 x 2 full screens? That may make sense from a practical standpoint, but by aligning the array boundary to a multiple of 8, bitwise operators can be used in the drawing algorithms, which are faster and more CPU efficient than the arithmetic operators in C++.

To understand why four screens of graphics are buffered in the NameTable, you next need to know about the viewport.

## The Viewport (Window)

 To be added...

## For More Information...

If you want to dig into this further, take the time to watch Ben's overview of how the graphics rendering in gameBadge3 works:

[![](https://img.youtube.com/vi/43q2bR-B3sI/0.jpg)](https://www.youtube.com/watch?v=43q2bR-B3sI)

Some additional things to note:

* For transparent sprites, the GameBadge 3 uses the 0x0001 by default as the transparency color. If you use the color black in your sprites, it's recommended that you use 0x0000 so the black pixels aren't treated as a transparent.
* More to come...

# Creating Graphics

When creating graphics for your game, we recommend using [YY-CHR](https://w.atwiki.jp/yychr/). GameBadge3 is modeled after NES-style graphics, so compatibility with YY-CHR's graphics format is built in.

The graphics for GameBadge3 are stored in 3 separate files:

* **RGB file (.PAL)** - Contains the entire set of possible colors that each palette can contain. There are 64 colors in total, which can be mixed and matched to be used in each palette. 
* **Palette file (.DAT)** - Defines which colors from the RGB file are in each palette set. You can define 8 palette sets in total in this file, each with 4 unique colors.
* **Pattern file (.NES)** - The pixel data for each tile and sprite used in your game. Pixels are 2-bits each, and these 2 bits are mapped to one of the four colors in the palette set you're using.

The following image shows which pieces of the YY-CHR editor are exported into each of these files:

![](images/yy-chr-files.png)



# Loading Graphics

When you load the graphics files in your game code, each file must be loaded in a specific order, as the palette data in the .DAT file is indexed into each color defined in the .PAL file. Here's an example of how you would load each graphics file in your `setup()` function. 

```c++
loadRGB("NEStari.pal");					// Load RGB file first
loadPalette("palette_0.dat");			// Then load the palettes
loadPattern("moonforce.nes", 0, 512);	// Load the patterns last
```

After the pattern file is initially loaded, it can later be swapped out and re-loaded with a different pattern mid-game. This will enable you to use different tiles and sprites throughout your game. To load a different pattern file, just call the `loadPattern()` function again.

> 

# Drawing Tiles

To draw a tile to the screen, the `drawTile()` function is used. When calling this function, you need to specify 3 things - (1) which tile you want to draw, (2) where in the name table you want it drawn at, and (3) which color palette to use.

The syntax to use is as follows:

```c++
drawTile(int tileX, int tileY, uint16_t patternX, uint16_t patternY, char whatPalette);
```

Here's what each parameter means:

* `tileX` - the X position of the tile grid in the name table, where the tile should be drawn.
* `tileY` - the Y position of the tile grid in the name table, where the tile should be drawn
* `patternX` - the X position of the tile grid in the pattern file
* `patternY` - the Y position of the tile grid in the pattern file
* `whatPalette` - the zero-based index of the palette the use from the palette file

For example, if you want to draw the tile at position (10, 1) in the pattern file onto the screen at position (1, 1) with the first color palette, you would use the following code:

```c++
// Draw the tile at (10, 1) in the pattern file to the upper-left position of
// the screen buffer
drawTile(1, 1, 10, 1, 0); 
```

![](images/drawtile.png)

# Drawing Sprites

