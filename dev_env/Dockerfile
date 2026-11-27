# 使用 DaoCloud 加速的 Ubuntu 22.04 基础镜像
# FROM docker.m.daocloud.io/library/ubuntu:22.04
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Asia/Shanghai \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# 1. 替换 Ubuntu 软件源为阿里云镜像
# 清理 APT 配置，避免 Post-Invoke 错误
RUN rm -f /etc/apt/apt.conf.d/docker-clean || true && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache

# 备份并替换为阿里云镜像源
RUN sed -i 's/archive.ubuntu.com/mirrors.aliyun.com/g' /etc/apt/sources.list && \
    sed -i 's/security.ubuntu.com/mirrors.aliyun.com/g' /etc/apt/sources.list

# 或者使用清华源（二选一）
# RUN sed -i 's/archive.ubuntu.com/mirrors.tuna.tsinghua.edu.cn/g' /etc/apt/sources.list && \
#     sed -i 's/security.ubuntu.com/mirrors.tuna.tsinghua.edu.cn/g' /etc/apt/sources.list

# 2. 恢复完整版 Ubuntu 特性
RUN apt-get update -y && \
    apt-get upgrade -y

RUN apt-get install -y --no-install-recommends \
        ubuntu-standard \
        ca-certificates \
        openssh-server tree \
        curl \
        wget \
        git \
        vim \
        xz-utils \
        tar \
        bzip2 \
        build-essential \
        locales \
        tzdata && \
    ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/pkgs
COPY pkgs/ /tmp/pkgs/

# 3. 安装 Miniforge3
RUN bash Miniforge3-26.9.4-2-Linux-x86_64.sh -b -p /opt/miniforge3 && \
    /opt/miniforge3/bin/conda clean -afy

# 4. 配置 conda 国内镜像源（清华 TUNA，社区频道，避开 Anaconda 官方仓库的商业条款）
RUN /opt/miniforge3/bin/conda config --set show_channel_urls yes && \
    /opt/miniforge3/bin/conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge && \
    /opt/miniforge3/bin/conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main && \
    /opt/miniforge3/bin/conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free && \
    /opt/miniforge3/bin/conda config --set channel_priority flexible

# 5. 安装 Node.js 并配置 npm 国内镜像源
RUN mkdir -p /opt/node && \
    tar -xJf node-v26.13.1-linux-x64.tar.xz -C /opt/node --strip-components=1
ENV PATH="/opt/node/bin:${PATH}"
RUN npm config set registry https://registry.npmmirror.com

# 6. 安装 uv 并配置 pip/uv 国内镜像源
RUN mkdir -p /tmp/uv && \
    tar -xzf uv-x86_64-unknown-linux-gnu.tar.gz -C /tmp/uv --strip-components=1 && \
    mv /tmp/uv/uv /usr/local/bin/ && \
    ( [ -f /tmp/uv/uvx ] && mv /tmp/uv/uvx /usr/local/bin/ || true ) && \
    chmod +x /usr/local/bin/uv*

# 配置 pip 全局镜像源（清华 TUNA，同时也作为 uv 的默认索引）
RUN mkdir -p /root/.config/pip && \
    printf '[global]\nindex-url = https://pypi.tuna.tsinghua.edu.cn/simple\n[install]\ntrusted-host = pypi.tuna.tsinghua.edu.cn\n' > /root/.config/pip/pip.conf && \
    printf '[global]\nindex-url = https://pypi.tuna.tsinghua.edu.cn/simple\n[install]\ntrusted-host = pypi.tuna.tsinghua.edu.cn\n' > /etc/pip.conf

# uv 默认会读取 pip.conf，但也可显式设置环境变量以确保生效
ENV UV_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple

# 7. 安装 code-server
RUN mkdir -p /opt/code-server && \
    tar -xzf code-server-4.146.0-linux-amd64.tar.gz -C /opt/code-server --strip-components=1 && \
    ln -sf /opt/code-server/bin/code-server /usr/local/bin/code-server
ENV PATH="/opt/code-server/bin:${PATH}"

# 7.1 配置 code-server
RUN mkdir -p /root/.config/code-server && \
    printf 'bind-addr: 0.0.0.0:8080\nauth: password\npassword: 123456\ncert: false\n' > /root/.config/code-server/config.yaml

# 8. 清理临时文件
RUN rm -rf /tmp/pkgs /tmp/uv

# 9. 配置全局环境变量
ENV PATH="/opt/miniforge3/bin:/opt/node/bin:${PATH}"

RUN /opt/miniforge3/bin/conda init bash

WORKDIR /root
CMD ["/bin/bash"]