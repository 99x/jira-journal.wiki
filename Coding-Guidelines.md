## Git

We prefer a **rebase workflow**. Most work happens directly on the `master` branch. For that reason, we recommend setting the following:
```
git config --global pull.rebase true
```

## NPM
We prefer to manage dependencies via npm. It's a good idea to have everyone on the same version. To make it easier to everone, we recommend setting the following:
```
npm config set save=true
npm config set save-exact=true
```

## VS Code

Most of the development done using [VS Code](https://code.visualstudio.com/). We prefer having a common **development workspace**. For that reason, we recommend installing following:

* Install [Beautify](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify) 
* Install [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

## Coding Style

We prefer a community driven **JavaScript Style Guide** when writing javascript. For that reason, we recommend to follow Airbnb [`javascript`](https://github.com/airbnb/javascript) style guide.

Since some of the [ES6 syntax doesn't are not supported](http://node.green/) by NodeJS yet we recommend to use existing best practices with ES5.
