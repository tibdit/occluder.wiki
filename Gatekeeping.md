# gatekeeping DOM elements

One or more DOM elements containing user functionality required to reveal the occluded content (e.g. a payment button and surrounding DIV) can be made visible using the 'display' [[action|Actions]]. 

They can be located anywhere in the DOM, providing they have been included by the time the occluder script is executed.  They should be loaded initially with display:none;

The display action can move the elements inside the parent container of the occluded content. This facilitates inserting elements used to control revealing the occluded content if (for example) the occluded content is being dynamically inserted by a content management system.

You will probably want to occlude the document before the page is fully loaded, and the non-occluded content shown to the user.   The script to call the occluder might be included in the document body shortly after the final closing tag of any occluded content parent containerSelectors.

