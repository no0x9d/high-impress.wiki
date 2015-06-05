# The journey of a thousand presentations begins with one `<hi-step>`.

## substeps
A substep is a part of a step which should be viewed in sequence while the parent step is active.
To mark a substep just add the `.substep` class to it. This is not restricted to `<li>` elements. In fact every
html element can be a substep. 

Most of the times you want to display entries of a list in order. For convenience, so you don't have to add a `class = "substep"` to every `<li>` element, just add the `.substeps` (note the plural s) to the parent `<ul>` or `<ol>` element.

The visibility of substeps is controlled via CSS classes, so it' full customizable. Substeps have one - and only one - of the following three CSS classes:
<dl>
    <dt>future</dt>
       <dd>every step is initialized with the class <code>.future</code></dd>
    <dt>present</dt>
    <dd>the current active substeps have the class <code>.present</code></dd>
    <dt>past</dt>
    <dd>when <code>nextSubstep()</code> is called the currently <code>.present</code> substeps get the class <code>.past</code>.</dd>
</dl>

Additionaly you can group substeps, so that they are processed at the same time by adding a `data-group` attribute with the same value to all elements of the group. it must not be a numeric value, because it does not change the order in which the substeps are processed.

## attributes
<dl>
    <dt>x (default:0)</dt>
        <dd></dd>
    <dt>y (default:0)</dt>
        <dd></dd>
    <dt>z (default:0)</dt>
        <dd></dd>
    <dt>rotate-x (default: 0)</dt>
        <dd></dd>
    <dt>rotate-y (default: 0)</dt>
        <dd></dd>
    <dt>rotate-z (default: 0)</dt>
        <dd></dd>
    <dt>rotate (default: 0)</dt>
        <dd>alias for <code>rotateZ</code></dd>
    <dt>scale (default: 1)</dt>
        <dd></dd>
    <dt>auto-position (default: false)</dt>
        <dd></dd>
    <dt>auto-margin (default: 0)</dt>
        <dd></dd>
    <dt>next-step(default: undefined)</dt>
        <dd></dd>
    <dt>prev-step (default: undefined)</dt>
        <dd></dd>
</dl>


## javascript API
<dl>
    <dt>nextSubstep()</dt>
        <dd>returns true if a next substep is available, otherwise returns false.</dd>
    <dt>initSubsteps()</dt>
        <dd>resets all substeps on this step to the 'future' state.</dd>
    <dt>on(event, callback [, capture])</dt>
        <dd>Shortcut for addEventListener</dd>   
    <dt>off(event, callback [, capture])</dt>
        <dd>Shortcut for removeEventListener</dd>
    <dt>onEnter (callback [, capture])</dt>
        <dd>a shortcut to this.addEventListener('hi:enter', callback, capture)</dd>
    <dt>onEntering (callback [, capture])</dt>
        <dd>a shortcut to this.addEventListener('hi:entering', callback, capture)</dd>
    <dt>onLeave (callback [, capture])</dt>
        <dd>a shortcut to this.addEventListener('hi:leave', callback, capture)</dd>
</dl>

## javascript events

<dl>
    <dt>hi:leave</dt>
        <dd>is triggered when the step is left</dd>
    <dt>hi:enter</dt>
        <dd>is triggered when the step is entered</dd>
    <dt>hi:entering</dt>
        <dd>is triggered when the transition animation to this step starts</dd>
    <dt>hi:entering</dt>
        <dd>is triggered when the transition animation to this step starts</dd>
    <dt>hi:substepChanged</dt>
        <dd>is triggered when the state of substeps on this step changes. Event details contains a list of
        old and new aktive substeps under <code>oldSubsteps</code> respectively <code>newSubsteps</code>.</dd>
</dl>