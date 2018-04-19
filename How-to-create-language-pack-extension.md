## One time local environment setup.
### 1. Follow [VS Code how to contribute](https://github.com/Microsoft/vscode/wiki/How-to-Contribute#prerequisites) instruction to prepare machine.
Please complete all steps in Prerequisites section. Actions include but not limited to below.
* Clone vscode repository.
* Install Git.
* Install Node.JS.
* Install Yarn.
* Install Python.
* Install C/C++ compiler tool chain.
### 2. Get and setup Transifex API token environment variable
* Get a Transifex API token from [https://www.transifex.com/user/settings/api](https://www.transifex.com/user/settings/api) that has access to projects `vscode-editor`, `vscode-workbench` and `vscode-extensions`.
* Set the API token to the environment variable `TRANSIFEX_API_TOKEN`.
### 3. Clone [vscode-loc](https://github.com/Microsoft/vscode-loc) repository

## Prepare language pack extension and package.json file.
### 1. If your language is not available, make a copy of [vscode-language-pack-template](https://github.com/Microsoft/vscode-loc/tree/master/i18n/vscode-language-pack-ps) on local machine.
* Name the folder as vscode-language-pack-[languageID]. See existing languages for reference.
### 2. Modify package.json and readme.md of your language
* Reference existing languages for example.
* Use VS Code to edit package.json in your language pack folder.
![](https://github.com/Microsoft/vscode-loc/blob/master/media/vscode-language-pack-package-json.PNG)
## Update local language pack folder with latest translation
### 1. Get latest of vscode-loc repository
* Run as Administrator of Command Prompt
* Change directory to local **vscode-loc** repository
* `git checkout master`
* `git pull`
* `git checkout -b yourbranchname`
### 2. Pull translation from Transifex
* Change directory to local **vscode** repository
* `git checkout master`
* `git pull`
* `npm run update-localization-extension {path_to_lang_pack_ext}`
## Build and test language pack extension vsix
### 1. Build vsix
* Change directory to local **vscode-loc** repository
* `npm install -g vsce`
* Change directory to vscode-language-pack[languageID]
* `vsce package` this will produce vsix package in vscode-language-pack[languageID] folder
### 2. Test vsix
* Install [VS Code Insiders](https://code.visualstudio.com/insiders/)
* Load vsix to test
``` bash
code --install-extension [name of your extension.vsix]
code --locale [the new locale id, e.g. tr]
```
### 3. Fix issues and repeat above steps if necessary.
### 4. Commit and push changes to repository
* `git add i18/vscode-language-pack[languageID]/*`
* `git commit -m "message/description"`
* `git push -u origin yourbranchname -vv`
* Visit [vscode-loc](https://github.com/Microsoft/vscode-loc) and create pull request against master branch.

## Need help
* Please create a [new GitHub issue](https://github.com/Microsoft/vscode-loc/issuesnew)
## Next Step
* See [how to publish language pack extension in Marketplace topic](https://github.com/Microsoft/vscode-loc/wiki/How-to-publish-to-Marketplace)

