# Ionic Quick guide

## Load Resources

`ionic resources`

## Build Application

add android to platform available

`ionic platform add android`

generate android apk

`ionic build android`

Run android in device or emulated

`ionic run -cls`

**Just in mac devices.**

add ios to platform available

`ionic platform add ios`

generate ios pakage

`ionic build ios`

## Plugins
### Only install all plugins

`ionic state restore --plugins`

### or

`cordova state restore --plugins`

### Only remove all installed plugins

`ionic state clear -- plugins`

### Remove all then Install all plugins in package.json

`ionic state reset -- plugins`