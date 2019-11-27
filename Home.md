# Common problems
## Some games are missing
- check if plugin reports those games to Galaxy
    - game name and id should be send in `owned_games` list
- if there is such game, most probably it is spammed in galaxyDb, so Galaxy ignores it
    - report an issue within Galaxy by clicking cogwheel menu -> Report issue
    - write the game title and id (seen in plugin logs)
    - fix is usually shipped up to few weeks
- if there is no such game, please create an issue in this repository

# How to attach integration log files?
In most cases it is enough to attach one, the newest** log file:

**Windows:**

    %programdata%\GOG.com\Galaxy\logs\plugin-<plugin_name>-<guid>.log.txt
most commonly in `C:\\ProgramData\GOG.com\Galaxy\logs\`

**macOS:**
 
    /Users/Shared/GOG.com/Galaxy/Logs/plugin-<plugin_name>-<guid>.log.txt

### Make sure you do all reproduction steps just before attaching log file:

- if "install button" doesn't work, click it
- if it crashes, just attach logs after a crash
- if there are problems with achievements or imported games, restart Galaxy, and wait a few minutes


\** Logs are rolled. That means your newest plugin actions are written into `plugin-<plugin_name>-<guid>.log.txt`. When its size is about 5Mb, it's renamed to `plugin-<plugin_name>-<guid>.log.1`, previous `plugin-<plugin_name>-<guid>.log.1` renamed to `plugin-<plugin_name>-<guid>.log.2` ect.
