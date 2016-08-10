# About Modules
The Siva Siva App is a collection of modules. Each module holds an interactive experience that together comprise the main usage of the app. Some features that are used across multiple modules are implemented as libraries.

Each module lives in its own folder named with the same name as the module itself, so a module called ```surprise-me``` would exist as ```modules/surprise-me/surprise-me.livecode```. Each module controls its own folder and the path to the modules folder can be obtained by using ```getPathToModulesFolder()```.

If there is a JSON file with the same name as the module in that folder, it is automatically loaded and its contents can be retrieved with ```getModuleConfiguration()```. As an example, the configuration file for the ```surprise-me``` module would be located at ```modules/surprise-me/surprise-me.json```.

# Currently available modules
You can check out the available modules [at the modules folder inside the source folder](https://github.com/Himalayan-Academy/Siva-Siva-App/tree/master/source/modules).

* fun
* affirmations
* gems
* home
* look
* listen
* practice
* read
* surprise
* traits
* website
* word-puzzle