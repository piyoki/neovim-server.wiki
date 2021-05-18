## Table of Contents

* [Instantiation](#instantiation)
  * [Launch](#launch)
  * [Flags and Parameters](#flags-and-parameters)
  * [Volume Mount](#volume-mount)
* [Basic Usage](#basic-usage)
  * [Leader Key](#leader-key)
  * [Save, Quit, and Reload](#save-quit-and-reload)
  * [Navigation](#navigation)
  * [Terminal](#terminal)
  * [Insert](#insert)
  * [Move Lines](#move-lines)
  * [Mark](#mark)
  * [Selection](#selection)
  * [Register](#register)
  * [Copy & Paste](copy-and-paste)
  * [Macro](#macro)
  * [Substitute](#substitute)
  * [Search](#search)
  * [Comment](#comment)
  * [Indentation](#indentation)
  * [Window Management](#window-management)
  * [Tab Management](#tab-management)
  * [Buffer Management](#buffer-management)
* [File Manager](#file-manager)
* [Programming Essentials](#programming-essentials)
* [Extensions Usage](#extensions-usage)
  * [NERD Tree](#nerd-tree)
  * [Rnvimr](#rnvimr)
  * [Which Key](#which-key)
  * [Float Term](#float-term)
  * [Minimap](#minimap)
  * [LeaderF](#leaderf)
  * [Undo Tree](#undo-tree)
  * [Tabular](#tabular)
  * [Vim Surround](#vim-surround)
  * [Coc](#coc)
  * [Lazygit](#lazygit)
  * [AsyncRun](#asyncrun)
* [Markdown Support](#markdown-support)
  * [Custom Snippets](#custom-snippets)

## Instantiation

### Launch

To spin up the container, simply type the following commands:

```bash
docker run -d \
  --name nvim-server \
  --restart unless-stopped \
  -p 6080:3000 \
  -p 8090:8090 \
  -v ~/workspace:/workspace \
  -v /appdata/nvim-server:/config \
  -e TZ=Asia/Shanghai \
  -e USER=<USER> \
  -e SECRET=<PASSWORD> \
  hikariai/nvim-server:latest
```

Notes:

- Wait for a couple of seconds until the container finishes its bootstrap process, then visit `http://localhost:6080/wetty`
- You may check the log by running `docker logs nvim-server`
- After logging in with `username` and `password` in the web console, type `vim` to finish the initial setup
- For the first launch, NeoVim will install the coc-extensions defined in [coc.settings](https://github.com/yqlbu/neovim-server/blob/master/nvim/coc-settings.json). You may also download additional coc-extensions followed by the [instructions](https://github.com/neoclide/coc.nvim/wiki/Using-coc-extensions)

### Flags and Parameters

|            Parameters             |                            Usage                             |
| :-------------------------------: | :----------------------------------------------------------: |
|       `--name nvim-server`        |              Specify the name for the container              |
|          `-p 6080:3000`           |            Map the port for accessing the Web UI             |
|          `-p 8090:8090`           |     Map the port for the Instant Markdown Preview Server     |
|    `-v ~/workspace:/workspace`    |                  Map the working directory                   |
| `-v /appdata/nvim-server:/config` |     Contain all relevant configuration config directory      |
|           `-e TZ=<TZ>`            |        Specify a timezone to use e.g. `Asia/Shanghai`        |
|         `-e USER=<USER>`          | Specify the username for user login, default is set to `guest` |
|       `-e SECRET=<SECRET>`        | Specify the password for user login, default is set to `password` |

### Volume Mount

You may bind directories inside the container to directories on the host machine so that data can be preserved not limited to the life cycle of the container. By default, `/config` and `/workspace` are recommended to be bound. To learn more about Docker Volume, you may check out the official sites [HERE](https://docs.docker.com/storage/volumes/)

To mount directory other than `/config` and `/workspace`, simply pass additional `-v` flag to spin up the container instance

## Basic Usage

Notes:

* The NeoVim Server container ships with a set of key bindings or shortcuts to accelerate working efficiency. To review all shortcuts, please check out the [Cheat Sheet Page](https://github.com/yqlbu/neovim-server/wiki/cheat-sheet)
* If you wish to add/remove the default key bindings to adjust your need, please check out the [Customize Key Bindings Page](https://github.com/yqlbu/neovim-server/wiki/Customization#customize-key-bindings)

### Leader Key

The `<LEADER>` key is defined  as `<SPACE>` by default, `<SPACE>` will be referred to `<LEADER>`key below

### Save, Quit, and Reload

* By default, `S`, `Q`, and `R` are the shortcuts for Save, Quit, and Reload
* In `Insert` mode, type `jj` will go back to `Normal` mode and save the previous edit history

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23save_quit_reload.gif)

### Navigation

* `h`, `j`, `k`, and `l` represent the arrow keys `←`, `↓`, `↑`, and `→` in vim
* Use`H` to move the cursor to the previous word; `J` to move the cursor 5 lines backward; `K` to move cursor 5 lines upward; `L` to move the cursor to the next word
* `<Ctr> + e` to move the cursor to the end of the line; `<Ctr> + a` to move the cursor to the beginning of the line
* To learn more navigation shortcuts, please visit [HERE](https://github.com/yqlbu/neovim-server/wiki/cheat-sheet#navigation)

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23navigation.gif)

### Terminal

Coming soon

### Insert

Coming soon

### Move Lines

Coming soon

### Mark

- Use `m<Letter>`, e.g `ma` to mark/unmark the current cursor position as `a`
- Use `'<Letter>`, e.g `'a` to jump to the line of mark `a`
- Use <kbd>`</kbd> + <kbd>Letter</kbd> to jump to the position (line and column) of mark a
- Use `d'<Letter>`, e.g `d'a` to delete from current line to line of mark `a`
- Use `c'<Letter>`, e.g `c'a` to change text from current line to line of `a`
- Use `y'<Letter>`, e.g `y'a` to copy text from current line to line of `a`

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23mark.gif)

### Selection

- `Visual` mode only

- Use `vw` and `vb` to select the next and previous word
- Use `v$` to select the all content from the current cursor position to the end of the current line
- `i` refers to `in`. Use `vi"` to select the string wrapped by `""`, excluding `""`
- `a` refers to `one`. Use `va"` to select the string wrapped by `""`, including `""`
- Use `ggVG` to select all content in the current buffer

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%40basic_usage%23selection.gif)

### Register

- Turn on `relative number` by typing `:set relativenumber`

- Use `"<letter><linenumber>yy`, e.g `"q13yy` to copy the next 13 lines to register `q`
- Use `"<letter>p`, e.g `"qp` to paste the content from register `q`
- Use `Qyy`to add the content in the current line to the existing register `q`
- To learn more about how to use Register in Vim, please visit [HERE](https://www.tutorialspoint.com/vim/vim_registers.htm)

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23register.gif)

### Copy and Paste

Coming soon

### Macro

- Use `q<Number or Letter>0<Content>0j` to start recording Macro
- Use `q` to stop recording the Macro
- Use `@<Number or Letter>` to play the recorded Macro once
- Use `<Number>@@` to play the previous Macro N times

- To learn more about how to use Macro in Vim, please visit [HERE](https://www.tutorialspoint.com/vim/vim_macros.htm)

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23macro.gif)

### Substitute

- Work in `visual mode`and `insert mode`
- Use `\s` to enter the `command mode` to input the target text
- Use `\s{old}/{new}` + `<Enter>` or `:s/{old}/{new}/g` + `<Enter>` to substitute target text to the new text in the current selected/block of lines

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23substitute.gif)

### Search

* There are multiple ways to perform searching in `NeoVim Server`: `LeaderF` Plugin(recommended), `FZF` Plugin, `Telescope` Plugin, and the `default searching` offered by Vim
* Use `/` to search word in the current buffer, `ff`to search files, `fs` to search content in lines, and `fb` to search buffers with [LeaderF](https://github.com/Yggdroot/LeaderF)； use `<TAB>` to toggle between the `insert` mode and `select` mode
* You may modify the shortcuts in `/config/nvim/keys/mappings.vim` to adjust your need
* To learn more shortcuts about `LeaderF`, `FZF`, and `Telescope` Plugins, please visit [HERE](https://github.com/yqlbu/neovim-server/wiki/cheat-sheet)

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23searching.gif)

### Comment

* To achieve the commenter functionality, `NeoVim Server` uses [NERD Commenter](https://github.com/preservim/nerdcommenter) by default
* Use `<LEADER>/` in both `Visual` and `Normal` modes to toggle comment on the current line or selected block

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23commenter.gif)

### Indentation

* In `Normal` mode, use `>>` and `<<` to indent and unindent the current line
* In `Visual` mode, use `<TAB>` and `<Shift><TAB>` to indent and unindent the current line or the selected block of lines
* In `Insert` mode, use `<TAB>` and `<Shift><TAB>` to indent and unindent the current line

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23indentation.gif)

### Window Management

- Use `sr` to split window vertically and focus on the right window
- Use `sl` to split window vertically and focus on the left window
- Use `su` to split window horizontally and focus on the top window
- Use `sb` to split window horizontally and focus on the bottom window
- Use `<LEADER> + Arrow` to adjust the window size respectively
- Use `<LEADER>+ hjkl` to switch focus to different window
- Use `Q` to close the current focused window

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23window_management.gif)

### Tab Management

- Use [Rnvimr](#rnvimr) or [NERD Tree](#nerd-tree) Plugins to open files in a new tab

- Use `<LEADER>=` and `<LEADER>-` to switch the next tab and the previous tab

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23tab_management.gif)

### Buffer Management

- Use `<TAB>` and `<Shift><TAB>` to jump to the next and previous buffer
- Use `<Ctl> + i` and `<Ctl> + o` to jump to the next and previous position in the jump list
- Use `fb` to list and manage the buffer list

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23buffer_management.gif)

## File Manager

Coming soon

## Programming Essentials

Coming soon

## Extensions Usage

Coming soon

### NERD Tree

### Rnvimr

### Which Key

### Float Term

### Minimap

### LeaderF

### Telescope

### Undo Tree

### Tabular

### Vim Surround

### Coc

### Lazygit

### AsyncRun

## Markdown Support

Coming soon

### Custom Snippets

Coming soon