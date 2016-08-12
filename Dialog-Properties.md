The [DialogProperties](https://github.com/Angads25/android-filepicker/blob/master/filepicker/src/main/java/com/github/angads25/filepicker/model/DialogProperties.java) class define properties of the Dialog. Various actions like selection, filtering are performed upon these Properties.

## Summary

|Public constructors|
|---|
| `DialogProperties()` <br/>Creates a [DialogProperties](https://github.com/Angads25/android-filepicker/blob/master/filepicker/src/main/java/com/github/angads25/filepicker/model/DialogProperties.java) reference which is a wrapper for all Properties of Dialog. |

|Public Variables||
|---|---|
|`selection_mode`|int: Selection Mode defines whether a single of multiple Files/Directories have to be selected.|
|`selection_type`|int: Selection Type defines whether a File/Directory or both of these has to be selected.|
|`root`|File: The Parent/Root Directory. List of Files are populated from here. Can be set to any readable directory.|
|`error_dir`|File: The Directory is used when Root Directory is not readable or accessible. /sdcard is the default location.| 
|`extensions`|String[]: An Array of String containing extensions, Files with only that will be shown. Others will be ignored.|

## Public Constructors
###**DialogProperties** 

DialogProperties() 

Creates a [DialogProperties](https://github.com/Angads25/android-filepicker/blob/master/filepicker/src/main/java/com/github/angads25/filepicker/model/DialogProperties.java) reference which is a wrapper for all Properties of Dialog. 

Initializes Dialog Properties to default values. ie.
* Sets `selection_mode` to Single File/Directory Selection.
* Sets `selection_type` to File.
* Instantiates `root` with SDCard Location. ie. /sdcard.
* Instantiates `error_dir` with SDCard Location. ie. /sdcard.
* Initializes `extensions` with null.

## Public Variables
###**selection_mode** 
###**selection_type** 
###**root** 
###**error_dir** 
###**extensions** 