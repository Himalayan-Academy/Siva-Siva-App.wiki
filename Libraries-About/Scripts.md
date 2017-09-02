# Front, Back and Behavior Scripts
There are cases when instead of using a library, we want to inject code into a specific part of the message path. In such cases we can use ```config.json``` to auto-insert stacks on the front or back for us.

> **Context:** this feature was added so that we could implement mobile scrollers. Initially, we would have a frontscript that would check for groups whose formattedHeight was different than the actual height and initialize scrollers automatically. This might be better in a library though.

