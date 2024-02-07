# General Workflow

Adding a new icon to the kendo-icons repository is a two step process:

* [Create the Icon as SVG](#create-the-icon)
* [Commit the Icon to the repository](#commit-the-icon-to-the-repository)

## Create the Icon

1. Create your icon in Adobe Illustrator and follow the guidelines described in https://www.telerik.com/design-system/docs/foundation/iconography/styles-and-guidelines/
2. The final file is saved (exported) together with the canvas and these properties: 
<img src="https://github.com/telerik/web-components-ux/assets/52446546/ba24ed10-b2c9-408f-8299-c1d924f25396" width="460px">

## Commit the Icon to the repository

To add a new SVG icon in the kendo-icons repo, the steps below should be followed:
1. Create a new branch from develop by running `git checkout -b branch-name`.
1. Copy the newly created SVG icon in the `src/telerik-icons/solid` folder.
1. Stage and commit the changes.
1. Run `npm run update-icons` to update the `icons.json` and `icons-list.json` files.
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
