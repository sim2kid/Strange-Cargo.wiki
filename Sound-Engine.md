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


# Sources

# Containers