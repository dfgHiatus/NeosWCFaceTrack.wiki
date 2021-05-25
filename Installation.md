# Installation
## Step Zero: Getting WCFaceTrack to Work

This page covers the installation process for avatars within NeosVR. This section presumes you have a running copy of WCFaceTrack, and a basic knowledge of NeosVR tools (such as the NeosVR Developer's ToolTip).

## Step One: Getting a copy of the WCFaceTrack Installer
To get a copy of the WCFaceTrack Installer, copy and paste this URL into the NeosVR Window: neosrec:///U-dfgHiatus/R-894c9457-dbf8-4049-82ab-d34087e3b875

It will spawn the public folder "dfg's Contraptions", which contains the WCFaceTrack Installer under:
dfg's Contraptions / Logix and Tools / DIY Eye and Face Tracking / WCFaceTrack Installer

Double click it to spawn it into the world.

## Step Two: Using the WCFaceTrack Installer

Take a second to admire the marvelous UIX canvas that has just spawned out in front of you. Next, use a Developer's ToolTip to inspect your avatar and locate your Visemes/Blendshapes (typically found under your Avatar's Body). 

From here, drag your desired Visemes onto the UIX canvas. You'll see the canvas buttons turn green when they've been inserted, you can always undo a placement if you make a mistake.

You don't need to fill out all of the slots! Here is a list of all supported WCFaceTrack Visemes:

|Expressions	|Expression Description|
|-------|-----------------|
|`Blink Left`	|Opening/closing the left eyelid|
|`Blink Right`	|Opening/closing the right eyelid|
|`Mouth Small`	|Making a pouty face/puckering the lips|
|`Mouth Wide`	|Stretching the lips horizontally, ear to ear|
|`Mouth Open`	|Opening the jaw|
|`Mouth Closed`	|Closing the jaw with some effort. Not to be confused with a neutral expression|
|`Eyebrows Up`  |Raising the eyebrows|
|`Eyebrows Down`  |Lowering the eyebrows|
|`Eyebrows Angry`  |Furrowing the brows, an angered expression|
|`Eyebrows Angry`  |Softening the brows, an saddened expression|

|Other fields |Descriptions|
|-------|-----------------|
|`Gaze`  |What your eyes are looking at. This will always be the Eye Manager Slot Rotation|
|`Gaze Sensitivity`  |A measure of how sensitive the gaze detection is on an XY place. *Unless you absolutely have to, don't modify this.*|
|`Head Proxy Target Rotation`  |The forward direction of your head. This will always be the Head Proxy Target Slot Rotation|
|`IK Solver Head Target` |The Head Target Slot under the Avatar's IK component. This is experimental, you can leave this empty|

## Step Three: Final Touches

Once you have dropped all of your desired Visemes onto the Canvas, you're ready to setup! There are 2 final things to do here:
1) While *in the avatar*, click on the "Setup!" button at the bottom. 
2) If you specified the "IK Solver Head Target", you'll need to click the button once after Setup. Weird but that's the only way we can set this up realistically ¯\_(ツ)_/¯ 

## Step Four: Done!