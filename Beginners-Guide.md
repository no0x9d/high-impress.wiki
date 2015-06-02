## Before you start

This document tries to explain the different use cases of **high-impress** and how to build some basic presentations. 

I assume you have taken all steps described in [Getting started](), so you have: 
* a directory for your presentation, 
* **high-impress** and it's dependencies
* a minimal HTML page with **high-impress** imported or my starter-template
* a local webserver

## Build a basic PowerPoint'y presentation

#### Start your presentation

Building 2D slide based presentation is totaly possible and supported by **high-impress**.
 
Set the width and height for your presentation, use the auto-position feature of **high-impress** with `auto-position` and set the margin between your steps with `auto-margin`. 

```html
<hi-presentation width ="1280" height="720" auto-position auto-margin="50">
</hi-presentation>
```

#### Adding slides (steps in high-impress)

**high-impress** now takes care to position all your steps which have the default position of 0 for x and y and you can start adding steps by adding `<hi-step>` elements inside your presentation.

```html
<hi-presentation width ="1280" height="720" auto-position auto-margin="50">
    <hi-step id="hello" class="slide">
        <h1>Hello World<h2>
    </hi-step>
</hi-presentation>
```

Inside of `<hi-step>` elements can be any HTML structure of your liking. The styling of your presentation is completely realized by CSS and **high-impress** does nothing to aid to.
 
 The [high-impress-starter][high-impress-starter] project jumps into the breach and tries to provide some basic styling and sample presentations. One example for styles is the `.slide` class seen above, which transforms your step in a elegant slide with white background and rounded corners.

I challange you to build your very own presentation template, but until then the [high-impress-starter][high-impress-starter] project should give you an starting point for you.

## Quick'n dirty (markdown slides)
> **Info:** Please read the section about [hi-markdown](https://github.com/no0x9d/high-impress/wiki/Plugins#hi-markdown) on the [[Plugins wiki page|Plugins]] for more information on how to use markdown in your Slides.

If you need some quick slides for a spontaneous meeting or you brainstorm for you final presentation, the fastest way to do some textual slides is with markdown.

Set the width and height for your presentation and - to speed everything up - use the auto-position feature of **high-impress** with `auto-position` and set the margin between your steps with `auto-margin`.

Now annotate every `<hi-step>` with the `data-markdown` attribute, but remember to not indent your markdown text, because the parser will treat indented text as unformatted code blocks.

```html
<hi-presentation width="1280" height="720" auto-position auto-margin="50">
  <hi-step data-markdown>
# Rules of the fightclub
## fast and simple
  </hi-step>
  
  <hi-step data-markdown>
# The rules of the Fight Club
1. RULE: You do not talk about FIGHT CLUB.
2. RULE: You DO NOT talk about FIGHT CLUB.
3. RULE: If someone says "stop" or goes limp, taps out the fight is over.
4. RULE: Only two guys to a fight.
5. RULE: One fight at a time.
6. RULE: No shirts, no shoes.
7. RULE: Fights will go on as long as they have to.
8. RULE: If this is your first night at FIGHT CLUB, you HAVE to fight.
  </hi-step>
</hi-presentation>
```

**Please note:** It is possible to do an entire presentation in markdown, but because of the nature of the markdown language styling and positioning of elements is quite difficult. I recommend this only for textual slides with a good default stylesheet. Position and sizing of images can be archived with my custom markdown extension mentioned at [hi-markdown](https://github.com/no0x9d/high-impress/wiki/Plugins#hi-markdown). 
Class based functionality like substeps is not possible with pure markdown at the moment.

## The Presentation! (now in 3D)

While simple, slide-based presentation are well supported, the main use case is to build presentations that utilize all translate, rotate and scale functionality that high-impress has to offer, to create some outstanding pieces.
 
Every `hi-step`can be positioned anywhere on the presentation pane with setting it's attributes.

* **x, y, z** - sets the *center* of the `hi-step` to the specified coordinates. In the Browser the x-axis goes from left to right, the y-axis goes from top to bottom and the z-axis goes from back to front
* **rotate-x, rotate-y, rotate-z (aka rotate)** - rotates the `hi-step` around the chosen axis with values specified in degree. If you are just using 2D rotations, you can simply use the `rotate` attribute.
* **scale** - sets the size of the `hi-step` with 1 as default
 

[high-impress-starter]: https://github.com/no0x9d/high-impress-starter
