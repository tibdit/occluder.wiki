# Actions

The actions to perform on occlude are specified via the actions array passed in the occluder settings object.

### action types
* text: occlude selected text nodes
* link: occlude links in selected elements
* class: occlude classes used to convey information
* data: occlude data used to drive charts etc
* display: relocate and display an element (eg a DIV) while the content is occluded

When affecting the DOM, actions are applied within objects matching a parent container selector.

### specifying the action list

Each action is an object with defined contents.  Action objects are listed in the actions array property of an  occluderSettings object passed to the occluder.

```
var occluderSettings= { 
    containerSelector: cssSelectorString, // parent element(s) of content to occlude
    actions: [
        { 
            type: string, // one of 'text', 'link', 'data' etc
            setting: value,
            ...
        },
        { action }, 
        { action }, 
        ...
    ]
}
```

## Actions 

### Text occlude action

* Iterates over elements which fit the specified selector within the parent container selector.  
* Replaces textContent characters (except space) of child text nodes with an specified string.  
* Adds the class '_occluded-text'.
* e.g. replace all <P> text node content with strings like '------- --- ---- ---- ------- --- -------'

```js
{ 
    type: 'text', 
    selector: cssSelectorString, // CSS selector e.g. 'P, TD'
    with: string // replacement character while occluded, e.g. '-'
}
```

### Link occlude action

* Iterates over elements which fit the specified selector within the parent container selector.
* Replaces any href attribute value with specified string.
* Adds the class '_occluded-link'.
* e.g. replace <A> href and <FORM> action links in occluded content with a null link '#'

```js
{
    type: 'link',
    selector: cssSelectorString,  // CSS selector string, e.g. 'A, FORM'
    with: string // replacement link while occluded e.g. '#'
}
```

### Class occlude action

* Iterates over elements which fit the specified selector within the parent container selector
* Removes any of the listed classes
* Adds a replacement class if given
* e.g. replace classes used to show 'star ratings' with the zero stars class

```js
{
    type: 'class',
    selector: cssSelectorString, // CSS selector  e.g. '.stars-rating' 
    classes: string, // list of classes to remove eg 'stars5 stars4 stars3 stars2 stars1'
    with: string, // class to add while occluded eg 'nostars'
}
```

### Data occlude action

* Recursively iterates through specified arrays and objects
* Values of leaf properties (ie: those which are not themselves arrays or objects) are replaced with the specified string
* Values are not replaced for leaf properties where the key is in the provided list
* e.g. Iterate through a chart data-provider array to remove chart series values

```js
{
    type: 'data',
    arrays: [ array, object, ... ], // arrays or objects to iterate down
    keys: [ key1, key2 ],  // names of properties to not occlude e.g. 'year', 'category'
    with: string // replacement value for leaf node name-vale pair values
}
```

### Display while occluded action

* Relocates a specified DOM object to a new location within the parent container selector
* Displays a the previously hidden DOM object while the content is occluded
* Primary use is to show controls needed to reveal the occluded content
* The specified object is inserted immediately after the first element that matches the provided selector within the parent container selector
* see also [[Gatekeeping|Gatekeeping]]

```js
{
    type: 'display',
    id: id attribute of the DOM element
    after: cssSelectorString // e.g. '#section-title &gt; div &gt; div.banner'
}
