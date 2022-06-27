The audio backend is managed by the miniaudio library.  
Maybe in the future I`ll scrape out the particular functions needed, but for now this is more than good enough.  
  
You should know how to include resources before doing these steps  
If you don't know how to embed resources, check the [wiki page](https://github.com/Nostress767/Zenibou/wiki/How-to-Embed-Resources)  
## How To Play Music
``` c
// Supposing the included music file is called "Sample.mp3"

// Allocate the Sound
Sound sample = AllocSound(MediaStart(Sample, mp3), MediaSize(Sample, mp3), true);
// The last argument chooses if the music loops or not

// Start the music
SoundStart(sample);

// Stop the music
SoundStop(sample);

// If you want to replay the music from the very start after stopping
// Make sure to seek it to the first frame
SoundSeek(sample, 0);

// Now the music will start again from the first frame
SoundStart(sample);
```
## How To Play Sound Effects
``` c
// Supposing the included sound effect file is called "SE.mp3"

// Declare the sound to be used
DeclareSound(MediaStart(SE, mp3), MediaSize(SE, mp3), "Sound Effect");
// The string "Sound Effect" chosen here will be used to play the sound

// Play the sound, "fire and forget" style
PlaySound("Sound Effect");
// Unlike the previous music example, these sounds can be played
// many times at once
```