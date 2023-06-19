

#### Writing documentation  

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