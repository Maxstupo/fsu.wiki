### Basics

The basic concept of fsu is that you have a list of text called items, commonly these items are file paths but could be anything.

This list of items is given to a processor, which provides us with another list of items, this new list could have been changed, items could have been added, removed, or deleted. Additionally there might be no changes instead the items were read and passed through.

All we really need to know is that processors accept zero or more items, and output zero or more items. This allows us to chain several processors together to form a stream, where the items going into the stream will be potentially different to the ones coming out of the stream. 

View the [[processors]] section for more information about available processors and what they do.


[[Properties]] are essentially metadata about these items, they can be anything but as fsu is a utility for the file system, they are commonly file related. They allow us to dynamically change how the [[processors]] function depending on the item in question.