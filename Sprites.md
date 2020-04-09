# Overview
Sprites exist inside a `C2D_Sprite` struct. They are built loading from images or spritesheets (aka texture atlas). The program that we utilize to create those atlases is tex3ds.

# Preparation
## Makefile
Make sure that the following `Makefile` options are correctly set:
* `GRAPHICS	:=	gfx`
* `ROMFS    :=	romfs`
* `GFXBUILD	:=	$(ROMFS)/gfx`

## Storing graphics
Picture files should be kept inside the `gfx/` directory, in `png` format. Files that are too big to create a 3DS texture will give obscure errors.
## Tex3ds intructions
Every file with `t3s` extension in the `gfx/` folder is read at compile time by the program `tex3ds`. The file should have the following format:
```
--atlas -f rgba8888 -z auto
<first-file-name>
<second-file-name>
<third-file-name>
...
```
* `--atlas` tells the program to create a spritesheet.
* `-f rgba8888` stands for 32-bit RGBA color format (the default).
* `-z auto` enables the best available compression method.

## Output files
After succesful compilation of the program, the following files should be created for every `<name>.t3s` input file:
* `build/<name>.h`: contains the indexes of the different sprites. **NOTE**: These symbols are not visible to other files *unless* you `#import` them.
* `build/<name>.d`: contains the list of dependencies of the .t3x file
* `romfs/gfx/<name>.t3x`: the actual spritesheet we want to load.

# Usage
## Step 1: initializing the enviroment
Make sure that the following function calls have been made:
* `romfsInit()`
* `gfxInitDefault()`
* `C3D_Init(<args>)`
* `C2D_init(<args>)`
* `C2D_Prepare()`

## Step 2: loading spritesheets
* `C2D_SpriteSheet <spritesheet-name> = C2D_SpriteSheetLoad("romfs:/gfx/<filename>.t3x");`

## Step 3: extracting sprites
* `C2D_Sprite <sprite-name>;`
* `C2D_SpriteFromSheet(&<sprite-name>, <spritesheet-name>, <sprite-index>);`

## Step 4: proper usage
### Useful attributes
* `<sprite-name>.params.pos.w`: width of sprite.
* `<sprite-name>.params.pos.h`: height of sprite.

### Useful functions
* `C2D_SpriteSetCenter(&<sprite-name>, x, y)`: sets the center of the sprite for drawing and rotation between [0,1]f. Should only be called once.
* `C2D_SpriteSetRotation(&<sprite-name>, radians)`: rotates by x radians.
* `C2D_SpriteSetRotationDegrees(&<sprite-name>, radians)`: rotates by x degrees.

### Drawing
* `C2D_SpriteSetPos(&<sprite-name>, x, y);`: sets the sprite on a screen position. Should be called each frame.
* `C2D_DrawSprite(&<sprite-name>);`: draws sprite at current position. Should be called each frame.


# Documentation
### Sprites
* [Sprite .h headers](https://citro2d.devkitpro.org/sprite_8h_source.html)
* [Sprite signature](https://citro2d.devkitpro.org/structC2D__Sprite.html)
* [Sprite functions](https://citro2d.devkitpro.org/group__Sprite.html)

### Spritesheets
* [Spritesheet .h headers](https://citro2d.devkitpro.org/spritesheet_8h.html)
* [Spritesheet functions](https://citro2d.devkitpro.org/group__SpriteSheet.html)

### Tex3ds
* [Tex3ds options and overview](https://github.com/devkitPro/tex3ds/blob/master/README.md#tex3ds--mkbcfnt)

# Possible errors
The makefile assumes that `$DEVKITPRO` is correctly configured and that `$DEVKITPRO/tools/bin` is part of your `$PATH`. If you get weird, unhelpful errors please make sure that both are set, that you can run `tex3ds` manually and that your enviroment variables are correctly being exported while executing `make`.