This page was moved to https://docs.tlapl.us/using:vscode:fonts

--------

TLA<sup>+</sup> widely uses the language of mathematics, and its syntax contains great deal of character sequences that represent mathematical symbols. So why not use those symbols directly when displaying specifications in the text editor?

There're two levels of visualization improvements:

## Ligatures

Lots of fonts, especially designed for developers, have many ligatures that match TLA<sup>+</sup> character sequences: [Fira Code](https://github.com/tonsky/FiraCode), [Monoid](https://larsenwork.com/monoid/), [Hasklig](https://github.com/i-tu/Hasklig/), [JetBrains Mono](https://www.jetbrains.com/lp/mono/), [PragmataPro](https://fsd.it/shop/fonts/pragmatapro/) to name a few.

Switch to one of such fonts, turn ligatures on (provide the `"editor.fontLigatures": true` VS Code setting), and you'll get many fancy symbols in your specs:

![Fonts with ligatures](https://github.com/alygin/vscode-tlaplus/blob/master/resources/images/fonts-ligatures.png)

## Symbol substitutions

If you want go further, you can install the [Conceal extension](https://marketplace.visualstudio.com/items?itemName=BRBoer.vsc-conceal) and configure substitutions to make your specifications look even closer to math texts:

![Fonts with Conceal](https://github.com/alygin/vscode-tlaplus/blob/master/resources/images/fonts-conceal.png)

More information about substitutions, including settings examples, can be found in the [corresponding discussion](https://github.com/alygin/vscode-tlaplus/discussions/198).
