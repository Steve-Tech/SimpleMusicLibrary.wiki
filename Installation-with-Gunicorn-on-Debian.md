Here's how to install SimpleMusicLibrary, I will be assuming nothing is installed other than `apt`, `sudo` is not needed if running as root.

This is the Debian Guide, meaning it will work for Debian based distros such as Ubuntu.

1. Update Packages:
    
    ```sh
    sudo apt update
    sudo apt upgrade
    ```
2. Install Required Packages:
    
    ```sh
    sudo apt install python3 python3-pip git nano
    ```
    Python 3.9 seems to be installed on Debian 11 which is the required version, run `python3 --version` to check on the installed version.
    If Python 3.8 or lower was installed you may have to run `sudo apt install python3.9` or install python some other way.

3. Download Repo & Install Required Libraries:
    
    ```sh
    git clone --single-branch https://github.com/Steve-Tech/SimpleMusicLibrary.git
    cd SimpleMusicLibrary/
	pip install -r requirements.txt
    ```
    Git will be used for easy updating of the repo, run `git pull` to update.

3. Configure Settings

    ```sh
    nano settings.json
    ```
    - `database`: An SQLAlchemy database URI
    - `secret_key`: Something secure, long and random for flask sessions
    - `library`: Your library location
      - `\\` for Windows, `/` for everything else
    - `users`: An array of users to create
      - Default password is username with capital first letter + exclamation mark
        - eg. `admin` -> `Admin!`
    - `watchdog`: Watch and scan new files in library
    - `delete_allowed`: Is watchdog allowed to remove deleted files from database
    - `ignore_prefix`: Ignore new files starting with anything in array
    ```json
    {
      "database": "sqlite:///database.db",
      "secret_key": "replace with something random",
      "library": "/mnt/Music",
      "users": ["admin", "family", "guest"],
      "watchdog": true,
      "delete_allowed": true,
      "ignore_prefix": ["0tmp", "1tmp"]
    }
    ```
    The folder structure of your library should be `$genre$/$artist$/$album$/`, the folder names are only used if TinyTag could not read the metadata for each song.

4. Setup SimpleMusicLibrary
    ```sh
	python3 setup.py
	```
    - `Download Bootswatch Themes? [y/N]: y` - Download themes from bootswatch
    - `Drop All Tables? [y/N]: n` - Reset all data, only needed for reinstall
    - `Drop All Music Tables? [y/N]: n` - Reset all data except userdata, only needed for reinstall
    - `Create Users? [y/N]: y` - Create users from settings, does no harm if users exist
    - `Search Library for Songs? [y/N]: y` - Delete deleted songs and add new songs to the database

5. Test SimpleMusicLibrary
    ```sh
    gunicorn app:app -b 0.0.0.0:8000 --threads 4
    ```
	Navigate to [server ip]:8000 to see if the app has started correctly, if it doesn't load check for any errors from gunicorn
	
6. Add a systemd Service
    ```sh
	pwd # <- use this for 'WorkingDirectory'
    sudo nano /etc/systemd/system/simplemusiclibrary.service
    ```
    Paste in the following:
    ```
    [Unit]
    Description=SimpleMusicLibrary - A Simple Bootstrap Music Library
    Documentation=https://github.com/Steve-Tech/SimpleMusicLibrary
    After=network.target
    Wants=network-online.target
    
    [Service]
    Restart=always
    Type=simple
    ExecStart=gunicorn app:app -b 0.0.0.0:8000 --threads 4
    WorkingDirectory=[run pwd to get this]
    
    [Install]
    WantedBy=multi-user.target
	```
	Run the following to enable SimpleMusicLibrary to run on startup
	```sh
	sudo systemctl daemon-reload
	sudo systemctl enable --now simplemusiclibrary
	```

You should be good to go!