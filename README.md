# SCDA Alpha

Splinter Cell: Double Agent, the Alpha build: Experimental x95 with every SCDA plugin built into the game's own exe
(no plugin files: smoother frame times and no anti-virus trouble with `.asi` files), plus:

- **Dedicated servers.** A Server Browser tile with ping and connection quality, six real players per server, chat
  commands (`/startgame`, `/changemap`, `/changemode`, `/bots`, `/lobby`, `/kick`, `/matchsettings`) and a lobby
  Match Settings window that works for every player on a server.
- **Controller X / Y sensitivity.** Your Profile > Controls > Sensitivity: separate rows for turning and looking up / down.
- **Proximity chat speaker list.** The names of the players you hear, with a speaker symbol, your own name while you talk.
- **The x96 fixes.** Merc headshot sound, lobby frame cap, box minimaps on the eight 3v3 maps, the mode in the lobby title.
- Kinshasa and Secret Base without black doorways at distance; Club House (beta) and Warehouse (beta) removed.

## Install

Use the SCDA Launcher (3.35 or newer): choose **SCDA Alpha** under VERSION and press PLAY. The launcher downloads the
game (about 1.7 GB, 4.4 GB on disk) into a folder of its own; your Community Edition install is not touched.

## Run a dedicated server

Copy the Alpha folder for the server, add the `[Server]` section from `Server\ExeFeatures.server.ini` to that copy's
`System\ExeFeatures.ini`, then double-click `Server\Start Server.cmd` (stop it with `Server\Stop Server.cmd`).
The server records its matches and uploads the recordings like the launcher does (`[Server] UploadRecordings=0`
switches that off).

## Files

`alpha-game.json` on this branch names the current image; each release `alpha-<version>` carries the image
(`scda-alpha-<version>.zip`) and its file list (`scda-alpha-<version>.files.json`).
