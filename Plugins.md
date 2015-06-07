Functionality which does not need to be in the core of high-impress is available as plugins.
# hi-markdown
This plugin enables you to write your presentation steps in markdown.

To use it, import the hi-markdown.html from the plugin directory after you imported high-impress.
```html
<link rel="import" href="bower_components/high-impress/high-impress.html">
<link rel="import" href="bower_components/high-impress/plugins/hi-markdown.html">
```
Now every HTML element with a `data-markdown` attribute is rendered using the [marked](https://github.com/chjj/marked) library.

### Extensions of the markdown standart
#### Images
Default `![alt text](image.jpg "optional title")`

The alt text can now be surrounded by curly braces and contains a comma separated list of tokens. There are five different allowed token:

1. token starting with a # are considered the element id
2. token starting with a dot are considered class names for the element. A token can contain multiple classes, all with a trailing dot.
3. 'key = value' pairs are considered attributes
4. 'key : value' pairs are considered css styles
5. if now rule matches the text is considered the alt text for the img

Example: `![{#id, .class1.class2, width: 50px, lang=de, data-description=thumbs up, new alt text}](image.jpg "optional title")`

# hi-progress

This plugin allows you to add a simple progress bar for your presentation at the bottom of your screen.
To use it, import the hi-markdown.html from the plugin directory after you imported high-impress.
```html
<link rel="import" href="bower_components/high-impress/high-impress.html">
<link rel="import" href="bower_components/high-impress/plugins/hi-progress.html">
```

Then add a `<hi-progress>` element after your presentation.
```
<hi-presentation>
    <!-- awesome presentation with a lot of steps -->
</hi-presentation>
<hi-progress></hi-progress>
```

You can customize the appearance with 3 optional attributes `color`,`height` and `tip`.
* `color` takes a CSS valid color like `color="black"` or `color=#FFF` (default = teal)
* `height` sets the height of the progress-bar (takes CSS size, default = 10px)
* `tip` sets the width of the skewed tip (takes CSS size, default = 10px)

Example: `<hi-progress color="black" height="1vh" tip="20px"></hi-progress>` sets a black progress bar whose height is allways 1% of the viewport. The tip of the progress bar is constant 20px wide.