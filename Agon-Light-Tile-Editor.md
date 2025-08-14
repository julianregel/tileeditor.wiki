The Agon Light Tile Editor is a program that runs on the Agon Light and can be used to easily create and edit tiles in a format that can be used by the VDP's Tile Engine.

To use the Tile Editor, copy the TILEEDITOR.BAS file to the Agon Light's SD card and run it with:

```
CHAIN "TILEEDITOR.BAS"
```

The following screen should load:

<img width="1282" height="992" alt="Agon Light Tile Editor" src="https://github.com/user-attachments/assets/e4f98123-ea97-470a-920b-9074739626ee" />


# Usage

The Tile Editor starts by positioning the cursor in the top left of the Pixel Editor window. The grey checkerboard background is used to show pixels that the Tile Engine will treat as transparent. The cursor can be moved up/down/left/right using the keyboard arrow keys.

## Painting Pixels

To paint a pixel, move the cursor to the desired position using the arrow keys and press the ENTER key. The pixel will be drawn using the currently selected colour. The currently selected colour is shown in the top-left of the four smaller windows to the right of the Pixel Editor window.

## Selecting Colours

To select a different colour, press the TAB key to move to the cursor to the Palette Select window. Use the keyboard arrow keys to highlight the colour you want to choose and press the ENTER key to select it. Press the TAB key to return to the Pixel Editor window.

To specify a transparent pixel, press the "T" key.

## Tile Previews

An actual size representation of the edited tile will be shown in the top-right window. The bottom-left window will show four of the tile next to each other, allowing the user to see how the tile works in a repeated pattern. The bottom-right window also shows four copies of the tile next to each other, but with the horizontal and vertical flip bits enabled.

The preview windows default to using black as the transparent colour. If your graphic makes actual use of black and you need to differentiate between black and transparent, pressing the "B" key will cycle through three other colours (yellow, magenta and grey) that represent transparent pixels.

## Saving and Loading

To save the tile, press the "S" key and enter the name of the file. It is suggested (but not required) to use the ".TILE" file extension.

To load a previously saved file, press the "L" key and enter the name of the file.

## Quitting

To exit the program back to the MOS, press the "Q" key.
