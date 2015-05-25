Functionality which does not need to be in the core of high-impress is available as plugins.
# hi-markdown
This plugin enables you to write your presentation steps in markdown.

To use it, import the hi-markdown.html from the plugin directory after you imported high-impress.
```html
<link rel="import" href="bower_components/high-impress/high-impress.html">
<link rel="import" href="bower_components/high-impress/plugins/hi-markdown.html">
```

Now every HTML element with a `data-markdown` attribute is rendered using the [marked](https://github.com/chjj/marked) library.