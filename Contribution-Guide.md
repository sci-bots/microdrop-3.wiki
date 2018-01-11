# Contribution Guide

## Unix Line Endings

## If contributing a package name, use the following name conventions:
- "NAME-ui-plugin": Javascript plugins that will appear in the ui
- "NAME-SOFTWARE-extension": For microdrop plugins that are extending other software
- "NAME-(node / web)": for libraries that are only available in either node or web environments
- "NAME-process-plugin": for plugins that should be launched as a separate process

## Plugin Locations:
- For node/web plugins: Place under /packages directory
- For python plugins: Place under /python directory
- For conda plugins: place under /conda directory

## Package formatting:
- Every package should contain a README file with documentation

## Styling:
- For node / web plugins: https://github.com/felixge/node-style-guide
- For python plugins: https://www.python.org/dev/peps/pep-0008/

## Pull Requests:
- Squash PR's into a single commit
- Ensure commit's do not contain unnecessary line deletions or refactoring
- See: https://gist.github.com/stephenparish/9941e89d80e2bc58a153

## Branch handling
- Actively commit to master
- Create Branches for each major release