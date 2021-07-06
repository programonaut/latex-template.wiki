# Setup Writing Enviroment

## Setup VS Code

### Required settings:

1. Download and install [Perl](https://strawberryperl.com/)\
Uncheck `Read README file.` and click `Finish`.\
![image](https://user-images.githubusercontent.com/81083674/124607032-bedeb500-de6d-11eb-8fb1-bc24af1a5f77.png)
2. Download and install [MiKTeX](https://miktex.org/download)\
Follow the installation steps.\
Select `Yes` for `Install missing packages on-the-fly`.\
![Screenshot 2021-07-06 143520](https://user-images.githubusercontent.com/81083674/124600869-7b814800-de67-11eb-8ef6-4b2669fd81dc.png)\
Uncheck `Tell me more` and click `Close`.\
![Screenshot 2021-07-06 144023](https://user-images.githubusercontent.com/81083674/124601447-20038a00-de68-11eb-9920-bd93db7cf0e7.png)\
Double-click the MiKTeX icon in the toolbar.\
![Screenshot 2021-07-06 144457](https://user-images.githubusercontent.com/81083674/124602066-c6e82600-de68-11eb-80d3-bbfc139f41b5.png)\
Open the `Update` tab and click on `Update now`.\
![image](https://user-images.githubusercontent.com/81083674/124602453-28a89000-de69-11eb-977f-ea08edd3bf85.png)\
Click `OK` and MiKTeX will be closed.\
![image](https://user-images.githubusercontent.com/81083674/124602887-9fde2400-de69-11eb-8613-3f275303c5b1.png)
3. Download and install [Visual Studio Code](https://code.visualstudio.com/Download).
4. Open VSCode and install extensions.\
Open the `Extensions` tab.\
![image](https://user-images.githubusercontent.com/81083674/124603746-8e494c00-de6a-11eb-8098-df694189cae2.png)\
Search for `LaTeX Workshop` and click `Install` on the package as shown in the screenshot below.\
![image](https://user-images.githubusercontent.com/81083674/124604142-f13ae300-de6a-11eb-93a2-fffacdebb66f.png)

### Optional settings

1. Open the `Extensions` tab and click on the `Settings`-gear-wheel to open the settings.\
![image](https://user-images.githubusercontent.com/81083674/124605629-678c1500-de6c-11eb-8bc5-e0a20a8f61bd.png)
2. Add `output` in the searchbar and add `%DIR%/build-files` in `Out Dir`-Settings.\
![image](https://user-images.githubusercontent.com/81083674/124604981-c1400f80-de6b-11eb-9b52-a332c0ed719c.png)
3. Add `build` in the searchbar and select `never` in `Auto Build: Run`-Settings.\
![image](https://user-images.githubusercontent.com/81083674/124605423-2b58b480-de6c-11eb-968a-640b32735a72.png)

### Optional extensions

1. Bracket Pair Colorizer 2\
![image](https://user-images.githubusercontent.com/81083674/124608315-e97d3d80-de6e-11eb-9d14-c88aa3f09747.png)
2. Todo Tree\
[Setup for Latex](https://github.com/Gruntfuggly/todo-tree/wiki/Configuration-Examples#latex)\
![image](https://user-images.githubusercontent.com/81083674/124608725-3fea7c00-de6f-11eb-96c7-84c7c7e04f33.png)\
Open extension settings and search for
```
Todo Tree: Regex: Regex:
```
and insert
```
((//|#|<!--|;|/\*|^|%|\\)\s*($TAGS)\{*|^\s*- \[ \])
```
Search for
```
Todo Tree: General: Tags:
```
and click `Add Item`. Add `todo` to show todo's from the todonotes-package (LaTeX).\
3. WIP (Spell checker).

## Setup Atom (not recommended)

### Required settings:

1. Download and install [Perl](https://www.perl.org/get.html)
2. Download and install [MiKTeX](https://miktex.org/download)
3. Download and install [Atom](https://atom.io/)
4. Open Atom
5. Press 'ctrl + ,' to open settings
6. Open the install tab
7. Install the following packages by writing the names in the search bar

    required:

    - latex - (required, ability to compile latex)

    ---

    optional (but highly recommended):

    - language-latex (syntax highlighting, makes the tex file much easier to read)
    - latex-autocomplete (helps you to create figures, items, etc.)
    - autocomplete-latex (helps you to create figures, items, etc.)
    - pdf-view - (shows the compiled pdf file in the editor)

### Optional settings:

#### 'latex' package settings:
![latex-image](https://user-images.githubusercontent.com/47224024/98450442-1db42900-213d-11eb-92b1-827688ae54e3.png)

- Ouput Directory: saves the meta files in the defined directory, this helps to keep your root directory clean
- Move Result to Source Directory: saves the pdf file in the same folder as the producing tex document
- Build on Save: starts a build when the file is safed ('ctrl + s' or by clicking 'File>Save..')
- Open Result after Successful Build: opens the pdf in the 'pdf-view' after the build finished

**To edit the settings:**

1. Open packages tab in the settings window
2. Search for the package latex and open the package settings

#### 'spell-check' package settings:
![spell-check-image](https://user-images.githubusercontent.com/47224024/98450472-3cb2bb00-213d-11eb-95d6-fa9f94c29a64.png)

- Grammars: the file types that will be spell checked
- Use Locales: if locals should be used for the spell check
- Locales: what locals should be used for the spell check (example: en-US, de-DE)

**To edit the settings:**

1. Open packages tab in the settings window
2. Search for the package 'spell-check' and open the package settings
3. Add 'text.tex.latex' and the end of the field 'Grammars'
4. Enable 'Use Locals'
5. Add desired language to 'Locales' (for german add: 'de-DE')
> To add support for more languages in 'Locales', check [here](https://atom.io/packages/spell-check) in the 'Changing the dictionary' section