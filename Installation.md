[Package Control]: https://sublime.wbond.net/installation

SublimeLinter can be installed via [Package Control][] or from source. We **strongly** recommend that you use Package Control! Not only does it ease installation, but more importantly it automatically updates the plugins it installs, which ensures you will get the latest features and bug fixes.

Regardless of how you install SublimeLinter, once it is installed you will want to install linters appropriate to the languages in which you will be coding. Again, we **strongly** recommend that you use Package Control to install linters. To install linters from source, see the install instructions in the linter’s repository.

### Installing via Package Control
To install via [Package Control][], follow these steps:

1. Open the Command Palette (`cmd+shift+p` on Mac OS X, `ctrl+shift+p` on Linux/Windows).
1. Type `install` and select `Package Control: Install Package` from the Command Palette. There will be a pause of a few seconds while Package Control finds the available packages.
1. When the list of available packages appears, type `linter` and select `SublimeLinter`.
1. After a few seconds SublimeLinter will be installed and loaded. Depending on your setup, you may see some prompts from SublimeLinter. For more information on SublimeLinter’s startup actions, see [Startup actions](#startup-actions) below.

### Installing from source
To install from source, quit Sublime Text and do the following from a terminal:

```sh
cd '/path/to/Sublime Text 3/Packages'
git clone https://github.com/SublimeLinter/SublimeLinter3.git SublimeLinter
```

### Startup actions
When SublimeLinter is loaded, it performs a number of actions to initialize its environment:

* **Settings** – The default settings are loaded from the plugin and merged with the settings in `Packages/User/SublimeLinter.sublime-settings`. For more information on SublimeLinter settings, see [Configuration](wiki/Configuration).

* **Gutter themes** – A list of available gutter themes is built and menus to access the themes are generated. SublimeLinter then checks to see if the directory `Packages/User/SublimeLinter-gutter-themes` exists, and if not creates it. It then spawns a thread that checks that directory for changes every 10 seconds, and if changes are detected, rebuilds the gutter theme menus. For more information on gutter themes, see [Gutter Themes](wiki/Gutter-Themes).

* **Color scheme** – In order to color errors, warnings and gutter icons correctly, SublimeLinter relies on specific named colors being available in the current color scheme. Whenever a color scheme is loaded — either implicitly at startup or by selecting a color scheme — SublimeLinter checks to see if the color scheme contains its named colors. If not, it adds those colors to a copy of the color scheme, writes it to the `Packages/User` directory with a “ (SL)” suffix added to the filename, and switches to the modified color scheme. You are then notified of the change. If an existing color scheme with the same name already exists in `Packages/User`, you are asked if you would like to overwrite it or use the existing one.

  For more information on customizing the colors used by SublimeLinter, see [Configuration](wiki/Configuration).

* **Customized syntax definitions** – SublimeLinter supports linting of embedded languages, such as JavaScript and CSS within an HTML file, by specifying a scope to which the linter is limited. Unfortunately the stock HTML syntax definition that ships with Sublime Text incorrectly classifies the scope of embedded JavaScript and CSS, which leads to false errors during linting. To solve this problem, at load time SublimeLinter installs a fixed version of the HTML syntax package in the `Packages` directory.

**Next:** [Usage](wiki/Usage)

[Back home](home)
