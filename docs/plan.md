# Plan for the first version of Containers

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `Containers: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Porto first, Docker as fallback. Executables: macos
`/Applications/Porto.app/Contents/Resources/porto`, `/opt/homebrew/bin/porto`,
`/usr/local/bin/porto`, `/usr/local/bin/docker`, `/opt/homebrew/bin/docker`;
linux `/usr/local/bin/porto`, `/usr/bin/porto`, `/usr/bin/docker`,
`/usr/local/bin/docker`; windows
`C:\Program Files\Docker\Docker\resources\bin\docker.exe`.

Porto facts: `porto list` prints one JSON array of
projects with `id`, `name`, `path`, `strategy`, `command`, `port`, `status`
(`running`, `stopped`), `branch`, `dirty`, `httpsUrl`; `porto start|restart|stop
<project>`; `porto logs <project> -n 200 --stream all`; `porto ps` passes
through to Docker (`porto ps --all --format "{{json .}}"`). Docker:
`docker ps --all --format "{{json .}}"` (one object per line: `ID`, `Names`,
`Image`, `State`, `Status`, `Ports`), `docker start|stop|restart <name>`,
`docker logs --tail 200 <name>`, `docker compose ps --format json`,
`docker compose up --detach`, `docker compose down` (in the project or vault
root). More in [the Porto README](https://github.com/porto-containers/porto).

Commands: refresh (sidebar with Porto projects and containers, status item
"Containers: N running"); dynamic per item, at most 15 projects and 15
containers, running first: start <name>, stop <name>, show the logs of
<name>; compose up in this project; compose down in this project; compose
status. Only names matching `^[A-Za-z0-9][A-Za-z0-9_.-]*$` become arguments.
A start that takes over 30 seconds is cut by the host: say so and tell the
user to refresh.
Setting: `engine` (select auto, porto, docker).
Permissions: commands, sidebar, status, process, project-context.
Not yet possible: live logs, terminals and stats, dev-container builds (over
30 seconds), image and volume management.
