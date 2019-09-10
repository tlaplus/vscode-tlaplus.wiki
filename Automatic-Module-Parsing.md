The extension provides the command `TLA+: Parse module` for both translating a PlusCal algorithm to TLA<sup>+</sup> code and parsing a TLA<sup>+</sup> module. This command is so important in the specification writing process that you might want it to be executed every time you save a .tla file to get quicker response.

Luckily, there's a simple way to do that:

1. Open the [Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette) and execute the command `Preferences: Open Settings (JSON)`.
2. Find the group of the `tlaplus` language settings (a property with the `[tlaplus]` name). If there's no such group, create it.
3. Set the `source` property of the `editor.codeActionsOnSave` setting to `true`. The final result should look like this:

```json
    "[tlaplus]": {
        "editor.codeActionsOnSave": {
            "source": true
        }
    }
```

That's it. From now on, every time you save a .tla file the extension will automatically run the `TLA+: Parse module` on it and report errors if there's any.