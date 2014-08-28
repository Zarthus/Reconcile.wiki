The formatter is a tool that is used within Reconcile to make human-readable colours. It's syntax is `$(content)`, for example, `$(red, blue)` becomes red with a blue background, and `$(blue, bold)` turns it into a bold blue message.

The formatter supports both British English and American English spellings. (i.e. colour vs color).

The formatter simply transforms `This is $(red)My Red Message$(clear).` in a message where 'My Red Message' is red.

In addition to static colours, it also introduces a `$(random)` colour, should you ever want to have a different colour every time you use a command. 

For a list of every acceptable colour, call `getAvailableColours()` and `getAvailableFormats()`

Should you wish a live demonstration within your own bot, load the `debug_colour.py` module in `modules_disabled`.  
`
$ cp modules_disabled/debug_colour.py modules/
`

From within IRC, with `basics.py` loaded, use the `loadmodule debug_colour` command, then the commands `colour [message]` and `strip [message]` are usable.
