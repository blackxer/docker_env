# 目录结构
```bash
.
├── dev_env # docker 镜像构建目录
│   ├── Dockerfile
│   └── pkgs
│       ├── Miniforge3-26.9.4-2-Linux-x86_64.sh
│       ├── code-server-4.146.0-linux-amd64.tar.gz
│       ├── node-v26.13.1-linux-x64.tar.xz
│       ├── readme.md
│       └── uv-x86_64-unknown-linux-gnu.tar.gz
├── dev_script # 启动容器目录
│   ├── cache
│   │   ├── cache
│   │   ├── conda
│   │   ├── node
│   │   ├── pip
│   │   └── uv
│   └── docker-compose.yml
└── readme.md
```

# 构建镜像
```bash
cd dev_env
docker build -t ubuntu-2204-full:latest .
```

# 启动容器
## 检查镜像
```bash
docker run --rm -it ubuntu-2204-full:latest bash -c "
  cat /etc/apt/sources.list | head -n 5 && \
  conda --version && \
  python --version && \
  node -v && \
  npm -v && \
  uv --version && \
  code-server --version
"
```
## docker 启动命令
```bash
cd dev_script
./init.sh
docker run -itd --name my-dev-env \
  --network host \
  -v "$(pwd)/cache/conda/pkgs:/opt/miniforge3/pkgs" \
  -v "$(pwd)/cache/conda/envs:/opt/miniforge3/envs" \
  -v "$(pwd)/cache/pip:/root/.cache/pip" \
  -v "$(pwd)/cache/uv:/root/.cache/uv" \
  -v "$(pwd)/cache/node:/root/.npm" \
  -v "/ml/ly/workspaces:/root/workspaces" \
  ubuntu-2204-full:latest 
  
docker exec -it my-dev-env /bin/bash -c "
  ./code-server --port 9999 --host 0.0.0.0 --auth password
"
```
## docker compose 启动命令
```bash
cd dev_script
./init.sh
docker-compose up -d
docker-compose down -v
```