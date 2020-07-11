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
|`eventTreePreview`|`false`|Enable the WIP event tree preview feature.|
