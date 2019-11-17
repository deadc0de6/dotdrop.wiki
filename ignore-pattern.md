It is possible to ignore specific patterns when using dotdrop. For example for compare when temporary
files don't need to appear in the output of compare or for update

* for [install](usage#install-dotfiles)
  * using `instignore` in [the config file](config)
* for [compare](usage#compare-dotfiles)
  * using `cmpignore` in [the config file](config)
  * using the command line switch `-i --ignore`
* for [update](usage#update-dotfiles)
  * using `upignore` in [the config file](config)
  * using the command line switch `-i --ignore`

The ignore pattern must follow Unix shell-style wildcards like for example `*/path/to/file`.
Make sure to quote those when using wildcards in the config file.

```yaml
config:
  cmpignore:
  - '*/README.md'
  upignore:
  - '*/README.md'
  instignore:
  - '*/README.md'
...
dotfiles:
  d_vim
    dst: ~/.vim
    src: vim
    upignore:
    - "*/undo-dir"
    - "*/plugged"
...
```

These patterns can be specified relative to the dotfile destination (`dst`).