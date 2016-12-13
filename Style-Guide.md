Here we look to develop some standards and general principles for coding and documentation styles. These are guidelines only. Developers tend to have their own coding styles, but by using common standards this helps each of us understand other peoples code and just as importantly where we are likely to find the handlers. This is particularly important as Siva Siva App is a large application with handlers distributed across many smaller libraries.

## Handler Naming
Local handlers - that is handlers within a particular module, typically attached to a Livecode object such as a button, card or stack script - can be named however you want, but ideally they should be a single camel-case word that describes it's function. So a handler that hides an image might be called:

    command hideImage
      - hide image 1
    end hideImage

If a handler is in a library or a model it should be named using the underscore convention with the first part of the handler reflecting the name of the model or library the handler is in. In this way we can see at a glance that a handler in a script is likely to come from a particular library stack. This also helps us remember the handler name.

For example a handler that displays a dialogue might be called:

    command dialogue_Display
      -- code here
    end dialogue_Display

and be placed in a library called `lib_Dialogue`.

## Parameter Naming
It is handy to indicate the difference between required parameters and optional parameters by omitting the standard "p" prefix to a parameter name for required parameters. So in the example below the parameter `someMsg` is required (there is no default message supplied by the script), while `pWidth` is optional and can be omitted in most cases.

    command dialogue_Display someMsg, pWidth
      -- code here
    end dialogue_Display

## Commands, Private Commands and Messages
It's could practice to distinguish between normal commands that are called in scripts in the normal way and handlers that are designed to be called by a system level event or using `send` or `dispatch`. For event-like handlers use:

    on refreshDisplay
      - code here
    end refreshDisplay

naming the handler this way signals that a developer is encouraged to interact with the code by sending or dispatching a message to the script - ie `dispatch "refreshDisplay" to group 1`. Ideally all the handlers that are designed to handle events are grouped together at the top of a script and optionally marked as a script section (see below).

On the other hand a command that is called in the normal way within a script would be styled:

    command addTextToField
      - code here
    end addTextToField

Whenever it is possible handlers that are specific to the internal workings of a script should be designated private using the private keyword and for clarity prefixed with and underscore:

    private command _addTextToField
      - code here
    end _addTextToField

    private function _getTextFromField
      - code here
    end _getTextFromField

This aids clarity, and speeds up script execution.

## SivaSiva Names
Stacks that are clearly specific to the SivaSiva app can or perhaps should use SivaSiva in the stacks name. This may make the name a bit longer, but it indicates a more narrow functionality that is specific to this particular app. For example `lib_SivaSiva` or `lib_SivaSivaPortal`.

## Library Stacks
Libraries should be named with a prefix starting `lib_` or `model_`. Models should provide an api that wraps access to some sort of data, while libraries should provide more general functionality. This is a soft distinction and code may well start of in a simple library until there is a significant number of handlers that are associated with data access, at which point these handlers can be moved to a separate `model_` stack. Models and libraries are automatically used on startup if they are placed in the top level models, and libraries folders.

## Behavior Stacks
Behavior stacks should be prefixed `behavior_` and placed in the top level behaviors folder or if specific to a module to a behaviors folder within the modules folder. Ideally behaviors are standalone scripts without library dependencies, although behaviors that provide a convenient api to library functionality are also usefu on occasion.