# OSScreen

I found that it was best to use WHBProcInit() and  WHBLogConsoleInit() to initialise the screen. Some code examples I found included allocating memory for the screens within the program, however I had some odd behaviour with some interaction between the screens I was updating and log console. I therefore found it easier to call these two functions for initialisation and use the OSScreen functions (OSScreenClearBufferEx,  OSScreenFlipBuffersEx etc.) where the screen memory pointers do not need to be passed to the function.

This API fills the entire screen with one colour:
```c
OSScreenClearBufferEx(screen, 0xRRGGBBxx)	where:
screen		selects screen to use (SCREEN_TV or SCREEN_DRC).
0xRRGGBBxx	is the 24-bit red, green blue colour, xx being unused padding.
```

The OSScreen interface has two screen buffers. One being updated in the background and the other being displayed. This API swaps the buffers so that the new screen is displayed (used once screen update is complete).
```c
OSScreenFlipBuffersEx(screen)	where:
screen		selects screen to use (SCREEN_TV or SCREEN_DRC).
```

I found it looked cleanest if any text is sent to the gamepad (SCREEN_DRC) and the TV is (SCREEN_TV) is used for the game graphics. The x and y parameters for the OSScreenPutFontEx(SCREEN_DRC, x,  y, "some text") API count in characters not pixels. I found it best to not use the top row (y = 0); I found there was some flickering in the top left corner of the TV display, if the top row of the gamepad screen was used. The OSScreen interface does not seem to include a way to change the colour of text, it is always white. 

The OSScreenPutFontEx API is more limited that printf; any parameters to be displayed must be put into a string variable, before being displayed.

There is an API for putting a pixel on the screen:
```c
OSScreenPutPixelEx(screen, x, y, 0xRRGGBBxx)	where:
screen		selects screen to use (SCREEN_TV or SCREEN_DRC).
x 		is the x coordinate (0 to 1280).
y 		is the y coordinate (0 to 720) (note 0 is at the top of the screen).
0xRRGGBBxx	is the 24-bit red, green blue colour, xx being unused padding.
```

# Draw

As the above is the only API for graphics, it must be used to draw all details. I therefore produce Draw.c code with the function drawLine (x1, y1, x2, y2, colour) to allow lines to be drawn, and the more useful drawImage:

```c
bool drawImage(ImageP,  x, y, direction) 	where:
ImageP	is the name of the 2-dimensional array of the image pixel colours.
x 		is the x coordinate (0 to 1280 - SQX) of the top left corner of the image. 
y 		is the y coordinate (0 to 720 - SQY) of the top left corner of the image.
direction	is UP, DOWN, LEFT, RIGHT (or 0 for default to right).
```

All of the images used to draw the PacMan-ish screen are 32-bit x 32-bit. The size being set by constants SQX and SQY in the Draw.h header file. The direction parameter allows PacMan to face in the direction of movement.

The header files (/Source/Images/Images.h) containing the images were created using a ProcessBmp tool. I wrote this tool to take a 24-bit .bmp file as input and creates a .h file with a 2-dimensional array of the pixel colours, in the correct format for the Wii U (see [MartinButlerAAA/ProcessBmp: Process a bitmap image to a C header file for use on the Wii U.](https://github.com/MartinButlerAAA/ProcessBmp)). This approach means that all images can be built into the program, rather than organising folders of images to be loaded on program start-up.

Next page [Sound](https://github.com/MartinButlerAAA/PacMan-ishU/wiki/Sound)