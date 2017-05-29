[DialogConfigs](https://github.com/Angads25/android-filepicker/blob/master/filepicker/src/main/java/com/github/angads25/filepicker/model/DialogConfigs.java) is the helper class that keeps Default/Supported Configurations of Dialog.

## Summary


|Constants|Description|
|---|---|
|int|[SINGLE_MODE](https://github.com/Angads25/android-filepicker/wiki/Dialog-Configs#single_mode) <br/>It specifies that a single File/Directory has to be selected from the list of Files/Directories. It is the default Selection Mode.|
|int|[MULTI_MODE](https://github.com/Angads25/android-filepicker/wiki/Dialog-Configs#multi_mode) <br/>It specifies that multiple Files/Directories has to be selected from the list of Files/Directories.|
|int|[FILE_SELECT](https://github.com/Angads25/android-filepicker/wiki/Dialog-Configs#file_select) <br/>It specifies that from list of Files/Directories a File has to be selected. It is the default Selection Type.|
|int|[DIR_SELECT](https://github.com/Angads25/android-filepicker/wiki/Dialog-Configs#dir_select) <br/>It specifies that from list of Files/Directories a Directory has to be selected.|
|int|[FILE_AND_DIR_SELECT](https://github.com/Angads25/android-filepicker/wiki/Dialog-Configs#file_and_dir_select) <br/>It specifies that from list of Files/Directories both can be selected.|
|String|[DEFAULT_DIR](https://github.com/Angads25/android-filepicker/wiki/Dialog-Configs#default_dir) <br/>All directories are initialized with this value. It is the root mount point of the all internal and external memories.|

## Public Variables
### **SINGLE_MODE** 
int SINGLE_MODE 

It specifies that a single File/Directory has to be selected from the list of Files/Directories. It is the default Selection Mode. 

Constant Value: 0 <br/><br/>

### **MULTI_MODE** 
int MULTI_MODE 

It specifies that multiple Files/Directories has to be selected from the list of Files/Directories. 

Constant Value: 1 <br/><br/>

### **FILE_SELECT** 
int FILE_SELECT 

It specifies that from list of Files/Directories a File has to be selected. It is the default Selection Type. 

Constant Value: 0 <br/><br/>

### **DIR_SELECT** 
int DIR_SELECT 

It specifies that from list of Files/Directories a Directory has to be selected. 

Constant Value: 1 <br/><br/>

### **FILE_AND_DIR_SELECT** 
int FILE_AND_DIR_SELECT 

It specifies that from list of Files/Directories both can be selected. 

Constant Value: 2 <br/><br/>

### **DEFAULT_DIR** 
String DEFAULT_DIR 

All directories are initialized with this value. It is the root mount point of the all internal and external memories. 

Constant Value: "/mnt"