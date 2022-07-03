1. Download a portable Sublime [https://www.sublimetext.com/3](https://tracker.iplocation.net/icrm/)
2. Run once, and install Package Control
3. Create a fake `repo.json` locally, say at `/c/Test/repo.json`

```json
{
  "schema_version": "2.0",
  "packages": [
    {
      "name": "SublimeLinter",
      "description": "A full-featured linter framework",
      "author": "et.al.",
      "homepage": "https://sublimelinter.io",
      "donate": "https://sublimelinter.io/about",
      "releases": [
        {
          "sublime_text": "*",
          "version": "10",
          "url": "http://localhost:8000/sublime_linter.sublime-package",
          "date": "2017-12-15 19:23:00"
        }
      ]
    }
  ]
}
```

4. Register this file in Package Control user settings

```json
{
	"auto_upgrade_frequency": 0,
	"bootstrapped": true,
	"in_process_packages":
	[
	],
	"installed_packages":
	[
		"Package Control",
		"SublimeLinter",
		"SublimeLinter-eslint",
		"SublimeLinter-flake8"
	],
	"repositories":
	[
		"C:\\Test\\repo.json"
	]
}
```

5. Within the SublimeLinter repo run `git archive --format=zip -o /c/Test/sublime_linter.sublime-package HEAD`

6. Serve `/c/Test` over localhost. E.g.

```
cd /c/Test
python -m SimpleHTTPServer 8000
```

7. Restart portable Sublime

## Iterate

1. `git checkout some-branch`
1. `git archive --format=zip -o /c/Test/sublime_linter.sublime-package HEAD`
1. Bump version in `repo.json`
1. Restart portable Sublime