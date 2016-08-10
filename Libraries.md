# Introduction
Libraries contains code to be used across modules. You can check the current libraries [at the shared/libs folder](https://github.com/Himalayan-Academy/Siva-Siva-App/tree/master/source/shared/libs). Having a library present at that folder is not enough to make it autoload, you need to fill the correct information in ```config.json```.

# Current libraries

* **DB Lib:** third-party (andres actually) that provides an *active record like* implementation for SQLite. Based on RevIgniters own database library but much smaller. Currently unused but about to be used as we start bundling content as a SQLite database.
* **animationEngine:** third-party (maltes) that provides animation features. Currently used by the *traits* module.
* **hapMediaViewers:** Two stacks, one for portrait and another for landscape. They provide features for displaying web pages, video and audio. Whenever a stack wants to display a piece of media (specially the ones from the item table) or from the web, they call handlers from this library.