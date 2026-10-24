# Data

Everything is stored as JSON in the data folder — by default `~/.config/Hermes` (Linux),
`%APPDATA%\Hermes` (Windows) or `~/Library/Application Support/Hermes` (macOS). The data folder can be changed in
Settings; `HERMES_CONFIG_DIR` overrides the config folder (useful for portable setups and tests).

```
settings.json              app settings
collections/{id}.json      one file per collection
environments/{id}.json     one file per environment
globals.json               global variables
history/yyyy-MM-dd.json    request history, one file per day
responses/{requestId}.json last responses of a saved request
session.json               open tabs, drafts, active environment
```
