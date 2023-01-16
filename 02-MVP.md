# MVP
Because of the timeframe, the team decided to set focus on just the most important elements of the concept. These contained: Building and editing a simple mind palace about one specific topic in a building with 2-3 rooms. Testing the knowledge was also seen as mandatory but later dropped when it became visible that multiplayer interaction was more important. 
The content was agreed on to be basic physics formulas, as they are sufficiently abstract and clearly separable enough to serve as examples for this project.

## Activities and Interactions
Based on the basic idea, the team developed the UI click prototype and storyboard mentioned above. From this point they thought further about the activities and interactions of the user with the VR environment.
For the implementation of the flow and activities, Prof. Joed suggested sketching an architecture diagram.

# Setup
Before the user enters the environment to create the mind palace, all the city assets,  and environment prefab are loaded. The environment and assets are created in prefabs so that it is reusable.

## Initial Interaction
When the user enters the environment, on the wall he can see the list of equations that can be mind mapped in the locispace. With the controllers, the user can select the equation that he wants to study.

## Interaction with Assets
On proceeding with the equation selection, the user is given the choice of assets that he relates to the term. For example in a force equation, on selecting the term half (½) user is given the option of assets - half-filled cup, dwarf, sliced pizza. On selecting any one of the options a GameObject asset falls on the table. User can grab, hold and pick up the asset and place it inside the room wherever user feels it is suitable and maps it with their chain of thoughts.

## Final Interaction
The user continues to collect the assets for each term in the equation. In the final phase, the user can move and place the assets as he desires. Even if the user forgets the symbolism of the asset, he can hover over the asset to get the tooltip of information. For eg: the user hovers over the dwarf asset to learn “Half-> ½  Dwarf”.
Once he is satisfied with the positioning and placement of the asset, he then memorizes and saves the progress.

<img width="1116" alt="Screenshot 2023-01-17 at 1 05 34 AM" src="https://user-images.githubusercontent.com/49235802/212754157-5766045b-b66f-4589-85bf-069e53dda8b9.png">
