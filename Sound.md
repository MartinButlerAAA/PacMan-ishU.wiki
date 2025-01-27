Once the game was working, I decided to add sound. I used [LiveSynthesisU](https://github.com/ashquarky/LiveSynthesisU) as an example. However, I wanted to use sounds that I had found on the internet, rather than just fixed tones. I wrote a tool to convert .wav files into arrays within .h files (see [ProcessWav](https://github.com/MartinButlerAAA/ProcessWav)). This allows all sound to be built into the binary, rather than organising file loading on start-up. The tool also changes the 8-bit data from the .wav unsigned format, to the Wii U signed format by subtract 128.

I don’t fully understand the API, but the code I have now works. Sounds.c has three functions for use by the game:
* setupSounds(), performs all necessary sndcore2 initialisation.
* QuitSounds(), performs necessary sndcore2 exit.
* putsoundSel(soundsel_t sndSel), passes in an enumerated value for the sound callback function to change sound.

The setupSound() function must be as it is written. I spent several days trying to use the data structures and APIs from the sndcore2 voice.h header file. I could not get any sound from the Wii U using this header file. I have therefore adopted the same approach as LiveSynthesisU, defining the APIs and data structures differently (see /Source/Sounds/SoundData.h). The APIs are the subset of APIs needed for sounds to operate, and these have been used from LiveSynthesisU. The data structures are taken from sndcore2/voice.h, but modified to be consistent with the APIs.

As previously stated, I don’t fully understand the API, but the initialisation now works. I have used the Wii U API to report the number voices available (which is 96). So, the code could be modified to add further voices. However, I found background music and sound effects to be enough for a retro game.

The AXSetVoiceVe(voice pointer, volume) API can be used to adjust the volume. I am guessing that 0x8000 is half volume. I used this API to set the background music to half the volume of the sound effects.

Sounds.c includes axFrameCallback(). This is a function called periodically by the sound processing within the Wii U. It seems that changes to the voices must be made by the callback function, rather than in the main program. I have worked out more of the API used here.

* voiceOffsets.loopingEnabled, is 1 for looping (used for background music) or 0 not looping (play sound effect once).
* voiceOffsets.loopOffset, set to 0 for the start of the data.
* voiceOffsets.endOffset, set to the length of the sound data array – 1.
* voiceOffsets.data, an unsigned char pointer to the sound data array.
* AXSetVoiceOffsets(voice pointer, &voiceOffsets),is used to pass in the voice settings to the voice.

The data array names are in the SoundDatah file. The array sizes are in the individual sound header files, for example BiteWave in /Source/Sounds/Bite.wav.h. The sounds used can therefore be changed by adding different header files and updating the endOffset to match the array size from the header file.
