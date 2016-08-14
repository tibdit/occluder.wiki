# gatekeeping DOM elements

They can be anywhere in the document so long as that part of the document has been constructed by the time the occluder is executed, as they can be moved inside the parent container of the occluded content by the occluder.

This facilitates inserting elements used to control revealing the occluded content (e.g. a payment button and surrounding DIV) if (for example) the occluded content is being dynamically inserted by a content management system.

As you will probably want to occlude the document before the page is fully loaded and the non-occluded content shown to the user, the script to call the occluder might be included in the document body shortly after the final closing tag of any parent container containerSelectors.

Any element that is to be moved into the parent container via a 'display' action must be included in the DOM before the point that the occluder script is called.


