# Spawn Jobs — lineman app

The Spawn Internet lineman app (a web app, installable on a phone). Served by GitHub Pages from `main` at
https://spawninternet.github.io/SpawnJobs/ .

It lives in its own repository so its install scope does not overlap Spawn Harvest, which claims the whole
`/VendoMonitor/` path. The office command center (`jobs/office.html`) stays inside Vendo Monitor.

Every call goes through the `spawn-gw-field` gateway; this repository holds no keys and no internal documents.
