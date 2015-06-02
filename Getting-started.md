# Get the good stuff


## Get a template with batteries included (recommend)
There are two ways to get you going with high-impress presentations. For new standalone presentation I recommend to use my [high-impress-starter](https://github.com/no0x9d/high-impress-starter) template which includes every dependency you need and also includes a ready-to-go presentation template, additional samples and styles.

It is a git repository, so you can simply clone it from your command line with
```
$ git clone https://github.com/no0x9d/high-impress-starter.git
```
or download it from [here](https://github.com/no0x9d/high-impress-starter/archive/master.zip).

## Bower to the rescue
The second option is to use bower, because this repository is actually a bower component.
```
$ bower install high-impress
```
This downloads you high-impress and all it's dependencies (mainly [polymer](https://www.polymer-project.org)) and you are ready to go.

The code for a minimal HTML page, which creates a presentation with just a single step, would look like this.
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <!-- the next two scripts are for compatibility reasons only, 
         because firefox doesn't have html imports-->
    <script src="bower_components/webcomponentsjs/webcomponents-lite.min.js"></script>
    <script src="bower_components/high-impress/libs/helper.js"></script>
    
    <link rel="import" href="bower_components/high-impress/high-impress.html">
</head>
<body>
    <hi-presentation auto-position>
        <hi-step>
            Hello World!
        </hi-step>
    </hi-presentation>
</body>
</html>
```

# And show what you have got

Because most modern browser have restrictions, when opening files directly from the filesystem I recommend to open your presentation from a local webserver. There are many simple methods to do this depending on your system.
All methods require you to have a command line open in your presentation directory.

### Node.js or iojs
When you use my [high-impress-starter](https://github.com/no0x9d/high-impress-starter) template, you can use the included [node-static](https://www.npmjs.com/package/node-static) module to run your presentation with

```
$ npm start
```

### Python 2.x
```
$ python -m SimpleHTTPServer
```


### Python 3.x
```
$ python -m http.server
```

Now view your presentation at [http://localhost:8080](http://localhost:8080)

Reading further at [[Beginners guide|Beginners-guide]]