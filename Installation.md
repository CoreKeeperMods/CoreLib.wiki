To develop with CoreLib, you will need to install the CoreLib package into your mod SDK project.
### Preparation
CoreLib packages use git packages, this means you **MUST** install [git](https://git-scm.com/download/win) and add it to your PATH environment variable.  

Note:
- After installing git make sure to close Unity and Unity Hub ***COMPLETELY!***
- Unity Hub does not close when you close the window and needs to be exited from the Windows Notification Area

### Installation
Navigate to your mod SDK project root, and open the `Packages` folder. Edit the `manifest.json` file with your favorite text editor. 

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
Please note that the CoreLibPackage version is separate from CoreLib submodules version on Mod IO. This is because this package combines all submodules and other tools. 

To find out the correct version to target read the release notes for the CoreLibPackage [here](https://github.com/CoreKeeperMods/CoreLib/releases).

### Done
Now you can open your project, and you will have Core Lib ready to be used.

![Unity Package Directory](./pics/package-directory.png)

You can access CoreLib documentation from within your editor, by navigating to CoreLib package folder and viewing `README.md`

![Unity Package Directory](./pics/corelib-readme.png)
