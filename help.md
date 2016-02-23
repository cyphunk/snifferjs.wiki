## User permissions

See 

### Linux

It's a gui app but because setcap on Linux appears to destroy the electron.js enviornment (https://github.com/atom/electron/issues/4583) you will need to run as root. Unzip and then execute:

### OSX

You can change the permissions on the network device and then run the app (double click) as your own user.

```
sudo chgrp admin /dev/bpf*
sudo chmod g+rw /dev/bpf*
```

To make this permanent across system reboot run the following commands to create startup items in ``/Library/StartupItems/``:

```
sudo su

mkdir /Library/StartupItems/ChmodBPF

cat <<EOF > /Library/StartupItems/ChmodBPF/ChmodBPF
#! /bin/sh
. /etc/rc.common
StartService () {
chgrp staff /dev/bpf*
chmod g+rw /dev/bpf*
}
StopService () { return 0; }
RestartService () { StartService; }
RunService "$1"
EOF

cat <<EOF > /Library/StartupItems/ChmodBPF/ChmodBPF.sh
#!/bin/bash
syslog -s -l notice "ChmodBPF: Setting permissions for /dev/bpf*"
/usr/bin/chgrp staff /dev/bpf*
/bin/chmod g+rw /dev/bpf*
EOF

cat <<EOF > /Library/StartupItems/ChmodBPF/StartupParameters.plist
{
	Description     = "Change BPF permissions";
	Provides        = ("ChmodBPF");
}
EOF
```

