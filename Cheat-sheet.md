# Cheat Sheet

* [Basic Key Mappings](#basic-key-mappings)
* [Plugins Key Mappings](#plugins-key-mappings)
  * [vim-surround](#vim-surround)

## Basic Key Mappings

## Plugins Key Mappings

### vim-surround

Surround.vim is all about "surroundings": parentheses, brackets, quotes, XML tags, and more. The plugin provides mappings to easily delete, change and add such surroundings in pairs

Docs: [https://github.com/tpope/vim-surround](https://github.com/tpope/vim-surround)

|  Mode  |  Operators  |              Example              |            Usage             |
| :----: | :---------: | :-------------------------------: | :--------------------------: |
| normal | yss<quote>  |               yss"                | wrap the entire line with "" |
| normal | ysiw<quote> |               ysiw"               |      wrap word with ""       |
| visual |  S<quote>   | Selected the text then press [S"] |  wrap selected text with ""  |
| normal |  ds<quote>  |                ds"                |       delete quote ""        |
| normal |  cs<quote>  |               cs"'                |  change quote from "" to ''  |



