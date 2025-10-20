# Corosync-qnetd
Access to Corosync-qnetd is controlled by the file permissions of its socket (by default `/var/run/corosync-qnetd/corosync-qnetd.sock`). This avoids the real GID issues present in `corosync` itself.

On Fedora/CentOS/RHEL, `corosync-qnetd` typically runs using the `coroqnetd` user and group. This allows `corosync-qnetd-tool` to be run as the `coroqnetd` user:

```
[root@vmfed-n06 ~]# sudo -u coroqnetd corosync-qnetd-tool -s
QNetd address:			*:5403
TLS:				Supported (client certificate required)
Connected clients:		0
Connected clusters:		0
```

To allow access for other users, you must change the default umask used to create the socket file. Edit `/etc/sysconfig/corosync-qnetd` and add the `local_socket_umask` option to `COROSYNC_QNETD_OPTIONS`:

```
[root@vmfed-n06 sysconfig]# cat /etc/sysconfig/corosync-qnetd
# Corosync Qdevice Network daemon init script configuration file

# COROSYNC_QNETD_OPTIONS specifies options passed to corosync-qnetd command
# (default is no options).
# See "man corosync-qnetd" for detailed descriptions of the options.
COROSYNC_QNETD_OPTIONS="-S local_socket_umask=007"

# COROSYNC_QNETD_RUNAS specifies user under which qnetd daemon should be running
# (not set or empty is default and means "user who executes init script")
# Make sure to set correct owner of directories /etc/corosync/qnetd and
# /var/run/corosync-qnetd
# This has no effect if systemd unit is used (you have to change unit file)
COROSYNC_QNETD_RUNAS=""
```

Restart the `corosync-qnetd` service. Any user who is a member of the `coroqnetd` group (either as a primary or secondary group) will now have access.

```
[testuser5@vmfed-n06 ~]$ id
uid=1005(testuser5) gid=988(coroqnetd) groups=988(coroqnetd) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[testuser5@vmfed-n06 ~]$ corosync-qnetd-tool -s
QNetd address:			*:5403
TLS:				Supported (client certificate required)
Connected clients:		0
Connected clusters:		0
```

```
[testuser@vmfed-n06 ~]$ id
uid=1001(testuser) gid=1001(testuser) groups=1001(testuser),988(coroqnetd) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[testuser@vmfed-n06 ~]$ corosync-qnetd-tool -s
QNetd address:			*:5403
TLS:				Supported (client certificate required)
Connected clients:		0
Connected clusters:		0
```

If `corosync-qnetd` runs as a different user (not `coroqnetd`), more configuration is required, similar to `corosync-qdevice`.

# Corosync-qdevice
Like `corosync-qnetd`, access is controlled by socket file permissions (by default `/var/run/corosync-qdevice/corosync-qdevice.sock`). However, because the daemon runs as root, more configuration is needed.

You must set both the `local_socket_umask` and the `local_socket_gid option`s. This example uses the `haclient` group.

First, edit or create `/etc/sysconfig/corosync-qdevice`:

```
[root@vmfed-n06 sysconfig]# cat /etc/sysconfig/corosync-qdevice 
# Corosync Qdevice daemon init script configuration file

# COROSYNC_QDEVICE_OPTIONS specifies options passed to corosync-qdevice command
# (default is no options).
# See "man corosync-qdevice" for detailed descriptions of the options.
COROSYNC_QDEVICE_OPTIONS="-S local_socket_umask=007 -S local_socket_gid=haclient"
```

This makes the socket file accessible to the `haclient` group, but the parent directory is still inaccessible. To change it for systemd-based distributions, edit `corosync-qdevice.service` to change `RuntimeDirectoryMode` to `0771`, or use drop-in functionality.

```
[root@vmfed-n06 ~]# echo -e "[Service]\nRuntimeDirectoryMode=0771\n" | systemctl edit --stdin corosync-qdevice.service
Successfully installed edited file '/etc/systemd/system/corosync-qdevice.service.d/override.conf'.
[root@vmfed-n06 ~]# cat '/etc/systemd/system/corosync-qdevice.service.d/override.conf'
[Service]
RuntimeDirectoryMode=0771
```

On non-systemd distributions, you must modify the init script to change the permissions when `/var/run/corosync-qdevice` is created. For example, in the `init/corosync-qdevice` script from the tarball, change line 131 to `chmod 0770 "/var/run/corosync-qdevice"`.

Restart the `corosync-qdevice` service. Any user belonging to the `haclient` group (primary or secondary) can now use the tool.

```
[testuser3@vmfed-n06 ~]$ id
uid=1003(testuser3) gid=189(haclient) groups=189(haclient) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[testuser3@vmfed-n06 ~]$ corosync-qdevice-tool -s
Qdevice information
-------------------
Model:			Net
...
```

```[testuser4@vmfed-n06 ~]$ id
uid=1004(testuser4) gid=1004(testuser4) groups=1004(testuser4),189(haclient) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[testuser4@vmfed-n06 ~]$ corosync-qdevice-tool -s
Qdevice information
-------------------
Model:			Net
Node ID:		1
...
```
