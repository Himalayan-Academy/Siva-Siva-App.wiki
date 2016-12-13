Source: from Scott Rossi, via Jacque... then added to the repo as a separate lib by Brahmanathaswami. We can extend/improve this as needed... for now you can show a msg in your module by calling:
this is dyncamically created custom control using a background grc and a field by tweaking the template field and the template graphic and then creating on the fly... allows for dynamic changes.

## dialog_CustomMsg pShow,pMsg,pLoc,pWidth,pHeight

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

