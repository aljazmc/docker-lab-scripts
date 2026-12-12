# Contributing to docker-lab-scripts

Hello, and thank you for being here! Whether a lab doesn't start or you miss
your favourite monitoring system, your help is welcome.

| You want to… | Do this |
| --- | --- |
| Report a bug | Look through the [issues](https://github.com/aljazmc/docker-lab-scripts/issues) first. If it is new, open one with the command you ran, the whole output, what you expected, and your operating system and Docker version. Name the lab, such as `zabbix-lab`. |
| Suggest an idea | Open an issue before you write the code. Tell us the problem it solves, and we will find the best way together. |
| Add a lab | Open an issue first, then see [Adding a lab](#adding-a-lab). |
| Improve the docs | Send a pull request right away. Typos count too. |

New to pull requests? You are welcome here. Open yours even if you are unsure
about something, and say what it is: we will sort it out together.

## Making a change

1. Fork the repository and create a branch from `main`, named after the change,
   such as `feat/netdata-lab`.
2. Make **one change**. Two fixes are two pull requests.
3. Try it:

   ```sh
   cd zabbix-lab         # the lab you changed
   ./project.sh clean
   ./project.sh start
   ./project.sh start
   ./project.sh traffic
   cd ..
   shellcheck */project.sh
   ```

   Start **from nothing**, as a new user does: `clean` first, then `start`. Then
   run `start` again, as it has to work on existing files too. `clean` deletes
   your own files in the lab, so move them out first.

   No ShellCheck? [Install
   it](https://github.com/koalaman/shellcheck#installing), or paste the script
   into [shellcheck.net](https://www.shellcheck.net/).

4. Commit it as described in [Commits](#commits).
5. Open a pull request against `main`. Say what you changed, why, and how you
   tried it.

## Coding standards

We are easy-going about questions and strict about code. These rules hold for
every change, whoever makes it:

- **ShellCheck reports nothing.** Fix what it finds; don't silence it. If it is
  wrong, disable that one check on that one line, with a comment that says why.
- **Quote every expansion**, `"$file"`, and declare the variables of a function
  `local`.
- **Fail loudly.** Say on stderr what went wrong and what to do about it, and
  exit with 1.
- **Indent with four spaces**, never with tabs.
- **`set -euo pipefail` at the top.** A script stops at the first error, and
  never goes on as if nothing happened.
- **Pin every version**, of images, tools and packages. `latest` is not a
  version.
- **`start` can run twice.** It never overwrites a file that exists.
- **`clean` asks first.** Copy `generated()`, `confirm()` and `clean()` from
  another lab as they are. They delete people's files, so this is no place to be
  creative.
- **Files belong to the user.** On GNU/Linux, containers that write to the
  directory run with the user's own id, never as root.
- **Ports follow `PORT_BASE`**, four in a row: WordPress, phpMyAdmin, Grafana
  and the monitoring.
- **Every lab stands on its own.** It uses no file outside its directory. If you
  change a function that others have a copy of, change every copy.
- **Ready-made images only.** A lab has no `Dockerfile`.
- **The same site in every lab.** Labs are there to be compared, so they monitor
  the same WordPress, Apache and MariaDB, and show them on a Grafana dashboard
  that is there from the start.
- **Comments say why**, not what. The code already says what.
- **The README stays true.** A change that makes it wrong also corrects it, in
  the same pull request.

## Adding a lab

1. Copy the directory of the lab that comes closest, and name it `<name>-lab`.
2. Change its `project.sh` until `./project.sh start` sets up everything from
   nothing, with a working example to look at.
3. Describe it in its `README.md`, in the order of the others: what it is, the
   commands, the addresses and passwords, what `start` does, and the license of
   the software.
4. Add it to the table in the main [README](README.md#labs), and raise the count
   in the badge.

## Commits

Commit messages follow [Conventional
Commits](https://www.conventionalcommits.org/en/v1.0.0/), **without exception**.
The history is our changelog, so it has to read like one. A pull request with
other messages waits until they are rewritten.

```
<type>(<optional scope>): <what the commit does>
```

| Type | For | Example |
| --- | --- | --- |
| `feat` | a new lab or ability | `feat: add zabbix lab environment` |
| `fix` | something that was broken | `fix: wait for the zabbix api before the setup` |
| `docs` | only documentation | `docs: list the passwords of every lab` |
| `refactor` | code that does the same as before | `refactor: write the configuration in one function` |
| `style` | formatting only | `style: indent the compose files with four spaces` |
| `chore` | versions, settings and housekeeping | `chore: update grafana to 13.2.6` |

1. **Pick the type by what changes for the user**, not by the size of the
   change. A new lab is a `feat`, a newer version a `chore`, unless it repairs
   something: then it is a `fix`.
2. **Write an order, in lower case, without a full stop**: `add`, not `added` or
   `adds`.
3. **Be specific.** Someone who reads only this line should know what changed.
4. **Keep it to one line** of at most 72 characters. The reasons go into the
   pull request.
5. **One commit, one change.** If you need an "and", you probably need two
   commits.
6. **Name a scope only if it helps**: the lab, as in `fix(zabbix-lab): …`.
7. **Mark a breaking change** with `!`, as in `feat!:`, and explain in the pull
   request what people have to do.

| Instead of | Write | Because |
| --- | --- | --- |
| `update zabbix` | `chore(zabbix-lab): update zabbix to 8.0.1` | It has a type, and says which version of what. |
| `feat: Added Netdata.` | `feat: add netdata lab environment` | An order, in lower case, without a full stop. |
| `chore: fix graphs, cleanup` | `fix(icinga-lab): show the response times in grafana` | A bug fix is a `fix`. The cleanup is a commit of its own. |

Got one wrong? `git commit --amend` rewords the last commit, and
`git rebase -i main` the earlier ones.

## Before you open the pull request

- [ ] `clean`, `start`, `start` again and `traffic` all work in the labs I changed
- [ ] The dashboard in Grafana shows data
- [ ] `shellcheck */project.sh` reports nothing
- [ ] Every version is pinned
- [ ] The `README.md` of the lab and the main README are still true
- [ ] No generated files are committed
- [ ] Every commit is a Conventional Commit, on one line

Thank you for taking the time. It makes a difference!
