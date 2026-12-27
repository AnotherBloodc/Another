# 安装Minio

```docker
docker run -d --name minio -p 9000:9000 -p 9001:9001 -e MINIO_ROOT_USER=admin -e MINIO_ROOT_PASSWORD=12345678 -v D:/ThisAnother/Docker/Minio/data:/data -v D:/ThisAnother/Docker/Minio/config:/root/.minio minio/minio server /data --console-address ":9001"
```

‍
