public class [FilePickerDialog](https://github.com/Angads25/android-filepicker/blob/master/filepicker/src/main/java/com/github/angads25/filepicker/view/FilePickerDialog.java)<br/>
extends [Dialog](https://developer.android.com/reference/android/app/Dialog.html) implements [AdapterView.OnItemClickListener](https://developer.android.com/reference/android/widget/AdapterView.OnItemClickListener.html)

[FilePickerDialog](https://github.com/Angads25/android-filepicker/blob/master/filepicker/src/main/java/com/github/angads25/filepicker/view/FilePickerDialog.java) shows the list of files and directories in the device storage, based on properties they can be selected.

## Summary


|Constants||
|---|---|
|static final int|[EXTERNAL_READ_PERMISSION_GRANT](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#external_read_permission_grant) <br/>Use this constant as requestCode for granting external read permission.|

|Public constructors|
|---|
| [FilePickerDialog](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#filepickerdialog)([Context](https://developer.android.com/reference/android/content/Context.html) context) <br/>Creates dialog window with default DialogProperties. |
| [FilePickerDialog](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#filepickerdialog-1)([Context](https://developer.android.com/reference/android/content/Context.html) context, [DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties)properties) <br/>Creates a dialog window with custom DialogProperties. |
| [FilePickerDialog](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#filepickerdialog-2)([Context](https://developer.android.com/reference/android/content/Context.html) context, [DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) properties, int themeResId) <br/>Creates a dialog window with custom DialogProperties. |

|Inherited Methods||
|---|---|
|void|[show](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#show)()<br/>Start the dialog and display it on screen.|
|void|[dismiss](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#dismiss)()<br/>Dismiss this dialog, removing it from the screen..|
|void|[setTitle](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#settitle)([CharSequence](https://developer.android.com/reference/java/lang/CharSequence.html) title)<br/>Set the title text for this dialog's window.|

|Public Methods||
|---|---|
|[DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties)|[getProperties](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#getproperties)()<br/>Retrieve the Properties this Dialog is using.|
|void|[setProperties](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#setproperties)([DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) properties)<br/>Set properties dialog would be using.|
|void|[setDialogSelectionListener](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#setdialogselectionlistener)([DialogSelectionListener](https://github.com/Angads25/android-filepicker/wiki/DialogSelectionListener) callbacks)<br/>Set a listener to be invoked when SELECT button is pressed.|
|void|[setPositiveBtnName](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#setpositivebtnname)([CharSequence](https://developer.android.com/reference/java/lang/CharSequence.html) positiveBtnNameStr)<br/>CharSequence to be shown on positive action button.|
|void|[setNegativeBtnName](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#setnegativebtnname)([CharSequence](https://developer.android.com/reference/java/lang/CharSequence.html) negativeBtnNameStr)<br/>CharSequence to be shown on negative action button.|
|void|[markFiles](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#markfiles)([List](https://developer.android.com/reference/java/util/List.html)<[String](https://developer.android.com/reference/java/lang/String.html)> paths)<br/>File Paths specified in list are pre marked in the dialog before showing.|

## Constants
### **EXTERNAL_READ_PERMISSION_GRANT** 
Use this constant as requestCode for granting external read permission.

Constant Value: 112 

## Public Constructors
### **FilePickerDialog** 
FilePickerDialog([Context](https://developer.android.com/reference/android/content/Context.html) context)

Creates dialog window with default DialogProperties.

The supplied `context` is used to obtain the window manager, populate dialog list and checking permissions.

|Parameters||
|---|---|
|context|Context: the context in which the dialog should run|

### **FilePickerDialog** 
FilePickerDialog([Context](https://developer.android.com/reference/android/content/Context.html) context, [DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) properties)

Creates a dialog window with custom DialogProperties.

The supplied `context` is used to obtain the window manager, populate dialog list and checking permissions.

The supplied `properties` is used to define selection modes, types and directories.

|Parameters||
|---|---|
|`context`|`Context`: the context in which the dialog should run|
|`properties`|`DialogProperties`: the properties dialog would be using|

### **FilePickerDialog** 
FilePickerDialog([Context](https://developer.android.com/reference/android/content/Context.html) context, [DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) properties, int themeResId)

Creates a dialog window with custom DialogProperties.

The supplied `context` is used to obtain the window manager, populate dialog list and checking permissions.

The supplied `properties` is used to define selection modes, types and directories.

|Parameters||
|---|---|
|`context`|`Context`: the context in which the dialog should run|
|`properties`|`DialogProperties`: the properties dialog would be using|
|`themeResId`|`int`: a style resource describing the theme to use for the window, or 0 to use the default dialog theme|

## Inherited Methods
### **show**

void show ()

Start the dialog and display it on screen. The window is placed in the application layer and opaque. Note that you should not override this method to do initialization when the dialog is shown, instead implement that in [onStart()](https://developer.android.com/reference/android/app/Dialog.html#onStart()).

### **dismiss** 

void dismiss ()

Dismiss this dialog, removing it from the screen. This method can be invoked safely from any thread. Note that you should not override this method to do cleanup when the dialog is dismissed, instead implement that in [onStop()](https://developer.android.com/reference/android/app/Dialog.html#onStop()).

### **setTitle** 

void setTitle([CharSequence](https://developer.android.com/reference/java/lang/CharSequence.html) titleStr)
Set the title text for this dialog's window.

|Parameters||
|---|---|
|`titleStr`|CharSequence: The new text to display in the title.|

## Public Methods
### **getProperties** 
[DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) getProperties()

Retrieve the Properties this Dialog is using.

|Returns||
|---|---|
|[DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties)|properties dialog is using.|

### **setProperties** 

void setProperties([DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) properties)

Set properties dialog would be using.

|Parameters||
|---|---|
|`properties`|[DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties): properties dialog will be using.|

### **setDialogSelectionListener** 

void setDialogSelectionListener([DialogSelectionListener](https://github.com/Angads25/android-filepicker/wiki/DialogSelectionListener) callbacks)

Set a listener to be invoked when SELECT button is pressed.

|Parameters||
|---|---|
|`callbacks`|[DialogSelectionListener](https://github.com/Angads25/android-filepicker/wiki/DialogSelectionListener): listener to be invoked when SELECT button is pressed.|