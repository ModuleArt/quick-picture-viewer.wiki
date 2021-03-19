If you would like to help us translate the Quick Picture Viewer into your language or fix something in the current translation, then follow these instructions.

# Using Crowdin:

<a href="https://crowdin.com/project/quick-picture-viewer">Quick Picture Viewer translations in Crowdin</a>

# Using GitHub:

### How to add a new translation:
1) Fork the <a href="https://github.com/ModuleArt/quick-picture-viewer">repository</a>;
2) Duplicate <a href="https://github.com/ModuleArt/quick-picture-viewer/blob/master/quick-picture-viewer/languages/lang_en.resx">this file</a>;
3) Rename the cloned file to `lang_`<a href="https://www.sitepoint.com/iso-2-letter-language-codes/">[TWO_LETTER_CODE_OF_YOUR_LANGUAGE]</a>`.resx`, and translate it;
4) Make a pull request with this new file.

### How to edit an existing translation:
1) Fork the <a href="https://github.com/ModuleArt/quick-picture-viewer">repository</a>;
2) Find a correct translation file <a href="https://github.com/ModuleArt/quick-picture-viewer/tree/master/quick-picture-viewer/languages">here</a>;
3) Fix what you think is wrong;
4) Make a pull request with your changes.

### How to translate a `.resx` file:
1) Open file in your text editor;
2) You need to translate only `<data><value>...</value></data>` tags. For example:
```xml
Before:
<data name="background-color" xml:space="preserve">
    <value>Background color</value>
    <comment>Menu</comment>
</data>

After:
<data name="background-color" xml:space="preserve">
    <value>背景颜色</value>
    <comment>Menu</comment>
</data>
```
Or you can simply use this <a href="https://sourceforge.net/projects/resx/">tool</a> to edit `.resx` files.

### P.S.
No need to translate `lang_en.Designer.cs` file.