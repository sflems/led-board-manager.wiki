## Description
Designed as a solution to manage the NHL LED Scoreboard project by [Joel Joannisse](https://github.com/riffnshred), as well as custom board integration. 

The app uses a Django webserver to manage profiles in a simple SQLite database. Users can access the web interface which can be hosted on their local machine or network. If a schema is found in a board's config directory, Django generates an easy to use form to create a `config.json` file. It saves a new `config.json` in the appropriate `config` directory and restarts your board process to implement any changes on the fly! 

JSON can also be edited manually in the `/admin` interface. The admin app also has the ability to backup configurations to file from the dashboard and set various scoreboard flags on the fly.

Boards and their paths/settings may also be added or configured in the admin panel.

## Features
- GUI / Today's NHL Games Dashboard
  - Swap between various board projects ie. NHL, NFL, MLB, etc.
  - Easily Toggle your scoreboard On and Off
  - Profile Status & Resource Monitor
- Profiles Dashboard
  - Manage Configurations on the Fly
  - Create Configurations with a Simple Form (schema dependant)
  - Configuration/Profile Backup
- Supervisor Integration
  - Activating A Profile Updates the Board in Real Time
  - Scoreboard Status Monitor
- Pi Commands
  - Scoreboard On/Off Toggle
  - Stop Server
  - Reboot
  - Shutdown
- Admin Dashboard
  - Boards Management (NHL / NFL / MLB / etc.)
  - Profiles Management
  - User Management
  - Scoreboard Flags (ie. `--led-brightness`, `--led-gpio-mapping`, `--update-check`, etc.)
  - WebGUI Defaults (ie. Default paths, Supervisor `[program:names]`)
- REST API (W.I.P.)
  - Interact with the board management backend API routes. (via http://`YOUR_IP`:9002/api)

## Usage
__Be sure to back up any previous configurations before use!!!__
### To start the webserver:

To start the server manually, and from the `led-board-manager` directory, enter:
```
source env/bin/activate && gunicorn Capstone.wsgi -b 0:9002
```

### To start the webserver with a script:
Simply run `./scripts/autorun.sh` from the same location.

This command, and the default configuration, start the server on `0.0.0.0` and port `9002` making it available to any connected devices on your local network. Alternatively, you can run the server on a different port, e.g. `0:8000`, `0:PORT`, or available to _just_ the `localhost` machine by running:
```
source env/bin/activate
gunicorn Capstone.wsgi -b 127.0.0.1:9002
```

__Note__: *This server should not be served over a public connection or used in a production environment. If you wish to view the scoreboard WebGUI remotely, you can do so securely by accessing your local network using a VPN service.*

### To access the server:
Access the dashboard at `YOUR_IP:PORT` in the browser.

###### Default Login (Change me in the admin panel!)

Username: `admin`

Password: `scoreboard`


#### Remote Viewing from External Networks

Viewing the board manager from an external network is possible. For more information, [see the following wiki article.](https://github.com/sflems/led-board-manager/wiki/Remotely-Viewing-Your-Board-Manager-via-SSH-Tunnel)

_____________

### To stop the server:
In a terminal shell with the server running, `Ctrl` + `C` will terminate the process. Then, `deactivate` at any time to stop the `venv`.

###### If the server is running in the background:
`pkill -f Capstone.wsgi`

...Or to find the process IDs, enter `ps aux | grep gunicorn`

Example response:
```
    user@raspi:~ $ ps aux | grep gunicorn
--> user      6300 26.6  0.8  38236 33364 pts/0    S+   00:22   0:01 gunicorn Capstone.wsgi -b 0:9002
    user      6319  0.0  0.0   3160  1536 pts/1    S+   00:22   0:00 grep --color=auto gunicorn
    user@raspi:~ $ 
```
This is the second number in the table following the username (Use caution if you have more than one python/Django server running!). Change the `PID` in the following command to that number to kill the server:

`kill -9 PID`

_Better yet_... simply stop the server from supervisor, or the dashboard  :).

_____________

### Default Admin Login

`YOUR_IP:9002/admin`

Username: `admin`

Password: `scoreboard`

__Please change this password!__ You can do this by visiting `YOUR IP:PORT/admin` and clicking the change password button. Email currently isn't configured.

_____________

## Info 
- The supervisor configuration is updated when saving flag settings or BoardType settings in the admin panel.
- When a profile is activated, the appropriate `config.json` contents are replaced with an updated configuration. You can do this on the profiles page. Your previous config.json is still "active" until you activate one here.
- When a profile is backed up, a file is created in the same folder as `profile_name.config.json`. It's path and name are displayed as a message in the browser. 
- Deleted profiles do not delete the `config.json` files; it only removes them from the Django Sqlite database. 
- The `supervisor-daemon.conf` used by the `led-board-manager` app prefixes any configured BoardTypes with `boards:`.
  - These programs are grouped in supervisor with the `boards:` prefix.
  - `sudo supervisorctl restart scoreboard` would become `sudo supervisorctl restart boards:scoreboard`.
- The GUI Defaults (ie Scoreboard path, Supervisor Program Name, etc.) can be changed in the admin panel. Alternatively, they can be modified manually in the `Capstone/settings.py` file under the `CONSTANCE_CONFIG` variable.
  - Scoreboard Flags (ie. `--led-brightness`, `--led-gpio-mapping`, `--update-check`, etc.) can be changed here too.