The new sound system is broken down into 3 main parts:
1. A Player where all sound is funneled through.
2. A Source where sounds are loaded from files or from the internet.
3. Some form of container/structure that houses sounds and the logic to play those sounds.

We will lightly go over each of these sections in this document.

# Index
* [Audio Player](#Audio-Player)
* [Sound Sources](#Sources)
* [Sound Containers](#Containers)

# Audio Player
The AudioPlayer component is the base component that helps interpret and play all containers and audio sources in this engine.

Within the Audio Player Component, you can set up your containers under the ResourceList property.

![Image of audio player component's resource list](https://placekitten.com/500/300)

*For details on the different properties any container can have, please refer to [Containers](#Containers).*

Within this menu, you're able to set the global volume of the player via `Player Volume`.

The `OnPlay` and `OnPlayEnd` events are exposed which will run when audio begins to play and when audio stops playing respectively. This refers to playing the entirety of a container as opposed to playing just a single audio clip that may be inside of a container.

## Technical Jargon
The `Sound.Player.AudioPlayer` class has several exposed properties and methods you can use to know what's going on and to interact with.

| Property | Type | Description |
| --- | --- | --- |
| IsPlaying | bool | Is true when audio is being played. |
| IsDelayed | bool | Is true when the player is still working on playing audio but is delayed and waiting to start the next clip. |
| Volume | float | The volume of the audio player. This should range from 0-1. This will cascade down to the clips. |
| OnPlay | UnityEvent | This event is called when the audio player starts playing a new sound container. |
| OnPlayEnd | UnityEvent | This event is called when the audio player stops playing its last sound container. |
| Container | ISound | This is the sound container that will be played by default. This can be modified in the inspector. |

| Method | Return Type | Description |
| -- | -- | -- |
| Play() | void | This will play the audio from the currently set container. This will not run if the player is playing. |
| Play(bool force) | void | This will force the current container to start regardless of playing status if `force == true`. |
| Stop() | void | This will signal the container to stop the currently playing audio. |
| Pause() | void | **Untested.** This will pause the playing of audio. |
| UnPause() | void | **Untested.** This will unpause the playing of audio. |
| PlayOneShot(string resourceAudioLocation) | void | **Obsolete** This will load the audio resource list and put it in a random container, then play that container. This method should not be used as it will cause lag when loading audio into memory. |
| PlayOneShot(ISound container) | void | Plays the container as a one-shot. |
| LegacyResourcePlay(string resourceAudioLoc) | void | **Obsolete** This method will be removed in the future but is here as compatibility from the old audio system. |

# Sources

# Containers