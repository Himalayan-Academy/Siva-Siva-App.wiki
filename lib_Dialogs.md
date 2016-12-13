Source: from Scott Rossi, via Jacque... then added to the repo as a separate lib by Brahmanathaswami. We can extend/improve this as needed... 

The concept fort his library is: we don't want developers of different modules displaying display different modal dailogs or status messages or feedback etc. that is a global view. Of course some modules will have unique requirements for selection of prefs etc for that module, but for more common kinds of dialogs or messages status displays, they should all look the same across the entire app. 

So this lib is just a seed for now, and only displays a msg. But we will extend this lib for global dialogs later. obvious use cases will be: user entry of name passwords for sharing, seeing global preferences, any app feedback from any module. 

Currently this message display is dynamically created custom control using a background grc and a field by tweaking the template field and the template graphic and then creating on the fly... allows for dynamic changes. But we are not "married" to that method... we may need refactor this moving forward.. or have multiple options in the same library

for now you can show a msg in your module by calling:


## dialog_CustomMsg Show,Msg,pLoc,pWidth,pHeight

* Parameters
  * Show - true | false  # REQUIRED: set the vis of the control 
  * Msg - text string # REQUIRED: if you make it short you can skip the other params
  * pLoc - e.g (200,200) # OPTIONAL: leave empty and it default to card loc/center of the card
  * pWidth- integer-pixels # # OPTIONAL: default is 350
  * pHeight - integer-pixels # # OPTIONAL: default is 36; increase this to show more lines 75 for 2 lines 100 for 3 lines

e.g. 

put "Congratulations! You Did it" into pMsg

showCustomMsg true,pMsg,,,75  # where we allow defaults for the empty params

use

send showCustomMsg "false" to me in 2 seconds to delete any instances of the control 

Code is transparent

See wordpuzzles.livecode card script for sample usage.

