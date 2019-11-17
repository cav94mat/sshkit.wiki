# cav94mat/sshkit-server
The server image, once run, starts an OpenSSH server listening on the default
port (22), accepting only SSHv2 pubkey-authenticated connections, and forbidding
any kind of tunnelling or service/port forwarding. These and other [settings can be
overridden](./server-configuration) via environment variables, configuration files
and mounted volumes:

```yaml
# docker-compose.yml
version: 3.7
services:
  sshd:
    image: cav94mat/sshkit-server:latest
    environment:
      SSHD_ClientAliveInterval: 30
    ports:
      - 22
    restart: unless-stopped
    volumes:
      - ./conf:/conf:ro
      - data:/data      
volumes:
    data:
```

Unless changed by settings, users are automatically created and deleted whenever the
relative homonymous _authorized-keys_ file is added to or removed from `/conf/authorized-keys/`:

```sh
$ cat > ./conf/authorized-keys/user
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCae6vLG2tZUcz...
```