# Welcome to the Siva-Siva-App wiki!
Here you will find up to date documentation for our application. Below are the main entry points for the docs.

* [Life cycle of the app](Life Cycle for the App): A page explaining the architecture and workflow of the app.
* [API docs](API docs): We have a common API that can be used throughout the app. Lets learn more about it.
* [Modules](Modules): The application is composed from independent modules. This link lists the current ones.
* [Libraries](Libraries): Common reusable code is grouped into libraries that are autoloaded. This page explains more about which libraries are available and their API.
* [Front and Back scripts](Scripts): We can also inject scripts on the front or the back through configuration files. This can be really useful, want to check it out?  

## Notes on new architecture
We are moving to a new architecture for the Siva-Siva-App. The cored design principles behind this architecture are:

1. Moving to a full MVCP architecture compatible with [revIgniter](revIgniter)
2. Modular views (nested views with behaviors)
3. Full integration with GitHub and git
4. Separation of logging and testing into it's own project
5. Documentation on this wiki
