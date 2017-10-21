1. Install:
```bash
# Clone into the following structure:
# /microdrop-env
#    /packages
#    /processplugins
#    /webplugins

# microdrop-3.0:
mkdir microdrop-env
git clone https://github.com/sci-bots/microdrop-3.0
cd microdrop-3.0
npm install
cd ui/src
npm install
cd ../..
mkdir packages
git clone https://github.com/Lucaszw/microdrop-async
cd ..

# process plugins:
mkdir processplugins
cd processplugins
conda config --add channels sci-bots lucaszw
conda install --channel https://conda.anaconda.org/lucaszw microdrop.droplet-planning-plugin
conda install --channel https://conda.anaconda.org/lucaszw microdrop.device-info-plugin
conda uninstall --force microdrop.droplet-planning-plugin
conda uninstall --force microdrop.device-info-plugin
git clone https://github.com/Lucaszw/droplet_planning_plugin
git clone https://github.com/Lucaszw/device_info_plugin
cd ..

# web plugins:
mkdir webplugins
cd webplugins
git clone https://github.com/Lucaszw/default-ui-plugins
git clone https://github.com/Lucaszw/device-loader-ui-plugin
git clone https://github.com/Lucaszw/dropbot-ui-plugin
git clone https://github.com/Lucaszw/experiment-ui-plugin
git clone https://github.com/Lucaszw/protocol-execution-ui-plugin
git clone https://github.com/Lucaszw/protocol-ui-plugin
cd ..
```
2. Launch
```bash
cd microdrop-3.0
node index.js
```

3. Enable Plugins

- Navigate to http://localhost:3000/plugin-manager
- Add absolute path to microdrop-env/webplugins
- Add absolute path to microdrop-env/processplugins
- Enable all the webplugins
- Navigate to http://localhost:3000/display
