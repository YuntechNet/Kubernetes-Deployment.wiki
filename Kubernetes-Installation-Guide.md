# Version
Kubernetes 1.14
# Environment
|       | Version         |
|-------|-----------------|
|Storage| 10GB            |
|Memory | 4GB             |
|OS     | ubuntu 18.04 LTS|
|Docker | 18.09.7         |
# Before Begin
If the hostname requires to change, please follow the following instruction.
* Use hostnamectl to replace your hostname.
```bash
sudo hostnamectl set-hostname k8s-hostname
```
(* Replace `k8s-hostname` with the hostname you want)
* After changing the hostname, open `/etc/cloud/cloud.cfg` and set `preserve_hostname` to `true` .
```bash
preserve_hostname: true
```

