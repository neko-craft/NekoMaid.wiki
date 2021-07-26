# 更改默认的端口和路径

你需要编辑服务端根目录的 `plugins/Uniporter/route.yml` 文件

## 修改端口

```yml
server:
    # Listen on 2333 port
    :2333:
        /NekoMaid:
            handler: NekoMaid
        /NekoMaidUpload:
            handler: NekoMaidUpload
        /NekoMaidDownload:
            handler: NekoMaidDownload
```

## 修改路径

```yml
server:
    # Listen on Minecraft port
    :minecraft:
        /your/new/path/NekoMaid:
            handler: NekoMaid
        /your/new/path/NekoMaidUpload:
            handler: NekoMaidUpload
        /your/new/path/NekoMaidDownload:
            handler: NekoMaidDownload
```