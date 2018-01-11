## Opening UI

1. Navigate to localhost:3000/plugin-manager after launching microdrop. 
2. Enable the extensions you like
3. Navigate to localhost:3000/display

## Running a video feed

1. Connect the dropbots webcam to your computer and reload the page
2. Focus on the device-ui-plugin, you should see a video feed
3. Select "display-anchors" on the top right of the device-ui-plugin
4. Hold "shift" and slowly move one of the anchors to adjust the view window
5. Unhold "shift" and again slowly move and anchor to adjust its pivot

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

