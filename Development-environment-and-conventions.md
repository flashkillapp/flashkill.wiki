# Setup your flashkill development environment

* Clone the repository from `git clone git@github.com:flashkillapp/flashkill.git`
* You are likely already running the production version of the extension in your main browser. To have a comparison all the time and to distinguish between the development and production versions more easily, we suggest to use a different browser for development. If chrome is your main browser, consider downloading [chromium](https://www.chromium.org/) but make sure that the extension also runs in firefox before you commit your changes.
* The directory that you should load as an unpacked extension into your browser is the `src` directory.
In chrome you simply choose the directory, in firefox you choose the `manifest.json` files as the source.
For detailed instructions please checkout [this wiki post](https://github.com/flashkillapp/flashkill/wiki/Manual-browser-extension-install#import-the-extracted-extension-into-your-browser).

# Navigating the extension code

We aim to maintain a directory structure as close to the industry standards as possible but if this is your first time editing a browser extension, this might give a good starting point on where to look at.

## `src` directory

## `manifest.json`

## `content` and `backend` scripts

# What to contribute

We keep track of all the known issues on [this board](https://github.com/flashkillapp/flashkill/projects/1). By looking at the issues on the board you get a view on what we already filtered out to be issues to be worked on and usually some clear description of what has to be done to fix the issue. We even mark issues with [good first issue](https://github.com/flashkillapp/flashkill/projects/1?card_filter_query=label%3A%22good+first+issue%22) if we consider an issue to be solvable without too much knowledge about the extension code.

You are of course also welcome to just code away and implement your own ideas and enhancements into the this extension. Please let us know if you came up with something amazing :)

# Commit your changes