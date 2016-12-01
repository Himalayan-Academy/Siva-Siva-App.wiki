# Life cycle of the Siva Siva App
The Siva Siva App is composed of multiple modules which make the user visible part of the app. The user interacts and benefit from those modules which can be developed independently of each other. All modules share a common [API](api.md) and can access features provides by [our libraries](libraries.md).

---

## Folder structure
The repository holds more than just the Siva Siva App. All the application source is contained in [the folder called source](https://github.com/Himalayan-Academy/Siva-Siva-App/tree/master/source). This folder contains the following items:

### The Siva-Siva-App.livecode aka "Loader"  stack
This stack serves the same purpose as what we used to call a **splash stack** in the old days. It is responsible for initializing the app and loading the necessary resources. This is **the stack you open in the IDE when you want to work on the app**, it will load all the rest. It also displays the main portal group that is dynamically built

 Remember that **the loader is a binary stack** so be careful when working on it because we can't merge changes.

### The configuration file
The [config.json](https://github.com/Himalayan-Academy/Siva-Siva-App/blob/master/source/config.json) holds a lot of information about which libraries, front/back scripts, behaviors should load. Besides that, it tells the loader stack which module should be considered the *home module* which is the first one to launch.

### Modules folder
Each module is self-contained in its own folder inside this folder. You can learn more about them [at their own documentation page](modules.md).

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

 and behaviolaunches and reads **config.json**. Based on the data it acquires from that file it proceeds to load resources in the following order: libraries, behaviors, backscripts and then frontscripts. After all that loading it proceeds to load the module specified in the **config.json** as the home module.

> **Locations of interest:** This happens in the stack script of the loader stack in the ```loadAppConfiguration``` and ```_initializeDependencies``` handlers. The home module loading is triggered by ```goHome``` command.

> **Warning:** Right now, the loader stack will ```lock error dialogs``` and direct error output to the ```sivasiva.log``` log file. We're investigating removing this because we're having silent errors on mobile devices that are tricky to debug.