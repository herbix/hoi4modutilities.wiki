## Demo
![Demo](https://github.com/herbix/hoi4modutilities/raw/master/demo/1.gif)

## How to open
* Click button ![Preview HOI4 file button](https://github.com/herbix/hoi4modutilities/raw/master/demo/preview-icon.png) on tool bar of editor of an opened focus tree file.
* When editing an opened focus tree file, open command palette (`Ctrl+Shift+P`), type command `Preview HOI4 File`, and press enter to confirm.

## Focus tree view
* Hold button on blank and drag to move focus tree view.
* Click a focus to navigate to focus tag in file.

Icons in focus tree are from `interface/goals.gfx`. If your focuses use icons from other files and want it to be shown in preview, please refer to: [Reference custom sprite_type in focus/technology tree](Reference-custom-sprite_type).

## Allow branch checkboxes
A Focus with `allow_branch` field will have a corresponding checkbox on focus tree view, indicating whether this focus and its successors are shown. There's a `Goto` link after the checkbox, making it easier to find the branch.

## Multiple focus trees in focus tree file
Only first focus tree in the file is shown in preview.