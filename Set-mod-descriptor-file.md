Mod descriptor file, which is controlled by setting `hoi4ModUtilities.modFile`, is used to read `replace_path` fields. This helps HOI4 mod utilities to read correct files. It's not required, but it's strongly recommended to set it.

## How to set
### Set in VSCode settings
Edit setting `hoi4ModUtilities.modFile` to path to the descriptor file.

### Use quick pick
1. One of:
    * Click `(No mod descriptor)` on status bar (if extension is loaded and no mod descriptor set).
    * Open command palette (`Ctrl+Shift+P`), type `Select mod file`, press enter.
2. Select one of the listed descriptor, or choose `Browse a .mod file` and select a file in open file dialog.
3. VSCode setting `hoi4ModUtilities.modFile` in workspace will automatically updated. `(No mod descriptor)` on status bar will be updated to the selected file name.
