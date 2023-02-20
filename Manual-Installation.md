#### From the `/home/pi` directory:
###### (or the same location as your `nhl-led-scoreboard` directory)

```bash
git clone --recursive https://github.com/sflems/led-board-manager.git
cd led-board-manager
touch .secret.txt
chmod g+w .secret.txt
```

##### Install `supervisor` (as root): 

```bash
echo "files = $HOME/led-board-manager/supervisor-daemon.conf" >> scoreboard/static/supervisor/supervisord.conf
sudo mkdir /etc/supervisor && sudo cp ~/led-board-manager/scoreboard/static/supervisor/supervisord.conf /etc/supervisor/supervisord.conf
sudo chmod 644 /etc/supervisor/supervisord.conf

sudo cp ~/led-board-manager/scoreboard/static/supervisor/supervisord.service /etc/systemd/system/supervisord.service
sudo chmod 644 /etc/systemd/system/supervisord.service

sudo python3 -m pip install supervisor

sudo systemctl unmask supervisord
sudo systemctl enable --now supervisord

mv sample.supervisor-daemon.conf supervisor-daemon.conf
```

If you have the [MLB Board](https://github.com/MLB-LED-Scoreboard/mlb-led-scoreboard) installed (in default location):

```bash
cp ~/led-board-manager/scoreboard/static/schema/mlb.config.schema.json ~/mlb-led-scoreboard/config.schema.json
```
If you have the [NFL Board](https://github.com/mikemountain/nfl-led-scoreboard) installed (in default location):

```bash
cp ~/led-board-manager/scoreboard/static/schema/nfl.config.schema.json ~/nfl-led-scoreboard/config.schema.json
```

Follow either command with:

```bash
sudo supervisorctl reread && sudo supervisorctl reload
```

###### Sample configurations can be found in the [`nhl-led-scoreboard-img`](https://github.com/falkyre/nhl-led-scoreboard-img/tree/master/stage2/06-supervisor/files) project, by [@falkyre](https://github.com/falkyre).

##### Install `python3-venv` and create the Web Gui environment: 

```bash
sudo apt install python3-venv python3-dev
python3 -m venv env
source env/bin/activate
```

Your shell should have the `(env)` prepended if active:

```bash
(env) pi@raspberrypi:~/led-board-manager $ 
```

_To exit the `(env)` at any time __after__ installing and running the `test` step, enter the command `deactivate` in the terminal._

##### Install the app requirements and dependencies from the included requirements.txt file:

```bash

pip3 install --upgrade pip
pip3 install --upgrade setuptools
pip3 install -r requirements.txt
```

##### Once complete, we'll make, migrate and fill our sqlite3 database with the supplied teams data in the fixtures folder:

 ```bash
 python3 manage.py makemigrations
 python3 manage.py migrate
 python3 manage.py loaddata teams.json
 python3 manage.py collectstatic
 python3 manage.py test
 ```

See also: [Auto-Starting the Server](https://github.com/sflems/led-board-manager/wiki/Auto-Starting-the-server-@-Boot)