# docker-lab-scripts

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Labs](https://img.shields.io/badge/labs-5-0a7bbb)](#labs)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](CONTRIBUTING.md#commits)

**Monitoring labs in Docker, one command each.** Every lab runs a WordPress site,
watches it with Checkmk, Icinga, Prometheus, VictoriaMetrics or Zabbix, and shows
it in Grafana. Start one to learn it, or a few to compare them. Your system needs
nothing but Docker.

## Quick start

```sh
git clone https://github.com/aljazmc/docker-lab-scripts.git
cd docker-lab-scripts/zabbix-lab   # or any other lab
./project.sh start
./project.sh traffic               # a few minutes of visits, to have something to see
```

Open Grafana on http://localhost:3000 and log in with the name of the lab,
`zabbix-lab`, as both the user and the password. The dashboard of the site is
already there.

## Requirements

Bash and [Docker](https://docs.docker.com/engine/install/) with the
[Compose plugin](https://docs.docker.com/compose/install/linux/), running. The labs
are developed on GNU/Linux.

## Labs

Every lab has the same site and monitors WordPress, Apache and MariaDB. They differ
in what does the monitoring:

| Lab | Monitoring | Its address | User / password |
| --- | --- | --- | --- |
| [checkmk-lab](checkmk-lab/) | Checkmk | http://localhost:8081 | `cmkadmin` / `checkmk-lab` |
| [icinga-lab](icinga-lab/) | Icinga, with InfluxDB | http://localhost:8081 | `icinga-lab` / `icinga-lab` |
| [prometheus-lab](prometheus-lab/) | Prometheus and its exporters | http://localhost:9090 | none |
| [victoriametrics-lab](victoriametrics-lab/) | VictoriaMetrics and Prometheus exporters | http://localhost:8428/vmui | none |
| [zabbix-lab](zabbix-lab/) | Zabbix | http://localhost:8081 | `Admin` / `zabbix` |

The other services are the same everywhere. `<lab>` is the name of the directory:

| Service | Address | User / password |
| --- | --- | --- |
| WordPress | http://localhost | `<lab>` / `<lab>` |
| Grafana | http://localhost:3000 | `<lab>` / `<lab>` |
| phpMyAdmin | http://localhost:8080 | `root` / `<lab>` |

> [!WARNING]
> These passwords are easy to guess. The labs are for your own computer, not for a
> server on the internet.

## Usage

Run the commands in the directory of the lab.

| Command | What it does |
| --- | --- |
| `./project.sh start` | installs the site, sets up the monitoring and runs everything |
| `./project.sh traffic` | visits the site for a few minutes, to fill the graphs |
| `./project.sh clean` | removes the lab, after asking |

> [!CAUTION]
> `./project.sh clean` removes **your own files and databases too**: everything in
> the directory of the lab except `project.sh` and `README.md`,
> and its containers, volumes and images. It lists the files and asks first, unless
> you add `--force`. Images that other projects share, such as `mariadb`, go as
> well; Docker downloads them again when needed.

### Ports

They all share these ports, so run one at a time, or give the next one ports of
its own, four in a row from `PORT_BASE` on:

```sh
PORT_BASE=9000 ./project.sh start   # WordPress, phpMyAdmin, Grafana and the monitoring on 9000 to 9003
```

`docker-compose.yml` remembers the ports, so you need `PORT_BASE` only the first
time.

## How it works

A lab is a directory with a `project.sh` and a `README.md`. Git ignores the rest.
`start`:

1. writes `docker-compose.yml` and the configuration in `config/`
2. starts the containers, all from ready-made images of pinned versions
3. installs WordPress with a few sample posts
4. connects the monitoring to the site, and Grafana to the monitoring

It never overwrites the configuration, so change it and run `start` again. The
`README.md` of each lab tells what is monitored and how.

## Troubleshooting

`start` stops at the first error, so the last message is the one to solve. Then
run `./project.sh start` again.

| What you see | What to do |
| --- | --- |
| `Compose plugin is not installed` or `unknown command: docker compose` | Install the [Compose plugin](https://docs.docker.com/compose/install/linux/). The old `docker-compose` is not enough. |
| `permission denied while trying to connect to the docker API` | Add yourself to the `docker` group and log in again, see [Docker's guide](https://docs.docker.com/engine/install/linux-postinstall/). |
| `failed to connect to the docker API` | Start Docker, such as with `sudo systemctl start docker`. |
| `port is already allocated` | Stop what uses the port, or choose others with `PORT_BASE`, see [Ports](#ports). |
| `PORT_BASE must be a number from 1024 to 65532` | Choose a number in that range. |
| `docker-compose.yml was made with …, not with PORT_BASE=…` | The ports are set on the first start. Leave `PORT_BASE` out to keep them, or `clean` and start over. |
| `Nothing removed: run ./project.sh clean --force` | Without a terminal, `clean` can't ask you. `--force` removes everything without asking. |

## License

The scripts are under the [MIT License](LICENSE). The software they download has
licenses of its own, listed in the `README.md` of each lab.
