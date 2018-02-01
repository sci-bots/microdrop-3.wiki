# Install Microdrop 3

1. [Download and install Microdrop 3](#1-download-and-install-microdrop-3)
2. [Launch Microdrop 3](#2-launch-microdrop-3)

## 1. Download and Install Microdrop 3

Ensure you have nodejs installed on your computer (found here: nodejs.org)
Ensure you have git installed on your computer (found here: https://git-scm.com/downloads)

Run the following:
```
git clone --recursive https://github.com/sci-bots/microdrop-3.git
cd microdrop-3
npm run bootstrap
npm run build
```

## 2. Launch Microdrop 3
From inside the microdrop-3 repository, run the following:
```
npm run start
```
Then navigate to [localhost:3000](localhost:3000) in your web browser


# Connect DropBot

## Run the on-board hardware diagnostic tests

(TODO)

## Attach webcam

(Same)

## Insert DMF Chip

(Same)

# Align webcam to drawing device

1. Navigate to localhost:3000/display
2. In the panel titled "device-ui-plugin" select "display_anchors" in the top right control panel.
3. The goal is to align particular areas of the device displayed in the camera image to the simulated device displayed in microdrop. 
* i. Move a red box to a point of interest on the camera image (I recommend the corner of a reservoir fluxel)
* ii. Hold shift, and the box should turn green
* iii. While holding shift move the box, and the camera should morph. Move the box until the point of interest in the camera feed aligns with the point of interest on the rendered device. For the first box, the device will appear incredibly skewed; so no sweat
* iv. Let go of shift, and repeat steps i-iii for all three of the remaining boxes
4. un-check display_anchors in the control panel on the top-right of device-ui-plugin

# Loading liquid onto the chip

1. Click on a reservoir fluxel with your mouse to turn it on
2. Pipette 6uL of fluid onto the active fluxel

## Controlling fluxels

1. Focus on the device-ui-plugin view
2. Select a fluxel to turn it on, and shift-click to select it
3. When a fluxel is selected, use the arrow keys to select it's neighbors (for easier drop control)
4. Select a fluxel again to turn it off
5. Right click and select "Clear electrodes" to turn of all fluxels

## Drawing routes

1. Click and drag from one fluxel to another to draw a route
2. Alt-Click (or Option-Click) a route to select it
3. Use the focus on the state-saver ui plugin and activate the selected-route view to modify the routes properties
4. Transition Duration MS will change the speed the route is executed
5. Num Repeats will cause the route to execute N number of times (only if the route is looping)
6. Repeats Duration Seconds will cause the route to repeat until the duration is achieved (only if the route is looping)
7. Right click and select "Execute Route" to make it run

## Writing multiple steps

1. Focus on the State-Saver ui plugin
2. activate the Steps View
4. Turn on the routes and electrodes you with in the ui and click "Create Step"
5. Clear the previous routes and electrodes, and draw another set. Click "Create Step" again
6. Click the menu icon next to the first step (second button) and select "Load Step" to make it load again
7. Reopen the menu and select "Execute" to make it execute all steps starting from this step
8. Reopen the menu and select "Remove" to delete the step
9. Select the anchor button (first button) next to the menu icon to draw the steps around in order to change their order


