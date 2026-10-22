# Json Package for Roc 🤘

> [!WARNING]
> **This package is no longer maintained and is not needed.**
>
> It has been superseded by Roc's builtin `Json` type, which decodes JSON directly into records using type-driven information. Please use the builtin instead.
>
> For custom parsers that the builtin cannot handle, see [roc-parser](https://github.com/lukewilliamboswell/roc-parser).
>
> This repository is archived and kept for historical reference only.

:warning: On linux `--linker=legacy` is necessary for this package because of [this roc issue](https://github.com/roc-lang/roc/issues/3609) 

## Example 

```sh
$ roc run examples/simple1.roc --linker=legacy
Successfully decoded image, title:"View from 15th Floor"
```

## Documentation

See [https://lukewilliamboswell.github.io/roc-json/](https://lukewilliamboswell.github.io/roc-json/)

Alternatively, generate docs locally using `roc docs package/main.roc` and then serve the html files. 

## Package URL Release

You can use the release URL package in your Roc app. In your `app.roc` file you can import the json package like so.

```roc
app [example] {
    cli: platform "https://github.com/roc-lang/basic-cli/releases/download/[REPLACE WITH RELEASE URL].tar.br",
    json: "https://github.com/lukewilliamboswell/roc-json/releases/download/[REPLACE WITH RELEASE URL].tar.br",
}
...
```
