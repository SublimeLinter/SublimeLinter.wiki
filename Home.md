
### Writing code

Clone this repo directly into the Packages folder.  This one:

![image](https://github.com/SublimeLinter/SublimeLinter/assets/8558/20b3551a-71d7-4813-bb22-c38e37e15624)

Open the Terminal 

![image](https://github.com/SublimeLinter/SublimeLinter/assets/8558/bceb5c1a-acac-47b3-907b-64868e7725a0)

and execute `git clone https://github.com/SublimeLinter/SublimeLinter`

Then open `subl SublimeLinter`.  

The files in the top folder of the project (the "views") can be modified and will hot-reload after saving
automatically.  However, after editing other files, e.g. the backend, the Linter classes, a manual hot reload
is necessary.

![image](https://github.com/SublimeLinter/SublimeLinter/assets/8558/d652d0bd-2868-46ab-9267-2c1105f89239)

This should still be very fast.  You might want to add a build system for it.  E.g.

```
    "build_systems": [
        {
            "name": "Reload SublimeLinter",
            "target": "sublime_linter_reload",
        },
    ],

```

### To run the tests

Install https://github.com/SublimeText/UnitTesting using Package Control

![image](https://github.com/SublimeLinter/SublimeLinter/assets/8558/55f31f74-2b16-4d75-8317-3c68272552e7)

After that various commands are available.  (Make sure the current Window points to SublimeLinter!)

![image](https://github.com/SublimeLinter/SublimeLinter/assets/8558/e06fc2e8-6ebb-46ca-aa18-27dcad10b9c1)


### Writing documentation  

```
pip install Sphinx sphinx-rtd-theme sphinx-autobuild
# then
sphinx-autobuild --open-browser docs docs/_build/html
```

Preferable not global but in a virtual environment:

```
python -m venv --prompt . .env
# activate e.g. on Windows
cmd /k .env\Scripts\activate.bat
pip install -e requirements-dev.txt
```

---

[Test updating SublimeLinter locally](wiki/Test-upgrade-locally)