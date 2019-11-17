The creation and deletion of users can be controlled through the [`SSHKIT_LoginMgr` environment variable](./server-configuration). The value assigned to this variable is the name of the policy that should be used:

| Policy         | Behavior                                                                                                                                                                                                                      |
|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `INOTIFY_KEYS` | (**Default**) Users are created and deleted respectively when a file is added to or removed from the `/conf/authorized-keys` volume, even while the container is running. The user name is derived from the name of the file. |
| `KEYS` | Like `INOTIFY_KEYS`, but the creation and deletion is performed only once when the container is started, no monitoring occurs.
| `NONE` | No user is created or deleted by the image scripts.