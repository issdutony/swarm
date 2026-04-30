# Jenkins Docker Swarm Cloud Agent (DinD 架構) 建置指南

這份指南是「動態隨選 Cloud Agent」的進階版本。我們將捨棄掛載宿主機的 `docker.sock` (DooD)，改為使用 **DinD (Docker-in-Docker)** 架構。

在這種架構下，每一個動態生成的 Jenkins Agent 內部，都會**擁有一套自己獨立的 Docker Daemon**。這能帶來最高級別的環境隔離，保證平行的 Pipeline 之間完全不會互相干擾。

---

## 1. 準備 DinD 專用的 Agent Image

由於官方並沒有直接提供同時包含 `Docker Daemon` 與 `Jenkins Java Agent` 的映像檔，我們需要自行打包。

### 1.1 撰寫啟動腳本 `entrypoint.sh`

在同一個目錄下建立 `entrypoint.sh`。這個腳本非常關鍵：因為容器啟動時，它必須**先在背景把 Docker Daemon 帶起來**，等 Docker 就緒後，再**切換為 jenkins 使用者來執行 Agent 程式**。

```bash
#!/bin/bash
set -e

echo "Starting Docker Daemon in background..."
# 呼叫官方 dind 映像檔內建的腳本啟動 dockerd
/usr/local/bin/dockerd-entrypoint.sh dockerd &

# 迴圈等待，直到 Docker Daemon 完全啟動並可接收指令
echo "Waiting for Docker daemon to be ready..."
while ! docker info >/dev/null 2>&1; do
    sleep 1
done
echo "Docker daemon is ready!"

# 放寬 docker.sock 的權限，讓接下來的 jenkins 使用者可以無障礙呼叫
chmod 666 /var/run/docker.sock

echo "Executing Jenkins Agent command..."
# 使用 su-exec 降權為 jenkins 使用者，並執行 Jenkins Plugin 傳遞過來的 Java 啟動指令
exec su-exec jenkins "$@"
```

### 1.2 撰寫 `Dockerfile.dind-agent`

接著建立 Dockerfile：

```dockerfile
# 使用 Alpine 版的 Docker-in-Docker 作為基底
FROM docker:dind

# 安裝 Java (OpenJDK 21), curl, bash 以及降權工具 su-exec
RUN apk add --no-cache openjdk21-jre curl git bash su-exec

# 建立 jenkins 使用者與群組
RUN addgroup -g 1000 jenkins && \
    adduser -D -u 1000 -G jenkins -s /bin/bash jenkins && \
    addgroup jenkins docker

# 下載 Jenkins Agent JAR 檔 (請根據您 Jenkins Controller 的版本，這裡使用通用穩定版)
ARG AGENT_VERSION=3206.vb_15dcf73f6a_9
RUN curl -create-dirs -sSLo /usr/share/jenkins/agent.jar https://repo.jenkins-ci.org/public/org/jenkins-ci/main/remoting/${AGENT_VERSION}/remoting-${AGENT_VERSION}.jar \
  && chmod 755 /usr/share/jenkins \
  && chmod 644 /usr/share/jenkins/agent.jar

# 複製剛才寫好的啟動腳本並賦予執行權限
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

# 注意：這裡不能切換 USER jenkins，因為啟動 dockerd 必須是 root。
# 降權動作將在 entrypoint.sh 中透過 su-exec 完成。
ENTRYPOINT ["/entrypoint.sh"]
```

### 1.3 建置並推送 Image

```bash
docker build -t my-jenkins-agent:dind -f Dockerfile.dind-agent .
```
*(確保 Swarm 叢集中的 Worker 節點都能抓到這包 `my-jenkins-agent:dind`)*

---

## 2. 在 Jenkins Web UI 設定 DinD Cloud Template

由於架構改變，我們必須修改 Jenkins 的 Docker Swarm Plugin 設定：

1. 進入 Jenkins Web UI -> **Manage Jenkins** -> **Clouds**。
2. 找到您建立的 `Swarm-Cloud`，編輯其 **Docker Template**。

### 2.1 修改 Image 與執行指令設定
* **Docker Image**: 更改為 `my-jenkins-agent:dind`
* **User**: 保持空白或是填寫 `root` *(必須以 root 啟動容器，腳本才會自動降權)*。
* **Command**: 填寫 `java -jar /usr/share/jenkins/agent.jar` *(如果 Plugin 沒有自動帶入的話，通常 Plugin 會自動處理)*。

### 2.2 🚨 關鍵：開啟 Privileged 特權模式
* 在 Template 設定中點擊 **Advanced... (進階)**。
* 找到 **Privileged** 核取方塊，並 **務必將其打勾**。
  *(沒有打勾的話，容器內的 Docker Daemon 會因為缺乏系統權限而啟動失敗，報出 iptables 或 mount 錯誤)*。

### 2.3 修改 Volumes 掛載 (解決效能問題)
把原本 DooD 用的 `/var/run/docker.sock:/var/run/docker.sock` **刪除**！

取而代之，為了解決 DinD 下載 Image 會佔用虛擬檔案系統導致效能低下的問題，我們建議掛載 `/var/lib/docker` 到一個獨立的 volume：
* **新增 Volume**: `jenkins_dind_cache:/var/lib/docker`
  *(這樣不同次 Build 雖然容器換了，但底層儲存的 Image 快取還在，速度會快很多)*。

* 保留 Workspace 的掛載避免路徑對應錯誤：`/opt/jenkins_agent_workspace:/home/jenkins/agent`。

儲存設定！

---

## 3. 驗證與效能比較

現在您可以執行原本的 Pipeline 進行測試了。在 Pipeline 執行期間，如果您進入正在運行的 Agent 容器中：

```bash
# 進入容器內部
docker exec -it <agent_container_id> /bin/bash

# 執行 docker ps
docker ps
```
您會發現 `docker ps` 只會列出 Pipeline 剛剛啟動的容器，完全**看不到 Host 宿主機上的其他容器 (例如 Controller 或其他服務)**。這證明了您的 DinD 環境是完全獨立且高度隔離的！

> **⚠️ 小提醒 (DinD 效能調校)**：
> 如果您發現 Build 的過程中 I/O 速度變慢，可以考慮在 Docker Template 設定中加入 `tmpfs` 掛載（例如將某個編譯暫存目錄掛載到記憶體），或是確保 `/var/lib/docker` 使用的是高效能的 SSD Volume，這對於 DinD 的執行速度會有顯著的幫助。
