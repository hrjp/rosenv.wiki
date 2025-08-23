## Ubuntu software setup

## 1. install git
```bash
sudo apt install -y git
```
## 2. software install 
```bash
git clone https://github.com/hrjp/rosenv
./rosenv/software_setup.bash
```

## 3. docker install
```bash
curl https://get.docker.com | sudo sh
```
## 4. GPU搭載の場合　Nvidia driver install
# 先にSecure boot をoffにしておく
cuda install 不要
[ubuntuにCUDA、nvidiaドライバをインストールするメモ](https://qiita.com/porizou1/items/74d8264d6381ee2941bd)

## 5. reboot
```bash
reboot
```
## 6. GPU搭載の場合 Nvidia docker install
```bash
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
   && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
   && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update
sudo apt-get install -y nvidia-docker2
sudo systemctl restart docker
```

## 7. 各種ソフトウェアをinstall
* vscode
* slack

## 8. USBシリアル接続時に自動で書込権限を付与する
[USBシリアル接続時に自動で書込権限を付与する（ubuntu,/dev/ttyACM0）](https://www.robotech-note.com/entry/2018/07/23/ubuntu%E3%81%A7USB%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%EF%BC%88/dev/ttyACM0%E7%AD%89%EF%BC%89%E6%8E%A5%E7%B6%9A%E6%99%82%E3%81%AB%E8%87%AA%E5%8B%95%E3%81%A7%E6%9B%B8)

## 9. シリアルデバイスの名前を固定する
このリポジトリの[99-serial.rules](https://github.com/hrjp/rosenv/blob/main/99-serial.rules)を/etc/udev/rules.dにコピーする
```bash
sudo cp rosenv/99-serial.rules /etc/udev/rules.d
```
## 10. tmux
マウスでウィンドウ移動できるようにする
```bash
touch ~/.tmux.conf && echo "set-option -g mouse on" > ~/.tmux.conf
```

---

# Tips

## [NVIDIAのGPUドライバを楽にインストールしたい](https://zenn.dev/190ikp/articles/how_to_install_nvidia_drivers)

## secure boot off
## [ubuntuにCUDA、nvidiaドライバをインストールするメモ](https://qiita.com/porizou1/items/74d8264d6381ee2941bd)

## [USBシリアル接続時に自動で書込権限を付与する（ubuntu,/dev/ttyACM0）](https://www.robotech-note.com/entry/2018/07/23/ubuntu%E3%81%A7USB%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%EF%BC%88/dev/ttyACM0%E7%AD%89%EF%BC%89%E6%8E%A5%E7%B6%9A%E6%99%82%E3%81%AB%E8%87%AA%E5%8B%95%E3%81%A7%E6%9B%B8)

## [Velodyne HDL-32Eから始める](http://wiki.ros.org/ja/velodyne/Tutorials/Getting%20Started%20with%20the%20HDL-32E)
## network ipv4
ip: 192.168.1.100
netmask: 255.255.255.0






