docker run -dit --name server1 ubuntu sleep infinity
docker run -dit --name server2 ubuntu sleep infinity
docker run -dit --name server3 ubuntu sleep infinity

docker exec -it server1 bash
apt update
apt install -y openssh-server
service ssh start
passw
apt install -y iproute2

docker exec -it server1 service ssh status

docker rm -f server1

docker run -dit \
  --name server1 \
  -p 2221:22 \
  ubuntu sleep infinity



ssh-keygen -A

ssh-keygen -t rsa -b 4096

sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

