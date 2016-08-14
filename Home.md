occluder.js is a tool that modifies DOM object contents to obscure it.

jQuery or equivalent DOM selection $() and object/array iterators like $().each() and $().merge() are required.

For example:

Text node strings can be regex replaced with a character.
Links (href) can be removed from A tags.
Classes can be removed from elements.
And arrays and objects can be iterated to replace leaf values.

One or more DOM elements used for [[gatekeeping|Gatekeeping]] the occluded content (e.g. payment functions) can be specified.  These should be display: none; by default.  

occlude() returns a function used to reveal the occluded content.

### Options

Container elements for the content to be occluded are specified using the containerSelector property.
A list of [[Actions|Actions]] are used to control the occluding process
After-occlude and after-reveal [[Callbacks|callbacks]] are available to update other page elements, for example, refreshing charts to reflect occluded or restored chart data.




