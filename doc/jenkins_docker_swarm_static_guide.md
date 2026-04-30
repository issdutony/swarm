# Jenkins Docker Swarm 自動註冊 Agent 建置指南 (使用 Swarm Plugin)

這份指南詳細說明如何使用 **方案 B (Jenkins Swarm Plugin)** 來建置 Jenkins DooD。
此方案的特色在於：我們不需要手動在 Jenkins Web UI 新增節點與處理 Secret。Agent 在啟動時會主動帶著帳號密碼連線到 Controller 並**自動註冊自己**。搭配 Docker Swarm 的 `mode: global`，您可以非常輕鬆地將 Agent 部署到叢集中的所有 Worker 節點。

---

## 1. 在 Controller 安裝 Swarm Plugin

要讓 Agent 能夠自動註冊，Controller 必須先安裝對應的接收端套件：

1. 登入 Jenkins Web UI。
2. 前往 **Manage Jenkins (管理 Jenkins)** -> **Plugins (外掛程式管理)** -> **Available plugins (可用的外掛)**。
3. 搜尋 **`Swarm Plugin`**。
4. 勾選並點擊 **Install**，安裝完成後請重新啟動 Jenkins。
5. **(強烈建議)**：基於安全考量，建議在 Jenkins 的 **Manage Users** 中，建立一個專門給 Agent 登入用的獨立帳號（例如：帳號 `agent-user`，密碼 `agent-pass`），避免使用最高權限的 Admin 帳號進行連線。

---

## 2. 準備自動註冊版 Agent Image (加入 Docker CLI)

這次我們必須將 Base Image 換成官方的 `jenkins/swarm-agent`，並在裡面安裝 Docker CLI 來達成 DooD。

### 2.1 建立 `Dockerfile.swarm-agent`

請建立一個名為 `Dockerfile.swarm-agent` 的檔案：

```dockerfile
# 改用官方的 swarm-agent 作為基底
FROM jenkins/swarm-agent:latest-jdk21

# 切換為 root 以進行套件安裝
USER root

# 安裝必備套件與 Docker CLI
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

# 建立 docker 群組並將 jenkins 加入
RUN groupadd -g 999 docker && \
    usermod -aG docker jenkins

# 切換回 jenkins 使用者
USER jenkins
```

### 2.2 建置映像檔

```bash
docker build -t my-swarm-agent:dood -f Dockerfile.swarm-agent .
```
*(請確保所有預計會跑 Agent 的 Worker 節點都能取得這個映像檔)*

---

## 3. 撰寫 Docker Stack 設定檔 (全局部署)

現在，我們只需在 `docker-compose` 寫一個 Agent 服務，並設定為 `mode: global`，它就會自動長遍所有 Worker 節點。

建立或修改 `jenkins-swarm-static-stack.yml`：

```yaml
version: "3.8"

networks:
    jenkins-net:
        driver: overlay

volumes:
    jenkins_data:
        driver: local

services:
    # Controller 服務
    controller:
        image: jenkins/jenkins:lts-jdk21
        user: root
        ports:
            - "8080:8080"
            - "50000:50000"
        networks:
            - jenkins-net
        volumes:
            - jenkins_data:/var/jenkins_home
        deploy:
            placement:
                constraints:
                    - node.hostname == swarm-1
            restart_policy:
                condition: on-failure

    # 自動註冊的 Agent 服務 (只需寫一個)
    swarm-agents:
        image: my-swarm-agent:dood
        user: root
        networks:
            - jenkins-net
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock
            - /opt/jenkins_agent_workspace:/home/jenkins/agent
        # 透過 command 將參數傳遞給 swarm-agent 的啟動腳本
        command: >
            -url http://controller:8080 
            -username 請填寫Jenkins連線帳號 
            -password 請填寫Jenkins連線密碼
            -name swarm-agent-{{.Node.Hostname}} 
            -labels "dood docker" 
            -webSocket
        deploy:
            # 關鍵！這會讓 Swarm 自動在每一個符合條件的節點上各啟動一個 Agent 容器
            mode: global
            placement:
                constraints:
                    - node.role == worker
            restart_policy:
                condition: any
```

> **💡 重點參數說明：**
> * `-username` 與 `-password`: Swarm Plugin 需要帳密來驗證註冊權限。
> * `-name swarm-agent-{{.Node.Hostname}}`: 利用 Docker Swarm 的模板語法，自動帶入該節點的機器名稱（例如會自動變成 `swarm-agent-swarm-2`）。
> * `-labels "dood docker"`: 在註冊時直接幫節點貼上標籤，供 Pipeline 指定使用。
> * `mode: global`: 這是 Swarm 的殺手級功能。如果您未來加入了 `swarm-4`，Docker 會自動在上面啟動一個 Agent 容器，接著 Agent 就會自動註冊到 Jenkins，完全**零人工介入**！

---

## 4. 部署與驗證

1. **部署 Stack**：
   ```bash
   docker stack deploy -c jenkins-swarm-static-stack.yml jenkins
   ```

2. **驗證節點註冊**：
   * 部署完成後，等待約 10~20 秒讓容器啟動。
   * 進入 Jenkins Web UI -> **Manage Jenkins** -> **Nodes**。
   * 您會驚喜地發現，`swarm-agent-swarm-2` 與 `swarm-agent-swarm-3` 已經**自動出現在清單中**，並且狀態是已連線！

3. **撰寫測試 Pipeline**：
   ```groovy
   pipeline {
       agent {
           label 'dood' // 這是我們剛剛在 command 裡面幫它貼上的標籤
       }
       stages {
           stage('Verify Auto-Registered DooD Environment') {
               steps {
                   script {
                       sh 'docker info'
                       sh 'docker run --rm alpine echo "Swarm Agent 成功觸發 DooD!"'
                   }
               }
           }
       }
   }
   ```
