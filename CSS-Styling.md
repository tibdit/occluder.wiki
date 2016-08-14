# CSS

Elements with occluded text nodes have the CSS class '_occluded-text' added.

Unless a class rule for _occluded-text already exists, the following class style rule will be injected.

```css
._occluded-text, ._occluded-text * {
    text-shadow: 0px 0px 6px black, 0px 0px 8px black, 
        0px 0px 10px black, 0px 0px 12px black, 
        0px 0px 14px black, 0px 0px 16px black !important;
    color: rgba(0,0,0,0) !important;
    text-decoration: none !important;
}
```

With the text action using '-' as the replacement character, this gives an appearance similar to the below:

[[https://github.com/tibdit/occluder/blob/master/samples/images/occlude-text-sample-1.png|alt=occluded text]]
