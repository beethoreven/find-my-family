# find-my-family

## 中文

「你在哪兒」：家人之間的位置分享。Android App 在背景回報位置，網頁與 App 在地圖上看到全家人，網頁後台可以回放每個人 24 小時的軌跡、管理家人名單。位置資料只存在自己的後端與資料庫，不交給第三方。

這個 repo 本身不部署，透過 git submodule 掛上各子系統；各子系統的設計與本機開發方式見它們自己的 README。因為三個子系統的網址與 Google 用戶端 ID 要互相填進彼此的設定，上線步驟集中寫在這裡（[上線 SOP](#上線-sop)）。

### 子系統

| 子系統 | Repo | 部署/產出 |
|---|---|---|
| Android App | [find-my-family-app](https://github.com/beethoreven/find-my-family-app) | APK（GitHub Release，直接安裝，不上 Play 商店） |
| 網頁與後台 | [find-my-family-web](https://github.com/find-my-family/find-my-family-web) | GitHub Pages |
| 後端 | [router-backend](https://github.com/beethoreven/router-backend) 的 `apps/find_my_family` | Render（與其他 App 共用一個服務，網址前綴 `/find-my-family`） |

### 使用方式

**第一次拿到全部程式碼：**
```bash
git clone --recurse-submodules https://github.com/beethoreven/find-my-family.git
```

**已經 clone 過，只是要把子模組抓齊：**
```bash
git submodule update --init --recursive
```

**更新某個子模組到它自己 repo 的最新版本：**
```bash
cd find-my-family-web
git pull origin main
cd ..
git add find-my-family-web
git commit -m "Update find-my-family-web submodule pointer"
```

meta repo 記的是每個子模組「指到哪一個 commit」，不是子模組的內容。子模組推了新版之後，沒有在這裡 `git add` 並提交，別人 clone 下來拿到的還是舊的那個 commit。

### 上線 SOP

照順序做。每一步開頭寫了「怎麼確認做過了」，做過的可以跳過。

#### Part 0. 開始前準備

- 帳號：GitHub、Google（用來建 Google Cloud 專案）、[Neon](https://console.neon.tech/)、[Render](https://dashboard.render.com/)（router-backend 已經部署在上面）。
- 工具：Git、Python 3（跑網頁的本機預覽）、Android Studio（內附 JDK 與 Android SDK；打包 App 用）。各子系統需要的版本寫在它們的 README。

#### Part A. 建立 GitHub repo 並推上去

確認做過了：`https://github.com/beethoreven/find-my-family-app`、`https://github.com/find-my-family/find-my-family-web`、`https://github.com/beethoreven/find-my-family` 三個網址都打得開。

1. 到 <https://github.com/account/organizations/new> 建一個免費的組織 `find-my-family`，網頁的 repo 放在它底下。GitHub Pages 的網址是「帳號或組織.github.io」，而瀏覽器的 `localStorage` 以這個來源區分、不看後面的路徑；網站有自己的來源，登入資料才不會和同一個帳號的其他網站共用。
   再到 <https://github.com/new> 建三個 **Public**、**空的**（不要勾 README、.gitignore、License）repo：`find-my-family-web` 的 **Owner** 選組織 `find-my-family`；`find-my-family-app`、`find-my-family` 的 **Owner** 選個人帳號。
2. 推兩個子 repo（各自在自己的資料夾提交過之後）：
   ```bash
   git -C find-my-family-app remote add origin https://github.com/beethoreven/find-my-family-app.git
   git -C find-my-family-app push -u origin main
   ```
   ```bash
   git -C find-my-family-web remote add origin https://github.com/find-my-family/find-my-family-web.git
   git -C find-my-family-web push -u origin main
   ```
3. router-backend 的修改照它的流程開 pull request 合進 `main`（合進去就會自動部署，見 Part D）。
4. 在 meta repo 掛上三個子模組並推上去：
   ```bash
   git submodule add https://github.com/beethoreven/find-my-family-app.git find-my-family-app
   git submodule add https://github.com/find-my-family/find-my-family-web.git find-my-family-web
   git submodule add https://github.com/beethoreven/router-backend.git router-backend
   git commit -m "Add submodules"
   git remote add origin https://github.com/beethoreven/find-my-family.git
   git push -u origin main
   ```

#### Part B. Neon 資料庫

確認做過了：Neon 上有一個叫 `find-my-family` 的 project。

1. 到 <https://console.neon.tech/app/projects> 按 **New Project**。
2. **Project name** 填 `find-my-family`，**Region** 選 **AWS Asia Pacific 1 (Singapore)**（和 Render 同一區；建好之後不能改）。按 **Create project**。
3. 在 project 首頁按 **Connect**，複製 **Connection string**（`postgresql://…` 開頭）。這就是 Part D 的 `FIND_MY_FAMILY__DATABASE_URL`。資料表在後端第一次連上時自動建立，不用手動建。

#### Part C. Google Cloud（登入用的用戶端）

確認做過了：<https://console.cloud.google.com/apis/credentials> 裡有三個 find-my-family 的 OAuth 用戶端。

1. 到 <https://console.cloud.google.com/projectcreate> 建一個專案，名稱 `find-my-family`。
2. 到 <https://console.cloud.google.com/auth/branding> 設定同意畫面：應用程式名稱 `你在哪兒`、使用者支援 email 與開發人員聯絡 email 填你的信箱；**目標對象**選 **外部**。只用到名稱、email、頭像，不用送 Google 審查；在 <https://console.cloud.google.com/auth/audience> 按 **發布應用程式**，改成「實際運作中」，家人才能登入。
3. 到 <https://console.cloud.google.com/auth/clients> 建三個用戶端（**建立用戶端**）：
   - **網頁（正式）**：類型 **網頁應用程式**，名稱 `find-my-family-web`，**已授權的 JavaScript 來源**填 `https://find-my-family.github.io`。建好後複製**用戶端 ID**：它要填進後端（Part D）、網頁（Part E）、App（Part F），三個地方是同一個值。
   - **網頁（本機測試）**：類型 **網頁應用程式**，名稱 `find-my-family-web-local`，來源只填 `http://localhost:8010`。只給本機預覽網頁用；正式用戶端不放 localhost。
   - **Android**：類型 **Android**，名稱 `find-my-family-app`，套件名稱 `tw.com.tutorarthur.findmyfamily`，**SHA-1** 填正式簽署金鑰的指紋（Part F 第 2 步會印出來）。之後如果要用 debug 版測 Google 登入，再建一個 Android 用戶端填 debug 金鑰的 SHA-1。

#### Part D. 後端（router-backend 上的 find-my-family）

確認做過了：`https://router-backend-3hl2.onrender.com/find-my-family/ready` 回 `"ok": true`。

1. **先確認 router-backend 已經部署了有 find-my-family 的版本**（Part A 第 3 步的 PR 合併了）：打開 `https://router-backend-3hl2.onrender.com/ready`，`apps` 裡要有 `find-my-family`。還沒有就先不要設變數：服務啟動時會檢查每個變數的前綴，認不得 `FIND_MY_FAMILY__` 就拒絕啟動，那次部署會失敗（Render 會繼續跑舊版，不影響其他 App）。
2. 到 <https://dashboard.render.com/> 打開 router-backend 的服務 → **Environment** → **Add Environment Variable**，加入下表的變數（值不要加引號）。
3. `FIND_MY_FAMILY__SESSION_SECRET` 用下面的指令產生一個新的亂數，不能和其他 App 共用：
   ```bash
   python3 -c "import secrets; print(secrets.token_hex(32))"
   ```
4. 按 **Save, rebuild, and deploy**。部署完成後打開上面「確認做過了」的網址。

| 變數 | 必填 | 說明 |
|---|---|---|
| `FIND_MY_FAMILY__DATABASE_URL` | 是 | Part B 複製的 Neon 連線字串 |
| `FIND_MY_FAMILY__GOOGLE_CLIENT_ID` | 是 | Part C 的「網頁（正式）」用戶端 ID |
| `FIND_MY_FAMILY__SESSION_SECRET` | 是 | 通行證的簽章金鑰（上面第 2 步產生）。換掉它，所有人都要重新登入 |
| `FIND_MY_FAMILY__ALLOWED_ORIGINS` | 是 | `https://find-my-family.github.io` |
| `FIND_MY_FAMILY__FIRST_ADMIN_EMAIL` | 是 | 第一位管理員的 Google 帳號 email。第一次登入時自動加進名單，永遠是管理員 |
| `FIND_MY_FAMILY__REPORT_DISTANCE_M` | 否 | 移動多少公尺送一個點，預設 50 |
| `FIND_MY_FAMILY__HEARTBEAT_MINUTES` | 否 | 靜止時多久送一次心跳，預設 30 |
| `FIND_MY_FAMILY__OFFLINE_AFTER_MINUTES` | 否 | 多久沒有任何回報算失去聯絡，預設 60 |
| `FIND_MY_FAMILY__WEB_IGNORE_MINUTES` | 否 | 手機多久內回報過，就不採用網頁的位置，預設 30 |
| `FIND_MY_FAMILY__STAY_MINUTES` | 否 | 停多久算停留點，預設 15 |
| `FIND_MY_FAMILY__MAX_STORED_POINTS` | 否 | 每個人 24 小時內最多存幾個位置點，預設 10000（正常的手機一天最多 5760 個）。超過時後端先不收，App 會留著晚點再送 |
| `FIND_MY_FAMILY__UNKNOWN_LOGINS_PER_DAY` | 否 | 不在名單上的帳號，全部加起來一天最多幾次會查資料庫並留下登入紀錄，預設 20；之後直接拒絕 |
| `ROUTER_REQUESTS_PER_IP_PER_DAY` | 否 | 整個 router-backend 共用，不加前綴：每個 IP 每天（台北時間）最多幾次請求，預設 10000 |

回報門檻由後端下發給 App 與網頁，改這些變數不用發新版 App。選填的變數都有預設值，不設也能運作。

#### Part E. 網頁（GitHub Pages）

確認做過了：`https://find-my-family.github.io/find-my-family-web/` 打得開，看得到「用 Google 登入」按鈕。

1. 把 `find-my-family-web/js/config.js` 的 `googleClientId` 改成 Part C 的「網頁（正式）」用戶端 ID，提交並推上去：
   ```bash
   git -C find-my-family-web commit -am "Set Google client ID"
   git -C find-my-family-web push
   ```
2. 到 <https://github.com/find-my-family/find-my-family-web/settings/pages>：**Source** 選 **Deploy from a branch**，**Branch** 選 `main`、資料夾 `/ (root)`，按 **Save**。約一分鐘後網址就會生效。
3. 用 `FIND_MY_FAMILY__FIRST_ADMIN_EMAIL` 的帳號登入，進「後台」把家人的 Google 帳號 email 加進名單。

#### Part F. Android App

確認做過了：手機上裝好「你在哪兒」，能用 Google 登入並看到地圖。

1. 把 `find-my-family-app/app.properties` 的 `googleServerClientId` 改成 Part C 的「網頁（正式）」用戶端 ID（App 也是用「網頁」用戶端的 ID，後端驗的就是它），提交並推上去。
2. 建立正式簽署金鑰（只做一次，**金鑰與密碼要備份，遺失就只能換金鑰、每支手機重裝**）。Android Studio 內附 `keytool`：
   ```bash
   "/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool" -J-Duser.language=en -genkeypair -v -keystore ~/Keys/find-my-family/upload-keystore.jks -alias find-my-family -keyalg RSA -keysize 4096 -validity 10000 -dname "CN=find-my-family"
   ```
   印出 SHA-1，填進 Part C 的 Android 用戶端：
   ```bash
   "/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool" -J-Duser.language=en -list -v -keystore ~/Keys/find-my-family/upload-keystore.jks -alias find-my-family | grep SHA1
   ```
3. 在 `find-my-family-app/` 建 `keystore.properties`（不進 git）：
   ```
   storeFile=/絕對路徑/upload-keystore.jks
   storePassword=金鑰庫密碼
   keyAlias=find-my-family
   keyPassword=金鑰密碼
   ```
4. 打包：
   ```bash
   cd find-my-family-app && ./gradlew :androidApp:assembleRelease
   ```
   產出在 `find-my-family-app/androidApp/build/outputs/apk/release/androidApp-release.apk`。
5. 發布到 GitHub Release（家人從這裡下載）。先把檔名改成帶版本號的名字，再上傳：
   ```bash
   cp find-my-family-app/androidApp/build/outputs/apk/release/androidApp-release.apk find-my-family-app/androidApp/build/find-my-family-<版本>.apk
   ```
   ```bash
   gh release create v<版本> find-my-family-app/androidApp/build/find-my-family-<版本>.apk -R beethoreven/find-my-family-app --title v<版本> --notes "<這一版改了什麼>"
   ```
6. 每支手機用瀏覽器打開 <https://github.com/beethoreven/find-my-family-app/releases/latest>，下載 APK 安裝（第一次會要求允許「安裝不明來源的應用程式」）。打開 App、登入，照畫面上的引導完成位置權限（選「一律允許」）、通知與電池設定。

#### Part G. 驗收

- 網頁：重新整理、開新分頁、關掉瀏覽器再打開，都還是登入狀態。
- App：從最近使用的 App 列表滑掉、再打開，直接是登入狀態，不會跳出選帳號畫面。
- 走動超過 50 公尺，另一個家人的地圖上 1 分鐘內出現新的位置。
- 手機放著不動 1 小時，網頁上這個人沒有顯示「失去聯絡」。
- 關掉手機網路走一段路再打開，軌跡頁看得到那一段補上的點。
- 在後台把一位家人移出，他的 App 下一次更新時登出，網頁地圖上也看不到他。恢復之後，他要重新登入。
- 在地圖頁按「登出所有裝置」，這個瀏覽器和自己的手機都會登出；重新登入之後，手機恢復回報位置。

---

## English

"你在哪兒" (Where are you?): location sharing within a family. An Android app reports where each person is in the background; the website and the app show the whole family on a map, and the website's admin console replays each person's last 24 hours and manages the family list. Location data is kept only in our own backend and database, never handed to a third party.

This repo isn't deployed itself; it mounts each subsystem as a git submodule. Each subsystem's design and local development are in its own README. Because the three subsystems' URLs and the Google client ID have to be filled into each other's settings, the go-live steps live here ([Setup Guide](#setup-guide)).

### Subsystems

| Subsystem | Repo | Deployed as |
|---|---|---|
| Android app | [find-my-family-app](https://github.com/beethoreven/find-my-family-app) | APK (GitHub Release, installed directly, not on the Play Store) |
| Website and admin console | [find-my-family-web](https://github.com/find-my-family/find-my-family-web) | GitHub Pages |
| Backend | `apps/find_my_family` in [router-backend](https://github.com/beethoreven/router-backend) | Render (one service shared with other apps, under the `/find-my-family` prefix) |

### Usage

**Getting all the code for the first time:**
```bash
git clone --recurse-submodules https://github.com/beethoreven/find-my-family.git
```

**Already cloned, just need the submodules:**
```bash
git submodule update --init --recursive
```

**Updating a submodule to the latest version in its own repo:**
```bash
cd find-my-family-web
git pull origin main
cd ..
git add find-my-family-web
git commit -m "Update find-my-family-web submodule pointer"
```

The meta repo records which commit each submodule points to, not the submodule's contents. If a submodule is pushed but the pointer isn't added and committed here, anyone cloning still gets the old commit.

### Setup Guide

Follow the parts in order. Each part starts with how to check it's already done, so finished parts can be skipped.

#### Part 0. Before You Start

- Accounts: GitHub, Google (for the Google Cloud project), [Neon](https://console.neon.tech/), [Render](https://dashboard.render.com/) (router-backend already runs there).
- Tools: Git, Python 3 (for the local website preview), Android Studio (includes a JDK and the Android SDK; needed to build the app). The versions each subsystem needs are in its README.

#### Part A. Create the GitHub Repos and Push

Done when: `https://github.com/beethoreven/find-my-family-app`, `https://github.com/find-my-family/find-my-family-web` and `https://github.com/beethoreven/find-my-family` all open.

1. At <https://github.com/account/organizations/new>, create a free organization called `find-my-family`; the website's repo goes under it. A GitHub Pages address is "account or organization.github.io", and a browser's `localStorage` is separated by that origin, not by the path after it; with an origin of its own, the website doesn't share its sign-in data with other sites of the same account.
   Then, at <https://github.com/new>, create three **Public**, **empty** repos (don't add a README, .gitignore or License): `find-my-family-web` with the organization `find-my-family` as its **Owner**; `find-my-family-app` and `find-my-family` with your personal account as the **Owner**.
2. Push the two part repos (after committing in each folder):
   ```bash
   git -C find-my-family-app remote add origin https://github.com/beethoreven/find-my-family-app.git
   git -C find-my-family-app push -u origin main
   ```
   ```bash
   git -C find-my-family-web remote add origin https://github.com/find-my-family/find-my-family-web.git
   git -C find-my-family-web push -u origin main
   ```
3. Merge the router-backend changes into its `main` through a pull request, following that repo's process (merging deploys it automatically; see Part D).
4. Mount the three submodules in the meta repo and push it:
   ```bash
   git submodule add https://github.com/beethoreven/find-my-family-app.git find-my-family-app
   git submodule add https://github.com/find-my-family/find-my-family-web.git find-my-family-web
   git submodule add https://github.com/beethoreven/router-backend.git router-backend
   git commit -m "Add submodules"
   git remote add origin https://github.com/beethoreven/find-my-family.git
   git push -u origin main
   ```

#### Part B. Neon Database

Done when: Neon has a project called `find-my-family`.

1. At <https://console.neon.tech/app/projects>, click **New Project**.
2. **Project name** `find-my-family`, **Region** **AWS Asia Pacific 1 (Singapore)** (the same region as Render; it can't be changed later). Click **Create project**.
3. On the project page, click **Connect** and copy the **Connection string** (starting with `postgresql://…`). This is `FIND_MY_FAMILY__DATABASE_URL` in Part D. The backend creates its tables the first time it connects; nothing needs to be created by hand.

#### Part C. Google Cloud (Sign-in Clients)

Done when: <https://console.cloud.google.com/apis/credentials> lists the three find-my-family OAuth clients.

1. At <https://console.cloud.google.com/projectcreate>, create a project named `find-my-family`.
2. At <https://console.cloud.google.com/auth/branding>, set up the consent screen: app name `你在哪兒`, your email as the user support and developer contact email; **Audience** **External**. Only name, email and picture are requested, so no Google review is needed; at <https://console.cloud.google.com/auth/audience> click **Publish app** to move it to "In production" so family members can sign in.
3. At <https://console.cloud.google.com/auth/clients>, create three clients (**Create client**):
   - **Web (production)**: type **Web application**, name `find-my-family-web`, **Authorized JavaScript origins** `https://find-my-family.github.io`. Copy its **Client ID**: it goes into the backend (Part D), the website (Part E) and the app (Part F) — the same value in all three.
   - **Web (local testing)**: type **Web application**, name `find-my-family-web-local`, the only origin `http://localhost:8010`. Only for previewing the website locally; the production client never lists localhost.
   - **Android**: type **Android**, name `find-my-family-app`, package name `tw.com.tutorarthur.findmyfamily`, **SHA-1** the fingerprint of the release signing key (printed in Part F step 2). To test Google sign-in with a debug build later, add another Android client with the debug key's SHA-1.

#### Part D. Backend (find-my-family on router-backend)

Done when: `https://router-backend-3hl2.onrender.com/find-my-family/ready` answers `"ok": true`.

1. **First make sure router-backend is running a version with find-my-family** (the pull request in Part A step 3 is merged): open `https://router-backend-3hl2.onrender.com/ready`; `apps` must list `find-my-family`. If it doesn't, don't set the variables yet: the service checks every variable's prefix at start-up and refuses to start on one it doesn't recognise, so that deploy fails (Render keeps the previous version running; other apps are unaffected).
2. At <https://dashboard.render.com/>, open the router-backend service → **Environment** → **Add Environment Variable**, and add the variables in the table below (no quotes around values).
3. Generate a fresh random value for `FIND_MY_FAMILY__SESSION_SECRET`; it must not be shared with any other app:
   ```bash
   python3 -c "import secrets; print(secrets.token_hex(32))"
   ```
4. Click **Save, rebuild, and deploy**. When the deploy finishes, open the "Done when" URL above.

| Variable | Required | Description |
|---|---|---|
| `FIND_MY_FAMILY__DATABASE_URL` | Yes | The Neon connection string from Part B |
| `FIND_MY_FAMILY__GOOGLE_CLIENT_ID` | Yes | The "Web (production)" client ID from Part C |
| `FIND_MY_FAMILY__SESSION_SECRET` | Yes | The pass signing key (step 2 above). Changing it signs everyone out |
| `FIND_MY_FAMILY__ALLOWED_ORIGINS` | Yes | `https://find-my-family.github.io` |
| `FIND_MY_FAMILY__FIRST_ADMIN_EMAIL` | Yes | The first admin's Google account email. Added to the list on first sign-in and always an admin |
| `FIND_MY_FAMILY__REPORT_DISTANCE_M` | No | Metres moved before a point is sent; default 50 |
| `FIND_MY_FAMILY__HEARTBEAT_MINUTES` | No | Minutes between heartbeats while stationary; default 30 |
| `FIND_MY_FAMILY__OFFLINE_AFTER_MINUTES` | No | Minutes without any report before someone shows as lost; default 60 |
| `FIND_MY_FAMILY__WEB_IGNORE_MINUTES` | No | Website points are ignored while the phone reported within this many minutes; default 30 |
| `FIND_MY_FAMILY__STAY_MINUTES` | No | Minutes in one place before it counts as a stay; default 15 |
| `FIND_MY_FAMILY__MAX_STORED_POINTS` | No | The most location points kept per person within 24 hours; default 10000 (a phone normally sends at most 5760 a day). Past it the backend doesn't take more for now, and the app keeps them and sends them later |
| `FIND_MY_FAMILY__UNKNOWN_LOGINS_PER_DAY` | No | How many sign-ins a day by accounts not on the list, all together, are looked up in the database and recorded; default 20. After that they are refused straight away |
| `ROUTER_REQUESTS_PER_IP_PER_DAY` | No | Shared by the whole router-backend, no app prefix: the most requests one IP may send per day (Taipei time); default 10000 |

The backend hands the reporting thresholds to the app and the website, so changing them needs no new app version. Every optional variable has a default and can be left unset.

#### Part E. Website (GitHub Pages)

Done when: `https://find-my-family.github.io/find-my-family-web/` opens and shows the "Sign in with Google" button.

1. Set `googleClientId` in `find-my-family-web/js/config.js` to the "Web (production)" client ID from Part C, then commit and push:
   ```bash
   git -C find-my-family-web commit -am "Set Google client ID"
   git -C find-my-family-web push
   ```
2. At <https://github.com/find-my-family/find-my-family-web/settings/pages>: **Source** **Deploy from a branch**, **Branch** `main`, folder `/ (root)`, click **Save**. The URL works after about a minute.
3. Sign in with the `FIND_MY_FAMILY__FIRST_ADMIN_EMAIL` account, open the admin console and add each family member's Google account email.

#### Part F. Android App

Done when: "你在哪兒" is installed on a phone, signs in with Google and shows the map.

1. Set `googleServerClientId` in `find-my-family-app/app.properties` to the "Web (production)" client ID from Part C (the app also uses the web client's ID; it's what the backend checks), then commit and push.
2. Create the release signing key (once; **back up the key and its passwords — losing them means a new key and reinstalling on every phone**). Android Studio ships `keytool`:
   ```bash
   "/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool" -J-Duser.language=en -genkeypair -v -keystore ~/Keys/find-my-family/upload-keystore.jks -alias find-my-family -keyalg RSA -keysize 4096 -validity 10000 -dname "CN=find-my-family"
   ```
   Print its SHA-1 for the Android client in Part C:
   ```bash
   "/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool" -J-Duser.language=en -list -v -keystore ~/Keys/find-my-family/upload-keystore.jks -alias find-my-family | grep SHA1
   ```
3. Create `keystore.properties` in `find-my-family-app/` (not in git):
   ```
   storeFile=/absolute/path/upload-keystore.jks
   storePassword=keystore password
   keyAlias=find-my-family
   keyPassword=key password
   ```
4. Build:
   ```bash
   cd find-my-family-app && ./gradlew :androidApp:assembleRelease
   ```
   The output is `find-my-family-app/androidApp/build/outputs/apk/release/androidApp-release.apk`.
5. Publish it as a GitHub Release (family members download it from there). First give the file a name with the version, then upload it:
   ```bash
   cp find-my-family-app/androidApp/build/outputs/apk/release/androidApp-release.apk find-my-family-app/androidApp/build/find-my-family-<version>.apk
   ```
   ```bash
   gh release create v<version> find-my-family-app/androidApp/build/find-my-family-<version>.apk -R beethoreven/find-my-family-app --title v<version> --notes "<what changed>"
   ```
6. On each phone, open <https://github.com/beethoreven/find-my-family-app/releases/latest> in the browser, download the APK and install it (the first time, the phone asks to allow installing unknown apps). Open the app, sign in, and follow the on-screen guide for location permission (choose "Allow all the time"), notifications and battery settings.

#### Part G. Acceptance

- Website: reloading, opening a new tab, and closing and reopening the browser all stay signed in.
- App: swiping it away from recent apps and reopening it is signed in straight away, with no account picker.
- Walking more than 50 metres shows a new position on another family member's map within a minute.
- Leaving a phone still for an hour doesn't make that person show as lost on the website.
- Turning off the phone's network, walking a stretch and turning it back on fills in that stretch on the trail page.
- Removing a family member in the admin console signs their app out at its next refresh, and they disappear from the website's map. Once restored, they have to sign in again.
- "登出所有裝置" (sign out of all devices) on the map page signs out this browser and your own phone; after signing in again, the phone resumes reporting.
