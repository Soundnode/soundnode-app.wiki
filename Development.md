## Cloning

You must have installed [Git](http://git-scm.com/) for cloning this repo, after that run:
```sh
git clone https://github.com/Soundnode/soundnode-app.git
```
After that `cd` to the directory where you cloned it.

## Dependencies

You will also need to install [Node.js](http://nodejs.org/).
After that install [Grunt](http://gruntjs.com/) and [Webpack](https://webpack.github.io/):
```sh
npm i -g grunt-cli webpack
```

## Running and debugging

Run the following once to install the dependencies:
```sh
npm i --legacy-bundling
```

Watch for SCSS/CSS changes:
```sh
grunt watch
```

You can also build for all platforms with:
```sh
grunt build
```

Press <kbd>Cmd+/</kbd> (<kbd>Ctrl+/</kbd> on Windows) to display the dev tools. Enjoy!

---

## For Windows

### Apps needed

* [Git for Windows](http://git-for-windows.github.io/) - for cloning the repository
* [Node.js](http://nodejs.org/) - the programming language Soundnode is written in

Right click in the folder where you want to clone the repo, select `Git Bash` and then write the [commands above](#).