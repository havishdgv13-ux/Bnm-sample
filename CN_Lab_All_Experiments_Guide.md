# Computer Networks Lab — Complete Detailed Exam Guide (`exp1`, `exp2`, `exp3`, `exp8`, `exp10`)

> **Exam-Ready Reference** for all 5 files in `e:\Downloads\New folder`, with **complete step-by-step instructions, explanations, expected outputs, troubleshooting, and viva/observation answers** for **Exp 1**, **Exp 2**, and **Exp 3**.

---

## Experiment 1 (`exp1.pdf`): Wireshark — HTTP, HTTPS & TCP 3-Way Handshake

### Aim & Concept
- **HTTP (Port 80):** Transfers web pages in **plain text** (unencrypted), so anyone capturing packets on the network can read the entire HTML content.
- **HTTPS (Port 443):** Uses **TLS/SSL encryption** on top of TCP, so the application payload appears as unreadable encrypted data in Wireshark.
- **TCP 3-Way Handshake:** Before any HTTP/HTTPS data is sent, TCP establishes a connection in 3 steps:
  1. Client → Server: **`SYN`** (`SYN = 1`)
  2. Server → Client: **`SYN + ACK`** (`SYN = 1, ACK = 1`)
  3. Client → Server: **`ACK`** (`ACK = 1`)

---

### Task 1: Capture & Analyze HTTP Application Data (`http://www.example.com`)
1. Open a **new web browser window or tab**.
2. **Clear browser cache, cookies, and temporary files:**
   - Press `Ctrl + Shift + Delete` → select **Cached Web Content / Cookies** → click **Clear Now**.
   - *(Why? If the page is cached, the browser won't send a fresh HTTP GET to the server.)*
3. Open **Wireshark** → double-click your active network interface (**Wi-Fi** or **Ethernet**) to start capturing.
4. In the browser address bar, type:
   ```text
   http://www.example.com
   ```
   and press `Enter`. Wait for the page to load completely.
5. **Close the browser window or tab**.
6. Go back to **Wireshark** and click the **Red Square (Stop)** button.
7. In the **Display Filter** bar at the top, type:
   ```text
   http
   ```
   and press `Enter`.
8. Look for the packet with Info: **`HTTP/1.1 200 OK (text/html)`** and click on it.
9. View the plain-text HTML in either of two ways:
   - **Method A (Packet Details Pane):** Expand **Line-based text data** at the bottom — the entire HTML of `example.com` is clearly readable.
   - **Method B (Follow Stream):** Right-click **`HTTP/1.1 200 OK (text/html)`** → **Follow → HTTP Stream** (or **TCP Stream**) — the entire request and HTML response are visible in plain text.
10. **Observation / Conclusion:** Since the entire HTML page is visible in plain text without any decryption, **HTTP is not secure**.
11. **Screenshot:** Capture Wireshark showing `http` filter + `200 OK` + Line-based text data / Follow HTTP Stream.

---

### Task 1B: Show TCP 3-Way Handshake in HTTP
1. Open a new browser tab and clear cache/cookies (`Ctrl + Shift + Delete`).
2. Start **Wireshark** capture on your active interface.
3. Navigate to `http://www.example.com`, let it load, close the tab, and **Stop** Wireshark.
4. Apply filter `http`.
5. Right-click on the **`GET / HTTP/1.1`** (or `200 OK`) packet → **Follow → TCP Stream** (note the stream filter `tcp.stream eq <N>` in the Wireshark filter bar, then close the Follow popup).
6. Now you will see all TCP packets for that connection. Inspect the **very first 3 packets**:
   - **Packet 1 — `SYN` Message:**
     - Click Packet 1 → in the middle pane, expand **Transmission Control Protocol → Flags**.
     - Verify **`Syn: Set (1)`** (`SYN` flag = `1`, `ACK` = `0`).
   - **Packet 2 — `SYN + ACK` Message:**
     - Click Packet 2 → expand **Transmission Control Protocol → Flags**.
     - Verify **`Acknowledgment: Set (1)`** and **`Syn: Set (1)`**.
   - **Packet 3 — `ACK` Message:**
     - Click Packet 3 → expand **Transmission Control Protocol → Flags**.
     - Verify **`Acknowledgment: Set (1)`** (`ACK` flag = `1`, `SYN` = `0`).
7. **Screenshot:** Take screenshots with **TCP → Flags** expanded for `SYN`, `SYN+ACK`, and `ACK`.

---

### Task 2: Capture & Analyze HTTPS Application Data (`https://www.example.com`)
1. Open a new browser window/tab and clear cache/cookies (`Ctrl + Shift + Delete`).
2. Start **Wireshark** capture on your active interface.
3. Navigate to:
   ```text
   https://www.example.com
   ```
   *(Notice **`https://`** instead of `http://`.)*
4. Close the browser tab and **Stop** Wireshark capture.
5. In the Wireshark display filter bar, type:
   ```text
   ssl or tcp.port == 443
   ```
   *(In newer Wireshark versions, you can also use `tls`.)*
6. Click on a packet labeled **`TLSv1.2`** (or `TLSv1.3`) **`Application Data`**.
7. Expand **Transport Layer Security → TLSv1.2 Record Layer: Application Data** → click **Encrypted Application Data**.
8. **Observation / Conclusion:** The message payload is **encrypted** (random hexadecimal/gibberish bytes, not readable HTML). Hence **HTTPS is secure**.
9. **Screenshot:** Capture Wireshark showing `TLS Application Data` with encrypted payload.

---

### Task 3: Show TCP 3-Way Handshake in HTTPS
1. Clear browser cache (`Ctrl + Shift + Delete`), start Wireshark, visit `https://www.example.com`, close tab, and **Stop** capture.
2. Apply filter `ssl` (or `tls`).
3. Right-click a **`TLSv1.2 Application Data`** packet → **Follow → TCP Stream** (close the stream popup so `tcp.stream eq <N>` stays in the filter bar).
4. Inspect the **first 3 packets** of the stream (before `Client Hello`):
   - **Packet 1 (`SYN`):** Expand **TCP → Flags** → **`Syn` = `1`**.
   - **Packet 2 (`SYN+ACK`):** Expand **TCP → Flags** → **`Ack` = `1`**, **`Syn` = `1`**.
   - **Packet 3 (`ACK`):** Expand **TCP → Flags** → **`Ack` = `1`**.
5. **Screenshot:** Capture the 3-way handshake packets with `Flags` expanded.

---
---

## Experiment 2 (`exp2.pdf`): Lab 3 — HTTP Persistent & Non-Persistent Connections

### Aim & Concept
- **Non-Persistent HTTP (HTTP/1.0 style):** Each object (HTML file + each of the 10 images) requires a **separate TCP connection** (11 TCP 3-way handshakes total). Higher latency and slower page load.
- **Persistent HTTP (HTTP/1.1 Keep-Alive):** Multiple objects are fetched over **reused TCP connections** (controlled by `network.http.max-persistent-connections-per-server` in Firefox). Fewer handshakes → faster load time up to an optimal concurrency limit.

### Setup Topology
- **2 Ubuntu VMs** in VirtualBox / VMware (connected via Host-Only or Internal Network):
  - **Server VM:** `172.16.10.1/24`
  - **Client VM:** `172.16.10.2/24`

---

### Server-Side Procedure (On Server VM)

#### Step 1: Check & Start Apache2 Web Server
```bash
sudo service apache2 start
sudo service apache2 status
# Alternative: sudo systemctl status apache2
```
- **Expected Output:** `Active: active (running)` in green.
- **Verify locally:** Open browser on Server VM and visit `http://localhost` — you should see the Apache2 Ubuntu Default Page.

#### Step 2: Configure Static IP Address
1. Find your network interface name (e.g., `enp0s3`, `ens33`, or `enps0`):
   ```bash
   ip addr
   ```
2. Assign `172.16.10.1/24` to that interface:
   ```bash
   sudo ip addr add 172.16.10.1/24 dev enp0s3
   sudo ip addr
   ```
3. On the **Client VM**, assign `172.16.10.2/24` and test connectivity:
   ```bash
   sudo ip addr add 172.16.10.2/24 dev enp0s3
   ping -c 3 172.16.10.1
   ```
   - *(Note: If the IP fluctuates, open Ubuntu Network icon → **Edit Connections** → IPv4 Settings → **Manual** → Address `172.16.10.1`, Netmask `255.255.255.0`.)*

#### Step 3: Edit `/etc/apache2/apache2.conf`
```bash
cd /etc/apache2
sudo nano /etc/apache2/apache2.conf
```
Scroll down to the KeepAlive section and set:
```apache
Timeout 300
KeepAlive On
MaxKeepAliveRequests 2
KeepAliveTimeout 5
```
- Save and exit `nano`: press `Ctrl + O`, then `Enter`, then `Ctrl + X`.
- *(Tip: `MaxKeepAliveRequests 2` is shown in the lab manual; if you test 4, 6, 8, 10 persistent connections and want Apache to keep connections open for more objects without closing after 2 requests, you can set `MaxKeepAliveRequests 100`.)*
- **Restart Apache2** to apply changes:
  ```bash
  sudo service apache2 restart
  ```

#### Step 4: Store 10 Images (`>2MB` each) & Create `/var/www/html/a.html`
1. Copy 10 images (`1.jpeg` through `10.jpeg`, each **> 2 MB**) into `/var/www/html`:
   ```bash
   cd /var/www/html
   ls -lh
   ```
2. Grant read/execute permissions so the client doesn't get `403 Forbidden`:
   ```bash
   sudo chmod 755 /var/www/html/*
   ```
3. Create `a.html`:
   ```bash
   sudo gedit a.html   # or: sudo nano a.html
   ```
   Paste the exact HTML:
   ```html
   <!DOCTYPE html>
   <html>
   <body>
     <h2>images gallery</h2>
     <img src="1.jpeg" alt="img1" style="width:304px;height:228px;">
     <img src="2.jpeg" alt="img2" style="width:304px;height:228px;">
     <img src="3.jpeg" alt="img3" style="width:304px;height:228px;">
     <img src="4.jpeg" alt="img4" style="width:304px;height:228px;">
     <img src="5.jpeg" alt="img5" style="width:304px;height:228px;">
     <img src="6.jpeg" alt="img6" style="width:304px;height:228px;">
     <img src="7.jpeg" alt="img7" style="width:304px;height:228px;">
     <img src="8.jpeg" alt="img8" style="width:304px;height:228px;">
     <img src="9.jpeg" alt="img9" style="width:304px;height:228px;">
     <img src="10.jpeg" alt="img10" style="width:304px;height:228px;">
   </body>
   </html>
   ```
   Save and close.

---

### Client-Side Procedure (On Client VM)

#### Part 1: Non-Persistent Connection (`0`)
1. Open **Firefox** → type **`about:config`** in the address bar → click **Accept the Risk and Continue**.
2. Search for **`persistent`**.
3. Double-click **`network.http.max-persistent-connections-per-server`** and set its value to **`0`** *(and if a persistent-settings boolean appears, set it to `false`)*.
4. **Clear Firefox Cache** (`Ctrl + Shift + Delete` → check *Cache* → Clear Now).
5. Open **Wireshark** (on Server or Client capturing the `enp0s3` interface) and **Start** capture.
6. In Firefox, open:
   ```text
   http://172.16.10.1/a.html
   ```
   Wait until all 10 images finish loading.
7. **Stop Wireshark** and apply display filter:
   ```text
   http
   ```
8. **Calculate Load Time:**
   - Note the `Time` of the **first `GET /a.html`** packet ($t_1$).
   - Note the `Time` of the **last `HTTP/1.1 200 OK`** packet for `10.jpeg` ($t_2$).
   - $\text{Total Load Time} = t_2 - t_1$.
9. **Take Screenshot 1:** Wireshark showing `http` filter with `a.html` and all 10 images.

#### Part 2: Persistent Connections (`2, 4, 6, 8, 10`)
1. In Firefox `about:config`, set **`network.http.max-persistent-connections-per-server`** = **`2`** *(and set persistent-settings to `true` if applicable)*.
2. **Clear Firefox Cache** (`Ctrl + Shift + Delete`).
3. **Start a fresh Wireshark capture** (discard previous capture).
4. Open `http://172.16.10.1/a.html` in Firefox and wait for all 10 images to load.
5. **Stop Wireshark**, filter `http`, compute $t_{\text{last}} - t_{\text{first}}$ *(example from lab manual: `4.241013689 - 3.915242469 = 0.325771229 s`)*.
6. **Take Screenshot** of the Wireshark capture.
7. **Repeat steps 1–6** for values **`4`**, **`6`**, **`8`**, and **`10`**.

#### Observation Table & Conclusion
| Mode | `max-persistent-connections-per-server` | First GET ($t_1$) | Last 200 OK ($t_2$) | Load Time ($t_2 - t_1$) |
| :--- | :---: | :---: | :---: | :---: |
| Non-Persistent | `0` | *record* | *record* | *highest* |
| Persistent | `2` | *record* | *record* | *lower* |
| Persistent | `4` | *record* | *record* | *lower* |
| Persistent | `6` | *record* | *record* | *optimal / lowest* |
| Persistent | `8` | *record* | *record* | *record* |
| Persistent | `10` | *record* | *record* | *record* |

- **Conclusion:** Non-persistent connections open a new TCP connection per object (slowest). Persistent connections reuse TCP connections, reducing load time. The **optimal number of persistent connections** is the value that gives the **lowest load time** (typically `6` or `8`–`10`).

---
---

## Experiment 3 (`exp3.pdf`): Lab 4 — HTTP Headers (Basic Auth, Cookies & Conditional GET)

### Aim & Concept
This experiment demonstrates three core HTTP header mechanisms between Firefox and Apache2:
1. **Authentication (`Authorization: Basic` & `WWW-Authenticate`):** Protects pages with username/password; proves Basic Auth uses **Base64 encoding, NOT encryption**.
2. **Cookies (`Set-Cookie` & `Cookie`):** Server sets a cookie with `Set-Cookie`; browser stores it and sends it back on future requests using `Cookie`.
3. **Conditional GET (`If-Modified-Since` & `Last-Modified`):** Browser checks if a cached object changed; server replies **`304 Not Modified`** (no body) if unchanged, or **`200 OK`** (full body) if modified.

---

### Part 1: Password Authentication (`Authorization: Basic`)

#### Step 1: Install Apache2 & `apache2-utils`, Start Service
```bash
sudo apt-get update
sudo apt-get install apache2 apache2-utils -y
sudo service apache2 start
sudo service apache2 status
```

#### Step 2: Create Password File (`.htpasswd`)
```bash
sudo htpasswd -c /etc/apache2/.htpasswd seed
```
- Enter **`root123`** when asked for `New password:` and `Re-type new password:`.
- Verify the file:
  ```bash
  sudo cat /etc/apache2/.htpasswd
  ```

#### Step 3: Configure Authentication in `/etc/apache2/sites-available/000-default.conf`
```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```
Add the following `<Directory "/var/www/html">` block **inside** `<VirtualHost *:80>`:
```apache
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    <Directory "/var/www/html">
        AuthType Basic
        AuthName "RESTRICTED"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>
</VirtualHost>
```
Save (`Ctrl+O`, `Enter`, `Ctrl+X`) and restart Apache2:
```bash
sudo service apache2 restart
```
*(If restart fails, run `sudo apache2ctl configtest` to check for syntax typos.)*

#### Step 4: Capture Login & Decode Base64 in Wireshark
1. Open **Firefox** and **clear history/cache** (`Ctrl + Shift + Delete`).
2. Start **Wireshark** (capture on `lo` / `any`, display filter: `http` or `ip.addr == 127.0.0.1`).
3. Visit `http://localhost` in Firefox.
4. A popup **"Authentication Required"** appears (`"RESTRICTED"`). Enter:
   - **User Name:** `seed`
   - **Password:** `root123`
   - Click **OK**.
5. Stop Wireshark and inspect the `http` packets:
   - **Packet 1 (`GET /`):** Sent without credentials → Server responds **`HTTP/1.1 401 Unauthorized`** with `WWW-Authenticate: Basic realm="RESTRICTED"`.
   - **Packet 2 (`GET /`):** Browser retries with **`Authorization: Basic c2VlZDpyb290MTIz`** → Server responds **`HTTP/1.1 200 OK`**.
6. Right-click the 2nd `GET /` packet → **Follow → TCP Stream** → copy the Base64 string after `Basic `.
7. Decode it in the terminal:
   ```bash
   echo c2VlZDpyb290MTIz | base64 -d
   ```
   **Output:** `seed:root123`
8. **Conclusion:** HTTP Basic Auth transmits credentials in **Base64**, which is encoding, not encryption. Always use **HTTPS (SSL/TLS)** or token-based authentication (OAuth/Digest) in production.

---

### Part 2: Cookie Setting (`Set-Cookie` & `Cookie`)

#### Step 1: Create `/var/www/html/one.php`
```bash
cd /var/www/html
sudo nano one.php
```
Paste the exact PHP + HTML code (`setcookie()` must be at the top before `<html>`):
```php
<?php
  setcookie("namecookie", "network", time() + 123);
  setcookie("nickname", "work");
?>
<html>
<body>
  <img src="images/1.jpg" width="300" height="300" title="password">
</body>
</html>
```
Set permissions and verify image exists:
```bash
sudo chmod 755 /var/www/html/one.php
# Make sure images/1.jpg exists (or change src to an existing image in /var/www/html)
```
*(Troubleshooting: If Firefox tries to download `one.php` instead of running it, install PHP for Apache: `sudo apt-get install php libapache2-mod-php -y && sudo service apache2 restart`.)*

#### Step 2: Capture & Inspect Cookies
1. **Start Wireshark** *before* accessing `one.php` for the first time.
2. Open `http://localhost/one.php` in Firefox (enter `seed` / `root123` if prompted).
3. **Inspect Cookies in Firefox:**
   - **Method 1 (Preferences):** Open `about:preferences` → search `cookies` → click **Manage Data...** → verify `localhost` shows **2 cookies**.
   - **Method 2 (Storage Inspector):** Press `F12` → **Storage** tab → expand **Cookies → `http://localhost`** → see:
     - `namecookie` = `network` (Expires in +123 seconds)
     - `nickname` = `work` (Expires: `Session`)
4. **Compare 1st GET vs 2nd GET in Wireshark (Follow → TCP Stream):**
   - **1st Request:** Browser sends `GET /one.php` (no `Cookie:` header). Server responds `HTTP/1.1 200 OK` with:
     - `Set-Cookie: namecookie=network; expires=...; Max-Age=123`
     - `Set-Cookie: nickname=work`
   - **2nd Request (Reload page with `Ctrl + R`):** Browser sends:
     - `Cookie: namecookie=network; nickname=work`
5. **Observation (When Cookie is Removed):** If you remove cookies in `about:preferences → Manage Data...` and reload `one.php`, the browser sends no `Cookie:` header and the server issues fresh `Set-Cookie:` headers again.

---

### Part 3: Conditional GET (`If-Modified-Since` & `304 Not Modified`)

#### Step 1: Capture Procedure
1. **Clear Firefox Cache:** `Tools → Clear Recent History` (or `Ctrl + Shift + Delete`) → check **Cache** → Clear Now.
2. **Start Wireshark** packet capture.
3. In Firefox, open:
   ```text
   http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file2.html
   ```
   *(A simple 5-line HTML page appears.)*
4. **Immediately reload the page** by pressing **`Ctrl + R`** (or clicking Refresh).
5. **Stop Wireshark** and apply display filter:
   ```text
   http
   ```

#### Step 2: Exact Exam Questions & Answers
1. **Inspect the 1st HTTP GET request. Do you see an `IF-MODIFIED-SINCE` line?**
   - **No.** Because the browser cache was empty, it requests the full file without a conditional header.
2. **Inspect the 1st server response. Did the server explicitly return the contents of the file? How can you tell?**
   - **Yes.** Status is **`HTTP/1.1 200 OK (text/html)`**, **`Content-Length: 371`**, **`Last-Modified: <timestamp>`**, and the full HTML body is visible in the packet payload / Follow TCP Stream.
3. **Inspect the 2nd HTTP GET request. Do you see an `IF-MODIFIED-SINCE` line? What follows it?**
   - **Yes.** It contains **`If-Modified-Since: <exact Last-Modified timestamp from 1st response>`**, telling the server: *"Only send the file if it has been modified after this date/time."*
4. **What HTTP status code and phrase is returned in the 2nd response? Did the server return the file contents?**
   - **`HTTP/1.1 304 Not Modified`**.
   - **No.** The cached version is still valid, so `Content-Length` is 0/absent and the packet contains only HTTP headers (no HTML/image bytes).
   - *(Tip for local images: If testing on a local image and you want to see `200 OK` again after `304 Not Modified`, run `sudo touch /var/www/html/images/1.jpg` to update its modification timestamp, then reload.)*

---
---

## Experiments 8 & 10 (`exp8.pkt` & `exp10.pkt`): Cisco Packet Tracer Files

> **Note:** `exp8.pkt` and `exp10.pkt` are Cisco Packet Tracer binary/encrypted simulation files. Open them directly in **Cisco Packet Tracer** to inspect their topologies and run simulations.

### Checklist for Running `.pkt` Files in Exam
1. Open **Cisco Packet Tracer** → **File → Open** → select `exp8.pkt` or `exp10.pkt`.
2. **Verify Device Configurations (Realtime Mode):**
   - **PCs / Laptops:** Click device → **Desktop → IP Configuration** → verify IPv4/IPv6 address, Subnet Mask, Default Gateway, and DNS Server (or confirm DHCP is enabled and assigned).
   - **Servers:** Click server → **Services** → verify **DHCP**, **DNS**, **HTTP**, or **Email (SMTP/POP3)** are turned **ON** and configured.
   - **Routers:** Click router → **CLI** → run `show ip interface brief` (or `show ipv6 interface brief`) and `show ip route` to verify all links are `up/up`.
3. **Run Simulation Mode:**
   - Click **Simulation** (bottom-right) → **Edit Filters** → select relevant protocols (**ICMP**, **ARP**, **DHCP**, **DNS**, **SMTP/POP3**).
   - Trigger traffic from a PC (**Command Prompt → `ping <target_IP>`**, **Web Browser**, or **Email → Send**) and click **Capture / Forward** to trace packets across switches/routers and capture screenshots.
