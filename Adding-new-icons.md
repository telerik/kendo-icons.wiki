To add a new SVG icon in the kendo-icons repo, the steps below should be followed:
1. Create a new branch from develop by running `git checkout -b branch-name`.
1. Copy the newly created SVG icon in the `src/telerik-icons/solid` folder.

> **Note**: In its definition each SVG icon must have:
* `<?xml version="1.0" encoding="utf-8"?>` tag.
* **width="512"** and **height="512"** set to the `<svg>` element.

1. Stage and commit the changes.
1. Run `npm run update-icons` to update the `icons.json` and `icons-list.jcon` files.
1. Open the `icons.json` and fill in the relevant icon categories for the newly added icon, e.g:
    ```
      {
            "name": "caret-tr",
            "ligatures": [],
            "aliases": [],
            "categories": [ "navigation" ],
            "unicode": "e000"
        }
    ```

1. Fill in the aliases and ligatures fields (if there are any).
1. Stage and commit* the updated `icons.json` and `icons-list.json`.
1. Push the changes.
1. Create a Pull Request.
1. After the new icon and the updated files are pushed, an additional commit will be automatically generated with the updated font and styles referencing the new icon.

*Please follow the commit message guidelines described here: [Commit Message Guidelines Wiki](https://github.com/telerik/kendo-themes/wiki/Commit-Message-Guidelines).
