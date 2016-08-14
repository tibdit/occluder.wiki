# CSS

Elements with occluded text nodes have the CSS class '_occluded-text' added.

## CSS injection

### Default style rule

By default, the following CSS style rule will be injected into the document head:

```html
<style id='_occluder-css' type='text/css'>
    ._occluded-text, ._occluded-text * {
        text-shadow: 0px 0px 6px black, 0px 0px 8px black, 
            0px 0px 10px black, 0px 0px 12px black, 
            0px 0px 14px black, 0px 0px 16px black !important;
        color: rgba(0,0,0,0) !important;
        text-decoration: none !important;
    }
</style>
```

### Injecting a stylesheet link element instead

If `css: url` is specified in the settings object, occluder will instead create a link to the stylesheet specified by the url parameter.  This stylesheet should at least provide formatting for the _occluded-text class as above.

```html
<link id='_occluder-css' type='text/css' rel='stylesheet' href='url'>
```

### Preventing CSS injection

If `css: false` is specified in the settings object, no css injection will be attempted.

## Standard appearance

With the text action using '-' as the replacement character, the rule above gives an appearance similar to the below image:

[[https://github.com/tibdit/occluder/blob/master/samples/images/occlude-text-sample-1.png|alt=occluded text]]
