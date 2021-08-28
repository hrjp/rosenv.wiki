#### 適宜コマンドの先頭に sudo をつける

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
docker exec -it container_name　/bin/bash
```

#### dockerからdisplayへのアクセスを許可(GUIを使うのに必要)
```bash
xhost +
```
