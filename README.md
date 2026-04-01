# Personal NAS with FileBrowser & Tailscale
*Assignment 1 - Sistem Berbasis Mikroprosesor*

Proyek ini bertujuan untuk membangun sebuah **Network Attached Storage (NAS)** sederhana menggunakan perangkat Raspberry Pi yang dijalankan di lingkungan VirtualBox. Dengan mengintegrasikan **FileBrowser** sebagai pengelola file berbasis web dan **Tailscale** sebagai VPN/Virtual LAN, perangkat ini dapat berfungsi sebagai *cloud storage* pribadi yang dapat diakses secara aman dari mana saja tanpa konfigurasi jaringan yang rumit.

## 🚀 Fitur Utama
- **Akses Remote:** Menggunakan Tailscale (Virtual LAN) untuk menembus batasan NAT/Firewall.
- **Manajemen File Web-based:** Antarmuka GUI yang intuitif untuk upload, download, dan pembuatan folder.
- **Efisiensi:** Mengoptimalkan perangkat dengan sumber daya terbatas menjadi server fungsional (Edge Computing).

---

## 🛠️ Langkah Implementasi

### 1. Persiapan Jaringan (Tailscale)
Membangun Virtual LAN agar perangkat dapat berkomunikasi secara remote:
```bash
# 1. Instalasi Tailscale
curl -fsSL [https://tailscale.com/install.sh](https://tailscale.com/install.sh) | sh

# 2. Aktivasi dan Autentikasi Perangkat
sudo tailscale up
```
### 2. Instalasi & Konfigurasi FileBrowser
Langkah-langkah untuk menyiapkan server FileBrowser dan basis data sistem:
```bash
# 1. Download Binary FileBrowser
curl -fsSL [https://raw.githubusercontent.com/filebrowser/get/master/get.sh](https://raw.githubusercontent.com/filebrowser/get/master/get.sh) | bash

# 2. Inisialisasi Database
filebrowser config init -d /home/raspberrypi/filebrowser.db

# 3. Konfigurasi Jaringan, Port Akses, dan Root Directory
filebrowser config set -d /home/raspberrypi/filebrowser.db --address 0.0.0.0 --port 8080 --root /home/raspberrypi

# 4. Membuat User Admin (Ganti [PASSWORD_ANDA] dengan sandi pilihan Anda)
filebrowser users add admin [PASSWORD_ANDA] --perm.admin -d /home/raspberrypi/filebrowser.db
```
### 3. Menjalankan Layanan
Gunakan perintah berikut untuk mengaktifkan server agar siap menerima koneksi dari perangkat luar:
```bash
# Menjalankan server FileBrowser menggunakan database yang telah dikonfigurasi
filebrowser -d /home/raspberrypi/filebrowser.db
```
### 4. Dokumentasi & Akses
Setelah layanan berstatus Listening, Anda dapat mengakses dashboard NAS melalui browser pada Laptop/Client:
```bash
URL: http://[IP_TAILSCALE_PI]:8080
Username: admin
Password: [PASSWORD_YANG_ANDA_BUAT]
```
---

Author: Sri Kusmiyati S.Si

Dosen: Muhammad Qomaruz Zaman, S.T., M.T., Ph.D.

Instansi: Institut Teknologi Sepuluh Nopember (ITS)

Link Youtube: https://youtu.be/2ZEbzzyr33g
