To develop with `CoreLib`, you will need to install the `CoreLib Package` into your `ModSDK Project`.

## Preparation
The `CoreLib Package` uses `git` packages, this means you **MUST** install [git](https://git-scm.com/download/win) and add it to your `PATH environment variable`.  

Notes:
- After installing `git` make sure to close `Unity` and `Unity Hub` ***COMPLETELY!***
- `Unity Hub` does not close when you close the window and needs to be exited from the `Windows Notification Area`

## Installation
Navigate to your `ModSDK Project` root, and open the `Packages` folder. Edit the `manifest.json` file with your favorite text editor. 

Add following line at the beginning to your dependencies:
```
"ck.modding.corelib": "https://github.com/CoreKeeperMods/CoreLib.git?path=/Assets/CoreLibPackage#main",
```
It will look like this after adding it:
```json lines
{
  "dependencies": {
    "ck.modding.corelib": "https://github.com/CoreKeeperMods/CoreLib.git?path=/Assets/CoreLibPackage#main",
    //the rest of your package dependencies
  }
}
```
If you want to install latest version of CoreLib use `#main` at the end. However; it is highly recommended that you lock your version, and update it manually. To do that replace `#main` with `#tag`. For example `#3.6.4`.
```
"ck.modding.corelib": "https://github.com/CoreKeeperMods/CoreLib.git?path=/Assets/CoreLibPackage#3.6.4",
```
Please note that the `CoreLib Package` version is separate from CoreLib submodules version on Mod.io. This is because this package combines all submodules and other tools. 

To find out the correct version to target read the release notes for the CoreLibPackage [here](https://github.com/CoreKeeperMods/CoreLib/releases).

## Done
Now you can open your project, and you will have CoreLib ready to be used.

<img alt="package-directory" src="https://github.com/user-attachments/assets/ef618002-aec9-4add-89db-ce5112393096" />
