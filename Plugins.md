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

Example `![{#id, .class1.class2, width: 50px, lang=de, data-description=thumbs up, new alt text}](image.jpg "optional title")`
