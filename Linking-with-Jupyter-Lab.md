# Linking with JupyterLab

So long as Microdrop is running, you can control microdrop-3 ui plugins via JupyterLab. 
In order to accomplish this, perform the following steps:

1. Navigate to the root of the microdrop package. If installed globally, this will be ```${nodemodules root}/microdrop```
You can find this location via ```npm root --global```

2. From the root of the microdrop package run the following:

```
# either:
npm install --global gulp
gulp link:jupyterlab

# or:
nodemodules/.bin/gulp link:jupyterlab
```

3. You may encounter an error message similar to the following (since jupyterlab is being actively developed):
```
Conflicting Dependencies:
JupyterLab              Extension            Package
>=0.13.0-0 <0.14.0-0    >=0.12.0-0 <0.13.0-0 @jupyterlab/coreutils
>=0.13.1-0 <0.14.0-0    >=0.12.0-0 <0.13.0-0 @jupyterlab/application
>=0.13.1-0 <0.14.0-0    >=0.12.4-0 <0.13.0-0 @jupyterlab/apputils
>=0.13.2-0 <0.14.0-0    >=0.12.0-0 <0.13.0-0 @jupyterlab/launcher
```

If so run the following:
```
cd packages/jupyterlab-extension
gulp update:jlab:dependencies
cd ../..
gulp link:jupyterlab
```

4. Start Microdrop
```
# run:
microdrop-3
# or from the microdrop root:
npm run start
```