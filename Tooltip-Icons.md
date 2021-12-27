This page is dedicated to how to replace action prompts with icons in a TMP asset.

# The Problem
When trying to tell the player what button to press, we may not know what device they are using to play the game. This data is all handled by Unity's New Input System, so all we know is when they press the right button.

As a result, we have a hard time telling the player to press "WASD" to walk (as an example). If we were on a controller instead, we might want to tell them to use the Left Stick instead.

# The Solution
The solution to this is the Tooltip Icons script (in combination with the input context script). We can tell the player to run an action (like "Move") without specifying the device. This means if we put in "{move} to walk around" then this script will replace "{move}" with "WASD" on a keyboard and "Left Stick" on a gamepad.

All of these actions are based on the Input Actions defined in the Input Actions scriptable object. In our project, that asset is located at `Assets > InputActions > Interact`.

# Basic Usage

To replace a TMP text object with these strings/icons, we'll need to add the TooltipIcons script to the same gameobject.

![Example Gameobject Image](https://raw.githubusercontent.com/sim2kid/Strange-Cargo/main/Wiki%20Images/TooltipIconExampleGameobject.png)

After doing so, we can now convert actions into icons. To do so, all we need to do is specify the action inside of curly brackets {}.
As an example, we can write "Use {move} to move" where "{move}" is referencing the move action.

![Example Action Before Run](https://raw.githubusercontent.com/sim2kid/Strange-Cargo/main/Wiki%20Images/TooltipIconBasic.png)

Then when we run the game, the {move} section will be replaced with "WASD Up Left Down Right" which is the full move action.

![Example Action After Run](https://raw.githubusercontent.com/sim2kid/Strange-Cargo/main/Wiki%20Images/TooltipIconBasicInAction.png)

This will work nicely for single button actions (like a gamepad's movement) but looks bad when using a combination of keys. Because of this, we have options to refine what buttons are shown and when.

# Using Options
There are only a few different options which are listed below. Each one will help refine what buttons to display and in what context to display them.

An option can be applied by using option=value. You separate options with a space, but you can't have a space between the = sign.

We will use the "Move" results for the Keyboard as the base example. Its default output is "WASD Up Left Down Right".
| Option | What it Does | Example Usage |
| -- | -- | -- |
| Start | At what index to start listing buttons. This is 0 by default. | {move start=4} => "Up Left Down Right" |
| End | At which index to end. The default is the max length of buttons. | {move end=4} => "WASD" |
| Length | The number of buttons to display after the start. This will override the End option. | {move start=2 length=4} => "SD Up Left" |
| Index | The single index of the button to display. This will override the Start, End, and Length options. | {move index=6} => "Down" |
| Scheme | What schemes/device types should this option be shown. | {move scheme=keyboard} will only show with Keyboar&Mouse play. {move scheme=!keyboard} will always be shown excluding Keyboard&Mouse play. |
| Device | What specific device should this option be shown. | {move device=playstation} will only show on a PlayStation controller. {move device=!xbox} will always be shown excluding Xbox controllers. |
| Tint | The about that the Vertext Color will influence the icon. By default, this is 0. This is a range from 0 to 1. | {move tint=1} will fully change colors while {move tint=0} will stay the original icon color.

## Examples
Here's an example of how to use these options to make input look coherent for the case of "Move"

Setup:
```
{move scheme=keyboardmouse end=1}{move scheme=!keyboardmouse index=0}
{move scheme=keyboardmouse start=1 end=4}
```

Using a Keyboard & Mouse:
![Keyboard Running Example](https://raw.githubusercontent.com/sim2kid/Strange-Cargo/main/Wiki%20Images/TooltipIconKeyboardExample.png)

Using a Playstation Controller:
![Gamepad Running Example](https://raw.githubusercontent.com/sim2kid/Strange-Cargo/main/Wiki%20Images/TooltipIconPlaystationExample.png)