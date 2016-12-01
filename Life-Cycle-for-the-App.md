# Life cycle of the Siva Siva App
The Siva Siva App is composed of multiple modules which make the user visible part of the app. The user interacts and benefit from those modules which can be developed independently of each other. David Bovil set up the current structure to mirror RevIgniter folder/directory layout.

---

## Folder structure
The repository holds more than just the Siva Siva App. All the application source is contained in [the folder called source](https://github.com/Himalayan-Academy/Siva-Siva-App/tree/master/source). This folder contains the following items:

### The Siva-Siva-App.livecode aka "Loader"  stack
This stack serves the same purpose as what we used to call a **splash stack** in the old days. It is responsible for initializing the app and loading the necessary resources. This is **the stack you open in the IDE when you want to work on the app**, it will load all the rest. It also displays the main portal group that is dynamically built

 Remember that **the loader is a binary stack** so be careful when working on it because we can't merge changes.

### The main portal, configuration file
The [models/model_SivaSiva/model_SivaSiva.j\](https://github.com/Himalayan-Academy/Siva-Siva-App/blob/master/source/config.json) holds a lot of information about which libraries, front/back scripts, behaviors should load. Besides that, it tells the loader stack which module should be considered the *home module* which is the first one to launch.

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

This happens in the stack script of the loader stack in the ```loadAppConfiguration``` and ```_initializeDependencies``` handlers. The home module loading is triggered by ```goHome``` command.

> **Warning:** Right now, the loader stack will ```lock error dialogs``` and direct error output to the ```sivasiva.log``` log file. We're investigating removing this because we're having silent errors on mobile devices that are tricky to debug.