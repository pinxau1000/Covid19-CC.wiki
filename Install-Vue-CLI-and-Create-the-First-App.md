## Installing [Vue CLI](https://cli.vuejs.org/)
1. Install [Node.JS](https://nodejs.org/) (and [NPM](https://www.npmjs.com/)).
2. Install [Vue CLI](https://cli.vuejs.org/) globally [using NPM](https://www.npmjs.com/package/@vue/cli) with `npm install -g @vue/cli`.
   - If a `EACCES` error is thrown during installation probably you don't have the required permissions. You need to reinstall Node.JS and NPM with a Node version manager or change NPM's default directory. See this wiki's to install Node.JS or refer to [this NPM guide](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally) to solve this problem.


## Created the first Vue project
1. Run `vue create <Project Name>`. In this tutorial we will skip the prompts and use the default values using the command `vue create -d hello-world`.
   - If you get an `ENOENT` error you probably are creating the project on a shared folder. We could find solutions to this problems, so you either create the project on another folder or install [Node.JS](https://nodejs.org/) on the host machine.
2. Change directory to the project directory. `cd hello-world`.
3. Serve the app with `npm run serve`.
4. You should be able to navigate to the App interface using the browser.

### Done :ok_hand: