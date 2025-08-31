# 🐧 Production Cheatsheet: Linux + Docker + Kubernetes

A compact, table-based reference for the most essential commands in production environments.  
 

## 📂 File & Directory
| Command                | Description                     |
|-------------------------|---------------------------------|
| `ls`                   | List files and directories      |
| `pwd`                  | Show current directory          |
| `cd /path`             | Change directory                |
| `mkdir dir`            | Create directory                |
| `touch file.txt`       | Create empty file               |
| `cp src dest`          | Copy file or directory          |
| `mv old new`           | Move or rename file             |
| `rm file.txt`          | Remove file                     |


## 👤 User & Permissions
| Command                | Description                     |
|-------------------------|---------------------------------|
| `whoami`               | Show current user              |
| `adduser user`         | Add new user                   |
| `passwd user`          | Set/change password            |
| `su - user`            | Switch user                    |
| `chmod 755 file`       | Change file permissions        |
| `chown user:group file`| Change file ownership          |


## ⚙️ Processes
| Command                | Description                     |
|-------------------------|---------------------------------|
| `ps aux`               | List running processes         |
| `top` / `htop`         | Monitor processes              |
| `kill -9 PID`          | Kill process by ID             |


## 🌐 Networking
| Command                | Description                     |
|-------------------------|---------------------------------|
| `ip a`                 | Show IP addresses              |
| `ping google.com`      | Test connectivity              |
| `ss -tulnp`            | Show open ports                |
| `curl http://site`     | Test API request               |
| `wget URL`             | Download file                  |


## 📦 Package & Services
| Command                          | Description             |
|----------------------------------|-------------------------|
| `apt update && apt upgrade`      | Update system packages |
| `apt install pkg`                | Install package        |
| `systemctl status nginx`         | Check service status   |
| `systemctl restart nginx`        | Restart service        |


## 📊 Logs & Monitoring
| Command                | Description                     |
|-------------------------|---------------------------------|
| `tail -f /var/log/syslog` | Follow system logs           |
| `dmesg`                | Show kernel messages           |


## 🔐 SSH & Security
| Command                | Description                     |
|-------------------------|---------------------------------|
| `ssh user@host`        | Login to remote server          |
| `scp file user@host:/path/` | Copy file to server        |
| `chmod 600 key.pem`    | Secure private key              |


## 💾 Disk & System Info
| Command                | Description                     |
|-------------------------|---------------------------------|
| `df -h`                | Show disk usage                |
| `du -sh folder/`       | Show folder size               |
| `uname -a`             | System information             |
| `uptime`               | Show uptime & load             |
| `free -h`              | Show memory usage              |


## 🌍 Web Servers
| Command                        | Description              |
|--------------------------------|--------------------------|
| `systemctl status nginx`       | Check Nginx status      |
| `systemctl restart apache2`    | Restart Apache server   |
| `nginx -t`                     | Test Nginx config       |
| `apachectl configtest`         | Test Apache config      |


## 🐳 Docker
| Command                        | Description              |
|--------------------------------|--------------------------|
| `docker ps -a`                 | List all containers     |
| `docker start|stop ID`         | Start/stop container    |
| `docker logs -f ID`            | View container logs     |
| `docker exec -it ID bash`      | Exec into container     |


## ☸️ Kubernetes
| Command                                        | Description              |
|------------------------------------------------|--------------------------|
| `kubectl get nodes`                            | List nodes              |
| `kubectl get pods -A`                          | List all pods           |
| `kubectl describe pod pod -n ns`               | Pod details             |
| `kubectl logs pod -n ns`                       | Pod logs                |
| `kubectl rollout restart deploy app -n ns`     | Restart deployment      |
| `kubectl scale deploy app --replicas=3 -n ns`  | Scale deployment        |
| `kubectl apply -f file.yaml`                   | Apply resources         |
| `kubectl delete -f file.yaml`                  | Delete resources        |



