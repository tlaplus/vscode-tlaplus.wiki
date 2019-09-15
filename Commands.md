The extension provides the following commands in the [Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette):

- `TLA+: Parse module` for translating PlusCal to TLA<sup>+</sup> and checking syntax of the resulting specification.
- `TLA+: Check model` for running the TLC model checker on the TLA<sup>+</sup> specification.
- `TLA+: Check model with non-default config...` for running the TLC model checker on the TLA<sup>+</sup> specification. Lets the user select a non-default model config file.
- `TLA+: Visualize TLC output` for presenting model checking results.
- `TLA+: Export module to LaTeX` for generating a .tex and .dvi files from a TLA<sup>+</sup> specification.
- `TLA+: Export module to PDF` for generating a PDF document from a TLA<sup>+</sup> specification.

You'll probably want to [add keyboard shortcuts](https://github.com/alygin/vscode-tlaplus/wiki/Keyboard-Shortcuts) to some of these commands, or even make them [run automatically](https://github.com/alygin/vscode-tlaplus/wiki/Automatic-Module-Parsing).
