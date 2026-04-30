# Docker Swarm 與 GlusterFS 叢集建置指南

這份指南詳細說明如何建置 Docker Swarm 叢集，並搭配 GlusterFS 作為分散式儲存解決方案，實現容器資料的高可用性與持久化。

## 架構設計

假設我們有三台伺服器（節點），同時作為 Docker Swarm 的 Manager/Worker 節點以及 GlusterFS 的儲存節點：
- Node 1: `192.168.1.101` (Hostname: `node1`)
- Node 2: `192.168.1.102` (Hostname: `node2`)
- Node 3: `192.168.1.103` (Hostname: `node3`)

> [!IMPORTANT]
> 請確保所有節點的防火牆已開啟對應的通訊埠（Swarm 需要 2377, 7946, 4789；GlusterFS 需要 24007-24008 以及 49152 以上的埠口），或在內網環境中暫時關閉防火牆進行測試。

---

## 1. 系統前置作業 (所有節點)

首先設定機器的 Hostname 與 `/etc/hosts` 以便彼此能夠互相解析名稱。

### 1.1 設定 Hostname
在對應的機器上執行：
```bash
# 在 Node 1 執行 (設定主機名稱為 node1)
hostnamectl set-hostname node1

# 在 Node 2 執行 (設定主機名稱為 node2)
hostnamectl set-hostname node2

# 在 Node 3 執行 (設定主機名稱為 node3)
hostnamectl set-hostname node3
```

### 1.2 設定 `/etc/hosts`
在**所有節點**編輯 `/etc/hosts` 檔案，加入以下內容確保內網互相解析無誤：
```bash
# 使用 echo 附加內容到 hosts 檔案中
# -e: 允許解析跳脫字元 (\n 換行)
# >>: 將輸出的內容附加到檔案結尾，而非覆蓋原有內容
echo -e "192.168.1.101 node1\n192.168.1.102 node2\n192.168.1.103 node3" >> /etc/hosts
```

---

## 2. GlusterFS 安裝與設定

GlusterFS 會將多台機器的本機儲存空間，組合成一個龐大的網路共享檔案系統。

### 2.1 安裝 GlusterFS (所有節點)

以下以 Ubuntu 系統為例：
```bash
# 1. 更新 apt 套件清單
# apt-get update: 從軟體源抓取最新的套件列表
sudo apt-get update

# 2. 安裝軟體屬性共通套件，用來管理 PPA (Personal Package Archive) 來源
sudo apt-get install -y software-properties-common

# 3. 加入 GlusterFS 的官方 PPA (此處以版本 9 為例)
# --yes: 自動確認加入，不需手動按 Enter
sudo add-apt-repository --yes ppa:gluster/glusterfs-9

# 4. 再次更新清單並安裝 glusterfs-server 伺服器端套件
sudo apt-get update
sudo apt-get install -y glusterfs-server

# 5. 啟動 GlusterFS 服務並設定開機自動啟動
# systemctl enable: 設定為開機自動啟動
# --now: 除了設定開機啟動外，立即啟動該服務
sudo systemctl enable --now glusterd
```

### 2.2 建立 Trusted Storage Pool (僅在 Node 1 執行)

將另外兩個節點加入到 GlusterFS 的受信任儲存池叢集中。
```bash
# gluster peer probe <hostname>: 邀請其他節點加入叢集
gluster peer probe node2
gluster peer probe node3

# 檢查叢集狀態，應顯示 2 peers (不含自己) 且 State 狀態為 Connected
gluster peer status
```

### 2.3 建立儲存目錄 (所有節點)

在所有節點建立將用來作為 GlusterFS 磚塊 (Brick，即底層資料存放處) 的目錄。
```bash
# mkdir -p: 建立目錄，若上層目錄不存在則一併建立，不會報錯
sudo mkdir -p /gluster/data
```

### 2.4 建立 GlusterFS Volume (僅在 Node 1 執行)

建立一個 Replication (複製) 模式的 Volume，資料會自動同步到三個節點上，達成高可用性。
```bash
# gluster volume create: 建立新的磁碟區 (Volume)
# swarm-vol: 我們自訂的 Volume 名稱
# replica 3: 複本數為 3，代表同一份資料會在這 3 個節點都各存一份
# node1:/gluster/data ... : 指定三個節點與對應的本機儲存路徑 (Brick)
# force: 強制建立 (當 Brick 建立在 root '/' 檔案系統的同一個分區時會跳出警告，需加此參數)
gluster volume create swarm-vol replica 3 \
  node1:/gluster/data \
  node2:/gluster/data \
  node3:/gluster/data force

# 啟動剛建立的 Volume 讓其可被掛載
gluster volume start swarm-vol

# 檢查 Volume 狀態，確認 Status 為 Started
gluster volume info
```

### 2.5 在所有節點掛載 GlusterFS Volume (所有節點)

將 GlusterFS 掛載到本機目錄，這是為了讓後續的 Docker Swarm 可以輕易使用本機路徑來存取。
```bash
# 建立本機的掛載點目錄
sudo mkdir -p /mnt/glusterfs

# 將網路上的 GlusterFS Volume 掛載到本地的 /mnt/glusterfs
# mount -t glusterfs: 指定掛載檔案系統的類型為 glusterfs
# node1:swarm-vol: 來源位址 (填任何一個叢集內的節點都可以) 以及 Volume 名稱
# /mnt/glusterfs: 目標掛載路徑
sudo mount -t glusterfs node1:swarm-vol /mnt/glusterfs
```

> [!TIP]
> 建議將掛載設定寫入 `/etc/fstab`，確保重開機後會自動掛載。
> 
> **【高可用性最佳實踐】**
> 如果三個節點都填寫 `swarm-1:/swarm-vol`，雖然**可以運作**，但會產生一個「單點故障 (SPOF)」的隱患：萬一某天某個節點重開機時，剛好 `swarm-1` 處於停機狀態，該節點的 `/etc/fstab` 就會因為連不上 `swarm-1` 而導致開機掛載失敗。
> 
> 由於我們是將儲存與運算放在同一台機器上 (Hyperconverged)，強烈建議改用以下兩種方式之一來填寫 `/etc/fstab`：
> 
> **寫法 A (推薦)：各自連線本機的 Gluster daemon**
> 讓每個節點都指向自己，這樣完全不依賴別人：
> `echo 'localhost:/swarm-vol /mnt/glusterfs glusterfs defaults,_netdev 0 0' >> /etc/fstab`
> 
> **寫法 B：加入備援伺服器參數**
> 萬一首選伺服器掛了，會自動嘗試連線後面的伺服器：
> `echo 'swarm-1:/swarm-vol /mnt/glusterfs glusterfs defaults,_netdev,backup-volfile-servers=swarm-2:swarm-3 0 0' >> /etc/fstab`
> 
> *註：`_netdev` 參數的作用是告訴 Linux 系統，這是一個依賴網路的磁碟，必須等網路服務完全啟動後才能執行掛載。*

---

## 3. Docker Swarm 安裝與設定

### 3.1 安裝 Docker (所有節點)
```bash
# curl -fsSL: 靜默且發生錯誤時隱藏輸出，下載官方 Docker 一鍵安裝腳本
# -o get-docker.sh: 將下載內容儲存為該檔名
curl -fsSL https://get.docker.com -o get-docker.sh

# 執行安裝腳本
sudo sh get-docker.sh

# 將當前使用者加入 docker 群組，避免日後執行 docker 指令每次都需輸入 sudo
# usermod: 修改使用者帳號屬性
# -aG: -a 代表附加 (append)，-G 代表群組，將使用者加入特定群組
sudo usermod -aG docker $USER
```
*(注意：將使用者加入群組後，需登出再登入，或是執行 `su - $USER` 才會生效)*

### 3.2 初始化 Docker Swarm (僅在 Node 1 執行)
我們將 Node 1 作為 Swarm 的 Manager (管理節點)。
```bash
# docker swarm init: 初始化 Swarm 叢集
# --advertise-addr: 指定對外廣播的 IP (此處為 Node 1 的內網 IP)，其他節點將透過此 IP 與其通訊
docker swarm init --advertise-addr 192.168.1.101
```
執行後，終端機會輸出一串包含 `docker swarm join --token ...` 的指令。**請務必複製這段指令**。

### 3.3 加入 Swarm 叢集 (在 Node 2, Node 3 執行)

將剛剛複製的指令貼到 Node 2 與 Node 3 上執行，讓它們作為 Worker (工作節點) 加入：
```bash
# docker swarm join: 將節點加入現有的 Swarm 叢集
# --token: 叢集的驗證權杖 (Manager 產生)
# 192.168.1.101:2377: Manager 節點的 IP 與 Swarm 叢集預設的管理通訊埠 (2377)
docker swarm join --token SWMTKN-1-xxxxxxxxxxxxxxxxx 192.168.1.101:2377
```

### 3.4 驗證 Swarm 狀態 (僅在 Node 1 執行)
```bash
# 查看叢集中的所有節點狀態，應可看到三個節點且 STATUS 為 Ready
docker node ls
```

---

## 4. 部署具備持久化儲存的服務

現在我們利用掛載好的 GlusterFS 目錄 (`/mnt/glusterfs`) 作為 Docker 服務的持久化儲存 (Bind Mount)。即使容器在不同節點飄移，資料依然保持同步。

### 4.1 建立 Nginx Web 服務 (在 Node 1 執行)
```bash
# docker service create: 在 Swarm 叢集中建立新的服務
# --name my-web: 將此服務命名為 my-web
# --replicas 3: 設定要啟動 3 個容器實例 (Task)，Swarm 排程器會自動分配到三個節點上
# --publish published=8080,target=80: Routing Mesh 機制，將所有本機的 8080 埠口流量，導向至容器內的 80 埠口
# --mount type=bind,source=/mnt/glusterfs,target=/usr/share/nginx/html: 
#   使用 bind mount 類型掛載目錄。
#   source: 指向本機的路徑 (因為我們在所有節點都掛載了 GlusterFS 到這，所以資料是相同的)
#   target: 容器內部的路徑 (Nginx 預設網頁讀取目錄)
# nginx:latest: 指定使用的映像檔
docker service create \
  --name my-web \
  --replicas 3 \
  --publish published=8080,target=80 \
  --mount type=bind,source=/mnt/glusterfs,target=/usr/share/nginx/html \
  nginx:latest
```

### 4.2 測試資料持久化與高可用性

在 Node 1 產生一個測試用的網頁檔案：
```bash
# 將字串寫入 GlusterFS 掛載目錄下的 index.html
# tee: 讀取標準輸入並寫入檔案 (配合 sudo 提升寫入權限)
echo "<h1>Hello from Docker Swarm & GlusterFS</h1>" | sudo tee /mnt/glusterfs/index.html
```

開啟瀏覽器或使用 `curl` 訪問**任何一個節點**的 8080 埠：
```bash
# 由於 Swarm Routing Mesh 以及 GlusterFS 的資料同步
# 您訪問叢集內任何一個節點的 8080 埠，都會看到相同的網頁內容
curl http://192.168.1.101:8080
curl http://192.168.1.102:8080
curl http://192.168.1.103:8080
```
**結論**：
無論 Nginx 容器因為重啟或故障，被 Swarm 重新分配到哪一個節點上執行，它都能透過本機的 `/mnt/glusterfs` 讀取到底層由 GlusterFS 負責同步的相同檔案，完美實現了容器的高可用性與資料持久化！

---

## 5. 常見問題與除錯 (Troubleshooting)

### 5.1 GlusterFS 掛載失敗
若在執行 `mount -t glusterfs ...` 時遇到 `Mount failed. Check the log file for more details.` 錯誤，請依序進行以下排查：

#### 步驟 1：檢查詳細日誌 (Log)
```bash
# 使用 tail 顯示檔案最後 50 行的內容，查看最新的掛載錯誤日誌
# /var/log/glusterfs/mnt-glusterfs.log 為預設掛載日誌路徑
sudo tail -n 50 /var/log/glusterfs/mnt-glusterfs.log
```
- 若出現 `Transport endpoint is not connected` 或 `Connection refused`，多為網路/防火牆阻擋或名稱解析失敗。
- 若出現 `Volume ... does not exist`，請確認 Volume 是否已建立且啟動。

#### 步驟 2：確認 Hostname 名稱解析
```bash
# 測試是否能正確解析並連通目標主機
# -c 4: 傳送 4 個 ICMP 封包後自動停止
ping -c 4 swarm-1
```
- 若無法連通，請編輯 `/etc/hosts` 檔案，確保已正確加入目標主機名稱 (如 `swarm-1`) 與其 IP 位址的對應。
- **快速測試法**：嘗試直接在掛載指令中使用目標節點的 IP (如 `sudo mount -t glusterfs 192.168.1.101:swarm-vol /mnt/glusterfs`)。若成功，即代表純粹是 DNS/hosts 名稱解析未設定好。

#### 步驟 3：檢查 Volume 狀態
```bash
# 查看所有 GlusterFS Volume 的詳細狀態
sudo gluster volume info
```
- 確保輸出中的 `Status` 欄位顯示為 `Started`。
- 若為 `Created` 但未啟動，請執行 `sudo gluster volume start <volume-name>` 來手動啟動。

#### 步驟 4：確認防火牆規則 (TCP Port 通訊)
GlusterFS 用戶端在掛載時，需要與伺服器的多個埠口通訊。請在掛載失敗的機器上，使用 `nc` (Netcat) 測試目標主機的 Port 是否暢通：
```bash
# nc: Netcat 網路測試工具
# -z: 只進行掃描不發送資料 (Zero-I/O mode)
# -v: 顯示詳細連線輸出 (Verbose)
# 24007: 測試 Gluster Daemon 預設通訊埠
nc -zv swarm-1 24007

# 49152: 測試 Brick 的傳輸通訊埠 (通常從 49152 開始遞增)
nc -zv swarm-1 49152
```
- 若顯示 `Connection refused` 或 Timeout，代表防火牆已將其阻擋。
- **解決方式 (以 UFW 為例)**：至伺服器端執行 `sudo ufw allow 24007/tcp` 與 `sudo ufw allow 49152:49160/tcp` 來開放相關埠口。

### 5.2 Docker Service 報錯 "bind source path does not exist"
若在執行 `docker service create` 時遇到錯誤：`invalid mount config for type "bind": bind source path does not exist: /mnt/glusterfs/nginx/html`，代表 Swarm 準備將容器派發到某個節點上時，發現該節點的本機上沒有這個資料夾。這通常是以下兩個原因所致：

#### 原因 1：宿主機上的目錄尚未手動建立
與傳統 `docker run -v` 會自動幫您建立空資料夾的行為不同，Docker Swarm 在使用 `--mount type=bind` 時，**非常嚴格要求來源路徑 (Source path) 必須已經存在**。
**【解決方式】**：
在建立服務之前，請先確保該目錄已經建立：
```bash
# 預先在 GlusterFS 掛載點內建立所需的路徑
sudo mkdir -p /mnt/glusterfs/nginx/html
```
> **提示**：因為您建立在 GlusterFS 的掛載點內，只要在 Manager 節點執行一次，GlusterFS 就會自動同步到所有其他節點。

#### 原因 2：某個 Worker 節點忘記掛載 GlusterFS
如果目錄明明已經建立了，卻依然報錯，這是因為 Swarm 排程器剛好把這個 Nginx 容器分配到了 **Node 2** 或 **Node 3** 上，而剛好該節點**尚未掛載 GlusterFS** 到 `/mnt/glusterfs`，導致 Docker 引擎找不到路徑。
**【解決方式】**：
請登入所有參與叢集的節點 (特別是 Worker 節點)，並檢查是否有掛載：
```bash
# 查看所有掛載狀態，確認清單中是否有 /mnt/glusterfs
df -h | grep glusterfs

# 若沒有掛載，請立刻補掛載 (參考步驟 2.5)
sudo mkdir -p /mnt/glusterfs
sudo mount -t glusterfs node1:swarm-vol /mnt/glusterfs
```
