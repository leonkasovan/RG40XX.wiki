Default SSH
```
user: root
password: rocknix
```

Add /storage/bin in PATH
```
mkdir -p /storage/bin
nano ~/.config/profile.d/097-local_bin.sh
export PATH="$PATH:/storage/bin"
```

Stop weston and emulationstation
```
systemctl stop weston.service
systemctl start weston.service
```

Create SDL gamepad mapping gamecontrollerdb.txt
`sdljoymap`

