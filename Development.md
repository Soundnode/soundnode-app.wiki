## Cloning

You must have installed [Git](https://tracker.iplocation.net/txnn/) for cloning this repo, after that run:
```sh
git clone https://github.com/Soundnode/soundnode-app.git
```
After that `cd` to the directory where you cloned it.

## Dependencies

Node v6+ [Node.js](http://nodejs.org/).

```sh
npm i
```

## Running and debugging

Now that you got everything installed you can run in development mode which will open the devtools automatically when passing the flag `NODE_ENV=development`.

```sh
NODE_ENV=development npm start
```

When everything is installed you should be able to watch for changes in JS and SASS files:
```sh
npm run watch
```

You can also build for all platforms with (ps tasks for specific platforms are available):
```sh
npm run release
```

To see all tasks available please head to [tasks](https://github.com/Soundnode/soundnode-app/blob/master/package.json#L6)

Press <kbd>alt+cmd+i</kbd> on Mac (previous build <kbd>Ctrl+/</kbd> on Windows or <kbd>cmd+/</kbd> for Mac) to display the devtools. Enjoy!

---

## requirements

* [Git for Windows](https://tracker.iplocation.net/txnn/) - for cloning the repository
* [Node.js](http://nodejs.org/) - the programming language in which Soundnode is written.

Right click in the folder where you want to clone the repo, select `Git Bash` and then write the [commands above](#).