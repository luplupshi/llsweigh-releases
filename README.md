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

## Panduan Instalasi, Reinstall, & Uninstall per Sistem Operasi

### 1. Windows (`LLSWeigh-<versi>-windows-x64.exe`)
- **Install Baru:**
  1. Unduh dan jalankan `LLSWeigh-<versi>-windows-x64.exe`.
  2. Bila muncul peringatan *Windows SmartScreen* pada pembukaan awal, klik **More info** -> **Run anyway**.
  3. Ikuti wizard instalasi (*Install for me only* atau *Install for all users*), lalu centang opsi pemasangan driver **USB-to-Serial (CH340/FTDI/Prolific/CP210x)** dan/atau **Epson LX-310** bila dibutuhkan.
- **Update & Reinstall (Repair):**
  - Dari dalam aplikasi: buka **Pengaturan -> Aktivasi & Update -> Periksa Pembaruan -> Unduh & Pasang Pembaruan** (otomatis backup database `.sql`, verifikasi SHA-256, pasang diam-diam, dan buka ulang aplikasi).
  - Manual: jalankan `.exe` versi baru (upgrade in-place) atau versi sama (muncul konfirmasi **Repair/Pasang Ulang**). Downgrade ke versi lebih lama otomatis diblokir demi keamanan database.
- **Uninstall:**
  - Buka **Settings -> Apps** (atau *Control Panel -> Uninstall a program*) atau shortcut **Uninstall LLS Weigh** di Start Menu. Data transaksi (`data/`, `backups/`, `reports/`, `config/`) **tetap aman** dan tidak ikut terhapus.

### 2. macOS (`LLSWeigh-<versi>-macos-arm64.dmg` / `macos-x64.dmg`)
- **Install Baru:**
  1. Buka berkas `.dmg` sesuai arsitektur Mac Anda, lalu seret `LLSWeigh.app` ke folder **Applications**.
  2. Pada pembukaan pertama, bila macOS Gatekeeper menahan aplikasi, klik kanan `LLSWeigh.app` di `/Applications` -> pilih **Open**, atau jalankan di Terminal:
     ```bash
     xattr -cr /Applications/LLSWeigh.app
     ```
  3. Untuk indikator timbangan USB-Serial, pilih port `/dev/cu.*` (misalnya `cu.usbserial-*`) pada **Pengaturan -> Indikator**.
- **Update & Reinstall:**
  - Dari dalam aplikasi (**Pengaturan -> Aktivasi & Update**), berkas `.dmg` terverifikasi SHA-256 otomatis diunduh dan dibuka di Finder — tutup LLS Weigh lalu seret `LLSWeigh.app` ke **Applications** dan pilih **Replace**.
- **Uninstall:**
  - Hapus `LLSWeigh.app` dari folder **Applications** (Move to Trash). Data pengguna di `~/Library/Application Support/LLSWeigh/` tetap aman.

### 3. Linux — Debian / Ubuntu / Mint / Raspberry Pi OS (`.deb`)
- **Install Baru:**
  ```bash
  sudo apt install ./LLSWeigh-<versi>-linux-x64.deb
  # atau untuk ARM64:
  sudo apt install ./LLSWeigh-<versi>-linux-arm64.deb
  ```
  Pemasangan `.deb` otomatis memasang aplikasi di `/opt/llsweigh`, membuat shortcut menu **Office -> LLS Weigh**, perintah terminal `llsweigh`, serta menyiapkan aturan akses port serial (`dialout` + `udev`).
- **Update & Reinstall:**
  - **Otomatis dari dalam aplikasi:** buka **Pengaturan -> Aktivasi & Update -> Periksa Pembaruan -> Unduh & Pasang Pembaruan**. Aplikasi otomatis membuat backup `.sql`, memverifikasi SHA-256, menutup aplikasi sementara, meminta sandi administrator Ubuntu (dialog GUI Polkit `pkexec`), memperbarui paket `.deb`, lalu membuka ulang aplikasi.
  - **Manual / Reinstall:**
    ```bash
    sudo apt install --reinstall ./LLSWeigh-<versi>-linux-x64.deb
    ```
    *(Paket `.deb` dilengkapi proteksi anti-downgrade otomatis agar versi lama tidak menimpa skema database yang lebih baru.)*
- **Uninstall:**
  ```bash
  sudo apt remove llsweigh
  # atau lewat skrip terpadu (data transaksi tetap aman):
  sudo bash /opt/llsweigh/scripts/uninstall-linux.sh
  ```
  Data pengguna di `~/.local/share/LLSWeigh/` **tetap aman** saat upgrade maupun uninstall.

### 4. Linux — Portable (`.tar.gz`, Semua Distro)
- **Install / Upgrade / Reinstall (dengan shortcut & proteksi anti-downgrade):**
  ```bash
  tar -xzf LLSWeigh-<versi>-linux-x64.tar.gz
  cd LLSWeigh
  bash scripts/install-linux.sh                  # Pasang per-user (tanpa root)
  # atau sistem (/opt/llsweigh + auto-setup serial):
  sudo bash scripts/install-linux.sh --system
  # atau paksa pasang ulang versi sama (Repair):
  bash scripts/install-linux.sh --reinstall
  ```
- **Uninstall:**
  ```bash
  bash scripts/uninstall-linux.sh
  # Tambahkan --purge-data hanya jika ingin menghapus seluruh data lokal di ~/.local/share/LLSWeigh
  ```

### 5. Troubleshooting Kabel USB-Serial Indikator di Ubuntu / Linux
Jika indikator timbangan menggunakan kabel USB-Serial (khususnya chip **CH340**) dan port `/dev/ttyUSB0` belum terbaca atau muncul pesan izin ditolak (`EACCES`):
```bash
sudo bash /opt/llsweigh/scripts/setup-linux-serial.sh --disable-brltty
```
Lalu **logout dan login ulang** (atau cabut-pasang ulang kabel USB-Serial). Opsi `--disable-brltty` mencegah layanan Braille bawaan Ubuntu (`brltty`) merebut port chip CH340.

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

## Pemakaian Pertama Kali & Keamanan Data Saat Pembaruan

- **Instalasi Baru:** Saat aplikasi dijalankan pertama kali dengan basis data kosong, layar login otomatis menampilkan formulir **Pendaftaran Administrator Awal Offline** (tidak ada akun bawaan yang ditanam tetap).
- **Sinkronisasi Cloud Opsional (`https://llsweigh.com`):** Dapat dihubungkan kapan saja melalui **Pengaturan -> Sinkronisasi Cloud** untuk memantau pos timbang dari web maupun aplikasi mobile **LLS Weigh Monitor**, tanpa mengganggu operasional offline.
- **Pembaruan Versi (Upgrade Aman):** Data transaksi timbang, pengaturan profil usaha, master data, cadangan basis data (`.sql`), serta aktivasi lisensi perangkat **tidak akan terhapus** saat melakukan pembaruan versi—baik melalui installer terbaru maupun melalui tombol **Periksa Pembaruan** (oleh Administrator, otomatis mencadangkan `.sql` terlebih dahulu dan memverifikasi SHA-256 sebelum memasang pembaruan).