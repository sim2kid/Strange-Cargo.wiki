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

Note: The ExternalAudioPlayer has the same interface!

*Exposed Fields*
| Type | Field | Description |
| -- | -- | -- |
| bool | IsPlaying | (Ready-Only) True when the audio is playing |
| bool | IsDelayed | (Ready-Only) True when audio is waiting to play (or waiting to continue if DelayAfter is true) |
| [BasicSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#basic-sound)| Sound | The sound information to play |
| bool | DelayAfter | If true, the sound will play after a delay instead of before a delay. |
| UnityEvent | OnPlay | This event is called every time an audio clip is played. |
| float | Volume | The audio player's volume setting. It will get mixed with the volume of the sound to produce the output volume. |

# Background Music
Extends MonoBehaviour

*Summary*<br>
Plays the background music based on the exposed [LoopSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#loop-sound) data and the current time provided by the global TimeController.

This will require a TimeController to be in the scene to work.

*Exposed Fields*
| Type | Field | Description |
| -- | -- | -- |
| [LoopSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#loop-sound) | Sound | The sound information to loop |

# ISound
Interface

*Summary*<br>
Provides a basic structure for sound files to allow for dynamic and randomized sound. The fields for Pitch, Volume, and Delay use a "ValueRange" object which has a Base Value and a Random Range with a Min and Max. You can read these using ValueRange.Read().

*Exposed Fields*
| Type | Field | Description |
| -- | -- | -- |
| ValueRange | Pitch | The relative pitch of the audio clip |
| ValueRange | Volume | The relative volume of the audio clip |
| ValueRange | Delay | The relative delay before the start of an audio clip |
| bool | Loop | Whether to loop a clip or not |
| AudioClip | Clip | (Read-Only) The audio from a given sound |

# Basic Sound
Implements [ISound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#isound)

*Summary*<br>
Is a basic implementation of ISound. This will return a random clip from the provided Audio Pool.

*Exposed Fields*
| Type | Field | Description |
| -- | -- | -- |
| string | _audioPool | The relative location of the folder full of Audio Clips. See [SoundRepository](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#sound-repository) for more info |

*Exposed Methods*
| Type | Method | Description |
| -- | -- | -- |
| void | LoadAudio(string? newAudio) | Loads an audio repository from newAudio or from the _audioPool if null |

# Footstep Controller
Extends MonoBehaviour

*Summary*<br>
Controls the footsteps of the player (or NPC). Floor types are currently hardcoded in the [SoundRepository](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#sound-repository).

*Exposed Fields*
| Type | Field | Description |
| -- | -- | -- |
| float | StepRate | The speed at which steps are played |
| float | GroundCheckDistance | Adjust so that 'IsGrounded' is false during a jump | 
| bool | isPlayer | True if this is the player character. If Configured, this will changed the behavior of the Sound Repository |

# IAudioPlayer
Interface

*Summary*<br>
Interface for an Audio Player.

# Loop Sound
Extends [BasicSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#basic-sound)

*Summary*<br>
This will loop through sounds instead of picking them at random like a [BasicSound](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#basic-sound). use the NextIndex() function to go to the next sound.

*Exposed Methods*
| Type | Method | Description |
| -- | -- | -- |
| void | NextIndex() | Changes the clip to the next sound in the repository |
| void | SetIndex(int newIndex) | Sets the current index to newIndex |
| int | Count() | Returns the number of sound clips in the repository |

# Sound Repository

*Summary*<br>
This class loads AudioClips from our Database of file locations. If the toolbox is used, you can grab a copy of this class via `Toolbox.Instance.SoundPool`.

*Exposed Methods*
| Type | Method | Description |
| -- | -- | -- |
| List<AudioClip> | GrabBakedAudio(string location) | Returns a list of audio clips from the folder location provided. They should be in "Resources/Audio" |
| List<AudioClip> | GrabLiveAudio(string location) | !! Currently Not Implemented !! Returns a list of audio clips from the folder location provided. They should be in "StreamingAssets/Audio" |
| string | static EnviromentalSoundBank(Enviroment.Material enumm, bool? isAnimal) | Returns the file location of the footstep audio based on the material enumm. May take into account the second parameter to change the audio location. This is currently hardcoded. |

# IMaterial
Interface

*Summary*<br>
Basic interface for sound materials. 

# Material 
Enum

*Summary*<br>
The materials the environment may be made out of. Good use for sound implementation.

| Name | Value |
| -- | -- |
| None | 0 |
| Grass | 1 |
| Tile | 2 |
| Wood | 3 |

# Surface Material
Extends MonoBehaviour<br>
Implements [IMaterial](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine#imaterial)

*Summary*<br>
Stores the material of an object.