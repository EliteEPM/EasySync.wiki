## Restart python script if it fails
We need a way to restart the integration script if it fails and also a way to make the script start when the server starts. To achieve this we will register our Python script as a background service with [systemd](https://www.linux.com/training-tutorials/understanding-and-using-systemd/).

In this example we are using the included `run.py` in an Ubuntu VPS

### `systemd`
First make sure `systemd` is installed. The response should be something like this
```bash
$ systemd --version
systemd 245 (245.4-4ubuntu3.22)
+PAM +AUDIT +SELINUX +IMA +APPARMOR +SMACK +SYSVINIT +UTMP +LIBCRYPTSETUP +GCRYPT +GNUTLS +ACL +XZ +LZ4 +SECCOMP +BLKID +ELFUTILS +KMOD +IDN2 -IDN +PCRE2 default-hierarchy=hybrid
```

Next we will create the service file so that the OS can run it. We are using nano the included text editor
```bash
$ sudo nano /etc/systemd/system/anaplan.service
```

Paste in the below text and then hit ctrl+x and then enter to save. Change the path to your instance of `run.py`
```
[Unit]
Description=My test service
After=multi-user.target[Service]
Type=simple
Restart=always
ExecStart=/usr/bin/python3 /home/<folder_name>/run.py
[Install]
WantedBy=multi-user.target
```

### Start the service
Run the following in the terminal

```bash
$ sudo systemctl daemon-reload
$ sudo systemctl enable anaplan.service
$ sudo systemctl start anaplan.service
```

Now let us make sure the service is up and running
```bash
$ systemctl status anaplan.service
```
Should result in an output like this
![image](https://github.com/EliteEPM/EasySync/assets/146175575/caa7a4b2-1acf-424b-9a16-35d86cd1c36c)

### `systemd` error logs
If the service fails and does not restart or you see other issues with the service, use the `journalctl` command to investigate. This command will pipe out the error logs from the Python script as well

```bash
journalctl -u anaplan.service
# to restrict the time period of the log
journalctl -u anaplan.service --since 2023-10-01
# to dump to a file
journalctl -u anaplan.service --since 2023-10-01 > error_log.txt
```

### Alternatives
`tmux` and `runit` are good alternatives for Linux
