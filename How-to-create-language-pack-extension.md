## One time local environment setup.
### 1. Follow [VS Code how to contribute](https://github.com/Microsoft/vscode/wiki/How-to-Contribute#prerequisites) instruction to prepare machine.
Please complete all steps in Prerequisites section. Actions include but not limited to below.
* Clone vscode repo.
* Install Git.
* Install Node.JS.
* Install Yarn.
* Install Python.
* Install C/C++ compiler tool chain.
### 2. Get and setup Transifex API token environment variable
* Get a Transifex API token from [https://www.transifex.com/user/settings/api](https://www.transifex.com/user/settings/api) that has access to projects `vscode-editor`, `vscode-workbench` and `vscode-extensions`.
* Set the API token to the environment variable `TRANSIFEX_API_TOKEN`.
### 3. Clone [vscode-loc](https://github.com/Microsoft/vscode-loc) repo

## Prepare language pack extension package.json file.