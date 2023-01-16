# Development

Through the development of their own software snippets the team was able to create meaningful interactions and achieve functionality according to the concept.

## Architectural Diagram
![ar-vr-thi-app](https://user-images.githubusercontent.com/49235802/212754782-46c56e0d-34c2-43e5-89ad-69686ae43b95.jpg)


<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f641b4e6-7fff-8983-040d-b119e3159d83"><h2 dir="ltr" style="line-height:1.7999999999999998;text-align: justify;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Classes and Functions</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

sceneChanger | a class that is used to change the canvas scene depending upon the user's action.
-- | --
changeScene() | move to next requested UI Canvas
loadRequiredAsset() | activate an asset that the user wants to interact with

</div><br /></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-82c06c65-7fff-e84a-765a-e6804af0e22f"><div dir="ltr" style="margin-left:0pt;" align="left">

Simple Tooltip | this class as the name suggest is used to show a tooltip when hovered over the gameObject or Asset. Singleton Pattern is used in this script to make sure only one tooltip is visible at a time.
-- | --
simpleTooltipstyle() | In this method, it defines the style, visualization, and aesthetic of the tooltip.
onPointerEnter() | this tells that raycast is entered on the asset and the tooltip can be displayed
onPointerExit() | this tells that raycast is exited and hide the tooltip

</div><br /><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The tooltip works on the principle of hovering. The hovering effect is achieved by using two event methods of pointerEventData.</span><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">InfoLeft and Info Right. In this project, we use InfoLeft i.e. information on the left-hand side for addressing the term for which the asset is used.</span></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">InfoRight i.e. information on the right-hand side for addressing the name of the asset.</span></p></b><br class="Apple-interchange-newline">

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-216e752f-7fff-26e2-0f30-295134c64242"><div dir="ltr" style="margin-left:0pt;" align="left">

Outline | this class is used to attach an outline to a selected asset. This helps the user to understand that the requested asset is available.
-- | --
Outline Mode | which tells the mode to apply for a particular asset
Outline Color | allows selecting the color for the outline
Width | allows the thickness of the outline to increase or decrease

</div></b>


UICanvas Manager: It acts as a GameManager GameObject for the whole process. It dictates the user's action and contacts the sceneChanger to indicate the action to perform.
It keeps an eye on the action performed on the UI and decides the next appropriate stage. Once the process is finished it tells sceneChanger to load the final scene.
The main function of this GameManager is it not only tracks the whole overarching process, or the user is in which phase but also keeps track of a particular action phase until it is completed.

AudioSource: As the user is oftenly interacting with UI, audio source is added to give feedback of appropriate selection.

# Multi User Interaction
As suggested, the team used PUN Photon - Unity Networking to implement a multi user functionality. This allows multiple users to interact in one loci space and also includes voice chat.
## Setup
We have created an account on Photon. For this project, we required 2 channels. Once for networking and the other for voice. We activated both channels and assigned our app ID.
Initial interaction
Two or more users can join the room simultaneously. They can move around and take a look at the environment. The voice channel helps them to discuss. The first player who joins is the host and all others who join are participants.
## Interaction with assets
When multiple users are interacting in an environment, the host can interact with the UI. On discussing with fellow users they can request an asset resembling the term they want to code. Any one of the users can pick up the asset and place it as per his choice. The asset will move and position all other users as well. They can put forth their view and come to a conclusion about the final placement of the asset.
# Development of Interaction
NetworkManager - It is a game object which is used to synchronize the particular node with photon status.
NetworkVoice - It is a game Object which accesses the photon voice network and has a recorder to store and signal the user's voice.
Photon as a package provides different libraries. For the Interaction, the classes used are
Photon View() - it acts as a container to observe the different actions like transform or movement.
Photon Transform View() - it is used to synchronize the position, rotation, and scaling of an object.
Photon Rigidbody View() -  it is used to synchronize the velocity of the asset moved.

