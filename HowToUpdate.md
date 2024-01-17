**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/HowToUpdate)** 

| [< Participation Guidelines for Online Events (Festivals)](./HowToJoinEvents) || **How to upgrade** | [Migration Guide >](./MigrationGuide) |

# How to upgrade
- Dancing Onigiri "CW Edition" can basically be upgraded by replacing updated files.
- However, if you have added or modified scripts using [custom.js](AboutCustomJs) (not chart data), simply replacing them may not work. 
Please also check [Update Info](UpdateInfo) and [Migration Guide](MigrationGuide) if necessary.
- If you want to publish your work on the Web, please also see [How to publish your work data on the Web](HowToFileUpload).

## Preparation
1. Check the version of the device. 
You can check the version on the title screen when you start Dancing Onigiri. (In this case, it is v19.3.0)
<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/danoniVersion2.png" width="60%">

## How to upgrade (when downloading from Changelog)
2. go to [Changelog](https://github.com/cwtickle/danoniplus-docs/wiki/Changelog-latest). 
In the "**Files changed**" section, you will find a list of files that should be updated this time.
Check the "destination directory", "file name", and "last modified version of the file".
All files **whose "last modified" version is greater than the current version** are to be updated.

<img src="https://user-images.githubusercontent.com/44026291/204007342-0ec1f7fc-9ff2-4bf8-94e6-924601254fe5.png" width="50%">

Normally, you only need to download "danoni_main.js".
If other files are also covered by the above, download them together. 

3. Save (copy) the contents of the [css][js] directory located directly under the [danoniplus] directory (the directory directly under the download) to the desktop, etc. 

4. Overwrite the files downloaded in step 2 into the [css][js] directory.
The destination directory is listed in the "Files changed" directory field.

5. Start Dancing Onigiri and if the version number is newer, the upgrade is complete.  
Play through the game and if there are no problems, use the game as is. 

## How to upgrade (when applying updates from npm)
- This is available for environments installed from npm.
- Go to the current directory and use the following command to check the current update status.
```
npm outdated
```
<img src="https://user-images.githubusercontent.com/44026291/154836753-315c6c77-6c7c-4d15-892e-e3227c3249cc.png" width="60%">

- `Current` is the current version, `Wanted` is the latest version that meets the semver criteria listed in "package.json", and `Latest` is the latest version.  
*Latest is not necessarily the **last version**, as shown above. Please note the version name.
- You can update the source with the following command (specify the version name after @).  
Play through it and if there are no problems, please use it as is.
```
npm update danoniplus@26.1.2
```

## Symbols used on the Changelog
- Dancing Onigiri "CW Edition" is divided into the following categories so that changes can be clearly identified.  
- The changes are linked to the relevant Pull Request or Issue number.

|-|Name|Description|
|----|----|---|
|:arrows_clockwise:|**Files changed**|Describe the list of files that have been changed most recently and the download links. **This is an important item for version upgrades**. |
|:star:|**New Features**|Describes new features.|
|:hammer_and_wrench:|**Improvements**|Described when the code is not a new feature, but the structure of the code has been revised.|
|:lady_beetle:|**Bug Fixes**|Described when a bug in the previous version has been corrected.|
|📁|**Tree**|Displays the list of files and directories for the target version.|
|↕️|**Diffs**|Displays source code comparison results between the target version and the previous version.|
|📥|**Download**|Download the full package of the target version.|
|🎣|**Related Releases**|Describe related versions with similar changes.|

| [< Participation Guidelines for Online Events (Festivals)](./HowToJoinEvents) || **How to upgrade** | [Migration Guide >](./MigrationGuide) |
