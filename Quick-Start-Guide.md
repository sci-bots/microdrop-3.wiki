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
