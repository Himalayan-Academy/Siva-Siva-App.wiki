# Introduction
The API is **a text-only stack** which makes it easier to be worked by many authors at the same time. It is located at [the shared/libs/backscripts folder and named api.livecode](https://github.com/Himalayan-Academy/Siva-Siva-App/blob/master/source/shared/libs/backscripts/api.livecode).

The purpose of the API stack is to provide features to enable **module loading**. We should try to restrict adding features to it and only add stuff that is related to **modules and app life cycle**. All the other shared handlers that we want to use across modules can be implemented as libraries.

## Conventions
We follow LC best practices in this project as much as we can. The one convention that will make our life easier is that private handlers name should start with an underscore character.

---
# API

## command scaleStackIfNeeded
We're using machines with a varied range of resolutions. This routine changes the scaleFactor of the stack in case your screen is too small to see it.

This was mostly added for Andres benefit since he somehow enjoys working on tiny machines like 11'' macbook air and 10'' Surface 3.

This command must be called explicitly on the stack script, there is no automatic scaling.

## command goHome
Goes back to the module configured as home module by *config.json*. This can be used by any module in their *home button*.

## command loadModule pModule
Loads the stack named ```pModule``` from ```modules/<pModule>/<pModule>.livecode```. The passed module becomes the active module.

If there is a JSON file called ```modules/<pModule>/<pModule>.json``` it is also loaded and modules can query their own configuration using ```getModuleConfiguration()```.

 