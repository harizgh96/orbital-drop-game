# Game Concept & Product Blueprint: Hybrid Co-op Shooter + Lobby Rebirth (Roblox)

> [!TIP]
> **Prinsip Utama Blueprint Ini:** Kita kekalkan *enjin pertumbuhan* yang terbukti berjaya dalam **Operation Z-Day: Zombies** (FTUE pantas + Hybrid Action/Idle Loop + 6-layer progression + Game Pass murah + 20-player Hub), tetapi kita **naik taraf tema & kohesi dunia** supaya tiada jurang tema (*ludo-narrative gap*), lebih menonjol di Roblox Discover, dan realistik untuk dibina sebagai MVP.

---

## 1. Strategi Positioning & Pilihan Tema

Meniru "askar tembak zombi + angkat dumbbell di gym" secara terus akan memaksa kita bersaing kepala-ke-kepala dengan game 38M+ visits. Sebaliknya, kita selesaikan dua kelemahan terbesarnya: **tema zombi yang tepu** dan **sistem gym yang janggal dengan tema ketenteraan**.

### Pilihan Flagship (Disyorkan): `ORBITAL DROP: SWARM` *(Working Title)*
* **Fantasi Utama:** *Helldivers 2* + *Starship Troopers* + *Roblox Core Simulator*. Pasukan taktikal terjun guna *Drop Pod* ke planet yang dijajah serangga alien gergasi & bio-titan, selesaikan objektif, panggil *airstrike/turret*, dan lari naik *Evac Dropship* di saat akhir.
* **Penyelesaian Twist Lobby (Pengganti Gym):** Lobby ialah **Orbital Carrier Ship**. Di ruang **Reactor Bay**, pemain mengecas / *overclock* **Exo-Core** mereka (klik/tahan/auto-charge) untuk naikkan **Core Power** → lakukan **Core Ascension (Rebirth)** untuk stat kekal + **evolusi visual armor/aura** (jadi simbol status terus di hub 20 orang!).
* **Kelebihan Pemasaran (CTR Thumbnail):** Kontras warna sangat tinggi — askar berperisai gelap + cahaya neon/oren/asid hijau dari kawanan alien & letupan orbital sangat mudah dibaca pada skrin kecil telefon.

### 2 Tema Alternatif (Mekanik 100% Sama, Cuma Tukar "Kulit")
| Tema Alternatif | Fantasi & Rujukan | Pengganti "Gym" di Lobby | Kekuatan Pasaran Roblox |
|---|---|---|---|
| **`GATEBREAKER: HUNTERS`** | *Kaiju No. 8 / Solo Leveling* — Skuad moden (senapang + pedang tenaga) serbu Rift/Gate raksasa. | **Gravity / Aura Chamber** (Latih Aura → Rank Ascension). | Boleh tarik peminat *Anime Roblox* (audiens besar & suka gacha/rebirth) yang kurang pilihan shooter berkualiti. |
| **`CONTAINMENT ZERO`** | *SCP / Lethal Company / Backrooms* — Pasukan khas masuk fasiliti bocor, lawan anomali & boss mutan. | **Bio-Splicer Lab** (Suntik/cas mutagen → Genetic Rebirth). | Sangat kuat untuk klip viral YouTube/TikTok (*horror-action co-op*). |

---

## 2. Seni Bina Dual-Loop (Enjin Playtime & Retention)

Rahsia prestasi *Operation Z-Day* ialah gabungan **aksi beradrenalin tinggi** dengan **progression lobby tanpa tekanan**. Kedua-dua loop ini mesti **saling mengunci** supaya pemain AFK tetap perlu masuk misi, dan pemain yang tersekat pada difficulty tinggi sentiasa ada laluan kuasa yang jelas.

```mermaid
flowchart LR
    subgraph ACTIVE["Loop 1: Active Co-op Mission (3-6 min)"]
        A1["Drop Pod ke Map"] --> A2["Objektif & Wave Horde"]
        A2 --> A3["Pilih Roguelite Upgrade Card"]
        A3 --> A4["Boss Fight & 30s Chaos Evac"]
        A4 --> A5["Reward: Credits, XP, Reactor Fuel & Crates"]
    end

    subgraph LOBBY["Loop 2: Orbital Hub & Idle/Rebirth"]
        L1["Reactor Overclock Bay (Click / Auto)"] --> L2["Capai Had Core Power"]
        L2 --> L3["Core Ascension / Rebirth"]
        L3 --> L4["Permanent Damage & HP Multiplier + Aura Flex"]
        L5["Buka Crates, Upgrade Senjata & Pasang Modules"]
    end

    A5 -->|"Fuel & Credits buka tier baru"| L1
    A5 -->|"Crates & Shards"| L5
    L4 -->|"Tembus Hard / Nightmare / Raid"| A1
    L5 -->|"Build lebih kuat"| A1
```

### Syarat Kunci Cross-Loop (Penting untuk Balance)
1. **Combat → Lobby:** Setiap tier **Ascension (Rebirth)** memerlukan *Core Power* (dari Reactor Bay) **DAN** sedikit *Reactor Fuel* (hanya jatuh dari misi/boss). Ini menghalang bot AFK 100% daripada mencapai endgame tanpa bermain.
2. **Lobby → Combat:** Setiap Ascension memberikan multiplier stat kekal (contoh: `+12% Base Damage`, `+10% Max HP`, `+5% Credit Gain`) + kosmetik visual (*Core Halo / Shoulder Glow*) supaya kemajuan terasa serta-merta.

---

## 3. Skrip FTUE 180 Saat Pertama (Sasaran: >80% Tamat Tutorial)

Data badge *Operation Z-Day* membuktikan **86.6%** pemain menamatkan tutorial dan **65.1%** menang misi pertama. Peraturan emas Roblox: **jangan sambut pemain baru dengan menu UI atau teks panjang.**

| Masa | Pengalaman Pemain | Matlamat Psikologi |
|---|---|---|
| **0:00 – 0:15** | Terus masuk *Drop Pod* bergegar jatuh ke zon latihan (bukan spawn kosong di lobby). | Imersi serta-merta dalam 5 saat pertama. |
| **0:15 – 0:55** | Lawan 20 alien lemah dengan *floating damage numbers* besar, *hitmarker* bunyi sedap, dan *combo counter*. | Buktikan *gun feel* puas hati di PC & Mobile. |
| **0:55 – 1:25** | Prompt besar: **"PRESS Q — CALL ORBITAL STRIKE!"** → Satu letupan besar sapu bersih mini-boss. | Bagi rasa *power fantasy* awal (momen "wah!"). |
| **1:25 – 1:50** | Helikopter/Dropship turun — pemain lari masuk zon hijau **EVAC** → skrin kemenangan meletup dengan reward. | Kunci dopamin "First Win" (*Badge #2*). |
| **1:50 – 2:45** | Spawn di Hub betul-betul depan **Crate Terminal** (dapat 1 Rare Gun percuma) → anak panah terang bawa ke **Reactor Bay** (10 saat cas → terus dapat **Ascension #1**). | Kenalkan kedua-dua loop (Gacha + Rebirth) sebelum minit ke-3. |
| **2:45 – 3:00** | Terus nampak pintu **Quick Deploy (4-Player Co-op)** dengan countdown 15 saat bersama pemain sebenar. | Transisi tanpa geseran ke loop sosial sebenar. |

---

## 4. Sistem Progression 6-Lapisan

Enam lapisan ini mencipta matlamat jangka pendek (5 minit), sederhana (2 hari), dan panjang (berminggu-minggu):

| Lapisan | Skala MVP → Penuh | Mekanik & Fungsi |
|---|---|---|
| **1. Exo-Core & Ascension** | Tanpa had (Soft-cap scaling) | Latih Core Power di Reactor Bay → Rebirth untuk multiplier stat kekal & aura visual. |
| **2. Specialists (Classes)** | MVP: `6` → Penuh: `24+` | Setiap Specialist ada **1 Passive**, **2 Tactical (`Q`/`E`)**, **1 Ultimate (`G`)** — cth: *Vanguard* (Airstrike), *Bastion* (Dome Shield + Heal), *Breacher* (Shotgun + Dash), *Engineer* (Twin Auto-Turrets). |
| **3. Armory (Senjata)** | MVP: `15` → Penuh: `60+` | Tier *Common → Rare → Epic → Legendary → Mythic*. Senjata Mythic mesti ada **mekanik unik** (beam bercabang, peluru ricochet, letupan plasma), bukan sekadar naikkan angka damage. |
| **4. Neural Modules (Implants)** | MVP: `12` → Penuh: `40+` | 3 slot pasif untuk *buildcraft* (cth. *Siphon* heal bila kill, *Titan Bane* +35% boss dmg, *Chain Arc* tembakan melompat ke 2 musuh). |
| **5. In-Run Upgrade Cards** | MVP: `15` kad | Setiap selesai 1 objektif dalam misi, pilih **1 daripada 3 kad roguelite** (*Thermal Burn, Cryo Slow, Arc Chain, Overdrive Reload*) — jadikan setiap misi terasa segar walaupun di map sama. |
| **6. Account Rank & Difficulty** | 4 Tier Difficulty | *Standard → Veteran → Nightmare → Extinction* + unlock **20-Player Raid** & **Endless Gauntlet**. |

---

## 5. Strategi Monetisasi (Mesra F2P, Konversi Tinggi)

### A. Game Passes (Harga "Impulse-Buy" Bawah 300 Robux)
Fokus kepada **keselesaan (QoL) & kelajuan progression**, bukannya mengunci konten utama:

| Game Pass | Harga | Fungsi | Peranan Bisnes |
|---|---:|---|---|
| **Heavy Reactor Rig** | `99 Robux` | `1.5x` Core Power setiap cas di Reactor Bay | *Tripwire* — pembelian pertama paling murah untuk pecah rekod "non-payer". |
| **Auto-Charger** | `149 Robux` | Automatik cas Reactor pada kelajuan maksimum | Konversi tertinggi daripada pemain mobile & AFK. |
| **2X Account XP** | `149 Robux` | Gandakan XP rank & unlock difficulty/specialist | Tarik pemain aktif yang suka kejar level. |
| **Auto-Ascend** | `199 Robux` | Automatikkan kitaran Rebirth di lobby | Pasangan wajib dengan *Auto-Charger* (bundle psikologi). |
| **VIP Commander** | `249 Robux` | Tag Emas `[VIP]`, `+20%` Credits & XP, akses VIP Reactor Bay | Nilai jangka panjang + status sosial di hub. |
| **Extra Module Slot** *(Fasa 2)* | `299 Robux` | Buka slot ke-4 untuk Neural Module | Monetisasi endgame untuk pemain *hardcore*. |

### B. Developer Products (Repeat Spend & Whale Layer)
* **Tech Vaults / Crates (1x / 5x / 10x)** dengan **Pity System yang telus** (contoh: *Guaranteed Mythic dalam 50 bukaan* — wajib ada untuk elak pemain dislike!).
* **Server-Wide Boost (`99–149 Robux`):** Aktifkan `2X Credits & Core` untuk **semua 20 orang dalam server selama 30 minit** + pengumuman nama pembeli di skrin. Ini monetisasi sosial paling sihat (tiada tuduhan P2W, malah pembeli dipuji satu server).
* **Seasonal Event Pass (`399 Robux`):** Trek percuma untuk semua + trek premium kosmetik (skin armor, weapon wrap, drop pod trail, emote).

### C. Polisi Menjaga Rating >92%
* **Letak Promo Codes di baris #1 Description** pada setiap milestone (*10K Visits, 50K Favorites, Update Baru*) — bagi 1–2 Crate percuma untuk redakan rasa grind F2P.
* **Tiada Private Server percuma / atau tutup Private Server** pada fasa awal supaya Public Server 20-player sentiasa penuh dan matchmaking Raid tidak pernah mati.

---

## 6. Hub Sosial 20-Pemain & Live-Ops

* **Server Size: 20 Pemain:** Semua pemain berkumpul di geladak *Orbital Carrier* (nampak aura Rebirth, senjata Mythic, dan VIP orang lain → dorong *aspiration*).
* **4-Player Squads** untuk misi pantas (3–6 minit) + **20-Player Titan Raid** setiap 30/60 minit di mana satu server penuh bersatu menumbangkan Boss gergasi.
* **Global Planetary War (Conquest):** Setiap minggu ada 1 sektor planet dengan bar kemajuan global (*0% → 100%*). Setiap misi yang berjaya oleh mana-mana pemain di seluruh Roblox menolak bar ini. Bila planet bebas, semua penyumbang dapat ganjaran mingguan.
* **Guilds / Squadrons:** Papan pendahulu mingguan (*Squadron Rush*) untuk gelaran `#1` dan badge kosmetik.

---

## 7. Pelan MVP Realistik (8 Minggu — Solo Dev / Team Kecil 2–3 Orang)

> [!WARNING]
> **Kesilapan paling biasa dev Roblox:** Cuba bina 30 kelas, 80 senjata, Conquest, dan Guild sekaligus sebelum launch — akhirnya game tak pernah siap. Bina **Vertical Slice** yang padat dulu, launch awal, dan guna data **Badge Funnel** untuk sahkan retention sebelum skala besar!

### Fasa 1 (Minggu 1–2): Combat Feel & Prestasi Horde
* Fokus 100% pada **"rasa tembak sedap"** (recoil ringan, bunyi *punchy*, *hitmarker*, *floating damage numbers*, aim-assist lembut untuk mobile/console).
* **Seni Bina Teknikal Penting:**
  * **JANGAN guna Roblox `Humanoid` standard** untuk 60–100 musuh serentak (server akan lag teruk). Guna **server-side lightweight spatial table / ECS** (simpan posisi & HP sahaja di server) dan **render animasi & mesh di Client**!
  * Guna *client-first raycast* + *server sanity check* (jarak, fire-rate, line-of-sight) supaya tembakan rasa responsif walaupun ping 150–250ms.

### Fasa 2 (Minggu 3–4): Dual-Loop & Data Persistence
* Bina **Orbital Carrier Hub** (kompak & terang, semua stesen nampak dalam 1 pandangan: *Deploy Gate, Reactor Bay, Armory/Crates, Daily Rewards*).
* Siapkan **6 Specialists**, **15 Senjata** (3 Mythic), **Reactor Overclock + Ascension**, dan **Crate System** dengan Pity.
* Guna **ProfileStore** (session-locking) untuk simpanan data yang selamat daripada *data loss / duping*.

### Fasa 3 (Minggu 5–6): FTUE, Polish & Monetisasi
* Bina **Tutorial Drop Pod 180 Saat**, **2 Map Utama** (*Red Canyon* & *Frozen Outpost*), **2 Boss**, **3 Difficulty** (*Standard, Veteran, Nightmare*), dan **12 In-Run Upgrade Cards**.
* Masukkan **5 Game Passes teras**, **Daily Login 7-Hari**, **Sistem Codes**, dan **12–15 Badges** yang direka khas sebagai alat analitik funnel (*Masuk, Tamat Tutorial, Evac Pertama, Boss Pertama, 1x Rebirth, 10x Rebirth, Nightmare, 7-Hari*).

### Fasa 4 (Minggu 7–8): Soft Launch & Ujian Metrik
* Jalankan iklan kecil (Roblox Sponsored Ads) untuk dapatkan 5,000–10,000 pemain pertama dan ukur metrik sasaran sebelum tambah konten besar:
  * **Tutorial Completion:** Sasaran `>75%`
  * **First Mission Win / Evac:** Sasaran `>50%`
  * **1st Rebirth Rate:** Sasaran `>20%`
  * **Average Session Time:** Sasaran `>12–15 minit`
  * **Like Ratio:** Sasaran `>90%`
* **Selepas metrik lulus (Post-Launch Roadmap):** Baru buka **20-Player Titan Raid** → **Neural Modules (Implants)** → **Endless Gauntlet** → **Global Conquest** → **Guilds**.

---

## 8. Anggaran Risiko & Cara Mitigasi

| Risiko | Impak | Cara Elak |
|---|---|---|
| **Mobile UI sesak** | 60%+ pemain Roblox di telefon; jika susah aim/tekan skill, mereka quit di minit #1. | Sediakan **Auto-Fire (optional toggle)** + *soft aim-assist* + butang `Q/E/G` besar di ibu jari kanan. |
| **Lag bila horde ramai** | FPS drop bunuh retention. | Custom non-Humanoid enemy replication + object pooling untuk peluru, *damage popup*, & VFX. |
| **Ekonomi cepat bocor (inflation)** | Pemain habis beli semua benda dalam 2 hari. | Kurva eksponen untuk Ascension + sink Credits ke dalam Crates, Upgrade Senjata, & Reroll Modules. |
| **Dituduh P2W** | Like ratio jatuh bawah 80% → algoritma berhenti promote. | Semua senjata boleh dicapai F2P + Pity Counter + Server Boost + Kod percuma konsisten. |
