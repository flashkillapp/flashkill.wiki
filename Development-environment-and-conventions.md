# What do you need to know to contribute

* Well, `git` obviously 😄
* Some `JavaScript` and `HTML` knowledge will be usefull
* Know your way around the Browser debugging tools
* Most of what you need to know about browser extensions is described below
* The english language. You will have noticed by now, that we decided to keep everything, be it code, commit messages or documentation, in english. Even though the extension is only used by the german CS community, the contents of this repository could be helpful to anyone around the world. But only in english 😃 

# Setup your flashkill development environment

* Fork the `flashkillapp/flashkill` repository to your github account
* Clone the github repository with `git clone https://github.com/[your account name]/flashkill`
* You are likely already running the production version of the extension in your main browser. To have a comparison all the time and to distinguish between the development and production versions more easily, we suggest to use a different browser for development. If chrome is your main browser, consider downloading [chromium](https://www.chromium.org/) but make sure that the extension also runs in firefox before you commit your changes.
* The directory that you should load as an unpacked extension into your browser is the `src` directory.
In chrome you simply choose the directory, in firefox you choose the `manifest.json` files as the source.
For detailed instructions please checkout [this wiki post](https://github.com/flashkillapp/flashkill/wiki/Manual-browser-extension-install#import-the-extracted-extension-into-your-browser).

# Navigating the extension code

We aim to maintain a directory structure as close to the industry standards as possible but if this is your first time writing a browser extension, this is hopefully a good introduction.

## `src` directory

This is where all the extension code, that is everything that you actually load into the browser, lies.
The directories `icons` and `thirdParty` are pretty uninteresting, you don't really touch those.
The most interesting things happen in the `scripts` directory, all `JavaScript` code goes in there.
Appart from that you will find the `popup.html` and `.css` files which describe the popup window that appears when you click on the flashkill logo amongst your browser extensions. There is a `.js` file for the popup window as well and of course it is located in the `scripts` directory 😄.

And then there is one more file. The `manifest.json`, the heard of the browser extension.

## `manifest.json`

This file defines the extension, giving it a name, a version, listing its permissions and telling the browser when to execude which script. There are two different types of scripts defined, the `background` and the `content` scripts.

### `background` scripts

These scripts are loaded each time you visit one of the pages the extension has permissions for. On their own these scripts don't do anything with the extension because they don't even have access to what is going on in your browser window. We mainly use these scripts to define listeners that will for example request other 99Damage pages and provide their content. You can read more about `background` scripts [here](https://developer.chrome.com/extensions/background_pages).

```json
"background": {
  "scripts": [
    "scripts/teampage/members/background.js"
  ]
}
```

### `content` scripts

The `content` scripts on the other hand have access to the DOM and it is in here where we add elements such as the faceit elo and faceit level images into the page. You can see that they are paired with a match string, which describes the urls this script should be loaded on.

```json
"content_scripts": [
  {
    "matches": ["https://liga.99damage.de/de/leagues/teams*"],
    "js": [
      "scripts/teampage/members/content.js"
    ]
  }
]
```

# What to contribute

We keep track of all the known issues on [this board](https://github.com/flashkillapp/flashkill/projects/1). By looking at the issues on the board you get a view on what we already filtered out to be issues to be worked on and usually some clear description of what has to be done to fix the issue. We even mark issues with [good first issue](https://github.com/flashkillapp/flashkill/projects/1?card_filter_query=label%3A%22good+first+issue%22) if we consider an issue to be solvable without too much knowledge about the extension code.

You are of course also welcome to just code away and implement your own ideas and enhancements into the this extension. Please let us know if you came up with something amazing 😮 

# Commit your changes

* If you start development on a new issue, it might be a good idea to leave a comment, that you are looking into this and keep an eye on the conversation going foreward.
* Make sure you have the latest version of `flashkillapp/flashkill/master` and branch off from it with `git checkout -b short-description-of-the-issue`.
* After you made changes to your code and want to commit them, please write [a descriptive commit message](https://chris.beams.io/posts/git-commit/).
* It's good practice to make your branch a remote branch as soon as you do your first commit. To do so use `git push -u origin short-description-of-the-issue`. This will ensure that all future pushes on this local branch will go to the remote branch for this feature.
* If you are done and have tested the extension, you can create a pull request to the `flashkillapp/flashkill` repository. Visit `https://github.com/[your github username]/flashkill/branches` and click `New pull request`, on the remote branch you were working on. Make sure that you select `base repository: flashkillapp/flashkill` and `base: master`.
* Give the pull request some short descriptive title and use the body to describe on a high level what changes you made. Be sure to include something like "Resolves #13" in the body if you worked on resolving issue 13.
* After you created the pull request, we will take a look at your changes and hopefully be able to integrate them into the production version of the extension 😃.