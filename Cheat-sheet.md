* [Basic Key Mappings](#basic-key-mappings)
* [Plugins Key Mappings](#plugins-key-mappings)
  * [vim-surround](#vim-surround)
  * [Rnvimr](#rnvimr-ranger)
  * [NERD Commenter](#nerd-commenter)
  * [Which Key](#which-key)
  * [Float Term](#float-term)
  * [Minimap](minimap)
  * [LeaderF](#leaderf)

## Basic Key Mappings

Notes:

* The pre-built image contains a set of key mappings. You may find the configuration in [./nvim/keys/mappings.vim](https://github.com/yqlbu/neovim-server/blob/master/nvim/keys/mappings.vim)
* The pre-built image also comes with a set of `<LEADER>` key bindings with `which-key` plugin. You may find the configuration in [./nvim/keys/which-key.vim](https://github.com/yqlbu/neovim-server/blob/master/nvim/keys/which-key.vim)
* Feel free to modify the key-mapping configuration files inside the container to adjust your needs. They can be found in `./config/nvim/keys` 

### Default Key Mappings

Note: The `<LEADER>`key is defined  as `<SPACE>` by default

#### Save, Quit, and Reload

|  Mode  | Operator |     Equivalent     |            Usage            |
| :----: | :------: | :----------------: | :-------------------------: |
| Normal |   `S`    |        `:w`        | Write (Save) current buffer |
| Normal |   `Q`    |        `:q`        |   Quit the current buffer   |
| Normal |   `R`    | `:source $MYVIMRC` |    Reload neovim config     |
| Insert |   `jj`   |      `<Esc>`       |      Quit insert mode       |

#### File Navigation

|  Mode  | Operator | Equivalent |                      Usage                       |
| :----: | :------: | :--------: | :----------------------------------------------: |
| Normal |   `J`    |    `5j`    |             Move cursor 5 lines down             |
| Normal |   `K`    |    `5k`    |              Move cursor 5 lines up              |
| Normal |   `L`    |    `w`     |           Move cursor to the next word           |
| Normal |   `H`    |    `b`     |         Move cursor to the previous word         |
| Normal |   `=`    |    `n`     |                   Next result                    |
| Normal |   `-`    |    `N`     |                 Previous result                  |
| Normal |   `G`    |    `G`     |      Move cursor the last line of the file       |
| Normal |   `gg`   |    `gg`    |    Move cursor to the first line of the file     |
| Normal | `<C-e>`  |    `$`     |    Move cursor to the end of the current line    |
| Normal | `<C-a>`  |    `^`     | Move cursor to the beginning of the current line |
| Visual | `<C-e>`  |    `$`     |    Move cursor to the end of the current line    |
| Visual | `<C-a>`  |    `^`     | Move cursor to the beginning of the current line |
| Insert | `<C-e>`  |    `$`     |    Move cursor to the end of the current line    |
| Insert | `<C-a>`  |    `^`     | Move cursor to the beginning of the current line |

#### Indentation

|  Mode  | Operator  | Equivalent |      Usage       |
| :----: | :-------: | :--------: | :--------------: |
| Normal |   `>>`    |    `>>`    |   Indent once    |
| Normal |   `<<`    |    `<<`    | Undo indent once |
| Insert |  `<TAB>`  |  `<C-t>`   |   Indent once    |
| Insert | `<S-TAB>` |  `<C-d>`   | Undo indent once |
| Visual |  `<TAB>`  |   `>gv`    |   Indent once    |
| Visual | `<S-TAB>` |   `<gv`    | Undo Indent once |

#### Utilities

|  Mode  |    Operator    |    Equivalent     |          Usage          |
| :----: | :------------: | :---------------: | :---------------------: |
| Normal |      `sc`      | `:set spell!<CR>` |       Spell Check       |
| Normal |      `fg`      |   `:r !figlet`    |         Figlet          |
| Normal |      `za`      |       `za`        | Fold/Unfold a paragraph |
| Normal | `<LEADER><CR>` |   `:nohlsearch`   | Toggle highlight search |

#### Windows, Split, Buffer and Tab

|  Mode  |     Operator      |            Equivalent             |                         Usage                         |
| :----: | :---------------: | :-------------------------------: | :---------------------------------------------------: |
| Normal |       `sr`        | `:set splitright<CR>:vsplit<CR>`  |  Split window vertically and focus the right window   |
| Normal |       `sl`        |  `:nosplitright<CR>:vsplit<CR>`   |   Split window vertically and focus the left window   |
| Normal |       `su`        | `:set nosplitbelow<CR>:split<CR>` |  Split window horizontally and focus the top window   |
| Normal |       `sd`        |  `:set splitbelow<CR>:split<CR>`  | Split window horizontally and focus the bottom window |
| Normal |       `sh`        |          `<C-w>t<C-w>H`           |          Change split direction horizontally          |
| Normal |       `sv`        |          `<C-w>t<c-w>K`           |           Change split direction vertically           |
| Normal |    `<LEADER>h`    |             `<C-w>h`              |             Move focus to the left window             |
| Normal |    `<LEADER>j`    |             `<C-w>j`              |            Move focus to the bottom window            |
| Normal |    `<LEADER>k`    |             `<C-w>k`              |             Move focus to the top window              |
| Normal |    `<LEADER>l`    |             `<C-w>l`              |            Move focus to the right window             |
| Normal |  `<LEADER><up>`   |           `:res+5<CR>`            |        Increase the height of the window by 5         |
| Normal | `<LEADER><down>`  |           `:res-5<CR>`            |        Decrease the height of the window by 5         |
| Normal | `<LEADER><right>` |       `:vertical resize+5`        |         Increase the width of the window by 5         |
| Normal | `<Leader><left>`  |       `:vertical resize-5`        |        Decrease the height of the window by 5         |
| Normal |      `<TAB>`      |             `:bnext`              |                Move the to next buffer                |
| Normal |     `<S-TAB>`     |           `:bprevious`            |              Move to the previous buffer              |
| Normal |      `<C-i>`      |              `<C-i>`              |        Go to he next position in the jump list        |
| Normal |      `<C-o>`      |              `<C-o>`              |     Go to the previous position in the jump list      |

#### Searching (LeaderF Plugin)

|  Mode  | Operator |                  Equivalent                   |          Usage          |
| :----: | :------: | :-------------------------------------------: | :---------------------: |
| Normal |   `ff`   |              `:Leaderf file<CR>`              |      Search files       |
| Normal |   `fs`   |  `:<C-u><C-r>=printf("Leaderf line %s", "")`  | Search content in lines |
| Normal |   `fb`   | `:<C-u><C-r>=printf("Leaderf buffer %s", "")` |     Search buffers      |

## Plugins Key Mappings

### Vim Surround

Surround.vim is all about "surroundings": parentheses, brackets, quotes, XML tags, and more. The plugin provides mappings to easily delete, change and add such surroundings in pairs

Docs: [https://github.com/tpope/vim-surround](https://github.com/tpope/vim-surround)

|  Mode  |      Operator      |              Example              |            Usage             |
| :----: | :----------------: | :-------------------------------: | :--------------------------: |
| Normal | `yss<quote type>`  |               yss"                | Wrap the entire line with "" |
| Normal | `ysiw<quote type>` |               ysiw"               |      Wrap word with ""       |
| Visual |  `S<quote type>`   | Selected the text then press [S"] |  Wrap selected text with ""  |
| Normal |  `ds<quote type>`  |                ds"                |       Delete quote ""        |
| Normal | `cs<quote type> `  |               cs"'                |  Change quote from "" to ''  |

### Rnvimr (Ranger)

Rnvimr is a NeoVim plugin that allows you to use Ranger in a floating window.

Docs: [https://github.com/kevinhwang91/rnvimr](https://github.com/kevinhwang91/rnvimr)

|  Mode  |      Operator       |              Usage              |
| :----: | :-----------------: | :-----------------------------: |
| Normal |     `<LEADER>r`     | Toggle Ranger in a float window |
| Normal |       `<C-t>`       |     Open file in a new tab      |
| Normal |       `<C-v>`       |  Open file in a vertical split  |
| Normal |       `<C-x>`       | Open file in a horizontal split |
| Normal |       `<C-f>`       |            Open FZF             |
| Normal |         `M`         |     Create a new directory      |
| Normal | `:touch <filename>` |        Create a new file        |

### NERD Commenter

A powerful tool to comment lines

Docs: https://github.com/preservim/nerdcommenter

|  Mode  |      Operator      |                        Usage                         |
| :----: | :----------------: | :--------------------------------------------------: |
| Visual |    `<LEADER>/`     | Toggle comment on the current line or selected block |
| Visual |    `<LEADER>cc`    |    Comment out the current line or selected block    |
| Visual |    `<LEADER>cu`    |           Uncomments the selected line(s).           |
| Visual | `<LEADER>c<SPACE>` | Toggle comment on the current line or selected block |

### Which Key

vim-which-key is vim port of emacs-which-key that displays available keybindings in popup

Docs: https://github.com/liuchengxu/vim-which-key

|  Mode  |  Operator  |        Usage        |
| :----: | :--------: | :-----------------: |
| Visual | `<LEADER>` | Invoke the menu bar |
| Normal | `<LEADER>` | Invoke the menu bar |

### Float Term

Use (Neo)Vim terminal in the floating/popup window.

Docs: [https://github.com/voldikss/vim-floaterm](https://github.com/voldikss/vim-floaterm)

|   Mode   |         Operator         |                    Usage                    |
| :------: | :----------------------: | :-----------------------------------------: |
|  Normal  |       `<LEADER>T`        |      Invoke the float terminal window       |
| Terminal |           `X`            |       Hide the float terminal window        |
|  Normal  | `:FloatermNew <Program>` | Open a program in the float terminal window |

### Minimap

Blazing fast minimap for vim, powered by code-minimap written in Rust

Docs: [https://github.com/wfxr/minimap.vim](https://github.com/wfxr/minimap.vim)

|  Mode  |  Operator   |                 Usage                 |
| :----: | :---------: | :-----------------------------------: |
| Normal | `<LEADER>m` | Toggle the mini-map on the right side |

### LeaderF

|  Mode  | Operator |          Usage          |
| :----: | :------: | :---------------------: |
| Normal |   `ff`   |      Search files       |
| Normal |   `fs`   | Search content in lines |
| Normal |   `fb`   |     Search buffers      |

