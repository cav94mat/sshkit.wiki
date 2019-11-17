The server image loads its configuration from:
1. [**`SSHKIT_`** prefixed environment variables](#1-sshkit_-variables), which affect the behaviour of the server initialization code,
   as well as automatic users management, and other SSHKit-provided services,
2. [**`SSHD_`** prefixed environment variables](#2-sshd_-variables), which control the generation of the `/etc/ssh/sshd_config` file, along with
3. [the **/conf/sshd/** volume/directory](#3-confsshd-volume-or-directory), whose files are appended to the end of the `/etc/ssh/sshd_config` file in alphabetical order,
4. [the **/conf/authorized-keys**](#4-confauthorized-keys-volume-or-directory) volume/directory, which contains the authorized-keys file for every user that is
allowed to login,
5. [the **/conf** volume/directory](#5-conf-volume-or-directory), which contains additional files such as the `banner` to be displayed to the users before their authentication.

## 1. SSHKit_ variables
The scripts in the image can be configured through the following environment variables:

| Variable                    | Default value                           |                                                                                                                                                                                                            |
|-----------------------------|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **SSHKIT_LoginMgr**         | `INOTIFY_KEYS`                          | The method to be used to create users. Refer to the [Users management](./server-users-management) section for information.                                                                                                            |
| **SSHKIT_LoginMgr_CmdAdd**  | `/usr/sbin/adduser -D "$USER"`            | The command used to add users automatically.                                                                                                                                                               |
| **SSHKIT_LoginMgr_CmdDel**  | `/usr/sbin/deluser --remove-home "$USER"` | The command used to remove users automatically.                                                                                                                                                            |
| **SSHKIT_UserSuppliedKeys** | (_empty_)                               | A path relative to the user home directory to load authorized keys from, if the image-provided _AuthorizedKeysCommand_ is in use. Empty to discard user-provided authorized-keys files (default behavior). |

## 2. SSHD_ variables
The `/etc/ssh/sshd_config` file is generated from environment variables starting with `SSHD_` and named after the 
configuration option they intend to override. The image overrides OpenSSH default values for the following options:

| Variable                                 | Default value                                                                                                               |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **SSHD_AllowStreamLocalForwarding**      | `no`                                                                                                                        |
| **SSHD_AllowTcpForwarding**              | `no`                                                                                                                        |
| **SSHD_AuthorizedKeysCommand**           | `/bin/sshkit-authorized-keys`                                                                                               |
| **SSHD_AuthorizedKeysFile**              | `/conf/authorized-keys/%u`                                                                                                  |
| **SSHD_Banner**                          | `/conf/banner`                                                                                                              |
| **SSHD_ChallengeResponseAuthentication** | `no`                                                                                                                        |
| **SSHD_Ciphers**                         | `aes128-ctr,aes192-ctr,aes256-ctr`                                                                                          |
| **SSHD_GatewayPorts**                    | `no`                                                                                                                        |
| **SSHD_HostKeyAlgorithms**               | `ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,ssh-rsa,ssh-dss`                                               |
| **SSHD_KbdInteractiveAuthentication**    | `no`                                                                                                                        |
| **SSHD_KexAlgorithms**                   | `ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group14-sha1,diffie-hellman-group-exchange-sha256` |
| **SSHD_LogLevel**                        | `VERBOSE`                                                                                                                   |
| **SSHD_MACs**                            | `hmac-sha2-256,hmac-sha2-512`                                                                                               |
| **SSHD_PasswordAuthentication**          | `no`                                                                                                                        |
| **SSHD_PermitTunnel**                    | `no`                                                                                                                        |
| **SSHD_Protocol**                        | `2`                                                                                                                         |
| **SSHD_PubkeyAcceptedKeyTypes**          | (Same as *SSHD_HostKeyAlgorithms*)                                                                                          |
| **SSHD_RSAAuthentication**               | `no`                                                                                                                        |
| **SSHD_Subsystem**                       | `sftp /usr/lib/ssh/sftp-server`                                                                                             |

## 3. `/conf/sshd/` volume or directory
Files in `/conf/sshd/*` are first sorted alphabetically, and then their content is appended to the end of the `/etc/ssh/sshd_config` generated file. This is useful for defining options that can't be set via environment variables, such as `Match` groups.

## 4. `/conf/authorized-keys` volume or directory
Files in this directory should be named after the user they intend to provide public keys for, without any other extension, suffix or prefix.

Unless specified otherwise in configuration, the script in the image will [automatically create or delete users](./server-users-management) as soon as a file is added to or removed from this directory.

## 5. `/conf` volume or directory
Additional configuration files are loaded from this directory, such as:

* **/conf/banner**: The message presented to users before they authenticate.