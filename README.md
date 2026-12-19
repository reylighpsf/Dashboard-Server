# fathur-dev

Dashboard dan control plane server berbasis Rust untuk Debian 13 (Trixie) `amd64` yang mengelola mesin virtual KVM/QEMU, kontainer LXC, storage pool, software RAID, dan layanan NAS Samba melalui antarmuka web Modern Cloud Console (Dark-Only).

Proyek ini dikembangkan di atas fondasi multi-daemon Rust (`cero-ve` v1.0.1) dan dikustomisasi ulang untuk penggunaan homelab dan infrastruktur internal.

---

## Arsitektur Komponen

Berdasarkan `Cargo.toml`, sistem terdiri dari library inti `cero_core` dan 7 binary:

- `cero-proxy` (`src/bin/cero_proxy.rs`): Gateway web di port `8006` dengan deteksi otomatis HTTPS/TLS dan HTTP, menyajikan aset Web UI yang tertanam di binary, serta meneruskan permintaan API dan WebSocket ke `cero-daemon`.
- `cero-daemon` (`src/bin/cero_daemon.rs`): API control plane internal di `127.0.0.1:85` berbasis Axum dan Tokio untuk endpoint `/api/v1/...`, `/metrics` (Prometheus), terminal WebSocket (`/api/v1/shell/ws`), dan proxy VNC (`/api/v1/vms/{id}/vnc`).
- `cero-statd` (`src/bin/cero_statd.rs`): Pengumpul telemetri `/proc` setiap 2 detik dengan penyimpanan riwayat persisten ke disk.
- `cero-ha` (`src/bin/cero_ha.rs`): Daemon High-Availability watchdog (15 detik) serta penjadwal backup, replikasi, dan sinkronisasi cluster setiap 60 detik.
- `cero-guests` (`src/bin/cero_guests.rs`): Layanan boot/shutdown host untuk mounting remote storage, pengaturan spindown dan KSM, restorasi SDN dan firewall `nftables`, serta menyalakan atau mematikan VM/CT sesuai `startup_order`.
- `cero` (`src/bin/cero.rs`): Utilitas CLI untuk manajemen node, VM, CT, storage, backup, cluster, HA, dan audit log.
- `cero-installer` (`src/bin/cero_installer.rs`): Installer offline berbasis SquashFS (mode TUI dan grafis).

---

## Fitur Utama

- **Antarmuka Web Modern Cloud Console (`src/assets/`):**
  - Tema Dark-Only (Graphite `#111417`, Charcoal `#181C20`, aksen Emerald `#10B981`) sesuai panduan di [DESIGN.md](DESIGN.md).
  - Sidebar explorer yang dapat di-collapse (`Server View`, `Folder View`, `Storage View`, `Pool View`, `Tag View`).
  - Navigasi konteks horizontal di atas workspace utama.
  - Drawer Tasks & Cluster Log di bagian bawah dengan indikator jumlah task aktif di topbar.
  - Konsol VM inline via noVNC dan terminal host/CT via `xterm.js`.
- **Virtualisasi & Kontainer:**
  - **KVM/QEMU (`src/kvm.rs`):** SeaBIOS dan OVMF UEFI, Cloud-Init ISO, QMP hotplug, snapshot, clone/template, passthrough PCI/USB, serta import disk (`.vmdk`, `.vdi`, `.vhdx`, `.raw`).
  - **LXC (`src/lxc.rs`):** Manajemen kontainer, katalog template, pull OCI, snapshot, resize, clone, dan migrasi.
- **Storage, Disk & NAS:**
  - **Storage Pool (`src/storage_pools.rs`, `src/storage.rs`):** Directory, NFS, SMB/CIFS, ZFS, LVM-Thin, iSCSI, pengelolaan ISO, template LXC, dan snippets.
  - **Disk & RAID (`src/raid.rs`):** Pemantauan S.M.A.R.T, format/wipe/mount disk, spindown HDD, dan Software RAID (`mdadm`).
  - **NAS Samba (`src/smb.rs`):** Pengaturan SMB share dan user Samba langsung dari dashboard.
- **Jaringan, Keamanan & Cluster:**
  - **Networking & Firewall (`src/network.rs`, `src/firewall.rs`, `src/sdn.rs`):** Bridge, bond, VLAN, aturan `nftables` (IPSet, Alias, Security Group), dan SDN.
  - **Autentikasi & RBAC (`src/auth.rs`):** Password hashing Argon2id, 2FA TOTP, multi-user RBAC, `CeroAPIToken`, dan audit log.
  - **Cluster & Backup (`src/cluster.rs`, `src/backup.rs`, `src/enterprise.rs`):** Cluster mesh, HA failover, backup terjadwal, Corosync, ACME TLS, Ceph, dan export metrik Prometheus (`/metrics`).

---

## Instalasi di Linux (Debian 13 Trixie `amd64`)

Modul backend menggunakan API khusus Linux (`/proc/`, `std::os::unix`, `UnixStream`, QEMU, LXC, dan `nftables`). Untuk menjalankan server penuh, build dan install paket `.deb` langsung di Debian 13 (`amd64`).

### 1. Siapkan Tool Build & Rust

```bash
sudo apt-get update
sudo apt-get install -y git curl build-essential dpkg-dev pkg-config

curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
```

### 2. Clone Repository & Build Binary

```bash
git clone https://github.com/reylighpsf/Dashboard-Server.git
cd Dashboard-Server

cargo build --release
```

### 3. Kemas & Install Paket `.deb`

```bash
mkdir -p build packaging/cero-ve-native/usr/bin
for bin in cero cero-proxy cero-daemon cero-statd cero-ha cero-guests; do
  cp "target/release/${bin}" "packaging/cero-ve-native/usr/bin/${bin}"
  chmod 0755 "packaging/cero-ve-native/usr/bin/${bin}"
done

chmod 0755 packaging/cero-ve-native/DEBIAN/postinst \
           packaging/cero-ve-native/usr/sbin/cero-banner \
           packaging/cero-ve-native/etc/network/if-up.d/cero-banner

sed -i 's/\r$//' packaging/cero-ve-native/DEBIAN/postinst \
                packaging/cero-ve-native/usr/sbin/cero-banner \
                packaging/cero-ve-native/etc/network/if-up.d/cero-banner \
                packaging/cero-ve-native/etc/sysctl.d/99-cero-console.conf \
                packaging/cero-ve-native/etc/systemd/system/getty@tty1.service.d/override.conf \
                packaging/cero-ve-native/lib/systemd/system/cero-banner.service

dpkg-deb --build --root-owner-group packaging/cero-ve-native build/cero-ve-native_1.0.1_amd64.deb

sudo apt-get update
sudo apt-get install -y ./build/cero-ve-native_1.0.1_amd64.deb
```

### 4. Hapus Repo Upstream (Agar Paket Custom Tidak Tertimpa)

Skrip `postinst` bawaan masih menulis konfigurasi repo upstream ke `/etc/apt/sources.list.d/cero-ve.list`. Hapus file tersebut agar `apt upgrade` tidak menimpa build lokal Anda:

```bash
sudo rm -f /etc/apt/sources.list.d/cero-ve.list
```

### 5. Akses Dashboard

Cek status service lalu buka dari browser:

```bash
systemctl status cero-proxy cero-daemon cero-statd
```

```text
https://<IP_SERVER_LINUX>:8006
```

Login menggunakan akun Linux/PAM pada server (misalnya `root` beserta password root Debian Anda).

---

## Lisensi

Proyek ini menggunakan lisensi **[GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE)**.
