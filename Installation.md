## With Package Control _(preferred)_

The easiest way to install CursorRuler is through [Package Control](https://packagecontrol.io/installation).

After installing Package Control, restart Sublime Text and bring up the Command Palette (`Command+Shift+P` on macOS and `Control+Shift+P` on Linux/Windows).  Select `Package Control: Install Package`, wait while Package Control fetches the latest package list, then select CursorRuler when the list appears.


## Without Git

Download the latest source from [GitHub](https://github.com/icylace/CursorRuler) and then copy the CursorRuler folder to your Sublime Text's packages folder.


## With Git

Clone the CursorRuler repository while in your Sublime Text's packages folder:

```Shell
git clone https://github.com/icylace/CursorRuler.git
```


## Packages Folder

| OS      | Sublime Text 3 | Sublime Text 2 |
| ------- | -------------- | -------------- |
| macOS   | ~/Library/Application Support/Sublime Text 2/Packages | ~/Library/Application Support/Sublime Text 3/Packages
| Linux   | ~/.Sublime Text 2/Packages | ~/.Sublime Text 3/Packages
| Windows | %APPDATA%\Sublime Text 2\Packages | %APPDATA%\Sublime Text 3\Packages


Another way of getting the path of the packages folder is to open up Sublime Text's Python console by pressing `` Ctrl+` `` (backtick) and then typing `sublime.packages_path()` in it's input field and then pressing enter.
