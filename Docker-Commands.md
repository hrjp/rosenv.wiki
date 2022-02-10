
## [Docker Install](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)

### sudoを永続的に消す
```bash
sudo gpasswd -a $USER docker
```

---
## Dockerコンテナの外で使うコマンド
#### Imageの取得
```bash
docker pull  Image_name
```

#### コンテナの起動
```bash
docker start container_name
```

#### コンテナの作成
```bash
docker run -it --name container_name Image_name
```

#### コンテナに入る
```bash
docker attach container_name
```

#### 複数のターミナルからコンテナに入る
```bash
docker exec -it container_name /bin/bash
```

#### dockerからdisplayへのアクセスを許可(GUIを使うのに必要)(すべて許可なので危険)
```bash
xhost +
```

#### 指定したコンテナからdisplayへのアクセスを許可(GUIを使うのに必要)(こっちのほうが安全)
```bash
xhost local:containner_id
```


#### 現在起動しているコンテナの一覧を表示
```bash
docker ps
```

#### 全てコンテナの一覧を表示
```bash
docker ps -a
```

#### コンテナの削除
```bash
docker rm [コンテナID]
```

#### imageの削除
```bash
docker rmi [イメージID]
```

#### Dockerfileからイメージを作成
```bash
docker build -t image_name:tag_name /dockerfile_dir
```

---

## Dockerコンテナ内部で使うコマンド

#### dockerコンテナからimageを作成
```bash
docker commit container_name image_name:tag
```
