public class [FilePicker Dialog](https://github.com/Angads25/android-filepicker/blob/master/filepicker/src/main/java/com/github/angads25/filepicker/view/FilePickerDialog.java)<br/>
extends [Dialog](https://developer.android.com/reference/android/app/Dialog.html) implements [AdapterView.OnItemClickListener](https://developer.android.com/reference/android/widget/AdapterView.OnItemClickListener.html)

[FilePickerDialog](https://github.com/Angads25/android-filepicker/blob/master/filepicker/src/main/java/com/github/angads25/filepicker/view/FilePickerDialog.java) shows list of files and directories in the device storage, based on properties they can be selected.

|Constants||
|---|---|
|static final int|[EXTERNAL_READ_PERMISSION_GRANT](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#external_read_permission_grant) <br/>It specifies that a single File/Directory has to be selected from the list of Files/Directories. It is the default Selection Mode.|

|Public constructors|
|---|
| [FilePickerDialog](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#filepickerdialog)([Context](https://developer.android.com/reference/android/content/Context.html) context) <br/>Creates dialog window with default DialogProperties. |
| [FilePickerDialog](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Dialog#filepickerdialog-1)([Context](https://developer.android.com/reference/android/content/Context.html) context, [DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties)properties) <br/>Creates a dialog window with custom DialogProperties. |

|Public Methods||
|---|---|
|[DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties)|[getProperties]()()<br/>Retrieve the Properties this Dialog is using.|
|void|[setProperties]()([DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) properties)<br/>Set properties dialog would be using.|
|void|[setDialogSelectionListener]()([DialogSelectionListener](https://github.com/Angads25/android-filepicker/wiki/DialogSelectionListener) callbacks)<br/>Set a listener to be invoked when SELECT button is pressed.|

## Public Constructors
###**FilePickerDialog** 


###**FilePickerDialog** 