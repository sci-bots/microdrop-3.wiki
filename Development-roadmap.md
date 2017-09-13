# Potential features

## Plugin manager

 - Auto-launch list
     * How to store this?
     * How is this list set?
 - Plugin connection timeouts
     * e.g., plugin stopped while broker is not running
 - Export plugin(s) state
 - Plugin bundles
     * List of filepaths to plugins
 - Store:
     1. **List containing filepath to each known plugin directory**
     2. **List of parent directories to search under for plugins**
 - Allow explicit addition to **(1)** or **(2)**
 - Universal add plugin (i.e., process/Python or Javascript)
 - (optional) Environment variable containing list of MicroDrop plugin parent directories search path
     * e.g., `MICRODROP_PLUGINS_PATH=<conda prefix>/share/microdrop/plugins;...`
     * Add paths from `MICRODROP_PLUGINS_PATH` environment variable to list of parent directories to search (i.e., **(2)** above)

## Managing plugin statuses

 - Broker 

## Plugin installation

 - Wrap Conda installation?
 - Wrap `npm` installation?

## Plugin versions

 - Store version in metadata
 - Have default version if version is not set
 - Require version to be set before publishing plugin

## Session layout storage

 - Save/restore UI layout (PhosphorJS)

## Client library for synchronous calls

 - Python and Javascript
 - Async calls
 - Promises
 - Synchronous wrappers (with timeouts)

## State explorer

 - Display plugin states
 - Inspect and modify

## Developer shells (Python and javascript)

 - Python
 - Javascript
 - Include default libraries, etc.
 - Run script or interactive shell

## Droplet object

 - Translation of relative movements to electrode sequence

## Graph representation