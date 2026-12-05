# Port規劃
+ 作者: HsiupoYeh
+ 更新日期: 2026-12-05

### 常見保留／系統服務 Port
> 以下為作業系統、NAS 與常見服務預設使用的 Port，自訂程式應盡量避開。

#### 一、標準網路服務（0–1023）

| Port | 協定 | 常見用途 | 備註 |
|---|---|---|---|
| 20、21 | TCP | FTP 資料／控制 | 明文，建議改用 SFTP |
| 22 | TCP | SSH／SFTP | 遠端管理 |
| 23 | TCP | Telnet | 明文，不建議 |
| 25 | TCP | SMTP | 郵件寄送 |
| 53 | TCP/UDP | DNS | |
| 67、68 | UDP | DHCP | |
| 69 | UDP | TFTP | |
| 80 | TCP | HTTP | 網頁服務預設，常被 Web Server 使用 |
| 110 | TCP | POP3 | |
| 111 | TCP/UDP | rpcbind | NFS 相關 |
| 123 | UDP | NTP | 時間同步 |
| 135 | TCP | Windows RPC | |
| 137–139 | TCP/UDP | NetBIOS | 舊式 Windows 分享 |
| 143 | TCP | IMAP | |
| 161、162 | UDP | SNMP | |
| 389 | TCP/UDP | LDAP | |
| 443 | TCP | HTTPS | 加密網頁服務預設，常被 Web Server 使用 |
| 445 | TCP | SMB | Windows 檔案分享 |
| 465 | TCP | SMTPS | |
| 514 | UDP | Syslog | |
| 587 | TCP | SMTP Submission | |
| 636 | TCP | LDAPS | |
| 873 | TCP | rsync | Synology 備份常用 |
| 990 | TCP | FTPS | |
| 993 | TCP | IMAPS | |
| 995 | TCP | POP3S | |

#### 二、遠端管理與 VPN

| Port | 協定 | 常見用途 |
|---|---|---|
| 22 | TCP | SSH |
| 3389 | TCP | Windows RDP |
| 5900–5903 | TCP | VNC |
| 5985、5986 | TCP | WinRM |
| 1723 | TCP | PPTP VPN |
| 1701 | UDP | L2TP VPN |
| 1194 | UDP | OpenVPN |
| 51820 | UDP | WireGuard |
| 21115 | TCP | RustDesk：NAT 類型測試（hbbs） |
| 21116 | TCP/UDP | RustDesk：ID 註冊／心跳／連線（hbbs） |
| 21117 | TCP | RustDesk：Relay 中繼（hbbr） |
| 21118、21119 | TCP | RustDesk：Web Client（選用） |
| 21114 | TCP | RustDesk Server Pro：HTTP API（Pro 版選用） |

#### 三、Synology NAS／套件

| Port | 協定 | 常見用途 | 備註 |
|---|---|---|---|
| 5000 | TCP | DSM HTTP | 容易與 Flask 等開發服務衝突 |
| 5001 | TCP | DSM HTTPS | |
| 5005、5006 | TCP | WebDAV／WebDAV HTTPS | |
| 6690 | TCP | Synology Drive | |
| 2049 | TCP/UDP | NFS | |
| 3260 | TCP | iSCSI | |
| 2375、2376 | TCP | Docker API | 若啟用才占用 |
| 6281 | TCP | Hyper Backup Vault | |
| 9900 | TCP | Surveillance Station | 依套件版本／設定 |

> 套件連接埠會依安裝的套件與設定不同，實際仍以 DSM 顯示為準。

#### 四、開發與應用程式常用

| Port | 協定 | 常見用途 |
|---|---|---|
| 3000 | TCP | Node／React／Next 開發、Grafana |
| 3001 | TCP | 備用開發埠 |
| 4000 | TCP | 一般開發伺服器 |
| 4200 | TCP | Angular |
| 5000 | TCP | Flask／.NET（**與 DSM 5000 衝突**） |
| 5173 | TCP | Vite |
| 8000 | TCP | Django／Python `http.server` |
| 8080 | TCP | Tomcat／反向代理／備用 HTTP |
| 8081 | TCP | 備用 |
| 8443 | TCP | 備用 HTTPS |
| 8888 | TCP | Jupyter |
| 9000 | TCP | PHP-FPM／Portainer／SonarQube |
| 9090 | TCP | Prometheus／Cockpit |
| 1234 | TCP | LM Studio 本機 LLM API（OpenAI 相容，可變更） |

#### 五、資料庫與中介軟體

| Port | 協定 | 常見用途 |
|---|---|---|
| 1433 | TCP | Microsoft SQL Server |
| 1521 | TCP | Oracle |
| 3306 | TCP | MySQL／MariaDB |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 27017、27018 | TCP | MongoDB |
| 9200、9300 | TCP | Elasticsearch |
| 11211 | TCP/UDP | Memcached |
| 5672、15672 | TCP | RabbitMQ |
| 1883、8883 | TCP | MQTT |
| 9092 | TCP | Kafka |
| 2181 | TCP | ZooKeeper |

#### 六、多媒體與其他

| Port | 協定 | 常見用途 |
|---|---|---|
| 1080 | TCP | SOCKS Proxy |
| 3128 | TCP | Squid Proxy |
| 32400 | TCP | Plex |
| 8096、8920 | TCP | Jellyfin |
| 51413 | TCP | Transmission |
| 10000 | TCP | Webmin |

#### 七、保留與動態 Port

- **0–1023**：Well-known，通常需系統權限。
- **1024–49151**：Registered，應用程式常用。
- **49152–65535**：動態／暫時埠（Windows）；Linux 常見 **32768–60999**。
- 自訂常駐程式預設使用「年月 + 流水號」規則，上限 **32767**；並避開上述清單與動態範圍。

---

### 我的自訂程式使用 Port

> **預設首選**：年月 + 流水號。自訂程式優先使用此規則；不足或衝突時才改用其他區塊。
> 可用上限為 **32767**，不使用 32768 以上（多數系統的動態 Port 範圍）。

#### 選用規則：年月 + 流水號

- 格式：`YYMM` + 1 位流水號（0–9）
- 2026 年 12 月：`26120`–`26129`
- 2027 年 01 月：`27010`–`27019`
- 流水號 `0` 保留給主要服務，`1`–`9` 給附屬服務
- 跨月開發的程式，以「開始開發月份」為準
- 同月多個專案依流水號遞增，並登記於下表

> 限制：
> - 上限 **32767**：本規則適用到 **2032 年 12 月**（`32120`–`32129`）；2033 年起 `33xxx` 會超過上限，屆時需調整規則。
> - 每月只有 10 個 Port，不足時請改用專案區塊或另訂規則。
> - 此區間不在多數系統的動態 Port 範圍內，但仍須確認實際未被占用。

| Port | 協定 | 程式／服務 | 用途 | 備註 |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
