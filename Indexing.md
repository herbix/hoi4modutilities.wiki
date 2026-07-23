When previewing, a file may depend on other files. Like focus has icons, which is defined in `.gfx`. indexing saves all dependencies in current workspace thus you don't need to manually add dependency indicator (See [Reference custom sprite_type](Reference-custom-sprite_type)). All you need to do is enabling it in [extension settings](Extension-settings). By default it's fully enabled. You can disable some or all of them to save memory.

## Supported index types
|Setting|File type|Item type|
|----|----|----|
|`gfx`|`.gfx`|Sprite types|
|`sharedfocus`|Focus tree|Shared focus and joint focus|
|`localisation`|`.yml`|Localisation entries|
|`event`|Event|Events|