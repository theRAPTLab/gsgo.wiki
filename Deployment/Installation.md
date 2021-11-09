~~~
tested on Intel MacOS Mojave, Catalina, and clean Big Sur Intel.
tested on Apple Silicon MacOS Monterey clean
~~~

If you are installing on a clean MacOS Mojave or later system, you'll need to do some initial setup. After this, you shouldn't have to do it again. 

### 1. Install the **XCode Command Line Tools**

This adds a bunch of Unix-y command line utilities and program compilation tools. 

1. open **Terminal** app
2. enter `xcode-select --install` (accept dialog box, then wait for install to complete)

You may be asked to accept the xcode license agreement. Just type the command and press space a bunch of times until you can type "agree"

### 2. Install Node Version Manager

To install NodeJS, we are going to use the **Node Version Manager** (nvm). This will allow us to set which version of NodeJS we want to use on a per-directory basis. Quick install:

* open Terminal
* if you are on MacOS Catalina or later, type `touch .zshrc`. If you are on an earlier version, type `touch .bash_profile`
* go to `https://github.com/nvm-sh/nvm`
* copy the `curl` script string from the README, and execute it in the command line
* **close terminal window, and reopen it**...this will load the modified shell environment.
* `cd` to the GEMSTEP repo directory, and type `cat .nvmrc` to see which version of node we're using (v12.14.1 currently)
* `nvm install v12.14.1` - this this will install the version and set up the environment
* `nvm use` will set the current version of NodeJS to what is in the `.nvmrc` file. 

At this point, NodeJS is installed, which also installs the Node Package Manager (npm) which you will use to install and build packages. You can confirm NodeJS is installed by typing `node --version` into the terminal. You may also recover some disk space with `nvm cache clear`

NOTES on NVM USE

* You can specify a node version by name, for example `nvm use lts/fermium` will load the latest version of the "long term service Fermium" branch.
* `nvm current` will show you which version of NodeJS is active
* Apple Silicon requires Node v14 or higher
* If you get a **zsh: npm command not found** error, type `nvm alias default v12.14.1` (substitute whatever version of node you like; this will be the one that is made available if no valid `.nvmrc` is found

---
There are more developer notes in [`docs/20-tooling/20-dev-install.md`](https://gitlab.com/stepsys/gem-step/gsgo/-/blob/dev/docs/20-tooling/20-dev-install.md), but it is probably better to check with Sri or Ben about current practice first.

### 3. Running the System

After you've installed the development environment, follow the guide in [`docs/20-tooling/20-dev-running.md`](https://gitlab.com/stepsys/gem-step/gsgo/-/blob/dev/docs/20-tooling/20-dev-running.md). It covers running, updating, and switching different development branches.