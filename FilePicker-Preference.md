public class [FilePickerPreference](https://github.com/Angads25/android-filepicker/blob/master/filepicker/src/main/java/com/github/angads25/filepicker/view/FilePickerPreference.java)<br/>
extends [Preference](https://developer.android.com/reference/android/preference/Preference.html) implements [DialogSelectionListener](https://github.com/Angads25/android-filepicker/wiki/DialogSelectionListener), [Preference.OnPreferenceClickListener](https://developer.android.com/reference/android/preference/Preference.OnPreferenceChangeListener.html)

## Summary


|Public constructors|
|---|
| [FilePickerPreference](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Preference#filepickerpreference)([Context](https://developer.android.com/reference/android/content/Context.html) context) <br/>Constructor to create a Preference.|
| [FilePickerPreference](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Preference#filepickerpreference-1)([Context](https://developer.android.com/reference/android/content/Context.html) context, [AttributeSet](https://developer.android.com/reference/android/util/AttributeSet.html) attrs) <br/>Constructor that is called when inflating a Preference from XML.|
| [FilePickerPreference](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Preference#filepickerpreference-2)([Context](https://developer.android.com/reference/android/content/Context.html) context, [AttributeSet](https://developer.android.com/reference/android/util/AttributeSet.html) attrs, int defStyleAttr) <br/>Perform inflation from XML and apply a class-specific base style.|

|Public Methods||
|---|---|
|[DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties)|[getProperties](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Preference#getproperties)()<br/>Retrieve the Properties this Dialog is using.|
|void|[setProperties](https://github.com/Angads25/android-filepicker/wiki/FilePicker-Preference#setproperties)([DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) properties)<br/>Set properties dialog would be using.|

## Public Constructors
###**FilePickerPreference** 
FilePickerPreference([Context](https://developer.android.com/reference/android/content/Context.html) context)

Constructor to create a Preference.

The supplied `context` is used to obtain the window manager, populate dialog list and checking permissions.

|Parameters||
|---|---|
|`context`|[Context](https://developer.android.com/reference/android/content/Context.html): The Context in which to store Preference values.|

###**FilePickerPreference** 
FilePickerPreference([Context](https://developer.android.com/reference/android/content/Context.html) context, [AttributeSet](https://developer.android.com/reference/android/util/AttributeSet.html) attrs)

Constructor that is called when inflating a Preference from XML. This is called when a Preference is being constructed from an XML file, supplying attributes that were specified in the XML file. This version uses a default style of 0, so the only attribute values applied are those in the Context's Theme and the given [AttributeSet](https://developer.android.com/reference/android/util/AttributeSet.html).

|Parameters||
|---|---|
|`context`|[Context](https://developer.android.com/reference/android/content/Context.html): the context in which the dialog should run|
|`attrs`|AttributeSet: The attributes of the XML tag that is inflating the preference.|

###**FilePickerPreference** 
FilePickerPreference([Context](https://developer.android.com/reference/android/content/Context.html) context, [AttributeSet](https://developer.android.com/reference/android/util/AttributeSet.html) attrs, int defStyleAttr)

Constructor that is called when inflating a Preference from XML. This is called when a Preference is being constructed from an XML file, supplying attributes that were specified in the XML file. This version uses a default style of 0, so the only attribute values applied are those in the Context's Theme and the given [AttributeSet](https://developer.android.com/reference/android/util/AttributeSet.html).

|Parameters||
|---|---|
|`context`|[Context](https://developer.android.com/reference/android/content/Context.html): the context in which the dialog should run|
|`attrs`|AttributeSet: The attributes of the XML tag that is inflating the preference.|
|`defStyleAttr`|int: An attribute in the current theme that contains a reference to a style resource that supplies default values for the view. Can be 0 to not look for defaults.|

## Public Methods
###**getProperties** 
[DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) getProperties()

Retrieve the Properties this Dialog is using.

|Returns||
|---|---|
|[DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties)|properties dialog is using.|

###**setProperties** 

void setProperties([DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties) properties)

Set properties dialog would be using.

|Parameters||
|---|---|
|`properties`|[DialogProperties](https://github.com/Angads25/android-filepicker/wiki/Dialog-Properties): properties dialog will be using.|