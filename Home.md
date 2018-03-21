# MicroDrop 3

[![Build status](https://ci.appveyor.com/api/projects/status/cnb2m5x6a85kti5d?svg=true)](https://ci.appveyor.com/project/SciBots/microdrop-3-wikbc)
[![Build Status](https://travis-ci.org/sci-bots/microdrop-3.svg?branch=master)](https://travis-ci.org/sci-bots/microdrop-3)


MicroDrop with MQTT communication and web front end

## Installing From NPM (Latest, or Release)

```sh
# Install latest
> npm install https://github.com/sci-bots/microdrop-3

# Install latest release
> npm install microdrop
> microdrop-3
```

## Installing From Source (Latest)

```sh
# Install dependencies
> npm install -g yarn
> yarn global add lerna @yac/yac npm-check-updates electron

# Clone the github repo
> git clone --recursive https://github.com/Lucaszw/microdrop-3
> cd microdrop-3

# Make sure you have the latest versions of micropede and yac (these steps are optional)
> yarn upgrade:micropede
> yarn upgrade:yac

# Bootstrap packages in the current lerna repo
> lerna bootstrap

# Build
> yarn build

# Launch microdrop
> yarn start
```