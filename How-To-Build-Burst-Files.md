`CoreLib.Editor` allows for Burst Files to be created. Burst Files are created on Installation of the ModSDK allowing for your mod to more easily create Burst code.

## Instructions
Find File: `Assets/ModSDK/SDK/Editor/ModBuilderSettings.cs`

Add this line of code to line 22 just after the field `buildLinux`:
```c#
public bool buildBurst = false;
```
It should look like this after editing:

<img alt="corelib-burstbuild" src="https://github.com/user-attachments/assets/bab360cc-43c9-4d1e-b7b0-b99ebb842b93" />

## Done
Now you're good to go if you need to build the burst files for your mod. 
Make sure the box is checked to `true`; then,
install your mod like usual via the `Mod SDK Window` and the burst files will be added in automatically.

<img alt="corelib-metadata" src="https://github.com/user-attachments/assets/13c9e30a-e92b-4a9b-8162-173176f13b2e" />