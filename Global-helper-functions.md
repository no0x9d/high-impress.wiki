# sugar, sugar

## window.HighImpress || window.hi
**high-impress** comes with a bunch of helper functions to make your live a little bit easier when you want to interact with the presentation through it's API.

high-impress will publish it's API under the global object `window.HighImpress` and also - if it's not already present - under `window.hi`. 
For brevity I will from now on use `hi` as synonym for `HighImpress` in enviroments where `hi` is already an existing object.

### `hi.ready(callback)`
Because **high-impress** uses polymer you have to wait for the `polymer-ready` event, before you can safely use all public API calls.

To make interaction simpler, the `hi.ready()` function takes a callback, which is executed after the `polymer-ready` event or immediately if the event already fired.

To make things even more conviniend you can use a shorthand simmilar to jquery with just `hi(callback)`.

### `hi.getPresentation()`
If this method is called from a `<script>` tag within a `<hi-presentation>` this element is returned.

If the call happens from the outside or in a callback the funtion returns `hi.$("hi-presentation")`, which gives you the first `<hi-presentation>` on the page.

A shorthand is to call `hi()` with no parameters.

### `hi.setSteps(steps [, presentation])`
Helper method to call `setSteps` on `presentation` after the `hi-presentation:dom-ready` event

If no presentation is specified the return value of `hi.getPresentation()` is used.

Also available with `hi(steps[, presentation])`

### `hi.$(selector [, context])`
Shorthand for `context.querySelector(selector)` or `document.querySelector(selector)` if no context is specified.

Also available with `hi(selector[, context])` where selector has to be a string.

### `hi.$$(selector [, context])`
Same as `hi.$` but returns an array with all found elements instead only the first.

### `hi.byId(id)`
Shorthand for `document.getElementById(id)`

### `hi.arraify(a)`
`arraify` takes an array-like object and turns it into real Array to make all the Array.prototype goodness available.