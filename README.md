# LLS Weigh — Official Multi-OS Releases

Repositori ini merupakan jalur distribusi publik resmi **installer mandiri (Windows, macOS, Linux)** beserta metadata pembaruan otomatis (*offline-first updater*) untuk **LLS Weigh — Load Ledger System** (Aplikasi Manajemen Jembatan Timbang Multi-Usaha).

- **Unduh Rilis Desktop Terbaru:** [Latest Release](https://github.com/luplupshi/llsweigh-releases/releases/latest)
- **Daftar Semua Versi Desktop:** [All Releases](https://github.com/luplupshi/llsweigh-releases/releases)
- **Aplikasi Mobile Pendamping (Android APK — LLS Weigh Monitor):** [llsweigh-monitor-releases](https://github.com/luplupshi/llsweigh-monitor-releases/releases/latest)

> **Repositori Khusus Biner (Tanpa Source Code):** Repositori ini sengaja hanya berisi `README.md` dan aset installer resmi pada halaman Releases agar fitur *Cek Pembaruan* di dalam aplikasi dapat berjalan aman tanpa mempublikasikan kode sumber.

---

## Paket Installer Tersedia (`LLSWeigh-<versi>-<os>-<arch>.<ekstensi>`)

Seluruh paket sudah menyertakan **Java 25 Runtime** bawaan (termasuk dukungan HTTPS/TLS modern `jdk.crypto.ec`) sehingga tidak memerlukan instalasi Java terpisah di komputer operasional pos timbang.

| Sistem Operasi & Arsitektur | Nama Berkas | Keterangan |
| :--- | :--- | :--- |
| **Windows x64** *(+ emulasi Win11 ARM64)* | `LLSWeigh-<versi>-windows-x64.exe` | Installer Windows mandiri (Inno Setup + JRE 25, Repair/Reinstall, Anti-Downgrade, & opsi driver USB-Serial / Epson LX-310) |
| **macOS Apple Silicon (M1–M4)** | `LLSWeigh-<versi>-macos-arm64.dmg` | Disk image aplikasi native `LLSWeigh.app` (ARM64) + 3 PDF Panduan Resmi |
| **macOS Intel (x64)** | `LLSWeigh-<versi>-macos-x64.dmg` | Disk image aplikasi native `LLSWeigh.app` (x64) + 3 PDF Panduan Resmi |
| **Linux x64 (Debian / Ubuntu / Mint)** | `LLSWeigh-<versi>-linux-x64.deb` | Paket installer APT dengan shortcut menu, CLI `llsweigh`, anti-downgrade, & auto-setup serial `dialout`/`udev` |
| **Linux x64 (Portable)** | `LLSWeigh-<versi>-linux-x64.tar.gz` | Arsip portabel untuk seluruh distro Linux x64 + skrip `install-linux.sh`, `uninstall-linux.sh`, & `setup-linux-serial.sh` |
| **Linux ARM64 (Ubuntu ARM / Raspberry Pi OS)** | `LLSWeigh-<versi>-linux-arm64.deb` | Paket installer APT ARM64 dengan shortcut menu, CLI `llsweigh`, anti-downgrade, & auto-setup serial |
| **Linux ARM64 (Portable)** | `LLSWeigh-<versi>-linux-arm64.tar.gz` | Arsip portabel untuk distro Linux ARM64 + skrip install/uninstall/serial |

### Berkas Integritas & Metadata Pembaruan
- `<nama-berkas-installer>.sha256` — Checksum SHA-256 resmi untuk verifikasi keaslian unduhan tiap platform.
- `latest-release.json` — Manifes rilis Multi-OS yang dipakai langsung oleh fitur pembaruan otomatis di aplikasi (**Pengaturan -> Aktivasi & Update**) tanpa terkena batas rate-limit GitHub API.

---

## Ringkasan Cara Install, Update, Reinstall, & Uninstall Tiap OS

| OS & Paket | Install | Update | Reinstall / Repair | Uninstall | Lokasi Data User (Tetap Aman) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Windows (`.exe`)** | Jalankan `.exe` (Wizard GUI) | **Otomatis:** Pengaturan -> Aktivasi & Update *(silent + auto-restart)*<br>**Manual:** jalankan `.exe` baru | Jalankan `.exe` versi sama -> klik **Yes (Repair)** | **Settings -> Apps** atau Start Menu (**Uninstall LLS Weigh**) | `%LOCALAPPDATA%\LLSWeigh\` *(atau folder kerja)* |
| **macOS (`.dmg`)** | Buka `.dmg` -> seret `LLSWeigh.app` ke **Applications** | **Dari App:** unduh & buka `.dmg` di Finder -> seret & **Replace**<br>**Manual:** buka `.dmg` baru -> **Replace** | Tutup app -> seret `LLSWeigh.app` versi sama ke **Applications** -> **Replace** | Hapus `LLSWeigh.app` dari **Applications** (Move to Trash) | `~/Library/Application Support/LLSWeigh/` |
| **Linux Debian / Ubuntu (`.deb`)** | `sudo apt install ./LLSWeigh-*.deb` | **Otomatis:** Pengaturan -> Aktivasi & Update *(dialog sandi `pkexec` + auto-restart)*<br>**Manual:** `sudo apt install ./LLSWeigh-*.deb` | `sudo apt install --reinstall ./LLSWeigh-*.deb` | `sudo apt remove llsweigh` atau `sudo bash /opt/llsweigh/scripts/uninstall-linux.sh` | `~/.local/share/LLSWeigh/` |
| **Linux Portable (`.tar.gz`)** | `bash scripts/install-linux.sh` *(atau `--system`)* | **Dari App:** folder unduhan terbuka otomatis -> ekstrak & `install-linux.sh`<br>**Manual:** ekstrak `.tar.gz` baru -> `bash scripts/install-linux.sh` | `bash scripts/install-linux.sh --reinstall` | `bash scripts/uninstall-linux.sh` | `~/.local/share/LLSWeigh/` |

---

## Cara Update Aplikasi (Otomatis & Manual Offline)

### Cara 1 — Update Otomatis dari Dalam Aplikasi (Disarankan, Berlaku di Semua OS)
1. Login sebagai **Administrator**.
2. Klik pil **Update vX.Y.Z** di bilah atas (*topbar*), atau buka menu **Pengaturan -> Aktivasi & Update**.
3. Klik **Periksa Pembaruan**. Aplikasi membaca `latest-release.json` langsung tanpa terkena batas rate-limit GitHub API.
4. Jika versi baru tersedia, klik **Unduh & Pasang Pembaruan** lalu konfirmasi **OK**.
5. Aplikasi otomatis membuat **cadangan database (`.sql`)** ke folder `backups`, mengunduh paket sesuai OS & arsitektur perangkat, dan memverifikasi **checksum SHA-256** sebelum memasang:
   - **Windows (`.exe`):** aplikasi menutup otomatis, installer berjalan diam-diam (`/SILENT`), lalu aplikasi terbuka ulang otomatis dengan versi terbaru.
   - **Linux Debian / Ubuntu (`.deb`):** aplikasi menutup otomatis, muncul **dialog sandi administrator Ubuntu (Polkit `pkexec`)**, paket `.deb` diperbarui otomatis, lalu aplikasi terbuka ulang otomatis dengan versi terbaru.
   - **macOS (`.dmg`):** berkas `.dmg` terverifikasi otomatis terbuka di Finder -> tutup **LLS Weigh** (`Cmd + Q`) -> seret `LLSWeigh.app` ke **Applications** -> pilih **Replace** -> buka ulang aplikasi.
   - **Linux Portable (`.tar.gz`):** folder berkas unduhan (`~/.local/share/LLSWeigh/LLSWeigh-updates/`) otomatis terbuka -> ekstrak arsip `.tar.gz` terbaru -> jalankan `bash scripts/install-linux.sh` (atau `sudo bash scripts/install-linux.sh --system`).

### Cara 2 — Update Manual (Untuk Komputer Pos Timbang Offline)
Jika komputer jembatan timbang tidak terhubung ke internet:
1. Unduh berkas installer versi terbaru dari [Latest Release](https://github.com/luplupshi/llsweigh-releases/releases/latest) di komputer lain, lalu salin via flashdisk.
2. Jalankan langkah **Update Manual** sesuai OS pada panduan lengkap di bawah **tanpa perlu uninstall aplikasi lama** (data transaksi & pengaturan tetap aman).

---

## Panduan Lengkap per Sistem Operasi

### 1. Windows (`LLSWeigh-<versi>-windows-x64.exe`)

#### Install Baru
1. Unduh dan jalankan `LLSWeigh-<versi>-windows-x64.exe`.
2. Bila muncul peringatan *Windows SmartScreen* pada pembukaan awal, klik **More info** -> **Run anyway**.
3. Ikuti wizard instalasi (*Install for me only* atau *Install for all users*).
4. Centang opsi **Pasang Driver USB-to-Serial** (CH340/FTDI/Prolific/CP210x) dan/atau **Printer Epson LX-310** jika perangkat tersebut digunakan di pos timbang.

#### Update ke Versi Baru
- **Otomatis dari aplikasi:** buka **Pengaturan -> Aktivasi & Update -> Periksa Pembaruan -> Unduh & Pasang Pembaruan** (otomatis backup `.sql`, verifikasi SHA-256, pasang diam-diam, dan buka ulang aplikasi).
- **Manual:** unduh dan jalankan `LLSWeigh-<versi-baru>-windows-x64.exe` langsung (upgrade in-place tanpa uninstall dulu).

#### Reinstall / Repair (Pasang Ulang)
1. Jalankan kembali berkas `LLSWeigh-<versi>-windows-x64.exe` dengan versi yang sama.
2. Wizard otomatis mendeteksi versi terpasang dan menampilkan konfirmasi **Perbaikan (Repair)** — klik **Yes** untuk memasang ulang berkas aplikasi yang rusak/hilang.
3. Data transaksi, database, cadangan (backup), konfigurasi, dan laporan **tidak akan dihapus**.
4. *(Proteksi Anti-Downgrade: menjalankan `.exe` versi lebih lama dari yang sudah terpasang otomatis diblokir agar skema database tidak rusak.)*

#### Uninstall
1. Tutup **LLS Weigh**.
2. Buka **Windows Settings -> Apps -> Installed apps -> LLS Weigh -> Uninstall** (atau lewat *Control Panel -> Programs and Features*, atau shortcut **Uninstall LLS Weigh** di Start Menu).
3. Data transaksi (`data/`, `config/`, `backups/`, `reports/`, `logs/`) tetap aman dan tidak ikut dihapus.

---

### 2. macOS (`LLSWeigh-<versi>-macos-arm64.dmg` / `macos-x64.dmg`)

#### Install Baru
1. Unduh berkas `.dmg` sesuai chip Mac Anda (`macos-arm64.dmg` untuk Apple Silicon M1–M4, `macos-x64.dmg` untuk Mac Intel).
2. Klik ganda `.dmg` lalu seret `LLSWeigh.app` ke folder **Applications**.
3. Pada pembukaan pertama, bila macOS Gatekeeper menahan aplikasi, klik kanan `LLSWeigh.app` di `/Applications` -> pilih **Open**, atau jalankan di Terminal:
   ```bash
   xattr -cr /Applications/LLSWeigh.app
   ```
4. Untuk indikator timbangan USB-Serial, pilih port `/dev/cu.*` (misalnya `cu.usbserial-*`) pada **Pengaturan -> Indikator**.

#### Update ke Versi Baru
- **Dari aplikasi:** buka **Pengaturan -> Aktivasi & Update -> Periksa Pembaruan -> Unduh & Pasang Pembaruan**. Aplikasi otomatis mencadangkan database `.sql`, memverifikasi SHA-256 berkas `.dmg`, lalu membuka `.dmg` di Finder — tutup LLS Weigh (`Cmd + Q`), seret `LLSWeigh.app` ke **Applications** -> **Replace**, lalu buka ulang aplikasi.
- **Manual:** unduh `.dmg` versi terbaru, tutup aplikasi (`Cmd + Q`), buka `.dmg`, seret `LLSWeigh.app` ke **Applications** -> **Replace**.

#### Reinstall / Repair (Pasang Ulang)
1. Tutup **LLS Weigh** terlebih dahulu (`Cmd + Q`).
2. Buka berkas `.dmg` versi yang sama.
3. Seret `LLSWeigh.app` ke folder **Applications**, lalu pilih **Replace**.
4. Seluruh data di `~/Library/Application Support/LLSWeigh/` tetap aman.

#### Uninstall
1. Tutup **LLS Weigh** (`Cmd + Q`).
2. Buka folder **Applications**, klik kanan `LLSWeigh.app` -> **Move to Trash** (atau lewat Terminal: `rm -rf /Applications/LLSWeigh.app`).
3. Data pengguna di `~/Library/Application Support/LLSWeigh/` tetap aman (hapus manual hanya jika benar-benar ingin menghapus semua data lokal).

---

### 3. Linux — Debian / Ubuntu / Mint / Raspberry Pi OS (`.deb`)

#### Install Baru
```bash
sudo apt install ./LLSWeigh-<versi>-linux-x64.deb
# atau untuk ARM64 (Ubuntu ARM / Raspberry Pi OS 64-bit):
sudo apt install ./LLSWeigh-<versi>-linux-arm64.deb
```
Pemasangan `.deb` otomatis:
- Memasang aplikasi di `/opt/llsweigh`
- Membuat shortcut menu **Office -> LLS Weigh** dan perintah terminal `llsweigh`
- Menyiapkan aturan izin port serial (`dialout` + aturan `udev` untuk chip CH340/FTDI/CP210x/PL2303)

#### Update ke Versi Baru
- **Otomatis dari dalam aplikasi (Disarankan):** buka **Pengaturan -> Aktivasi & Update -> Periksa Pembaruan -> Unduh & Pasang Pembaruan**. Aplikasi otomatis mencadangkan `.sql`, memverifikasi SHA-256, menutup aplikasi sementara, memunculkan dialog sandi GUI Ubuntu (`pkexec`), memasang `.deb` terbaru, lalu membuka ulang aplikasi secara otomatis.
- **Manual:**
  ```bash
  sudo apt install ./LLSWeigh-<versi-baru>-linux-x64.deb
  ```

#### Reinstall / Repair (Pasang Ulang)
```bash
sudo apt install --reinstall ./LLSWeigh-<versi>-linux-x64.deb
```
- Data di `~/.local/share/LLSWeigh/` tetap aman.
- *(Proteksi Anti-Downgrade: memasang `.deb` versi lebih lama di atas versi lebih baru otomatis diblokir oleh skrip `preinst` untuk melindungi skema database Flyway.)*

#### Uninstall
```bash
sudo apt remove llsweigh
# atau lewat skrip uninstaller terpadu (data transaksi tetap aman):
sudo bash /opt/llsweigh/scripts/uninstall-linux.sh
```
- Seluruh data transaksi, database, config, dan backup di `~/.local/share/LLSWeigh/` **tetap aman**.
- Jika benar-benar ingin menghapus seluruh data lokal juga, tambahkan opsi `--purge-data`:
  ```bash
  sudo bash /opt/llsweigh/scripts/uninstall-linux.sh --purge-data
  ```

---

### 4. Linux — Portable (`.tar.gz`, Semua Distro: Fedora, Arch, openSUSE, Ubuntu, dll.)

#### Install Baru
```bash
tar -xzf LLSWeigh-<versi>-linux-x64.tar.gz
cd LLSWeigh

# Opsi A: Pasang khusus user saat ini (~/.local/share/LLSWeigh-app, tanpa root)
bash scripts/install-linux.sh

# Opsi B: Pasang sistem (/opt/llsweigh + otomatis setup izin serial)
sudo bash scripts/install-linux.sh --system
```

#### Update ke Versi Baru
- **Dari aplikasi:** klik **Unduh & Pasang Pembaruan** di **Pengaturan -> Aktivasi & Update** -> folder unduhan terbuka otomatis -> ekstrak `.tar.gz` terbaru -> jalankan `bash scripts/install-linux.sh` (atau `sudo bash scripts/install-linux.sh --system`).
- **Manual:** ekstrak berkas `.tar.gz` versi terbaru, lalu jalankan kembali `bash scripts/install-linux.sh` (atau `--system`). Versi terpasang dicek otomatis dan downgrade ke versi lebih lama diblokir.

#### Reinstall / Repair (Pasang Ulang)
```bash
# Untuk pemasangan per-user:
bash scripts/install-linux.sh --reinstall

# Untuk pemasangan sistem (/opt/llsweigh):
sudo bash scripts/install-linux.sh --system --reinstall
```

#### Uninstall
```bash
# Untuk pemasangan per-user:
bash scripts/uninstall-linux.sh

# Untuk pemasangan sistem (/opt/llsweigh):
sudo bash /opt/llsweigh/scripts/uninstall-linux.sh
```
Data di `~/.local/share/LLSWeigh/` tetap aman kecuali Anda menambahkan `--purge-data`.

---

### 5. Troubleshooting Kabel USB-Serial Indikator di Ubuntu / Linux
Jika indikator timbangan memakai konverter USB-Serial (terutama chip **CH340**) dan port `/dev/ttyUSB0` belum muncul atau muncul error izin ditolak (`EACCES`):
```bash
sudo bash /opt/llsweigh/scripts/setup-linux-serial.sh --disable-brltty
```
Setelah itu **logout lalu login ulang** (atau cabut-pasang kabel USB-Serial). Flag `--disable-brltty` mencegah layanan Braille bawaan Ubuntu (`brltty`) merebut port chip CH340.

---

## Verifikasi Checksum SHA-256 (Disarankan)

- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\LLSWeigh-<versi>-windows-x64.exe -Algorithm SHA256
  ```
- **macOS:**
  ```bash
  shasum -a 256 -c LLSWeigh-<versi>-macos-arm64.dmg.sha256
  ```
- **Linux:**
  ```bash
  sha256sum -c LLSWeigh-<versi>-linux-x64.deb.sha256
  ```

---

## Pemakaian Pertama Kali & Keamanan Data

- **Instalasi Baru:** Saat aplikasi dijalankan pertama kali dengan basis data kosong, layar login otomatis menampilkan formulir **Pendaftaran Administrator Awal Offline** (tidak ada akun bawaan yang ditanam tetap).
- **Sinkronisasi Cloud Opsional (`https://llsweigh.com`):** Dapat dihubungkan kapan saja melalui **Pengaturan -> Sinkronisasi Cloud** untuk memantau pos timbang dari web maupun aplikasi mobile **LLS Weigh Monitor**, tanpa mengganggu operasional offline.
- **Keamanan Data Saat Upgrade / Reinstall / Uninstall:** Data transaksi timbang, pengaturan profil usaha, master data, cadangan basis data (`.sql`), serta aktivasi lisensi perangkat **tidak akan terhapus** saat melakukan pembaruan, pemasangan ulang, maupun penghapusan aplikasi.