The following settings are with other VSCode settings. To modify settings, see [Visual Studio Code User and Workspace Settings](https://code.visualstudio.com/docs/getstarted/settings).

|Setting|Type|Description|
|-------|----------|--------|
|`hoi4ModUtilities.installPath`|`string`|Hearts of Iron IV install path. Without this, most features are broken.|
|`hoi4ModUtilities.loadDlcContents`|`boolean`|Whether to load DLC images when previewing files. Enabling this will use more memory (All DLCs are around 600MB).|
|`hoi4ModUtilities.modFile`|`string`|Path to the working `.mod` file. This file is used to read replace_path. If not specified, will use first `.mod` file in first folder of the workspace. Related topic: [Set mod descriptor file](Set-mod-descriptor-file).|
|`hoi4ModUtilities.enableSupplyArea`|`boolean`|If you are developing mod for HOI4(version<=1.10). Check this to enable supply area. Otherwise, new supply system from 1.11 is used by default.|
|`hoi4ModUtilities.previewLocalisation`|`enum`|Language of content in event tree preview.|
|`hoi4ModUtilities.indexing`|`array` of `string`|When enabled, the specified file types don't need to be manually added as reference.|
|`hoi4ModUtilities.featureFlags`|`array` of `string`|Feature flags are used to disable or enable features. Reloading is required after changing this. Related topic: [Feature flags](Feature-flags).|