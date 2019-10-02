Here you can find a list of known minor problems that you might encounter while working with the extension. We hope they'll be fixed some day, but at the moment, just be aware of them.

## PlusCal algorithm boundaries detection

The following PlusCal algorithm declaration is totally correct:

```
(*
-- algorithm Abc
{
    {
        skip;
    }
}
*)
```

yet the extension doesn't highlight it properly.

In order to make it detected as a PlusCal algorithm, the declaration must start on the first line of the comment. This works:

```
(* -- algorithm Abc
{
    {
        skip;
    }
}
*)
```

[Related issue](https://github.com/alygin/vscode-tlaplus/issues/104).
