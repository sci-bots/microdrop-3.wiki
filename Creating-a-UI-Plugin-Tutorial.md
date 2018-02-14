# MicroDrop By Example - Creating a State Manager

This tutorial provides an overview of developing MicroDrop Applications (µApps) for Digital Microfluidics Platforms.

## What is Digital Microfluidics?

Digital Microfluidics, also known as: Liquid Processing Units (LPUs) and Digital Biology is a fluid handling platform that controls the movement of fluid drops using a board made up of pixels that change from attracting certain fluids (hydrophilic) when on, to repelling certain fluids (hydrophobic) when off. When you have a grid of these pixel-like units (aka fluxels) you can precisely control the fluids location allowing for such operations as: mix, dispense, split, and merge. By building programs on top of these four operations, you can create complex applications for such things as disease diagnosis, or controlling cell cultures. These chips have been used to control various liquid and biological samples including, but not limited to:

* Blood (http://microfluidics.utoronto.ca/research_dmfclinical.php)
* Artificial Tissues (https://www.youtube.com/watch?v=8WOtmL2SS14)
* Cell Cultures (http://microfluidics.utoronto.ca/research_dmfcells.php)
* Neurons (http://microfluidics.utoronto.ca/papers/c5lc01515d.pdf)
* Nano Materials
* Bacteria
* Cells
* C. Elegans
* etc.

Digital Microfluidics is not only a platform for biologists, chemists, and engineers, but also: software developers, biohackers, students, and makers. DMF chips can operate at high speeds and in a massively parallel fashion similar to computer processors (connecting fields such as Machine Learning, Synthetic Biology, Automation, and Internet of Things). To learn more checkout:

* DropBot (http://microfluidics.utoronto.ca/dropbot/)
* OpenDrop (http://www.gaudi.ch/OpenDrop/)
* Sci-Bots (http://www.sci-bots.com/)


## Installing MicroDrop

You can install microdrop either through npm or from source. For this tutorial lets clone from source (you must clone with --recurse flag):

```bash
git clone --recursive -j8 https://github.com/sci-bots/microdrop-3.0
cd microdrop-3.0
npm run build-all-dev-unix # (for mac and linux systems) or build-all-dev-windows
npm run start
```

## Enabling Plugins

Go to localhost:3000 , and you will see the following:

> Navigate to one of the following: <br>
> /mqtt-admin : UI for mqtt broker <br>
> /plugin-manager : Manage process and js plugins <br>
> /display : Display User Interface 

If you were to navigate to **/display** immediately, you wouldn't see anything since no ui plugins are enabled. For this tutorial, the only plugin we will need to enable is *device-ui-plugin**. If you don't see any plugins under the ui-plugin-manager, then you likely didn't clone the git repository recursively.

* Navigate to **/plugin-manager**
* Enable device-ui-plugin
* Navigate to **/display**

## Getting Comfortable with the UI

You should now see a rendering of a device file on the display page. 

* By clicking a fluxel, you will notice it change color (this is to represent the fluxel changing from droplet repelling to a droplet wetting state.

* If you click a fluxel while holding the "shift" key, it will change color while also being outlined. This is so you can move move drops with your keyboard. Which is useful for debugging, and also real-time applications such as video games

* If you click and drag from one fluxel to another on the board, you will notice it will draw a path. If you right-click the path it will change color to signify it has been selected. A menu should also appear with various options. Select "execute route" and you should see the wetting fluxel follow the path you drew. If you had a DMF device connected, the drop would follow the path. Select "clear route" and your path should disappear.

## Creating a Plugin Skeleton

It would be nice to be able to save your paths so that you don't have to redraw them every time you need them. Let's create a simple plugin using javascript to do this. 

* Open terminal and type the following:
```bash
mkdir state-saver
cd state-saver
touch package.json
touch microdrop.json
touch webpack.config.js
mkdir src ; touch src/state-saver.js
mkdir build
```

* Copy and paste the following into package.json (change as you wish)
```json
{
  "name": "state-saver",
  "version": "0.0.1",
  "description": "Save and restore the state of microdrop",
  "main": "src/state-saver.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "./node_modules/.bin/webpack"
  },
  "devDependencies": {
    "css-loader": "^0.28.7",
    "style-loader": "^0.19.0",
    "url-loader": "^0.6.2",
    "webpack": "^3.8.1"
  },
  "keywords": [
    "MicroDrop",
    "Save",
    "State",
    "Plugin"
  ],
  "author": "",
  "license": "BSD-2-Clause"
}
```

* Copy and paste the following into microdrop.json
```json
{
  "name": "state-saver",
  "version": "0.0.1",
  "type": "ui",
  "script": "build/state-saver.js",
  "views": [
    "state-saver.html"
  ]
}
```

* Copy and paste the following into webpack.config.js

```javascript
var config = {
  entry: './src/state-saver.js',
  output: {
    filename: './build/state-saver.js',
    library: 'StateSaverUI',
    libraryTarget: 'var'
  },
  module:{
    loaders: [
      { test: /\.(png|woff|woff2|eot|ttf|svg)$/, loader: 'url-loader?limit=100000' }
    ]
  }
};

module.exports = config;

```


We will be using the "package.json" file for managing dependencies and the "microdrop.json" file for providing information about our µApp to microdrop's plugin manager.

* Copy and paste the following skeleton into src/state-saver.js:
```javascript

const UIPlugin = require('@microdrop/ui-plugin');

class SateSaverUI extends UIPlugin {
  // UIPlugin is a parent class to of ui-plugins
  // the listen() method is called as soon as microdrop is ready
  constructor(element, focusTracker) {
    super(element, focusTracker, "SateSaverUI");
  }

  listen() {
    this.render();
  }

  render() {
    // this.element refers to the html node element of plugins panel shown at /display
    this.element.innerHTML = "<b>Hello World!</b>";
  }
}

module.exports = SateSaverUI;

```

* Run the following to build your application
``` bash
 npm install
 npm install @microdrop/ui-plugin
 npm run build
```

Congrats. You've just made your first µApp & UI Plugin.

## Linking a plugin with MicroDrop

* In the browser navigate to localhost:3000/plugin-manager 
* Copy and paste the path of your plugin into the input field in the top panel. Press "Add Search Path"
* The plugin should appear in the bottom panel, press "Enable"
* Navigate to localhost:3000/display
* You should now see "Hello World" in one of the panels

## Subscribing to microdrop's state

* To start lets visualize the state of microdrop via a JSON editor such as this one by josdejong (https://github.com/josdejong/jsoneditor)

* Update src/state-saver.js to the following
```javascript
require('!style-loader!css-loader!jsoneditor/dist/jsoneditor.min.css');
const JSONEditor = require('jsoneditor');

const UIPlugin = require('@microdrop/ui-plugin');

class SateSaverUI extends UIPlugin {
  constructor(elem, focusTracker) {
    super(elem, focusTracker, "SateSaverUI");
    this.json = {};
    this.editor = null;
  }

  listen() {
    this.editor = new JSONEditor(this.element, {});
    var msg = this.onStateMsg("{pluginName}", "{val}", this.render.bind(this));
  }

  render(payload, pluginName, val) {
    if (model == "web-server") return;
    const json = this.json;
    if (json[pluginName] == undefined) json[pluginName] = {};
    json[pluginName][val] = payload;

    this.editor.set(json);
  }
}

module.exports = SateSaverUI;

```

* Install jsoneditor and rebuild

```bash
npm install jsoneditor
npm run build
```

* Reload localhost:3000/display, and you should see the json editor change as you draw paths and toggle fluxels!

## Save snapshots

This is great, but lets make the json editor a little more functional. Lets add "save" and "load" functionally by adding a couple methods to our UIPlugin ("takeSnapshot", and "loadSnapshot"). Notice that these methods are prefixed with the word "async". Since MicroDrop is communicating with hardware, all of its functionality must be wrapped in javascript promises. All asynchronous calls are separated into there own library: MicroDropAsync to help make this distinction more obvious. 

If you want to get the active electrodes for instance the following will not work:
```javascript
const microdrop = new MicroDropAsync();
const electrodes = microdrop.electrodes.activeElectrodes(); # Bad
console.log(electrodes);
```

Instead you must do one of the following:

```javascript

var getElectrodes = async() => {
  const microdrop = new MicroDropAsync();
  const electrodes = await microdrop.electrodes.activeElectrodes();
  console.log(electrodes);
}

var getElectrodes = () => {
  const microdrop = new MicroDropAsync();
    microdrop.electrodes.activeElectrodes().then((electrodes) => {
      console.log(electrodes);
    });
}

```

To learn more I recommend checking out https://hackernoon.com/6-reasons-why-javascripts-async-await-blows-promises-away-tutorial-c7ec10518dd9 .

* Modify src/state-saver.js to the following

```javascript
require('!style-loader!css-loader!jsoneditor/dist/jsoneditor.min.css');
const JSONEditor = require('jsoneditor');
const generateName = require('sillyname');
const yo = require('yo-yo');
const _ = require('lodash');

const MicroDropAsync = require('@microdrop/async');
const UIPlugin = require('@microdrop/ui-plugin');

class StateSaverUI extends UIPlugin {
  constructor(elem, focusTracker) {
    super(elem, focusTracker, "SateSaverUI");
    this.json = {};
    this.editor = null;
    this.editorContainer = yo`<div></div>`;
  }

  listen() {
    this.editor = new JSONEditor(this.editorContainer, {});
    this.bindStateMsg("snapshots", "set-snapshots");
    this.onStateMsg("{pluginName}", "{val}", this.render.bind(this));
  }

  async takeSnapshot() {
    const microdrop = new MicroDropAsync();
    let snapshots;
    // Try and get previous snapshots if they exist
    try {
      snapshots = await microdrop.getState("state-saver-ui", "snapshots", 1000);
    } catch (e) { snapshots = {};}

    // Get the current snapshot from the editor
    const snapshot = this.editor.get();
    delete snapshot["state-saver-ui"];

    // Push snapsot and update microdrops state
    snapshots[generateName()] = snapshot;
    this.trigger("set-snapshots", snapshots);
  }

  async loadSnapshot(snapshot, e) {
    try {
      this.element.style.opacity = 0.5;

      const microdrop = new MicroDropAsync();

      const msg = {routes: {}, "active-electrodes": []};
      _.set(msg, "__head__.plugin_name", microdrop.name);

      // Clear previous routes, and electrodes (incase the haven't been set)
      await microdrop.putPlugin("routes-model", "routes", msg);
      await microdrop.putPlugin("electrodes-model", "active-electrodes", msg);

      for (const [pluginName, props] of Object.entries(snapshot)) {
        // Skip loading schema and device
        if (pluginName == "schema-model") continue;
        if (pluginName == "device-model") continue;
        for (const [k,v] of Object.entries(props)) {
          _.set(msg, k, v);

          try {
            await microdrop.putPlugin(pluginName, k, msg, 1000);
          } catch (e) {
            console.error(e.toString());
          }
        }
      }
    } catch (e) {
      console.error(e.toString());
    } finally {
      this.element.style.opacity = 1;
    }
  }

  render(payload, pluginName, val) {
    if (pluginName == "web-server") return;
    const json = this.json;
    _.set(json, [pluginName, val], payload);
    this.editor.set(json);

    const snapshots = _.get(json, ["state-saver-ui", "snapshots"]) || [];

    this.element.innerHTML = "";
    this.element.appendChild(yo`
      <div>
        <button onclick=${this.takeSnapshot.bind(this)}>Take Snapshot</button>
        ${this.editorContainer}
        <ul>
          ${ _.map(snapshots, (v,k) => {
            return yo`
              <li>
                <button onclick=${this.loadSnapshot.bind(this, v)}>${k}</button>
              </li>`
            })
          }
        </ul>
      </div>
    `);
  }
}

module.exports = StateSaverUI;

```

* Install additional dependencies and rebuild.

```bash
npm install lodash sillyname yo-yo @microdrop/async
npm run build
```

* Reload localhost:3000/display