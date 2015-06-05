# the root of all ~~evil~~ impressive

This is root for every high-impress presentation. Just add a `<hi-presentation>` element to your html and let the magic happen.

## controlls

<dl>
    <dt>Move by mouse click</dt>
        <dd>click on a step which is currently not the active step to trigger a move to it.</dd>
    <dt>next substep</dt>
        <dd><kbd>Space</kbd> or <kbd>&rarr;</kbd> will show the next substep or goes to the next step if no more substeps are found.</dd>
    <dt>next step</dt>
        <dd><kbd>&darr;</kbd>, <kbd>&#8633;</kbd> or <kbd>Page down</kbd> goes to the next step ignoring potential substeps.</dd>
    <dt>previous step</dt>
        <dd><kbd>&uarr;</kbd>, <kbd>&larr;</kbd> or <kbd>Page up</kbd> goes to the previous step.</dd>
    <dt>B-key</dt>
        <dd><kbd>B</kbd> toggles the display to be black.</dd>
    <dt>reset substeps</dt>
        <dd><kbd>R</kbd> resets all substeps on the currently active step.</dd>
</dl>

## attributes
<dl>
    <dt>width (default:1024)</dt>
        <dd>sets the width high-impress should assume for all step of the presentation</dd>
    <dt>height (default: 768)</dt>
        <dd>sets the height high-impress should assume for all step of the presentation</dd>
    <dt>max-scale (default:1)</dt>
        <dd>set the maximum scale high-impress should use when upscaling steps, if the browser viewport is bigger then the given width and height</dd>
    <dt>min-scale (default: 0)</dt>
        <dd>set the minimum scale high-impress should use when upscaling steps, if the browser viewport is bigger then the given width and height</dd>
    <dt>perspective (default: 1000)</dt>
        <dd>CSS3 perspective used for transformations</dd>
    <dt>transition-duration (default: 1000)</dt>
        <dd>Duration of the animation between steps in ms</dd>
    <dt>auto-position (default: false)</dt>
        <dd></dd>
    <dt>auto-margin (default: 0)</dt>
        <dd></dd>
</dl>
> Every property can be found from javascript under a camelCased name instead of dashes.


## javascript API
<dl>
    <dt>nextStep([duration])</dt>
        <dd>triggers the presentation to move to the next step.
        <br>Takes an optional duration for the transition in ms</dd>
    <dt>nextSubstep([duration])</dt>
        <dd>goes to the next substep. If there are no more substeps to show nextStep is called
        <br>Takes an optional duration for the transition in ms</dd>
    <dt>prevStep([duration])</dt>
        <dd>triggers the presentation to move to the previouse step
        <br>Takes an optional duration for the transition in ms</dd>
    <dt>goto(step [, duration])</dt>
        <dd>goes directly to the specified step. step can be the index for the next step in the list of all steps or a string with a id.
        <br>Takes an optional duration for the transition in ms</dd>
    <dt>on (event, callback [, capture])</dt>
        <dd>a shortcut to this.addEventListener(event, callback, capture)</dd>
    <dt>onEnter (callback [, capture])</dt>
        <dd>a shortcut to this.addEventListener('hi:enter', callback, capture)</dd>
    <dt>onEntering (callback [, capture])</dt>
        <dd>a shortcut to this.addEventListener('hi:entering', callback, capture)</dd>
    <dt>onLeave (callback [, capture])</dt>
        <dd>a shortcut to this.addEventListener('hi:leave', callback, capture)</dd>
    <dt>setSteps(steps)</dt>
        <dd>modifies the current list of steps.
        <br>Triggers a autoposition but no goto.</dd>
    <dt>steps [read-only property]</dt>
        <dd>array of step elements in the presentation</dd>
    <dt>numberOfSteps [read-only property]</dt>
        <dd>the number of elemtents in the steps array</dd>
    <dt>activeStep [read-only property]</dt>
        <dd>the hi-step element which is currently active</dd>
    <dt>activeIndex [read-only property]</dt>
        <dd>the index of the active step in the steps array (zero based)</dd>
    <dt>activeNumber [read-only property]</dt>
        <dd>natural number of the current active step. Equals to activeIndex + 1 </dd>
</dl>

## javascript events

<dl>
    <dt>hi:ready</dt>
        <dd>is triggered when the api of the presentation and all steps is available</dd>
    <dt>hi:leave</dt>
        <dd>is triggered from the step that is left, but bubbles up</dd>
    <dt>hi:enter</dt>
        <dd>is triggered from the step that is entered, but bubbles up</dd>
    <dt>hi:entering</dt>
        <dd>is triggered from the step that is entered when the transition animation starts, but bubbles up</dd>
    <dt>hi:substepChanged</dt>
        <dd>is triggered form the currently active step, when the state of substeps changes. Event details contains a list of
        old and new aktive substeps under <code>oldSubsteps</code> respectively <code>newSubsteps</code>.</dd>
</dl>