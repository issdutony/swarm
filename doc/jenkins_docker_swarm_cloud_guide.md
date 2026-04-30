# Jenkins Docker Swarm Cloud Agent (動態隨選) 建置指南

這份指南將帶您將原本的靜態 Agent 架構，升級為**真正的 Cloud Agent 架構**。當有 Job 觸發時，Jenkins 會自動在 Swarm 叢集中建立 Agent 服務，執行完畢後立即銷毀。

---

## 1. 修改 Docker Stack 設定檔 (移除靜態 Agent)

由於 Agent 會變成「動態產生」，我們不需要在設定檔裡面寫死 Agent 服務。但相對的，我們必須給予 **Jenkins Controller** 呼叫 Docker API 的權限，讓它能夠建立新容器。

請修改您的 `jenkins-dood-stack.yml` 如下：

```yaml
version: "3.8"

networks:
    jenkins-net:
        driver: overlay

volumes:
    jenkins_data:
        driver: local

services:
    # Jenkins Controller 服務
    controller:
        image: jenkins/jenkins:lts-jdk21
        user: root # 必須使用 root 才能讀取底下的 docker.sock
        ports:
            - "8080:8080"
            - "50000:50000"
        networks:
            - jenkins-net
        volumes:
            - jenkins_data:/var/jenkins_home
            # [新增] 讓 Controller 可以指揮 swarm-1 (Manager Node) 的 Docker Daemon
            - /var/run/docker.sock:/var/run/docker.sock 
        deploy:
            placement:
                constraints:
                    # 必須跑在 Manager 節點上，因為只有 Manager 才能建立 Swarm Service
                    - node.role == manager 
                    - node.hostname == swarm-1
            restart_policy:
                condition: on-failure

    # 🛑 刪除原本的 agent-2 與 agent-3 服務，它們將被自動產生
```

修改完畢後，請重新部署以套用設定：
```bash
docker stack deploy -c jenkins-dood-stack.yml jenkins
```

---

## 2. 在 Jenkins 安裝 Docker Swarm Plugin

1. 登入 Jenkins Web UI。
2. 前往 **Manage Jenkins -> Plugins -> Available plugins**。
3. 搜尋 **`Docker Swarm Plugin`**。
   *(注意：請認明名稱為 "Docker Swarm Plugin"，不要裝成普通的 "Docker plugin")*
4. 勾選並點擊 **Install**，安裝完成後可能需要重啟 Jenkins。

---

## 3. 設定 Docker Swarm Cloud (重點核心)

這是最關鍵的一步，我們要教 Jenkins 如何產生具有 DooD 能力的 Agent。

1. 進入 **Manage Jenkins -> Clouds**。
2. 點擊 **New cloud (新增雲端)**。
3. Cloud name 可以填入 `Swarm-Cloud`，Type 選擇 **Docker Swarm**，然後點選 **Create**。

### 3.1 Swarm 連線設定 (Docker Host)
在 Cloud 設定頁面上方：
* **Docker Host URI**: 填寫 `unix:///var/run/docker.sock`。
  *(因為我們已經把 Manager 的 socket 掛給 Controller 了)*
* 點擊下方的 **Test Connection**。如果設定正確，會顯示目前 Swarm 叢集的版本與節點資訊。

### 3.2 建立 Agent Template
往下捲動，點擊 **Add Docker Template**。這些設定決定了動態產生出來的 Agent 容器長什麼樣子：

* **Label**: 填寫 `dood` (這是 Pipeline 用來呼叫這個 Cloud 的標籤)。
* **Name**: `swarm-agent`
* **Docker Image**: `my-jenkins-agent:dood` (我們之前建置好的 Image，必須確保 Swarm Worker 節點都抓得到這個 Image)。
* **User**: `root` (為了讓動態 Agent 也能存取 docker.sock)。
* **Placement Constraints**: 填寫 `node.role == worker`。
  *(這非常重要！確保繁重的 Agent 只會在 `swarm-2` 或 `swarm-3` 啟動，不會佔用 `swarm-1` 的資源)*。

### 3.3 設定 Agent 的掛載卷 (Volumes) 實現 DooD
在同一個 Template 設定區塊，找到 **Volumes** 或 **Mounts** 區塊：
新增兩組掛載點 (與原本 compose 中 agent 寫的一樣)：
1. **Docker Socket 掛載**：
   * Source: `/var/run/docker.sock`
   * Destination: `/var/run/docker.sock`
2. **工作目錄掛載 (避免 Workspace 路徑異常)**：
   * Source: `/opt/jenkins_agent_workspace`
   * Destination: `/home/jenkins/agent`

### 3.4 進階設定與儲存
* **Connect Method** (如果有此選項)：預設應該是 JNLP 或 Command，Plugin 會自動注入 Secret，無需您操心。
* 點擊頁面底部的 **Save**。

---

## 4. 驗證 Cloud Agent 自動啟動

現在，我們可以拿之前的 Pipeline 來測試了！
建立或修改一個 Pipeline Job，並確保 `agent { label 'dood' }`。

```groovy
pipeline {
    agent {
        label 'dood' 
    }

    stages {
        stage('Test Dynamic DooD') {
            steps {
                script {
                    echo "正在等待 Cloud Plugin 動態啟動容器..."
                    sh 'docker info'
                    sh 'docker run --rm alpine echo "成功在動態 Agent 中啟動 Docker!"'
                }
            }
        }
    }
}
```

### 觀察神奇的現象：
1. 點擊 **Build Now**。
2. Pipeline 一開始會顯示 `Waiting for next available executor on dood`。
3. 此時如果您在終端機輸入 `docker service ls`，您會發現 Swarm 自動多出了一個名為 `jenkins-agent-...` 的臨時服務！
4. 幾秒鐘後，Agent 自動連線，Pipeline 開始執行。
5. Pipeline 執行結束後，該臨時服務與容器會被**自動刪除，不留痕跡**！
