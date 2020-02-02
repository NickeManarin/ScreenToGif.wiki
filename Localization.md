# ❓ How can I localize/translate ScreenToGif?

_First thing, check if the translation isn't already done! Or up to date._ 

There's two ways to translate the texts of this app. I recommend using the **ScreenToGif Translator** tool, but you can use a standard text editor too.

## 🕶 Using the translator tool:

### 📃 Requirements

1. Download the [**Translator** from here.](https://github.com/NickeManarin/ScreenToGif-Website/raw/master/downloads/ScreenToGif%20Translator.zip)
2. Internet connection, because the app loads the resources from this project.
3. Since the Translator needs to download some files, put it inside a folder with enough privilegies to be able to create folder and files (such as your desktop or documents folder).

### ✏ Translating

![Translator](https://github.com/NickeManarin/ScreenToGif-Website/blob/master/screenshots/Translator.png)

The translation process is very basic, you can select a language of the list (at the top of the screen) or a open a translation by using the **Open** button.

If you choose to select a language from the list, you must click the **Refresh** button (top right) to load the table with the texts to translate. If the selected language was translated previously, it will be loaded into the table (as shown by the picture above, with Brazilian-Portuguese selected).

If you open a translation file from your computer, the app will recognize the language by the identifier on the name, such as *StringResources.en.xaml* recognized as English.

## 🧓 Using the old way (not recommended):

### 📃 Requirements

1. A **text editor** or maybe **Visual Studio**.
2. The `StringResources.en.xaml` file, that contains all the translatable text.
3. The language code (`LCID`) of your translation, something like `pt-BR` or `en`. It can be specific to a region or generic to an entire language branch.

_A generic translation acts as a fallback resource if a specific translation bound to the region of your environment is not present._

### 📡 Acquiring the translatable texts

1. Head over to the [Localization folder](https://github.com/NickeManarin/ScreenToGif/tree/master/ScreenToGif/Resources/Localization).
2. Download/copy any of the **xaml** files. (I recommend to download the [English](https://raw.githubusercontent.com/NickeManarin/ScreenToGif/master/ScreenToGif/Resources/Localization/StringResources.en.xaml) version or the [Brazilian Portuguese](https://raw.githubusercontent.com/NickeManarin/ScreenToGif/master/ScreenToGif/Resources/Localization/StringResources.pt-BR.xaml) because they are always updated)
3. When saving the text, please use the UTF-8 encoding.

### ✏ Translating

_It looks easy, but there's a lot to translate._

Each `<s:String...` tag represents a translatable string, you just need to translate the content of that tag:

`<s:String x:Key="Yes">Yes</s:String>`

English to Brazilian Portuguese.

`<s:String x:Key="Yes">Sim</s:String>`

_To represent a new line, you can use &#x0d; and to represent a carriage return + new line, use &#x0d;&#x0a;_

`<s:String x:Key="Editor.File.SaveProject">Save as&#x0d;Project</s:String>`

### 💾 File naming

Simple, name like (replace with your LCID): 

**StringResources.**pt-BR**.xaml**

## 🧪 Testing

You can test your translations by using the importer.

Go to **Options** > **Language** > Bottom of the page, **Import** and import your custom `xaml` file. 

The resource that is located at the last position (bottom) of the resource list will be used as the main source for the strings. 

_There's a fallback mechanism, if one resource is not found within the last resource, it will search inside the previous._

_Also, there's a problem with this feature, special characters such as **NewLine**: (&amp;#x0d;) may not appear correctly, but they will after I release your translation with the app._

## 📩 After it's done

* You can send the `xaml` file as attachment to [nicke@outlook.com.br](malito:nicke@outlook.com.br). Don't forget to provide your name or nickname.
* Or make a pull request (PR) using Git:
    1. [Create a fork](https://help.github.com/articles/fork-a-repo/) of ScreenToGif.
    2. Add your new or updated translation to the forked project (you can visit your forked project web page and simply upload the file to the folder ScreenToGif/Resources/Localization).
    3. [Create a pull request with your changes.](https://help.github.com/articles/creating-a-pull-request/)
