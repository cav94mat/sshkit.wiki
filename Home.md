The **SSHKit** project is a collection of Docker images aiming to simplify the 
deployment of a enterprise-grade secured OpenSSH infrastructures. Every
image is rebuilt automatically overnight to ensure the latest security fixes
from the Alpine stable repository are always installed.

It comes with:
* A [server image](./server-image), meant to deploy secure and configurable SSHv2 pubkey-authenticated OpenSSH servers, with no tunnelling or port-forwarding allowed by default.