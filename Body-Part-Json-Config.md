# Json Config
All body parts require a Json config in the same directory as the GLFT file for the part.
These configs tell us details on how to implement each body part and what other files are compatible with the body part.
Since these configs supply the texture files, they are required to load a body part into the game.

Other notes on part importing:
* All creatures are imported Bodies first. 
  * The order is Bodies, Ears, Heads, BackLegs, then FrontLegs. These will always be loaded if possible.
  * These parts will be random for their load, but load in this order. Accessories, Hats, Horns, Masks, then Tails.
* Armatures must have their position properly set on the Body object. Everything else must be placed as if it was using the body armature.
* Some creatures may have small or large bodies. Make sure self-made parts will extend far enough into the body to prevent floating parts.
* All creature parts should be placed in their standard position so accessory assets will be properly placed on the body.
  * These parts can later be moved via the bone they're attached to using the "Offset" config option.

## Table of Contents
* [Config Variables](https://github.com/sim2kid/Strange-Cargo/wiki/Body-Part-Json-Config/#variables)
* [Shader Enum](https://github.com/sim2kid/Strange-Cargo/wiki/Body-Part-Json-Config/#shader-enum)

# Variables
| Name | Type | Example | Description |
| -- | -- | -- | -- |
| Shader | Int | `"Shader": 1` | This field allows you to set the shader-based off on predefined shaders. The available shaders are listed in the [Shader Enum](https://github.com/sim2kid/Strange-Cargo/wiki/Body-Part-Json-Config/#shader-enum) down below. |
| Patterns | Array of Strings | `"Patterns": [ "Koi.png", "Fox.jpeg" ]` | This field references files in the **StreamingAssets > Texture** folder. These are images that can be used as the part's pattern. All of these images must be RGB defined as they will be converted into random colors at the start of the game. The currently supported formats are PNG, JPG, and JPEG. PNG is desired for its alpha channel. |
| PatternList | String | `"PatternList": "KoiPatterns"` | This field references folders in the **StreamingAssets > Texture** folder. These folders and their contents will be added to the `Patterns` array listed above. This is not recursive. |
| Scale | Float | `"Scale": 0.1` | (Obsolete) This field only works on a Body bodypart since this is the root of the creature. This field may be overwritten after the game loads and should not be used to change the creature's size. If you are making your own body parts, please use one of the models already created as a reference for size. |
| Sound | String | `"Sound": "Footsteps/Fish"` | (As of v0.1.24) This field is only loaded for legs. It designates the footstep profile to use. These sounds are loaded from the **StreamingAssets > Sound** folder. So, **StreamingAssets > Sound > Footsteps > Cat** would be written as `"Footsteps/Cat"`. |
| Offset | Array of 3 Floats | `"Offset": [0, 0.9, -0.21]` | The offset allows you to move a bone (defined in OffsetBone) any distance in meters. This is useful if the head or other object you made needs to be adjusted from the standard position to its final position. |
| OffsetBone | String | `"OffsetBone": "joint_head"` | This lists the name of the bone that should be offset with the "Offset" property. Make sure you use a standard bone or this process may fail. | 
| Eyes | String | `"Eyes": "honsey-eyes.gltf"` | On a head, this mesh will be used for the Eyes. | 
| Mouth | String | `"Mouth": "honsey-mouth.gltf"` | On a head, this mesh will be used for the Mouth. | 

## Example Config Files
<details>
<summary>Offset Example</summary>

```json
{
    "Shader": 1,
    "Patterns": [
        "gloo.png"
    ],
    "Offset": [0, 0.05, 0],
    "OffsetBone": "joint_head"
}
```
</details>
<details>
<summary>Footstep Profile Example</summary>

```json
{
    "Shader": 1,
    "Patterns": [
        "gloo.png"
    ],
    "Sound": "Footsteps/Hooves"
}
```
</details>
<details>
<summary>Another Basic Example</summary>

```json
{
    "Shader": 1,
    "Patterns": [
        "ramy.png"
    ]
}
```
</details>

## Important Notes with Json Files
* Jsons need to always start with **{** and end with **}**
* All fields should be separated with a **,** and the last field should not have one.
* All strings need to be inside of quotes `"String"` but Ints and Floats (numbers) should be outside of them.
* Arrays are enclosed by Square Brackets **[]** and should also have their contents comma separated

See the examples above if needed.


# Shader Enum
This is the list of all the built-in shaders. If the shader is for some reason not available in-game, the "Creature" shader is used by default.
| Shader | Int | Details |
| -- | -- | -- |
| Default Lit | 0 | This is the default lit Unity shader. If a shader number can't be found, this is what's used. |
| Fur | 1 | This shader has two options. Anything with alpha over 50% is rendered as horns while anything with alpha under 50% is rendered as Fur. |
| Scales | 2 | Currently not implemented (as of v0.1.24). Will default to Lit. |