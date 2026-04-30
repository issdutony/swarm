# 在 Docker Swarm 環境建置 Jenkins DooD 詳細指南

本指南詳細說明如何在給定的 Docker Swarm 環境中建置 Jenkins Controller，並透過 DooD (Docker-out-of-Docker) 模式部署 Jenkins Agent。

## 1. 架構概述與環境資訊

- **DooD (Docker-out-of-Docker) 概念**：DooD 是將 Host (宿主機) 的 `/var/run/docker.sock` 掛載到 Jenkins Agent 容器內。這樣當 Agent 執行 `docker run` 等指令時，實際上是透過 Host 的 Docker Daemon 啟動容器 (與 Agent 容器位於同一層級)，可避免 DinD (Docker-in-Docker) 帶來的效能損耗與複雜的權限、檔案系統問題。
- **節點資訊**：
    - `swarm-1` (192.168.88.91): Swarm Manager，將運行 Jenkins Controller。
    - `swarm-2` (192.168.88.92): Swarm Worker，將運行 Jenkins Agent。
    - `swarm-3` (192.168.88.93): Swarm Worker，將運行 Jenkins Agent。
- **使用映像檔**：
    - Controller: `jenkins/jenkins:lts-jdk21`
    - Agent 基底: `jenkins/inbound-agent:latest-jdk21`

---

## 2. 準備自訂 Jenkins Agent Image (加入 Docker CLI)

官方的 `jenkins/inbound-agent:latest-jdk21` 映像檔並未內建 `docker` 命令列工具。為了讓 Agent 能執行 DooD，我們需要基於官方映像檔，安裝 Docker CLI 並設定好權限。

### 2.1 建立 `Dockerfile.agent`

請在任意節點 (例如 `swarm-1`) 建立一個名為 `Dockerfile.agent` 的檔案，內容如下：

```dockerfile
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
RUN groupadd -g 999 docker && \
    usermod -aG docker jenkins

# 切換回 jenkins 使用者，保持安全性
USER jenkins
```

### 2.2 建置並發佈 Image

在 Swarm 環境中，因為 Agent 可能會在不同節點啟動，你需要將這個 Image 推送到 Registry (例如 Docker Hub 或是私有 Registry)，或者在 `swarm-2` 與 `swarm-3` 分別建置它。

此處以手動在需要的節點建置為例：

```bash
# 在需要執行 agent 的節點上執行此指令 (如 swarm-2, swarm-3)
# 參數說明：
# -t : 指定映像檔的名稱及標籤 (tag)
# -f : 指定使用的 Dockerfile 檔案名稱
# .  : 代表目前的目錄 (build context)
docker build -t my-jenkins-agent:dood -f Dockerfile.agent .
```

---

## 3. 撰寫 Docker Stack 設定檔 (`jenkins-dood-stack.yml`)

建立一個名為 `jenkins-dood-stack.yml` 的檔案，用來定義 Jenkins 的 Controller 與 Agent 服務。為了因應各個 Inbound Agent 需要不同的 Secret 進行連線，我們將 `agent` 拆分為針對 `swarm-2` 和 `swarm-3` 的獨立服務。

```yaml
version: "3.8"

networks:
    # 建立 overlay 網路，讓跨節點的 Controller 與 Agent 可以互相通訊
    jenkins-net:
        driver: overlay

volumes:
    # Jenkins Controller 的資料持久化卷
    # 注意：在此範例中，為了確保資料不遺失，將 Controller 綁定在 swarm-1，使用 local volume。
    # 若有 GlusterFS/NFS 等共享儲存，可改為指定對應的 driver。
    jenkins_data:
        driver: local

services:
    # Jenkins Controller 服務
    controller:
        image: jenkins/jenkins:lts-jdk21
        # 由於宿主機 volume 權限問題，初次啟動時可先用 root，或將宿主機目錄 chown 給 jenkins user (uid 1000)
        user: root
        ports:
            # Jenkins Web UI 的 port
            - "8080:8080"
            # Jenkins Agent 透過 JNLP 連線使用的 port
            - "50000:50000"
        networks:
            - jenkins-net
        volumes:
            # 將 jenkins 的設定與資料掛載出來
            - jenkins_data:/var/jenkins_home
        deploy:
            placement:
                constraints:
                    # 強制 Controller 只能在 swarm-1 上執行，避免 volume 飄移遺失資料
                    - node.hostname == swarm-1
            restart_policy:
                condition: on-failure

    # 運行在 swarm-2 的 Agent
    agent-2:
        image: my-jenkins-agent:dood
        # 在 Agent 容器中使用 root，最主要目的是無痛存取 Host 的 docker.sock
        user: root
        environment:
            # Controller 的內部網址，使用 service name 進行解析
            - JENKINS_URL=http://controller:8080
            # [重要] 這裡需要填寫在 Controller 建立 Node 後取得的 Secret
            - JENKINS_SECRET=請替換成從_Controller_取得的_swarm-2_SECRET
            - JENKINS_AGENT_NAME=swarm-agent-swarm-2
            - JENKINS_WEB_SOCKET=true # 啟用 WebSocket 模式，可以免去處理 50000 port 的網路防火牆問題
        networks:
            - jenkins-net
        volumes:
            # DooD 的核心：將宿主機的 Docker Socket 掛載進 Agent 容器
            - /var/run/docker.sock:/var/run/docker.sock
            # [建議] 為了讓 Agent 內用 docker run 掛載 volume 時，路徑能與宿主機一致，建議掛載一個工作目錄
            - /opt/jenkins_agent_workspace:/home/jenkins/agent
        deploy:
            placement:
                constraints:
                    # 限制這個服務只在 swarm-2 執行
                    - node.hostname == swarm-2
            restart_policy:
                condition: any

    # 運行在 swarm-3 的 Agent
    agent-3:
        image: my-jenkins-agent:dood
        user: root
        environment:
            - JENKINS_URL=http://controller:8080
            - JENKINS_SECRET=請替換成從_Controller_取得的_swarm-3_SECRET
            - JENKINS_AGENT_NAME=swarm-agent-swarm-3
            - JENKINS_WEB_SOCKET=true
        networks:
            - jenkins-net
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock
            - /opt/jenkins_agent_workspace:/home/jenkins/agent
        deploy:
            placement:
                constraints:
                    # 限制這個服務只在 swarm-3 執行
                    - node.hostname == swarm-3
            restart_policy:
                condition: any
```

---

## 4. 詳細部署步驟

### 步驟 4.1：先啟動 Controller 進行初始化

因為 Agent 需要 `JENKINS_SECRET` 才能連線，我們必須先啟動 Controller 完成基本設定。這時候 Agent 會因為沒有正確的 Secret 而連線失敗或不斷重啟，這是正常現象。

```bash
# 部署 Jenkins 服務堆疊
# 參數說明：
# -c : 指定 compose/stack 檔案
# jenkins : 指定 stack 的名稱為 'jenkins'
docker stack deploy -c jenkins-dood-stack.yml jenkins
```

### 步驟 4.2：取得 Jenkins 初始管理員密碼

```bash
# 找出 Controller 的容器 ID
docker ps | grep jenkins_controller

# 查看初始密碼
docker exec -it <controller_container_id> cat /var/jenkins_home/secrets/initialAdminPassword
```

使用瀏覽器開啟 `http://192.168.88.91:8080`，貼上初始密碼，完成基本設定並安裝建議的 Plugin。

### 步驟 4.3：在 Controller 建立 Agent 節點並取得 Secret

1. 登入 Jenkins Web UI。
2. 前往 **Manage Jenkins (管理 Jenkins)** -> **Nodes (節點管理)**。
3. 點擊 **New Node (新增節點)**。
4. Node name 填入 `swarm-agent-swarm-2`，選擇 **Permanent Agent (固定代理程式)**，點擊 Create。
5. 在設定頁面中：
    - **Number of executors**: 填寫 2 或 3 (視你的伺服器資源而定)。
    - **Remote root directory**: 填寫 `/home/jenkins/agent`。
    - **Labels**: 可以填上 `dood docker` 等標籤，方便你在 Pipeline 中指定。
    - **Usage**: Use this node as much as possible。
    - **Launch method**: 選擇 **Launch agent by connecting it to the controller** (或是 **Launch agent via WebSockets**，建議勾選 WebSocket)。
6. 點擊 **Save**。
7. 在節點清單點擊剛剛建立的 `swarm-agent-swarm-2`，畫面上會出現一串連線指令，其中有一段 `-secret XXXXXX`，請把那一串密碼複製下來。
8. 重複以上步驟，建立名稱為 `swarm-agent-swarm-3` 的節點，並取得它專屬的 Secret。

### 步驟 4.4：更新 Stack 部署 Agent

將取得的兩個 `JENKINS_SECRET` 分別填入 `jenkins-dood-stack.yml` 檔案中的 `agent-2` 與 `agent-3` 段落後，更新服務：

```bash
docker stack deploy -c jenkins-dood-stack.yml jenkins
```

更新後，回到 Jenkins Web UI 的 Nodes 頁面，你應該會看到 `swarm-agent-swarm-2` 與 `swarm-agent-swarm-3` 已經上線連線成功。

---

## 5. 驗證 DooD 功能 (撰寫測試 Pipeline)

在 Jenkins 中建立一個全新的 Pipeline 專案，貼上以下腳本，用來驗證 Agent 是否能成功呼叫宿主機的 Docker：

```groovy
// 宣告式 Pipeline 範例
pipeline {
    // 指定在我們剛剛建立的 agent 上執行 (根據你剛剛設定的 label)
    agent {
        label 'dood'
    }

    stages {
        stage('Verify DooD Environment') {
            steps {
                script {
                    // 1. 測試 Docker CLI 是否安裝成功，並能正常與 Daemon 溝通
                    sh 'docker info'

                    // 2. 測試是否能在 Agent 內透過 Docker CLI 啟動一個新容器
                    // 這裡啟動一個 alpine 容器印出 Hello World，驗證網路與執行能力
                    sh 'docker run --rm alpine echo "Hello from DooD! The Docker Daemon is working!"'
                }
            }
        }
    }
}
```

如果 Pipeline 成功執行並印出 `Hello from DooD!`，則代表你的 Docker Swarm Jenkins DooD 架構已經建置完畢且運作正常！

## 💡 DooD 常見注意事項 (Troubleshooting)

1. **Volume 掛載路徑不一致**：如果在 Pipeline 裡面使用 `docker run -v ${WORKSPACE}:/app`，請記住，因為 DooD 啟動的容器是在 **宿主機 (Host)** 上的，所以 Docker 會去 **宿主機** 上尋找 `${WORKSPACE}` 變數指向的路徑。
    - **解法**：這就是為什麼在前面的 docker-compose 中，我們掛載了 `- /opt/jenkins_agent_workspace:/home/jenkins/agent`。宿主機與 Agent 容器的工作目錄物理路徑必須一致，例如將 host 上的 `/home/jenkins/agent` 掛載到 container 內的 `/home/jenkins/agent`，這能避免許多詭異的檔案找不到問題。
2. **權限問題 (Permission Denied)**：如果遇到無法存取 `docker.sock` 的錯誤，請確認 `user: root` 是否有在 Compose 檔案中設定，或者進一步在 Dockerfile 中確保 `usermod -aG docker jenkins` 所對應到的群組 ID 與 Host 完全一致。
3. **Agent 連線狀態為 "connection was broken" (找不到 WebSocket 選項)**：如果您使用 `-webSocket` 參數啟動，但 Jenkins Controller 端的節點設定中沒有 `Use WebSocket` 可以勾選，會導致協定不合而斷線。
    - **解法**：放棄使用 WebSocket，改用預設的 TCP 連線。請至 Controller 的 **Manage Jenkins -> Security -> Agents** 將 TCP port 設為 `50000` (Fixed) 或 `Random`。接著將 Agent 啟動指令中的 `-webSocket` 拿掉（或在 docker-compose 中刪除 `JENKINS_WEB_SOCKET=true`），強迫 Agent 走標準 TCP 協議連線。
4. **Agent 報錯 `java.net.UnknownHostException: swarm-1`**：Agent 在啟動時能透過 IP 聯繫上 Controller，但在後續交握時，Controller 將自己設定裡的 Hostname (`swarm-1`) 回傳給 Agent，導致 Agent 找不到這台機器的 IP。
    - **解法**：前往 Jenkins Web UI -> **Manage Jenkins -> System -> Jenkins Location**，將 **Jenkins URL** 欄位的值從主機名稱（如 `http://swarm-1:8080/`）更改為實際的對外連線 IP，例如 `http://192.168.88.91:8080/`。儲存後直接重新啟動 Agent 即可成功連線。
