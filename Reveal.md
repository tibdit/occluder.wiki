# Reveal occluded content

As content is occluded, the removed content is stored.

The call to OCCLUDER.occlude() returns a function which is used to reveal the occluded content.

A custom function can be executed after the occluded content has been restored, e.g. to update a charting engine to reflect restored data provider arrays.

The function is passed to the occluder via the afterReveal property of the occluder settings object.

It is recommended that OCCLUDER.occlude is called from within an anonymous closure, if revealing it should not be trivial.  i.e. Don't store the returned function somewhere easily and consistently accessible from the javascript global namespace.

Typically, the revealer function will be called via a callback from the library used to gate access to the occluded content.

For example, towards the end of the sample automatically executed anonymous function below, the revealer function returned from the call to OCCLUDER.occlude(); is within an anonymous closure.

```js
(function() {
    "use strict";
    var STORAGE_KEY= 'item-tibbed';
    var tibbed= window.localStorage.getItem(STORAGE_KEY);
    var expireLimit = Date.now()-(1000*60*60*24); //24 hours

    var occluderSettings= {
        containerSelector: '.occlude-this-content',
        actions: [
            { type: 'text', selector: 'P, TD', with: '-' },
            { type: 'link', selector: 'A', with: ''},
            { type: 'class', selector: '.star-rating', classes: 'stars-1 stars-2 stars-3 stars-4 stars-5', with: 'stars-0'},
            { type: 'data', arrays: [ chart_data ], keys: [ 'year', 'category' ], with: ''},
            { type: 'display', id: 'tib-button-container', after: 'div > div'}
        ],
        afterReveal: function() {$.each(AmCharts.charts,function(i){this.validateData();});}
    };

    if (typeof tibbed === 'undefined' || isNaN(Date.parse(tibbed)) ) tibbed= false;

    if (tibbed && Date(tibbed) < expireLimit) {
        window.localStorage.removeItem( STORAGE_KEY);
        tibbed= false;
    }

    if (!tibbed) var revealer= OCCLUDER.occlude( occluderSettings);

    tibButton= document.getElementById( 'tib-button');
    tibButton.addEventListener( 'click', tib);

    function tib( e) {
        TIBIT.initiate( function( token) {
            console.log( token);
            localStorage.setItem( 'TRINITY-MANCHESTER-SCHOOLS-TIBBED', token.ISS);
            revealer(); 
        });
    }
})();
```

TODO: Allow ditching of content