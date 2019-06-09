# Life cycle of the Siva Siva App
The Siva Siva App is composed of multiple modules which make the user visible part of the app. The user interacts and benefit from those modules which can be developed independently of each other.

---


### The Siva-Siva-App.livecode aka "Loader"  stack

This stack serves the same purpose as what we used to call a **splash stack** in the old days. It is responsible for initializing the app and loading the necessary resources. This is **the stack you open in the IDE when you want to work on the app**.  It also displays the portal stack called _Siva-Siva-Portal.livecode. Which also call _the home stack_ . then it is hidden. To make a standalone, make it the top winder view from the Window menu in the IDE. It has all the OS settings, the stackfile and inclusion we needed,

Remember that **the loader is a binary stack** so be careful when working on it because we can't merge changes. You may need to stack the stack when you do a branch upload, or if you have 

### ```/behaviors/behaviors_InitSivaSivaProject.livecodescript```
Card 1 of  Siva-Siva-App.livecode has this behavior which does the initialization of the app. It main jobs are:
 - Be sure all necessary files a part of the stackfile
     - uses the disk file Siva-Siva-App.json for this
  - start using all the library and models etc.
  - sets long id of custom controls (see later)
  - and all variety of other function. View you familiar yourself with them
  - finally it boots the Siva-Siva-Portal.livecode, _home_ stack, and hides itself
   

**(STOP EDITING HERE)**

e main portal, configuration file

The [models/model_SivaSiva/model_SivaSiva.json]


### Assets Folder
This contains sitewide images and sound and possibly other icons

### Behaviors Folder
Scripts that can be attached to different cards or scripts used globally

### Controllers
Scripts that do "controller" work... like a menu

### Libraries
Scripts that are globally available all the time by being "libraried" with "start using" on start up.

### Models Folder
Scripts that manage data, These are also all initialized at start up with "start using"

### Modules folder
Each module is self-contained in its own folder inside this folder. You can learn more about them [at their own documentation page](modules.md).  The developer may use any global handler or encapsulate much of his or her code into the one module folder as needed. There are of course certain global requirements that all developers will need and should follow the global convention/scripts whereever functions use across the entire app would otherwise be duplicated. i.e. encapsulated code for a given module should be unique to that module, otherwise it should be part of a global script(s)

### Shared folder
This folder holds static assets that could be used between modules such as audio or graphical items.

---

## The loading process
The **loader stack** 
* The card script for Card 1
* and a behavior assigned to that card "behavior_InitSivaSivaProject.livecodescript"
* these two scripts initialize the app, by performing  three main functions
  1. Loading all the models and libraries via "start using " which put other stack into the message path
  2. Reads the "model_SivaSiva.json" file which contains all the data necessary for creating the portal groups/rows
  3. Builds the portal View layout for the Home view
* a trace through the code will show that handlers and get and set prop handlers are being fired in the following files:
  1. lib_SivaSiva
  2. model_SivaSivaFiles
  3. behavior_SivaSivaViewLayout
  4. behavior_SivaSivaViewContentsRow
  5. behavior_SivaSivaViewScrolling
  6. model_SivaSiva.livecodescript

* Once the home portal is built and display the initialization is complete



> **Locations of interest:** 
  * Do do a trace yourself, open the behavior attached to card 1 of the loader stack:
    * behavior_initSivaSiva.livecodescript  # set a break point on the preopenstack handler to watch what happens.
      * the handler "init_AppConfiguration" is the point where it all starts.
