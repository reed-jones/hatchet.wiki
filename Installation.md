`npm install global` and `yarn global add` are coming soon. At this point, the easiest way to get Hatchet up and running as a service on linux is Systemd. Docker is also in the works, but as of now is not yet ready.

The latest release can be found here: [Releases](https://github.com/reed-jones/hatchet/releases)

# Running from release
Compiled release 'binaries' are available from the [Releases](https://github.com/reed-jones/hatchet/releases) page. These have no dependencies, so you don't need to worry about running the wrong version of node or what have you. Theres no real 'install' step as it can run immediately after downloading, however I have documented my procedures setting it up on my server.

```bash
# start in home directory
cd ~

# find the proper release and copy the link
wget https://github.com/reed-jones/hatchet/releases/download/v1.0.0-alpha/hatchet-linux

# move executable & rename
sudo mv hatchet-linux /usr/local/bin/hatchet

# mark as executable
sudo chmod +x /usr/local/bin/hatchet

# verify its working
hatchet --version
> 1.0.0-alpha

```

# Running from source
Alternatively if you don't want to run the 'official' release and would prefer you can run from source directly. Running from source is easy, and you don't need to download the pre-compiled release version which contains its own version of node.js, however then you _could_ run into more problems such as wrong node.js version. (Although I don't anticipate such difficulties). This means you will have more files that will need to be put somewhere, but it also offers the opportunity to change the behaviour, and customize Hatchet to your liking (Pull Requests always welcome!)
```bash
# we will save hatchet into our /opt folder at /opt/hatchet
cd /opt

# clone the repo here
sudo git clone git@github.com:reed-jones/hatchet.git

# try to run!
node /opt/hatchet/hatchet.js --version
1.0.0-alpha
```

# Configuration
By default Hatchet will look for the configuration file found in your home folder called `.hatchetrc.js`. A well documented [example configuration file](https://github.com/reed-jones/hatchet/blob/master/.hatchetrc.example.js) is provided with most of the available options in use. If you would like to change the configuration file path, call Hatchet using the `--config` flag `hatchet --config /path/to/config`. Probably the most minimal config will print all updates, and will simply output it to the console. Not very handy, aside for debugging purposes.
```js
// .hatchetrc.js
module.exports = {
  CONSOLE: true,
  logs: [{
    file: '/var/log/example.log'
  }]
}
```

or if you are rotating logs and would prefer to point Hatchet at your log directory instead:
```js
// .hatchetrc.js
module.exports = {
  CONSOLE: true,
  logs: [{
    dir: '/var/log/myApp/'
  }]
}
```
this will always monitor the newest file in the directory (by creation date). Since logs is an array, feel free to add as many files/directories as you would like:
```js
// .hatchetrc.js
module.exports = {
  CONSOLE: true,
  logs: [{
    file: '/var/log/example.log'
  },{
    dir: '/var/log/myApp/'
  }]
}
```

# Running as a process
## systemd
Probably the easiest way to get up and running on many linux environments is to set it up with systemd. To do so you will need to make a new systemd service file. An example is provided below. Take care to replace `YOUR_USER` with the user account you wish to run Hatchet. ExecStart is using the path used in [Running From Release](#running-from-release). If you installed via another method you will need to update accordingly.

Create the file `/usr/lib/systemd/system/hatchet.service` with the following contents:

```ini
[Unit]
Description=Hatchet - Cutting down your logs
Documentation=https://github.com/reed-jones/hatchet
After=network.service

[Service]
Type=simple
User=YOUR_USER
ExecStart=/usr/local/bin/hatchet
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then reload systemd and enable Hatchet

```
sudo systemctl daemon-reload
sudo systemctl start hatchet
sudo systemctl enable hatchet

# check everything worked
sudo systemctl status hatchet
```

## Supervisord
Untested, however it should be simple to run Hatchet using Supervisord if you prefer. A sample script is supplied below, adjust as needed
```ini
[program:hatchet-worker]
process_name=%(program_name)s_%(process_num)02d
command=/usr/local/bin/hatchet
autostart=true
autorestart=true
user=YOUR_USER
numprocs=1
redirect_stderr=true
stdout_logfile=/var/logs/hatchet/hatchet.log
```