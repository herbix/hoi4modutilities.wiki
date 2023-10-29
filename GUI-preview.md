## Demo
![Demo](https://github.com/herbix/hoi4modutilities/raw/master/demo/7.gif)

## How to open
* Click button ![Preview HOI4 file button](https://github.com/herbix/hoi4modutilities/raw/master/demo/preview-icon.png) on tool bar of editor of an opened GUI file.
* When editing an opened GUI file, open command palette (`Ctrl+Shift+P`), type command `Preview HOI4 File`, and press enter to confirm.

## GUI view
* Click any GUI component to navigate to related tag in file.

Currently, only following GUI components are supported:
* `containerWindowType`
* `buttonType`
* `iconType`
* `instantTextboxType`

GUI preview will read images from `.gfx` with same name as the `.gui` file. If you need to read image from other `.gfx` file, please refer to: [Reference custom sprite_type](https://github.com/herbix/hoi4modutilities/wiki/Reference-custom-sprite_type).

## Container window selector
A GUI file may contain many `containerWindowType`s. Switch it to view all of them.

## Show or hide container windows
A `containerWindowType` may contain `containerWindowType`s inside it. You can toggle their visibilities from here.