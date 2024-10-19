This page was moved to https://docs.tlapl.us/using:vscode:visualizing_states

-----

TLC model checker can dump generated states to a file in [DOT notation](https://www.graphviz.org/doc/info/lang.html). Such .dot files can be visualized as graphs right in VS Code with the help of additional extensions. Here're the most popular of them:
- [Graphviz Interactive Preview](https://marketplace.visualstudio.com/items?itemName=tintinweb.graphviz-interactive-preview),
- [Graphviz Preview](https://marketplace.visualstudio.com/items?itemName=EFanZh.graphviz-preview),
- [Graphviz (dot) language support for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=joaompinto.vscode-graphviz).

To generate .dot files while running model checking, add `-dump dot file_name.dot` TLC option in the [extension settings](/alygin/vscode-tlaplus/wiki/Settings). Setting variables usually come handy here &mdash; one can provide `-dump dot ${modelName}.dot` as a TLC option to automatically generate the resulting .dot file name based on the model being checked.
