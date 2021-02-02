# Cheat Sheet

* [Basic Key Mappings](#basic-key-mappings)
* [Plugins Key Mappings](#plugins-key-mappings)
  * [vim-surround](#vim-surround)
  * [Rnvimr](#Rnvimr -(Ranger))
  * [NERD Commenter](#nerd-commenter)

## Basic Key Mappings

## Plugins Key Mappings

### vim-surround

Surround.vim is all about "surroundings": parentheses, brackets, quotes, XML tags, and more. The plugin provides mappings to easily delete, change and add such surroundings in pairs

Docs: [https://github.com/tpope/vim-surround](https://github.com/tpope/vim-surround)

|  Mode  |   Operators   |              Example              |            Usage             |
| :----: | :-----------: | :-------------------------------: | :--------------------------: |
| Normal | `yss<quote>`  |               yss"                | Wrap the entire line with "" |
| Normal | `ysiw<quote>` |               ysiw"               |      Wrap word with ""       |
| Visual |  `S<quote>`   | Selected the text then press [S"] |  Wrap selected text with ""  |
| Normal |  `ds<quote>`  |                ds"                |       Delete quote ""        |
| Normal | `cs<quote> `  |               cs"'                |  Change quote from "" to ''  |

### Rnvimr (Ranger)

Rnvimr is a NeoVim plugin that allows you to use Ranger in a floating window.

Docs: [https://github.com/kevinhwang91/rnvimr](https://github.com/kevinhwang91/rnvimr)

|  Mode  |      Operators      |              Usage              |
| :----: | :-----------------: | :-----------------------------: |
| Normal |     `<LEADER>r`     | Toggle Ranger in a float window |
| Normal |       `<C-t>`       |     Open file in a new tab      |
| Normal |       `<C-v>`       |  Open file in a vertical split  |
| Normal |       `<C-x>`       | Open file in a horizontal split |
| Normal |         `F`         |            Open FZF             |
| Normal |         `M`         |     Create a new directory      |
| Normal | `:touch <filename>` |        Create a new file        |

### NERD Commenter

A powerful tool to comment lines

Docs: https://github.com/preservim/nerdcommenter

|  Mode  |     Operators      |                        Usage                         |
| :----: | :----------------: | :--------------------------------------------------: |
| Visual |    `<LEADER>/`     | Toggle comment on the current line or selected block |
| Visual |    `<LEADER>cc`    |    Comment out the current line or selected block    |
| Visual |    `<LEADER>cu`    |           Uncomments the selected line(s).           |
| Visual | `<LEADER>c<SPACE>` | Toggle comment on the current line or selected block |



