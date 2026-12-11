# Making a Port

Nothing in `ports/` is edited by hand. `palette.json` is the source; each file in `build/ports/` turns it into one family of ports.

```sh
node build/build.js        # remake ports/, README.md and the website
node build/build.js --check   # fail if anything is out of date (CI runs this)
python3 tests/validate.py  # parse every port, read the .ase back, load the Vim theme in Vim, check contrast
```

## Adding an app

1. Add a function to the right file in `build/ports/` that returns `{ "ports/path/file": contents }`. Use the roles (`c.background`, `c.accent`…), not raw hex.
2. Add a line to `build/catalog.js` with its name, folder and install steps. The README, website and this wiki are made from it.
3. Run the two commands above and open a pull request.

## Changing a colour

Change it in `palette.json` and rebuild. Every port changes with it, and the contrast checks tell you if text got hard to read.

## Updating this wiki

```sh
git clone https://github.com/Edx-X11/E_DX-Rose.wiki.git ../E_DX-Rose.wiki
node build/wiki.js ../E_DX-Rose.wiki
```
