# OSScreen

I found it best to use WHBProcInit() and  WHBLogConsoleInit() to initialise the screen. Some app store code included screen memory allocation; however I had some interaction between the screens I was updating and log console. I therefore found it easier to use the APIs without screen buffer pointers, and rely on whb/log_console.h to set up the screens.

This API fills the entire screen with one colour:
```c
OSScreenClearBufferEx(screen, 0xRRGGBBxx)	where:
screen		selects screen to use (SCREEN_TV or SCREEN_DRC).
0xRRGGBBxx	is the 24-bit red, green blue colour, xx being unused padding.
```

The OSScreen interface has two screen buffers. One being updated in the background and the other being displayed. This API swaps the buffers, so that the new screen is displayed.
```c
OSScreenFlipBuffersEx(screen)	where:
screen		selects screen to use (SCREEN_TV or SCREEN_DRC).
```

I got best results sending all text to the gamepad (SCREEN_DRC) and all game graphics to the the TV (SCREEN_TV). The x and y parameters for the OSScreenPutFontEx(SCREEN_DRC, x,  y, "some text") API, count in characters not pixels. The OSScreen interface does not seem to include a way to change the text colour from white.

I found it best to not use the top row on the gamepad (y = 0); I got some flickering in the top left corner of the TV display, if it was used. 

The OSScreenPutFontEx API is more limited than printf; any parameters to be displayed must be put into a string variable first.

There is an API for putting a pixel on the screen:
```c
OSScreenPutPixelEx(screen, x, y, 0xRRGGBBxx)	where:
screen		selects screen to use (SCREEN_TV or SCREEN_DRC).
x 		is the x coordinate (0 to 1280).
y 		is the y coordinate (0 to 720) (note 0 is at the top of the screen).
0xRRGGBBxx	is the 24-bit red, green blue colour, xx being unused padding.
```

# Draw

As the above is the only API for graphics, I produced the code Draw.c. With the function drawLine (x1, y1, x2, y2, colour) to allow lines to be drawn, and the more useful drawImage:

```c
bool drawImage(ImageP,  x, y, direction) 	where:
ImageP	is the name of the 2-dimensional array of the image pixel colours.
x 		is the x coordinate (0 to 1280 - SQX) of the top left corner of the image. 
y 		is the y coordinate (0 to 720 - SQY) of the top left corner of the image.
direction	is UP, DOWN, LEFT, RIGHT (or 0 for default to right).
```

All of the images used to draw the PacMan-ish screen are 32-bit x 32-bit. The size being set by constants SQX and SQY in the Draw.h header file. The direction parameter allows PacMan to face in the direction of movement.

The header files (/Source/Images/Images.h) contains the images that were created using the ProcessBmp tool. I wrote this tool to take a 24-bit .bmp file as input and creates a .h file with a 2-dimensional array of the pixel colours, in the correct format for the Wii U (see [ProcessBmp](https://github.com/MartinButlerAAA/ProcessBmp)). This approach means that all images can be built into the program, rather than organising folders of images to be loaded on program start-up.

Next page [Sound](https://github.com/MartinButlerAAA/PacMan-ishU/wiki/Sound)