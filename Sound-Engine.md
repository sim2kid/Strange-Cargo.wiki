Looking for the old sound engine? That's [kept here](https://github.com/sim2kid/Strange-Cargo/wiki/Sound-Engine-OLD)!
# About

The new sound system is broken down into 3 main parts:
1. A Player where all sound is funneled through.
2. A Source where sounds are loaded from files or from the internet.
3. Some form of container/structure that houses sounds and the logic to play those sounds.

We will lightly go over each of these sections in this document.

## Table of Contents
* [Audio Player](#Audio-Player)
* [Sound Sources](#Sources)
  * [Internal Sources](#Internal-Sources)
    * [Silent Source](#Silent-Source)
    * [Sound Clip](#Sound-Clip)
    * [Resource Clip](#Resource-Clip)
    * [Resource List](#Resource-List)
  * [External Sources](#External-Sources)
* [Sound Containers](#Containers)
  * [ISound](#ISound)
  * [Random Container](#Random-Container)
  * [Sequence Container](#Sequence-Container)
  * [Switch Container](#Switch-Container)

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
| Container | [ISound](#ISound) | This is the sound container that will be played by default. This can be modified in the inspector. |

| Method | Return Type | Description |
| -- | -- | -- |
| Play() | void | This will play the audio from the currently set container. This will not run if the player is playing. |
| Play(bool force) | void | This will force the current container to start regardless of playing status if `force == true`. |
| Stop() | void | This will signal the container to stop the currently playing audio. |
| Pause() | void | **Untested.** This will pause the playing of audio. |
| UnPause() | void | **Untested.** This will unpause the playing of audio. |
| PlayOneShot(string resourceAudioLocation) | void | **Obsolete** This will load the audio resource list and put it in a random container, then play that container. This method should not be used as it will cause lag when loading audio into memory. |
| PlayOneShot([ISound](#ISound)container) | void | Plays the container as a one-shot. |
| LegacyResourcePlay(string resourceAudioLoc) | void | **Obsolete** This method will be removed in the future but is here as compatibility from the old audio system. |

# Sources
Sources can come from one of two places. From an internal asset (The resources folder) or from an external source (StreamingAssets and Internet).

For the different parameters a source can have, please refer to [ISound](#ISound).

## Internal Sources
### Silent Source
A silent source is just a sound that only has delay and loop. No actual audio is loaded or played.

### Sound Clip
A Sound Clip is just an audio clip from anywhere in the Assets folder. 

### Resource Clip
This is a clip from a specific path in the Resources folder. The Resource path will start looking anywhere within a `Resources/Audio` folder.

If you have a clip at `Assets/Resources/Audio/Folder/Clip.mp4`

You will set the audio file to `Folder/Clip`.

### Resource List
A resource list will act like multiple SoundClips at the same level as this sound. 

This will load audio from a `Resources/Audio` folder.

If you have a directory full of clips at `Assets/Resources/Audio/Folder/AllOfMyClips`

You will set the path to `Folder/AllOfMyClips`.

When put into a container like a random container, the random container will treat the Resource List as multiple Sound Clips.

## External Sources
As of now, no external sources have been written for this engine despite it being possible within the workings of the database. If needed, please make an Issue requesting it and it'll get added.

# Containers
A container is a sound that's made up of other sounds. The important part is how each of those other sounds is chosen to be played. A container can hold other containers and [sound sources](#Sources) as well.

## ISound
All sounds in the engine are using the ISound interface to know what is what.

To make sure all sound clips are loaded into the game, run `ISound#Prime()` to prime the sound. This will work for every item in a container, so only the topmost sound needs to be primed.

Each ISound has a few values that can be modified to change the properties of a sound. All of these modifications cascade through a container. That means that if a Random Container's volume is set to 0.5, all of its children will play with the max volume being 0.5 as well. If a child has a volume of 0.5 as well, then its volume played volume will be 0.25.

Most of these properties will be made up of a random component and a base value. If you have a Delay with a value set to 5 and a random component set to (Min -2, Max 2), then your final output will be a range between (Min 3, Max 7). 

| Property | Description |
| -- | -- |
| Volume | Will set the volume that audio will be played at. This should be between 0 (0%) and 1 (100%). |
| Pitch | The pitch (and subsequently speed) of the audio that can be played back. This should be between 0 (0%) and 2 (200%). The default pitch is 1. |
| Delay | How long in seconds before the next clip plays. This is set to 0 by default but can be increased to any length of time. |
| Loop | The number of times the sound should be played. This will get rounded to the nearest integer. This should be at least 1 if you want the audio to play at all. You can also set this to -1 to loop forever. |

## Random Container
The random container will pick a random [ISound](#ISound) from its children.

There are no special features with a random container.

## Sequence Container
A sequence container will play all of its children in order from start to finish.

There are no special features with a sequence container.

## Switch Container
A switch container will play from an [ISound](#ISound) from its children based on the `Selection` number it has been given.

The `Selection` refers to the index of its internal list of containers.

Immagine a switch container contains the following:
0. Random Container (Hive Noises)
1. Sound Clip (Bees Buzzing)
2. Sequence Container (Bees Talking To Eachother)

`Selection` would refer to the index listed next to the containers above. If selection is 0, then Hive Noises would be played. If selection is 2, then Beez talking to each other will be played. If selection is less than 0, it will be clamped to 0. If selection is greater than the list, it will be set to the last element in that list.