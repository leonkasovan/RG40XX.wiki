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

Stop weston (and emulationstation)
```
systemctl stop weston.service
systemctl start weston.service
```
Change weston setting not to watch emulationstation:   
`nano ~/.config/weston.ini`
```
[autolaunch]
path=/usr/bin/start_es.sh
watch=true

[autolaunch]
path=/usr/bin/start_es.sh
watch=false
```
Now we can stop emulationstation
```
systemctl restart weston.service
killall emulationstation
```

Create SDL gamepad mapping gamecontrollerdb.txt
`sdljoymap`

