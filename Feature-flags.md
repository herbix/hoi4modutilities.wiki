## Set feature flag

Edit setting `hoi4ModUtilities.featureFlags` in VSCode settings. Type of the setting is array of strings. To enable a feature, put flag into the array. To disable it, put `!` suffix to the flag.

Example:
```JSON
{
    "hoi4ModUtilities.featureFlags": [
        "!useConditionInFocus"
    ]
}
```

## List of feature flags

|Flag|Default value|Description|
|----|----|----|
|`useConditionInFocus`|`true`|Show `conditions` list instead of `allow branches` list in focus tree preview. It can control allow branch, offset, and shared focuses. Disable this feature will also disable shared focuses.|
|`eventTreePreview`|`true`|Enable the event tree preview feature.|
|`rightButtonDrag`|`true`|In preview window, use right mouse button to drag and scroll content.|
|<del>`gfxIndex`</del>|<del>`true`</del>|<del>Create GFX index when extension is loaded. If this is enabled, there's no need to add `.gfx` file as dependecy.</del>|
|<del>`localisationIndex`</del>|<del>`false`</del>|<del>Show localized name display for text ID in preview.</del>|
|<del>`sharedFocusIndex`</del>|<del>`true`</del>|<del>Index shared focuses thus you don't need to add the national focus files as dependency.</del>|

* Flags related to indexing are removed in v0.15.0 because a standalone indexing setting is added.