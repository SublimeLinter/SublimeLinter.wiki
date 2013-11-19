[Package Control]: https://sublime.wbond.net/installation

SublimeLinter can be installed via [Package Control][] or from source. We **strongly** recommend that you use Package Control! Not only does it ease installation, but more importantly it automatically updates the plugins it installs, which ensures you will get the latest features and bug fixes.

Regardless of how you install SublimeLinter, once it is installed you will want to install linters appropriate to the languages in which you will be writing. Again, we **strongly** recommend that you use Package Control to install linters. To install linters from source, see the install instructions in the linter’s repository.

### Installing via Package Control
To install via [Package Control][], follow these steps:

1. Open the Command Palette (`cmd+shift+p` on Mac OS X, `ctrl+shift+p` on Linux/Windows).
1. Type "install" and select "Package Control: Install Package" from the Command Palette. There will be a pause of a few seconds while Package Control finds the available packages.
1. When the list of available packages appears, type "linter" and select "SublimeLinter".
1. After a few seconds SublimeLinter will be installed and loaded. Depending on your setup, you may see some prompts from SublimeLinter. For more information, see [Usage](Usage).

### Installing from source
To install from source, quit Sublime Text and do the following from a terminal:

```sh
cd '/path/to/Sublime Text 3/Packages'
git clone https://github.com/SublimeLinter/SublimeLinter3.git SublimeLinter
```

[Back home](home)
