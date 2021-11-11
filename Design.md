## Welcome to the game design wiki for Strange Cargo. 
Strange Cargo is a game inspired by the likes of Nintendogs, Animal Crossing, and others. Take care of special monsters and make lifelong friends at the Strange Cargo Adoption Center.

## Pet Generation
Strange Cargo uses a unique system for pet generation. Instead of having fully connected models and finite textures for pets, randomization is deployed to allow for unique animals to care and love. This design is used to allow for a sense of individuality when playing the game. A pet that your friend has may nearly be impossible to be naturally generated in your game. This is done by separating the pet model into sections that are stitched together upon generation. In addition to this, specialty textures are used to allow for a variety of colors pallets to be applied to your pet at a randomized scale.

![](https://github.com/sim2kid/Strange-Cargo/blob/main/Wiki%20Images/Strange%20Cargo%20Style%20Wiki%201.png?raw=true)

All of the categories circled above are parts that are randomized per pet. This is achieved by using the same rig and modeling new parts to their respective bone. After being modeled, these respective body parts can be randomized to the model upon runtime, creating a unique final product. 


## Pet Care and Needs
Your pet's needs work on a metered system that is measured by points. For example, your pet has a maximum meter of 200 social points. Naturally, this meter starts out maxed out at 200 but will decay over time. In order to keep your pet happy you need to keep their stats up, or in some cases down. Playing with your pet via various interactions will raise their social by set values. Scratching your pet on their head may give your pet 25 social points on their meter while playing fetch with them may give them 50. The main gameplay loop Strange Cargo has to offer is interacting with your pet to keep them happy. Their happiness allows you to progress in the game (_see General Gameplay_). Sometimes actions you may take to change one stat will affect another. An example of this is your pet using the bathroom. If you pet needs to go outside to go potty, their bladder stat will be lowered but so will their hygiene. Your pet having a low bladder is important but so is keeping their hygiene up. Taking care of your pets with these needs that interact with each other may seem simple at first but can become a challenge the more creatures you take on.

An example interaction with your pet and their needs would be feeding them. Giving them a serving of food may lower their appetite by 100 points while they're eating. To further this, giving them a serving of water would decrease it by another 50. In turn, these two actions raise the bladder stat by 50 over the course of these actions. 

Overall, Strange Cargo's pets have 6 stats:
* Appetite
* Bladder
* Social
* Energy
* Happiness
* Hygiene

![](https://github.com/sim2kid/Strange-Cargo/blob/main/Wiki%20Images/Needs%20Diagram.png?raw=true)

![](https://github.com/sim2kid/Strange-Cargo/blob/Level-Design/Wiki%20Images/Strange%20Cargo%20Needs%20Demo.png?raw=true)

As seen in the picture above, these stats interact with each other. Mastering the balance of these interactions between multiple parts is the key to running a smooth, but strange adoption center. 

## Environment Interaction
The way the player interacts with the environment is a little different than most simulation games. Our goal is to create something we call 'pick up and play' where a majority of the items you interact with are not abstracted, but something that exists in the environment at all times. This means when you start to buy items for your pet, such as food and toys, they don't exist in a menu, but in the 3D environment itself. This allows for high immersion and plays into the general structure of the day, which is a day by day structure with fixed day lengths. 

This structure does have its advantages as well as its disadvantages. It can easily be ported to VR, which is something that would mesh well with the game style. A downside is having to carry around necessary tools all the time. In order to check in on your pets stats, you must bring a clipboard up to them which displays the information you need. Having to have this on you at all times would be frustrating because it would have to be picked up and set down anytime you would need to perform an action. This is circumvented by having the clipboard on your character at all times but out of site when needed. The clipboard can be summoned on your offhand, allowing you to view information while continuing to perform actions. 

## Art and Style

### Models
Models will be relatively simplistic and low detail, but not low in quality. Clean curved lines allow for an animated yet simple look. This relates well to the cute chibi-inspired artstyle the game is aiming at. Due to us wanting to use the same skeleton for our ‘generated’ models, extra details outside of our set rig on models will not be animated. This will also cause all varied body parts made to have to be tailored to one rig. Multiple types of each body part are to be made and randomly combined to create a unique creature.

### Texturing
Texturing will be similar to our style of modeling - clean and curved lines. Colors will include the use of pastels and general use of light gradients. For the creature's model, most detail will be found in the texture. This texturing will be flat but allows for definition to be shown via bump mapping as shown below. Head models will be smooth and lack features as they will be added on in texture - mouth and all. 

For expressions, there will be light animations made via swapping out facial textures. For our purposes, since fur color is randomized, faces will be a transparent png of just the facial features laid on top of randomized fur color, unlike the images below that include the fur texturing with the face texture. This technique along with the style of the texture gives off a fun, cartoonish vibe to the character. 

![](https://github.com/sim2kid/Strange-Cargo/blob/main/Wiki%20Images/Face%20Demo.jpg?raw=true)


### General Art Direction

Since the creatures being taken care of in this game are monsters, there are less limitations made to body part creation. This can include things as crazy as a tentacle mohawk or as tame as cat ears. The overall aesthetic for the creatures can best be described as chibi. This can be further summed up as cute, oversized, exaggerated, and soft. 

## General Gameplay (Day structure and general format)



