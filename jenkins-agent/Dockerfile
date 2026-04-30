# 使用官方指定的 Agent 映像檔作為基底
FROM jenkins/inbound-agent:latest-jdk21

# 切換為 root 以進行套件安裝與權限設定
USER root

# 更新 APT 來源並安裝必要的套件與 Docker CLI
# 1. 安裝 curl, gnupg2, ca-certificates 等相依套件
# 2. 加入 Docker 官方 GPG key 與 APT repository
# 3. 安裝 docker-ce-cli (只需要 CLI，不需要完整的 daemon)
RUN apt update && \
    apt install --no-install-recommends -y ca-certificates curl && \
    install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc && \
    chmod a+r /etc/apt/keyrings/docker.asc && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
    https://download.docker.com/linux/debian $(. /etc/os-release && echo \"$VERSION_CODENAME\") stable" \
    | tee /etc/apt/sources.list.d/docker.list > /dev/null && \
    apt update && \
    apt install --no-install-recommends -y docker-ce-cli docker-compose-plugin && \
    apt autopurge -y && apt clean && rm -rf /var/lib/apt/lists/* /var/cache/apt/* /tmp/* /var/tmp/*

# 建立 docker 群組 (GID 通常為 999，但會依據 Host 環境不同而異，這裡設定一般預設值)
# 將 jenkins 使用者加入 docker 群組，讓其有權限存取 /var/run/docker.sock
RUN groupadd -g 988 docker && \
    usermod -aG docker jenkins

# 切換回 jenkins 使用者，保持安全性
USER jenkins
