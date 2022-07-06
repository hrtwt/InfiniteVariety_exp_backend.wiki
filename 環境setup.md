```
#Ubuntu 22.04
# 初期セットアップ
sudo apt update
sudo apt upgrade -y
sudo apt -y install language-pack-ja
sudo update-locale LANG=ja_JP.UTF8
sudo timedatectl set-timezone Asia/Tokyo

sudo snap install docker
sudo -i
mkdir -p ~/snap/docker/current/.docker/cli-plugins/
curl -SL https://github.com/docker/compose/releases/download/v2.6.1/docker-compose-linux-x86_64 -o ~/snap/docker/current/.docker/cli-plugins/docker-compose
chmod +x ~/snap/docker/current/.docker/cli-plugins/docker-compose

git clone https://github.com/Haur514/InfiniteVariety_exp_frontend --recursive
cd Infinity_exp_frontend
cp {path-to-db}/*.db ./backend/db/
docker compose up
```

```yaml
#cat /etc/netplan/01-critical.yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      dhcp4: true
      critical: true
  version: 2
```

`localhost:3080`