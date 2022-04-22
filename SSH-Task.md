SSH Tasks allow you to execute commands using SSH, while this feature comes handy, it comes with a security risk.

In case of a breach of Go Deploy or the SSH private key is no longer private this will give access to all your applications' server, a highly recommended approach is to limit the commands this key can execute.

You can do so by adding the `command=` directing in the `authorized_keys` files, something like:

```
command="/home/sysadmin/upgrade.sh" ssh-rsa AAAAB3NzaC1yc2........
```

This will only allow `/home/sysadmin/upgrade.sh` to be executed when SSHing into the server