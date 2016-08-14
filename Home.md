occluder.js is a tool that modifies DOM object contents to obscure it.

jQuery or equivalent DOM selection $() and object/array iterators like $().each() and $().merge() are required.

Text node characters can be replaced with a character (e.g. '-').
Links (href) can be removed from A tags.
Classes can be removed from elements.
And arrays and objects can be iterated to replace leaf values.

One or more DOM elements used for [[gatekeeping|Gatekeeping]] the occluded content (e.g. payment functions) can be specified.  These should be display: none; by default.  

Occluder.occlude( { settings } ) returns a function used to reveal the occluded content.

### Settings

A settings object is passed to Occluder.occlude() and tells it what to do.

Container elements for the content to be occluded are specified using the containerSelector property.

A list of [[Actions|Actions]] are used to control the occluding process.  Multiple actions of each type are allowed.

After-occlude and after-reveal [[Callbacks|callbacks]] are available to update other page elements, for example, refreshing charts to reflect occluded or restored chart data.

e.g.
```js
var occluderSettings= {
    containerSelector: '.main-article-body',
    actions: [
        {   type: 'text', 
            selector: 'P, TD', 
            with: '-' 
        },
        {   type: 'link', 
            selector: 'A',
            with: '' 
        },
        {   type: 'class', 
            selector: '.star-rating', 
            classes: 'stars-1 stars-2 stars-3 stars-4 stars-5',
            with: 'stars-0'
        },
        {   type: 'data', 
            arrays: [ chart_data ], 
            keys: [ 'year', 'category' ], 
            with: '' 
        },
        {   type: 'display',
            id: 'tib-button-container',
            after: 'div > div.banner'
        }
    ],
    afterOcclude: function() { alert('occluded'); },
    afterReveal: function() { $.each( AmCharts.charts, function(i) { this.validateData(); }); }
};
revealer= Occluder.occlude( occluderSettings);
```
