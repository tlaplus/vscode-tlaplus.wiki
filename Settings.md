This section provides the list of various settings that allow you to configure the extension to fit your preferences.

## Extension Settings

These settings are available in the Extensions &rarr; TLA+ section of the [Settings panel](https://code.visualstudio.com/docs/getstarted/settings):

- `Java: Home` allows to provide location of the JVM that the extension must use for running TLA<sup>+</sup> tools.
- `Java: Options` allows to provide additional options that must be passed to the Java process when running TLA<sup>+</sup> tools. [More details](/alygin/vscode-tlaplus/wiki/Java-Options)
- `PlusCal: Options` allows to provide additional options to the PlusCal transpiler.
- `TLC Model Checker: Create Out Files` defines if TLC model checker output should be sent to a .out file.
- `TLC Model Checker: Options` allows to provide additional options to the TLC model checker. This setting supports variables `${specName}` and `${modelName}` that are automatically substituted to the .tla and .cfg file names (without extensions) respectively. [More details](https://github.com/tlaplus/tlaplus/blob/master/general/docs/current-tools.md#command-line-options)
- `TLC Model Checker: Statistics Sharing` allows to opt-in / opt-out sharing of TLC usage statistics. [More details](https://github.com/tlaplus/tlaplus/blob/master/tlatools/org.lamport.tlatools/src/util/ExecutionStatisticsCollector.md).
- `PDF: Convert Command` specifies what command should be used to generate PDF documents from .tla files.

## Other Useful Settings

These settings and configuration tricks are not provided by the extension itself, but leverage the general VS Code platform capabilities:

* [Keyboard Shortcuts](/alygin/vscode-tlaplus/wiki/Keyboard-Shortcuts)
* [Automatic Module Parsing](/alygin/vscode-tlaplus/wiki/Automatic-Module-Parsing)
* [Formatting Preferences](/alygin/vscode-tlaplus/wiki/Formatting-Preferences)