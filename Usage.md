## Table of Contents

* [Instantiation](#instantiation)
* [Extensions Usage](#extensions-usage)
* [File Manager](#file-manager)
* [Markdown Support](#markdown-support)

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

## Extensions Usage

## File Manager

## Markdown Support

