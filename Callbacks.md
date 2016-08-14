# Callbacks

To run custom code after content has been occluded or revealed, specify a callback function.

e.g. Refresh a charting engine after chart data objects have been occluded

```js
var occluderSettings= {
    containerSelector: cssSelectorString,
    actions: [ { action }, { action }, ... ]
    afterOcclude: function,
    afterReveal: function // e.g. function(){$.each(AmCharts.charts,function(i){this.validateData();});}
}
```
