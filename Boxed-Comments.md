this page was moved to https://docs.tlapl.us/using:vscode:boxed_comments

---------

It's a common practice to use boxed comments in TLA<sup>+</sup> specifications:

```
(**************************************************************)
(* This is a boxed comment.                                   *)
(* Such comment format is used in lots of specifications.     *)
(**************************************************************)
```

If you'd like to format your comments this way easily, you might want to install the [Comment Box extension](https://marketplace.visualstudio.com/items?itemName=slysherz.comment-box), and add the following settings to your `settings.json`:

```json
"commentBox.styles": {
    "defaultStyle": {
        "commentStartToken": "(**",
        "commentEndToken": "**)",
        "leftEdgeToken": "(* ",
        "rightEdgeToken": " *)",
        "topEdgeToken": "*",
        "bottomEdgeToken": "*",
        "topRightToken": "**)",
        "bottomLeftToken": "(**",
        "capitalize": false,
        "ignoreInnerIndentation": false,
        "ignoreOuterIndentation": false,
        "removeEmptyLines": false,
        "textAlignment": "left"
    }
}
```

You can add multiple styles with different settings, add shortcuts to quickly apply formatting, etc. Please, refer to the [Comment Box documentation](https://github.com/slysherz/vscode-comment-box/blob/master/README.md) for the full feature list.
