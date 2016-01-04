A note about API stability and experimental code

The first version pushed to github still contained some experimental code - namely the way formatters were done and the x/net/context stuff.

The latter is still here (and experimental), but the Formatting Handlers have been re-done, since the way it was done could simply not be made to work. The "old" code is available on the "v0" branch.

At least 2 problems cause removal of some exported function:

1. First of all, the Clone()/NamedClone() methods on *log.Logger simply didn't make sense the way they worked. They cloned the logger, but shared the Handler. This would make it unpredictable for users when a change to a Handler would affect more Loggers and when it would not - since any change causing the Logger to swap in a new Handler would make the Clones use different Handlers again. So given the probably very limited use cases for these functions, they were removed.

2. Secondly ... Handlers were never really meant to be modified once they were swapped in for logging. But the StdFormatter implementation would allow that. Implemeting general support for SetFlags()/SetPrefix() where some formatters could be modified in-place and some could not and had to be Cloned and Swapped would make a terrible API. Also encouraging users to make SetFlags/SetPrefix call directly on Handlers already in use would be a bad idea and only work for some Handlers in a non-predictable way. ... and not required by stdlib compatibility.
So a general rule was enforced that Handlers are *never* modified after creation, but some Handlers can support a Clone() methods and accept OptionFunctions to manipulate it *before* it's swapped into use.

... Thirdly ... it made little sense to have 3 different implementations of the standard log-line Formatter only to gain a little performance, now that any advantages of the stdformatter being able to change Flags/Prefix/Output while being used was removed anyway.
So the Log Line Formatter code was simplified to only have 1 implementation.


