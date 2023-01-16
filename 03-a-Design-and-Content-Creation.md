A lot of the application's content was created by the team themselves. This was beneficial for the goal to learn about the whole game development process. The environment, a large part of the assets and almost all UI elements were created by them. 

## Environment
The environment contains a ground plane, a house with four rooms and furniture within it. Using Fusion 360, various versions of the house shell and detailed kitchen furniture were created. 
<img width="1024" alt="Screenshot 2023-01-17 at 1 07 51 AM" src="https://user-images.githubusercontent.com/49235802/212754417-2eb55aef-c4d5-49c7-b324-52f3af1cf076.png">

These were then imported into Unity as FBX and in the later stages of the project enhanced with textures for the floor and surfaces. In order to improve the immersive effect,a  few wall decorations were also added in the kitchen environment.

Later after usability testing, the ground structure (a floating rock) and a lot of the bedroom furniture were added from free online asset libraries because the team wanted to work more efficiently now. Few came with a fitting texture, others were completed by adding one in Unity. 
## Assets
The objects used by users as visual cues to remember a term is called “Lociassets”. After analyzing the target group it was decided to move forward with Multicolor 3D lociassets, as it iss more relevant to users. 
Ideation and research phase 
Each physics formula was broken down into terms, arithmetic operators, and coefficients. For each of these values, approximately 9 relevant objects of the real world were selected. Some of them were more true to the meaning, some were fun and some matched by their starting letter and function. 		
brainstormed ideas for “force”
<img width="570" alt="Screenshot 2023-01-17 at 1 08 28 AM" src="https://user-images.githubusercontent.com/49235802/212754489-e03aba78-7036-4508-ac65-08edb9085946.png">

## Assets survey
To narrow down which assets to build as 3D objects the team created a quantitative survey among potential users.. There were 13 participants in the study who were asked to choose the top 3 most relevant loci assets per term. The results of this survey are attached in the appendix.
<img width="993" alt="Screenshot 2023-01-17 at 1 09 18 AM" src="https://user-images.githubusercontent.com/49235802/212754594-0da5b38b-8d14-446e-93de-ede8aaaa5beb.png">
## Modeling
Blender was used to newly model 20 lociassets and tweak 16 pre built models, and then defined materials for them. 
Although limited basic knowledge of Blender was present, more proficient ways of modeling, shading, meshing, and material designing were learned and incorporated.. Models include single-material models, multi-mesh models, and photo-realistic models.                                                                the “volleyball” asset in Blender 3D
## Asset migration to Unity
All the lociassets were bundled together as a package and imported to Unity. There multi-mesh loci assets such as glass, clock, and many more materials were created accordingly and applied. For photorealistic loci assets such as a boulder, a Groot figurine, and globe materials, textures were imported and defined. As except principle shader some other complex materials were not supported while importing to Unity and redone again for a few material parts.
an overview over all the assets
In Unity, all of the assets were relevantly resized according to real-world environments.Following this, every asset was positioned to fall on the kitchen table while spawning on selection. 

Additionally, colliders were defined:
* Box colliders for lociassets and a few kitchen instances.
* Mesh Colliders for floor and Kitchen slab.
* The rigid body component for lociassets and Table.
* User Interactable components were linked with respective scripts.
## UI
A 3D UI canvas with UI components was used for user guidance throughout the mind palace building process. This structure contained buttons and text. Then the team added a board 3D model as a background, applied textures, and designed different UI canvases according to the state of the process.  The TextMeshPro library is used for the compatibility of text with 3D objects.
![Screenshot 2023-01-11 172023](https://user-images.githubusercontent.com/49235802/212754661-bab4660c-75b5-4749-ba06-4222257da5ec.png)
