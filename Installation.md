Neovim-Server is mostly written in TypeScript and is compiled in a containerized environment.

## Requirements

* `Docker` >= 19.03
* `Nerd Font` is required to install, or you may encounter font distrotion issue

### Install Docker Daemon on Linux (amd64/arm64)

```bash
sudo wget -qO- https://get.docker.com/ | sh
sudo usermod -aG docker $USER
sudo systemctl enable docker
```

You may find installation guides on other platforms [HERE](https://docs.docker.com/get-docker/).

### Install NerdFont

```bash

```