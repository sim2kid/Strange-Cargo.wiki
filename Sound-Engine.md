# Sound Engine
Here, you can find the latest and greatest info on the current state of the sound scripts in the project and how to use them!

## Table of Contents
* Sound
  * [AudioPlayer](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#audio-player)
  * [BackgroundMusic](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#background-music)
  * [BasicSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#basic-sound)
  * [FootstepController](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#footstep-controller)
  * [IAudioPlayer](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#iaudioplayer)
  * [ISound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#isound)
  * [LoopSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#loop-sound)
  * [SoundRepository](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#sound-repository)
* Environment
  * [IMaterial](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#imaterial)
  * [Material](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#material)
  * [SurfaceMaterial](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#surface-material)

# Audio Player
Implements [IAudioPlayer](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#iaudioplayer)<br>
Extends MonoBehaviour

*Summary*<br>
This is the universal interface for an Audio Source component. It allows for the addition of Basic Sound sterilized objects and can automatically loop and run delays based on an ISound.

*Exposed Fields*
| Type | Field | Description |
| -- | -- | -- |
| bool | IsPlaying | (Ready Only) True when the audio is playing |
| bool | IsDelayed | (Ready Only) True when audio is waiting to play (or waiting to continue if DelayAfter is true) |
| [BasicSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#basic-sound)| Sound | The sound information to play |

# Background Music
Extends MonoBehaviour

*Summary*<br>
Plays the background music based on the exposed [LoopSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#loop-sound) data and the current time provided by the global TimeController.

This will require a TimeController to be in the scene to work.

*Exposed Fields*
| Type | Field | Description |
| -- | -- | -- |
| [LoopSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#loop-sound) | Sound | The sound information to loop |