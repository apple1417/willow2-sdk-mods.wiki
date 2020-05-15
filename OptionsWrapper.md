As the name might suggest, a small wrapper for the default SDK options classes.

Adds proper inheritance between options - all options inherit from `Base`, `Boolean` inherits from `Spinner`. Gives each class an `IsHidden` attribute, so you don't need to create an instance of a completely new class to hide an option.

Replaces the default SDK options classes (hence the name being prefixed with `AAA_`, so it loads first). It should be fully compatible with all existing calls, and have the exact same feature set (plus more). If you really need one of the original classes however, they're stored under `OptionsWrapper.SDKOptions`.

[Download](https://github.com/apple1417/bl-sdk-mods/raw/master/AAA_OptionsWrapper/OptionsWrapper.zip)
|:---:|