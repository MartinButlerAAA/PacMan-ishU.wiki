# Game

I started with an old Java programming exercise [PacMan-ish](https://github.com/MartinButlerAAA/PacMan-ish), a simple variation of PacMan; which is about right as a first programming exercise for the Wii U. I converted the game to a C console program to build and run under Visual Studio, with text output and keyboard input. I then developed the program for the Wii U, replacing keyboard controls with gamepad controls and replacing text output with graphics using OSScreen.

I found it best to separate the detail of the game into their own code files (Game.c/Game.h), the drawing functionality (Draw.c/Draw.h) and the sound functionality (Sounds.c/Sounds.h). The main program then operating the overall program.

# HOME Button

The main program must have as a minimum the following API header files included, with the initialisation and closedown as shown. The main operation of the program must be inside the ‘while (WHBProcIsRunning())’ loop. This is the loop that is interrupted by pressing the ‘HOME’ button, and this is where processing will continue if the ‘RESUME’ is selected. I found deviating from this approach meant the program may not respond to HOME correctly (i.e. the only way out of a program is to switch the Wii U off).

```c
#include <coreinit/screen.h>	// For OSScreen.
#include <coreinit/thread.h>	// For Sleep.
#include <whb/proc.h>	// For the main loop and for the home button to work correctly.
#include <whb/log.h>	// Using the console logging features sets up the screen output.
#include <whb/log_console.h>	// Found this is needed for the display to work properly.'
int main(int argc, char** argv)
{
    // This is the main process and must be in the program at the start for the home button to operate correctly.
    WHBProcInit();
    WHBLogConsoleInit();    // Console Init gets the display to operate correctly so keep in the build.

    // There must be a main loop on WHBProc running, for the program to correctly operate with the home button.
    // Home pauses this loop and continues if resume is selected. There must therefore be one main loop of 
    // processing in the main program.
    while (WHBProcIsRunning())
    {
        THE MAIN PROGRAM MUST GO HERE

        OSSleepTicks(OSMillisecondsToTicks(17));    // Allow time to for OS.
    }

    // If we get out of the program clean up and exit.
    WHBLogConsoleFree();
    WHBProcShutdown();
    return 0;
}
```

The main program can be controlled with a state machine, and a round robin to call the different parts of the game. I think other threads can be spawned, but this isn’t needed for a simple retro game. Notes from other users suggest that the value returned when the software closes does not matter, so I have returned 0.

OSSleepTicks can be used to provide a delay. Our Wii U is running at 60Hz TV update, which works out at just under 17ms. It is therefore probably pointless to run the main loop any more quickly.

# Gamepad 

The gamepad inputs are easy to process for simple games. The following API header must be included and a variable is needed to receive the gamepad button status:

```c
#include <vpad/input.h>    // For the game-pad inputs. </code></pre>
VPADStatus status;    // Status returned for the game pad buttons.
```

The following line reads the status. The NULL parameter is an error parameter. However, I found for a simple game this was not needed. The input.h header file includes masks for the different buttons. The example below is to check is the ZL button has been pressed. RESPOND TO BUTTON is then whatever action the program needs to take.

```c
VPADRead(VPAD_CHAN_0, &status, 1, NULL);    // Get the VPAD button last pressed.
if  (status.trigger & VPAD_BUTTON_ZL)    // Check specific button.
{ 
RESPOND TO BUTTON 
}
```

Next page [Screen Output](https://github.com/MartinButlerAAA/PacMan-ishU/wiki/Screen-Output)