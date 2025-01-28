# OSScreen

The OSScreen API is in the coreinit/screen.h file.

I found it best to use WHBProcInit() and WHBLogConsoleInit() to initialise the screens, rather than allocate my own buffers. There are APIs to set up screen buffers (OSScreenGetBufferSizeEx and OSScreenSetBufferEx). When I tried these I got some display problems, which I put down to an interaction with the Log Console buffers.

This API fills the entire screen with one colour:
```c
OSScreenClearBufferEx(screen, 0xRRGGBBxx)	where:
screen		selects screen to use (SCREEN_TV or SCREEN_DRC).
0xRRGGBBxx	is the 24-bit red, green blue colour, xx being unused padding.
```

The OSScreen interface has split buffers. One is updated in the background and the other is displayed. This API swaps the buffers to display the new screen.
```c
OSScreenFlipBuffersEx(screen)	where:
screen		selects screen to use (SCREEN_TV or SCREEN_DRC).
```

I got best results with all text on the gamepad (SCREEN_DRC) and all game graphics on the TV (SCREEN_TV). The x and y parameters for the OSScreenPutFontEx(SCREEN_DRC, x,  y, "some text") API, count in characters not pixels. I haven't found an API to change text colour.

It is best not to put text on the top row of the gamepad (y = 0); I got some flickering in the top left corner of the TV display, when I tried it. 

The OSScreenPutFontEx API is more limited than printf; any parameters to be displayed (like score), must be put into a string variable first.

There is an API for putting a pixel on the screen:
```c
OSScreenPutPixelEx(screen, x, y, 0xRRGGBBxx)	where:
screen		selects screen to use (SCREEN_TV or SCREEN_DRC).
x 		is the x coordinate (0 to 1280).
y 		is the y coordinate (0 to 720) (note 0 is at the top of the screen).
0xRRGGBBxx	is the 24-bit red, green blue colour, xx being unused padding.
```

# Draw

As the above is the only graphics API, I produced the code Draw.c. With the function drawLine (x1, y1, x2, y2, colour) to allow lines to be drawn, and the more useful drawImage:

```c
bool drawImage(ImageP,  x, y, direction) 	where:
ImageP	is the name of the 2-dimensional array of the image pixel colours.
x 		is the x coordinate (0 to 1280 - SQX) of the top left corner of the image. 
y 		is the y coordinate (0 to 720 - SQY) of the top left corner of the image.
direction	is UP, DOWN, LEFT, RIGHT (or 0 for default to right).

return true if image drawn, false if image coordinates were off the screen.
```

All of the images used to draw the PacMan-ish screen are 32-bit x 32-bit. The size is set by constants SQX and SQY in the Draw.h file. The direction parameter allows PacMan to face in the direction of movement.

The header files (/Source/Images/Images.h) contains the images that were created using the ProcessBmp tool. I wrote this tool to take a 24-bit colour .bmp file and creates a .h file with a 2-dimensional array of the Wii U pixel colours (see [ProcessBmp](https://github.com/MartinButlerAAA/ProcessBmp)). This approach means that all images can be built into the program, making a self-contained binary.

Next page [Sound](https://github.com/MartinButlerAAA/PacMan-ishU/wiki/Sound)