## Table of Contents

* [Instantiation](#instantiation)
  * [Launch](#launch)
  * [Flags and Parameters](#flags-and-parameters)
  * [Volume Mount](#volume-mount)
* [Basic Usage](#basic-usage)
* [Extensions Usage](#extensions-usage)
* [File Manager](#file-manager)
* [Markdown Support](#markdown-support)

[TOC]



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

- Wait for a couple seconds until the container finishes its bootstrap process, then visit `http://localhost:6080/wetty`
- You may check the log by running `docker logs nvim-server`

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



## Basic Usage

### Save, Quit, and Reload

### Navigation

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