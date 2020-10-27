The basic concept of fsu is that you have a list of text called items, commonly these items are file paths but could be anything.

The items are given to a processor, which provides us with another list of items, this new list could have been changed, items could have been added, removed, or deleted. Additionally, there might be no changes instead the items were read and passed through.

All we really need to know is that processors accept zero or more items, and output zero or more items. This allows us to chain several processors together to form a stream, where the items going into the stream will be potentially different to the ones coming out of the stream. 

View the [[processors]] section for more information about available processors and what they do.


[[Properties]] are essentially metadata about these items, they can be anything but as fsu is a utility for the file system, they are commonly file related. They allow us to dynamically change how the [[processors]] function depending on the item in question.

#### Note: File System Manipulation
fsu is designed with the `measure twice, cut once` philosophy.

The fsu shell will **always** start in simulation mode. This means any processors that can change the file system (e.g. rename, copy, move, delete) or potentially damage the system (e.g. exec) will run in simulation mode - giving you feedback via the console, without actually executing the action.

You can ensure simulation mode is active by using the shell command: `!simulate true`

## Language
fsu uses a simple interpreted language to provide ad hoc search capabilities.

Since fsu is inherently chainable [see above](#Basics) the basic syntax of the language is very simple.
If you specify a single piece of text, comma separated text, or a processor it needs to be followed by a pipe keyword (`>>`) unless it's the last item in the processor chain.

`<text/processor> >> ...`

**Examples**

`"C:\Pictures" >> scan files >> print`

`"C:\Videos", "C:\Images" >> scan files >> print`

`C:\Videos, C:\Images >> scan files >> print`

Specifying text (both quoted and unquoted) like in the above examples, adds those items into the item stream.