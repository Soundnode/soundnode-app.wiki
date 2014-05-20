## Dependencies

You will need [node.js](http://nodejs.org/). Then install grunt:
```
$ npm install -g grunt-cli
```

## Running and debugging

Run at least once to install dependencies
```
$ npm install
```

Watch for SCSS/CSS changes:
```
$ grunt watch
```

You can also build for all platforms with:
```
$ grunt build
```
Press F12 to display the dev tools. Enjoy!

**Attention: grunt build are not currently working for development.** <br>
please take a look here for [development build](https://github.com/Soundnode/soundnode-app/wiki/Development#ideseditors)

Currently Gaze to watch all files and reload the app is disabled due to memory leaks and instability.

***

# For Windows

## Apps needed

* [Git](http://git-scm.com/) - this is the base for every thing.
 * Note: Select this option while installing git <br>
![Git Installion](http://imgur.com/QbVf2rc.png)
* [NodeJs](http://nodejs.org/) - the base for the server
 * install both and then go to the folder where the app is like this: "G:\GitHub" and then that will be the folders of the app and right click, then go to "Git Branch" and choose version, after that click on "Git Bash"
![windows image](http://i.imgur.com/I5Rp4h5.png)

After this a console will appear, then write the following [codes above](https://github.com/Soundnode/soundnode-app/wiki/Development#running-and-debugging)

## IDE's/Editors

Debug using Sublime Text 2/3 [here](https://github.com/rogerwang/node-webkit/wiki/Debugging-with-Sublime-Text-2-and-3)