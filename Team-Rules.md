### Team Behavior

### Coding Practices
We will be using linters to enforce a common coding style. These should be run prior to any commits but they will be run at the end of every sprint to cover edge cases.

**Linters**: [NodeJS](https://marketplace.visualstudio.com/items?itemName=waderyan.nodejs-extension-pack), [Pug](https://marketplace.visualstudio.com/items?itemName=mrmlnc.vscode-pugbeautify), [Sass](https://marketplace.visualstudio.com/items?itemName=glen-84.sass-lint)

Below is the suggested Visual Studio Code settings.json file for using the above linters.
```json
{
    "git.ignoreLimitWarning": true,
    "eslint.run":"onSave",
    "sasslint.enable": true,
    "sasslint.run": "onSave"
}
```

**Repository**

All new branches should be branched off of the `develop` branch. After significant changes have occurred, the `develop` branch can be merged into `master`. `develop` should at no point be deleted. When testing, `develop` or anything branched off of it can be deployed to staging. Only after code runs properly on staging and it passes all written tests should it be merged onto `master`.