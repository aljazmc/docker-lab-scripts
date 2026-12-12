# docker-lab-scripts

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Bash](https://img.shields.io/badge/Bash-project.sh-4eaa25?logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Labs](https://img.shields.io/badge/labs-5-0a7bbb)](#labs)
[![ShellCheck](https://img.shields.io/badge/ShellCheck-checked-4eaa25?logo=gnubash&logoColor=white)](https://www.shellcheck.net/)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org/)

Monitoring labs in Docker that start with one command: Checkmk, Icinga,
Prometheus, VictoriaMetrics and Zabbix, each watching a WordPress site, with
Grafana. Nothing but Docker needs to be installed on the host.

Each lab has its own directory. `./project.sh start` sets it up and runs it,
`./project.sh clean` removes it.

**Contents:** [Features](#features) · [Quick start](#quick-start) ·
[Requirements](#requirements) · [Labs](#labs) · [Ports](#ports) ·
[Structure](#structure) · [Troubleshooting](#troubleshooting) ·
[Contributing](#contributing) · [License](#license)

## Features

- **Fully automated setup.** `./project.sh start` pulls the images, generates
  `docker-compose.yml` and the configuration, installs WordPress and runs
  everything.
- **Nothing overwritten.** Existing files are kept, so you can change the
  configuration and run `./project.sh start` again.
- **Files owned by you.** On GNU/Linux the containers that write to your
  directory run with your user and group id, so you can edit and delete what
  they create.
- **Simple cleanup.** `./project.sh clean` lists the files it is about to
  remove and asks first.

## Quick start

```sh
git clone https://github.com/aljazmc/docker-lab-scripts.git
cd docker-lab-scripts/zabbix-lab   # or any other lab
./project.sh start                 # set it up and run it
./project.sh clean                 # remove it, your own files in it too
```

Each lab's `README.md` lists its URLs, credentials and further commands.

## Requirements

- **bash.** The labs are developed and tested on GNU/Linux.
- **[Docker](https://docs.docker.com/engine/install/)** with the Compose
  plugin, installed and running.

## Labs

| Lab | Stack | `./project.sh start` |
| --- | --- | --- |
| [checkmk-lab](checkmk-lab/) | WordPress, Checkmk, Grafana | monitors WordPress, Apache and MariaDB |
| [icinga-lab](icinga-lab/) | WordPress, Icinga, InfluxDB, Grafana | monitors WordPress, Apache and MariaDB |
| [prometheus-lab](prometheus-lab/) | WordPress, Prometheus, exporters, Grafana | monitors WordPress, Apache and MariaDB |
| [victoriametrics-lab](victoriametrics-lab/) | WordPress, VictoriaMetrics, exporters, Grafana | monitors WordPress, Apache and MariaDB |
| [zabbix-lab](zabbix-lab/) | WordPress, Zabbix, Grafana | monitors WordPress, Apache and MariaDB |

## Ports

The labs publish their services on `localhost`:

| Service | Port |
| --- | --- |
| WordPress | 80 |
| phpMyAdmin | 8080 |
| Grafana | 3000 |
| Monitoring | 8081 (Checkmk, Icinga, Zabbix), 8428 (VictoriaMetrics), 9090 (Prometheus) |

As they share these ports, only one of them runs at a time. To run another one
next to it, give it ports of its own, four in a row from `PORT_BASE` on:

```sh
PORT_BASE=9000 ./project.sh start   # 9000 to 9003
```

## Structure

Each lab directory contains:

- `project.sh`: generates `docker-compose.yml` and the configuration, then
  starts the lab. Its argument is the function to run: `start`, `clean`, and
  others such as `traffic` where the lab's `README.md` mentions them.
- `README.md`: describes what `start` does, the generated files, the services
  and the license of the main project.

The labs use prebuilt images only, so there is no `Dockerfile`. Everything
else in a lab directory is generated and ignored by git.

> [!CAUTION]
> `./project.sh clean` removes **your own files too**:
>
> - all files in the lab directory except `project.sh` and `README.md`
> - the lab's containers, networks, volumes (with the databases) and images,
>   with `docker compose down -v --rmi all --remove-orphans`
>
> It lists the files and asks first; `./project.sh clean --force` does not ask.
> Other Docker projects keep their containers and volumes, but images they
> share with the lab are removed as well.

## Troubleshooting

### Starting

**`Compose plugin is not installed`, or `docker: unknown command: docker compose`.**
Install the [Compose plugin](https://docs.docker.com/compose/install/linux/)
and check it with `docker compose version`. The old `docker-compose` command
is not enough.

**`permission denied while trying to connect to the docker API`.** Your user
may not use Docker. Add it to the `docker` group and log in again, see
[Docker's post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/).

**`failed to connect to the docker API`.** Docker is not running. Start it,
e.g. with `sudo systemctl start docker`.

**`Usage: ./project.sh {start|clean|traffic}`.** The function is missing or
misspelled. The usage lists the ones of the lab.

**`start` stopped halfway.** It ends at the first error, which is the last
message. Solve that and run `./project.sh start` again. It keeps existing
files; `./project.sh clean` removes them, to start over.

### Ports

**`Bind for 0.0.0.0:80 failed: port is already allocated`.** Another
lab or program uses the port. Stop the other lab with
`docker compose stop` in its directory, or start this one on ports of its own:

```sh
PORT_BASE=9000 ./project.sh start
```

**`PORT_BASE must be a number from 1024 to 65532`.** Choose a number in that
range: the labs use four ports in a row.

**`docker-compose.yml was made with the default ports, not with PORT_BASE=9000`**
(or with another `PORT_BASE`). The ports are set when `docker-compose.yml` is
generated. Leave `PORT_BASE` out to go on with the ones it has.
`./project.sh clean` lets you start over with others, but removes your files
and databases too.

### Cleaning

**`clean removes the files of the current directory, so run it in the one of project.sh`.**
Change to the directory of the lab first; nothing was removed.

**`Nothing removed: run ./project.sh clean --force`.** Without a terminal, as
in a script, `clean` can't ask you. `--force` removes everything without
asking.

**An image of another project is gone after `clean`.** It removes all images
the lab uses, also shared ones such as `mariadb` or `wordpress`.
Docker pulls them again when they are needed, but images you built yourself
have to be built again.

## Contributing

Bug reports, ideas and pull requests are welcome, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

The scripts are licensed under the [MIT License](LICENSE). The labs download
and run third-party software under its own licenses, which each lab's
`README.md` lists.
