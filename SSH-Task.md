## Adding an SSH task

You can use the API's swagger UI to add an SSH task.

The `fingerprint` field is the target server's fingerprint, you can get your server's finger print by running:
```sh
for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -l -f "$f"; done
```

You also need to know which algorithm is going to be used, if you don't know you can simply use the `bin/console` to get the fingerprint:
```sh
bin/console get-fingerprint username hostname
```

## Securing SSH tasks

SSH Tasks allow you to execute commands using SSH, while this feature comes handy, it is a double edged sword.

In case of a breach or the SSH private key is no longer private this will give access to all your applications' server, a highly recommended approach is to limit the commands the key can execute.

You can do so by adding the `command=` directing in the `authorized_keys` files, something like:

```
command="/home/sysadmin/upgrade.sh" ssh-rsa AAAAB3NzaC1yc2........
```

This will only allow `/home/sysadmin/upgrade.sh` to be executed by Go Deploy