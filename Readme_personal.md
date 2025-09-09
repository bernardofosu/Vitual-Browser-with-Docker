

Open port on aws sg
- select custom UDP
- open range 52000-52100


clone the repo
```sh
git clone <repo>
```

Do long list because it is hidden folder
```sh
ls -l

cd .docker

cd /Vitual-Browser-with-Docker/.docker/firefox

docker build -t bofosu1/firefox:latest .

docker system prune

docker login -u bfosu1

cd ../..
```

Edit iamge to you build image name
```sh
nano docker-compose.yaml
```
```yaml
version: "3"
services:
  neko:
    image: "bofosu1/firefox:latest"
    restart: "unless-stopped"
    shm_size: "2gb"
    ports:
      - "8080:8080"
      - "52000-52100:52000-52100/udp"
    environment:
      NEKO_SCREEN: 1920x1080@30
      NEKO_PASSWORD: neko
      NEKO_PASSWORD_ADMIN: admin
      NEKO_EPR: 52000-52100
      NEKO_ICELITE: 1
```

error
```sh
ERROR: for neko  Cannot start service neko: driver failed programming external connectivity on endpoint vitual-browser-with-docker_neko_1 (90b0b345b63c656fd0b64c06e04a74de1ed6691b7f9ddcba0aae280994f0234b): failed to bind port 0.0.0.0:8080/tcp: Error starting userland proxy: listen tcp4 0.0.0.0:8080: bind: address already in use
```
```sh
ubuntu@ip-172-31-28-101:~/Vitual-Browser-with-Docker$ sudo lsof -iTCP:8080 -sTCP:LISTEN -P -n

COMMAND PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
java    637 root   43u  IPv6  10693      0t0  TCP *:8080 (LISTEN)

ubuntu@ip-172-31-28-101:~/Vitual-Browser-with-Docker$ ps -fp 637
UID          PID    PPID  C STIME TTY          TIME CMD
root         637       1  0 09:50 ?        00:00:17 /usr/lib/jvm/java-17-openjdk-amd64/bin/java -Djava.util.logging.config.file=/opt/apache-tomcat-9.0.65/conf
ubuntu@ip-172-31-28-101:~/Vitual-Browser-with-Docker$
```

```sh
java 637 root ... TCP *:8080 (LISTEN)
```
```sh
Find the service name and stop it
# See which Tomcat service is active
systemctl list-units --type=service | grep -i tomcat

# Common names to check directly
sudo systemctl status tomcat tomcat9 tomcat8 2>/dev/null
```
