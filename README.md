# docker-lab-scripts

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Labs](https://img.shields.io/badge/labs-5-0a7bbb)](#labs)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](CONTRIBUTING.md#commits)

**Monitoring labs in Docker, each started with a single command.** Every lab runs
a WordPress site, monitors it with Checkmk, Icinga, Prometheus, VictoriaMetrics or
Zabbix, and visualizes the results in Grafana. Start one to learn a tool, or
several to compare them. Docker is the only requirement on the host.

## Quick start

```sh
git clone https://github.com/aljazmc/docker-lab-scripts.git
cd docker-lab-scripts/zabbix-lab   # or any other lab
./project.sh start
./project.sh traffic               # generate a few minutes of visits to populate the graphs
```

Open Grafana at http://localhost:3000 and log in with the lab's name,
`zabbix-lab`, as both the user name and the password. The site's dashboard is
already provisioned.

## Requirements

Bash, and a running [Docker](https://docs.docker.com/engine/install/) with the
[Compose plugin](https://docs.docker.com/compose/install/linux/). The labs are
developed and tested on GNU/Linux.

## Labs

Every lab runs the same site and monitors WordPress, Apache and MariaDB. The labs
differ only in the monitoring system:

| Lab | Monitoring | Address | User / password |
| --- | --- | --- | --- |
| [checkmk-lab](checkmk-lab/) | Checkmk | http://localhost:8081 | `cmkadmin` / `checkmk-lab` |
| [icinga-lab](icinga-lab/) | Icinga, with InfluxDB | http://localhost:8081 | `icinga-lab` / `icinga-lab` |
| [prometheus-lab](prometheus-lab/) | Prometheus and its exporters | http://localhost:9090 | none |
| [victoriametrics-lab](victoriametrics-lab/) | VictoriaMetrics and Prometheus exporters | http://localhost:8428/vmui | none |
| [zabbix-lab](zabbix-lab/) | Zabbix | http://localhost:8081 | `Admin` / `zabbix` |

The remaining services are identical in every lab, where `<lab>` is the name of
the lab's directory:

| Service | Address | User / password |
| --- | --- | --- |
| WordPress | http://localhost | `<lab>` / `<lab>` |
| Grafana | http://localhost:3000 | `<lab>` / `<lab>` |
| phpMyAdmin | http://localhost:8080 | `root` / `<lab>` |

> [!WARNING]
> These passwords are easy to guess. The labs are intended for a local machine,
> not for a server exposed to the internet.

## Usage

Run the commands in the lab's directory.

| Command | Description |
| --- | --- |
| `./project.sh start` | Installs the site, sets up the monitoring and starts all services. |
| `./project.sh traffic` | Generates visits to the site for a few minutes, to populate the graphs. |
| `./project.sh clean` | Removes the lab without asking for confirmation. |

> [!CAUTION]
> `./project.sh clean` also removes **your own files and databases**: everything in
> the lab's directory except `project.sh` and `README.md`, as well as the lab's
> containers, volumes and images. It does not ask for confirmation. Images shared
> with other projects, such as `mariadb`, are removed as well; Docker downloads
> them again when needed.

### Ports

All labs use the same default ports, so run one at a time, or assign the next lab
its own range of four consecutive ports starting at `PORT_BASE`:

```sh
PORT_BASE=9000 ./project.sh start   # WordPress, phpMyAdmin, Grafana and the monitoring on 9000 to 9003
```

`docker-compose.yml` records the ports, so `PORT_BASE` is needed only on the first
start.

## How it works

A lab is a directory containing a `project.sh` and a `README.md`; git ignores
everything else. `start`:

1. writes `docker-compose.yml` and the configuration in `config/`;
2. starts the containers, all from prebuilt images at pinned versions;
3. installs WordPress with a few sample posts;
4. connects the monitoring system to the site, and Grafana to the monitoring system.

`start` never overwrites existing configuration, so it can be edited and applied
by running `start` again. Each lab's `README.md` describes what is monitored and
how.

## Troubleshooting

`start` stops at the first error, so the last message printed is the one to
address. Then run `./project.sh start` again.

| Symptom | Solution |
| --- | --- |
| `unknown command: docker compose` or `'compose' is not a docker command` | Install the [Compose plugin](https://docs.docker.com/compose/install/linux/). The legacy `docker-compose` is not supported. |
| `permission denied while trying to connect to the docker API` | Add your user to the `docker` group and log in again; see [Docker's post-installation guide](https://docs.docker.com/engine/install/linux-postinstall/). |
| `failed to connect to the docker API` | Start Docker, for example with `sudo systemctl start docker`. |
| `port is already allocated` | Stop the process using the port, or choose other ports with `PORT_BASE`; see [Ports](#ports). |
| `PORT_BASE must be a number from 1024 to 65532` | Choose a number in that range. |
| `docker-compose.yml was made with …, not with PORT_BASE=…` | The ports are fixed on the first start. Omit `PORT_BASE` to keep them, or run `clean` and start over. |

## License

The scripts are released under the [MIT License](LICENSE). The software they
download is subject to its own licenses, listed in each lab's `README.md`.
