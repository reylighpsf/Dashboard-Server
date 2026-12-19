# Thur-dev

Dashboard dan control plane server berbasis Rust untuk Debian 13 (Trixie) `amd64` yang mengelola mesin virtual KVM/QEMU, kontainer LXC, storage pool, software RAID, dan layanan NAS Samba melalui antarmuka web Modern Cloud Console (Dark-Only).

---

## Arsitektur Komponen

Berdasarkan `Cargo.toml`, sistem terdiri dari library inti `thur_dev_core` dan 7 binary:

- `thur-dev-proxy` (`src/bin/thur_dev_proxy.rs`): Gateway web di port `8006` dengan deteksi otomatis HTTPS/TLS dan HTTP, menyajikan aset Web UI yang tertanam di binary, serta meneruskan permintaan API dan WebSocket ke `thur-dev-daemon`.
- `thur-dev-daemon` (`src/bin/thur_dev_daemon.rs`): API control plane internal di `127.0.0.1:85` berbasis Axum dan Tokio untuk endpoint `/api/v1/...`, `/metrics` (Prometheus), terminal WebSocket (`/api/v1/shell/ws`), dan proxy VNC (`/api/v1/vms/{id}/vnc`).
- `thur-dev-statd` (`src/bin/thur_dev_statd.rs`): Pengumpul telemetri `/proc` setiap 2 detik dengan penyimpanan riwayat persisten ke disk.
- `thur-dev-ha` (`src/bin/thur_dev_ha.rs`): Daemon High-Availability watchdog (15 detik) serta penjadwal backup, replikasi, dan sinkronisasi cluster setiap 60 detik.
- `thur-dev-guests` (`src/bin/thur_dev_guests.rs`): Layanan boot/shutdown host untuk mounting remote storage, pengaturan spindown dan KSM, restorasi SDN dan firewall `nftables`, serta menyalakan atau mematikan VM/CT sesuai `startup_order`.
- `thur-dev` (`src/bin/thur_dev.rs`): Utilitas CLI untuk manajemen node, VM, CT, storage, backup, cluster, HA, dan audit log.
- `thur-dev-installer` (`src/bin/thur_dev_installer.rs`): Installer offline berbasis SquashFS (mode TUI dan grafis).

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
  - **Autentikasi & RBAC (`src/auth.rs`):** Password hashing Argon2id, 2FA TOTP, multi-user RBAC, `ThurAPIToken`, dan audit log.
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
mkdir -p build packaging/thur-dev-native/usr/bin
for bin in thur-dev thur-dev-proxy thur-dev-daemon thur-dev-statd thur-dev-ha thur-dev-guests; do
  cp "target/release/${bin}" "packaging/thur-dev-native/usr/bin/${bin}"
  chmod 0755 "packaging/thur-dev-native/usr/bin/${bin}"
done

chmod 0755 packaging/thur-dev-native/DEBIAN/postinst \
           packaging/thur-dev-native/usr/sbin/thur-dev-banner \
           packaging/thur-dev-native/etc/network/if-up.d/thur-dev-banner

sed -i 's/\r$//' packaging/thur-dev-native/DEBIAN/postinst \
                packaging/thur-dev-native/usr/sbin/thur-dev-banner \
                packaging/thur-dev-native/etc/network/if-up.d/thur-dev-banner \
                packaging/thur-dev-native/etc/sysctl.d/99-thur-dev-console.conf \
                packaging/thur-dev-native/etc/systemd/system/getty@tty1.service.d/override.conf \
                packaging/thur-dev-native/lib/systemd/system/thur-dev-banner.service

dpkg-deb --build --root-owner-group packaging/thur-dev-native build/thur-dev-native_1.0.1_amd64.deb

sudo apt-get update
sudo apt-get install -y ./build/thur-dev-native_1.0.1_amd64.deb
```

### 4. Akses Dashboard

Cek status service lalu buka dari browser:

```bash
systemctl status thur-dev-proxy thur-dev-daemon thur-dev-statd
```

```text
https://<IP_SERVER_LINUX>:8006
```

Login menggunakan akun Linux/PAM pada server (misalnya `root` beserta password root Debian Anda).

---

## Build & Instalasi via ISO Installer

Selain instalasi paket `.deb` di atas, Anda juga dapat membangun file `.iso` bootable (`thur-dev-native-1.0.1-amd64.iso`) berisi Debian 13 + SquashFS offline installer.

### Opsi A: Build `.iso` Otomatis via GitHub Actions

Workflow [.github/workflows/build.yml](.github/workflows/build.yml) akan membangun `.deb`, `.iso`, dan `SHA256SUMS` lalu menerbitkannya di tab **Releases** saat Anda push tag versi:

```bash
git tag v1.0.1
git push origin v1.0.1
```

### Opsi B: Build `.iso` Manual di Linux (`amd64`)

Pastikan Anda sudah menyelesaikan langkah build binary (`cargo build --release`) dan menghasilkan `build/thur-dev-native_1.0.1_amd64.deb`, serta memiliki ruang kosong sekitar 6-8 GB.

```bash
# 1. Install tool pembuat ISO
sudo apt-get update
sudo apt-get install -y \
  debootstrap squashfs-tools xorriso mtools \
  grub-common grub-pc-bin grub-efi-amd64-bin \
  curl ca-certificates

# 2. (Opsional untuk Debian 13 jika /tmp bertipe tmpfs dan ukurannya kecil)
# Alihkan folder kerja sementara dari /tmp ke /var/tmp:
sed -i 's|/tmp/thur-dev-iso-|/var/tmp/thur-dev-iso-|g' installer/build-native-iso.sh

# 3. Siapkan binary installer dan bangun file ISO
cp target/release/thur-dev-installer build/thur-dev-installer
chmod +x installer/build-native-iso.sh build/thur-dev-installer
sed -i 's/\r$//' installer/build-native-iso.sh

sudo bash installer/build-native-iso.sh \
  "1.0.1" \
  "build/thur-dev-native_1.0.1_amd64.deb" \
  "build/thur-dev-installer" \
  "build"

sudo chown -R "$(id -u):$(id -g)" build
ls -lh build/*.iso build/SHA256SUMS
```

### Cara Install dari File `.iso`

1. **Siapkan media boot:**
   - Untuk **VM** (KVM, Proxmox, VirtualBox, VMware): mount `thur-dev-native-1.0.1-amd64.iso` sebagai CD/DVD drive.
   - Untuk **server fisik / mini PC**: flash `.iso` ke USB flashdisk (min. 4 GB) dengan Balena Etcher, Rufus (DD mode), atau `sudo dd if=build/thur-dev-native-1.0.1-amd64.iso of=/dev/sdX bs=4M status=progress oflag=sync`.
2. **Pengaturan BIOS/UEFI:** aktifkan **Intel VT-x / AMD-V** dan nonaktifkan **Secure Boot**.
3. **Jalankan installer:** pada menu GRUB pilih **Install Thur-dev (Graphical GUI Installer)** atau **Terminal TUI Installer**, pilih target disk (data lama di disk target akan terhapus), atur password `root` serta jaringan (`DHCP` atau `Static IP` pada `vmbr0`), lalu klik **Install Thur-dev**.
4. **Reboot & akses:** cabut USB/ISO setelah instalasi selesai, reboot, lalu buka `https://<IP_SERVER>:8006` dari browser.

---

## Lisensi

Proyek ini menggunakan lisensi **[GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE)**.
