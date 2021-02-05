## Table of Contents

* [Instantiation](#instantiation)
  * [Launch](#launch)
  * [Flags and Parameters](#flags-and-parameters)
  * [Volume Mount](#volume-mount)
* [Basic Usage](#basic-usage)
  * [Leader Key](#leader-key)
  * [Save, Quit, and Reload](#save-quit-and-reload)
  * [Navigation](#navigation)
  * [Search](#search)
  * [Comment](#comment)
  * [Indentation](#indentation)
  * [Window Management](#window-management)
  * [Tab Management](#tab-management)
  * [Buffer Management](#buffer-management)
* [File Manager](#file-manager)
* [Extensions Usage](#extensions-usage)
  * [NERD Tree](#nerd-tree)
  * [Rnvimr](#rnvimr)
  * [Which Key](#which-key)
  * [Float Term](#float-term)
  * [Minimap](#minimap)
  * [LeaderF](#leaderf)
  * [Telescope](#telescope)
  * [Undo Tree](#undo-tree)
  * [Tabular](#tabular)
  * [Vim Surround](#vim-surround)
  * [Coc](#coc)
* [Markdown Support](#markdown-support)
  * [Custom Snippets](#custom-snippets)

## Instantiation

### Launch

To spin up the container, simply type the following commands:

```bash
docker run -d \
  --name nvim-server \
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

| Parameters |              Usage              |
| :--------: | :-----------------------------: |
|    name    |     Name for the container      |
|    6080    |             Web UI              |
|    8090    | Instant Markdown Preview Server |
| /workspace |        Working directory        |
|  /config   |        Config directory         |
|     TZ     |            Timezone             |
|    USER    |       Username for login        |
|   SECRET   |       Password for login        |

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
* `H` to move cursor to the previous word; `J` to move cursor 5 lines backward; `K` to move cursor 5 lines upward; `L` to move cursor to the next word
* `<Ctr> + e` to move cursor to the end of the line; `<Ctr> + a` to move cursor to the beginning of the line

![](https://objectstorage.ca-toronto-1.oraclecloud.com/n/yzpqsgba6ssd/b/bucket-20200425-1646-media/o/Usage%23basic_usage%23navigationNavigation.gifnavigation.gif)

### Search

### Comment

### Indentation

### Window Management

### Tab Management

### Buffer Management

## File Manager

## Extensions Usage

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

## Markdown Support

### Custom Snippets