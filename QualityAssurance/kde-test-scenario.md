# Skenario Tes KDE — BlankOn Linux Sinambung

Varian KDE memakai aplikasi inti yang sama dengan Praya untuk peramban, kantor, dan video. Antarmuka desktop dan utilitas yang menempel pada shell memakai KDE Plasma.

Dokumen ini dijalankan pada image KDE. Kasus Firefox, LibreOffice, dan VLC hasilnya dibandingkan dengan Praya. Kasus UI hanya berlaku untuk KDE.

Daftar paket mengacu pada ISO harian build `20261207-1` (7 Desember 2026):

`https://jahitan.blankonlinux.id/development/kde/release-candidate/current/blankon-live-image-kde-amd64.packages`

## Image

| Item | Nilai |
| --- | --- |
| Berkas | `blankon-live-image-kde-amd64.hybrid.iso` |
| Build | `20261207-1` |
| Arsitektur | amd64 |
| Desktop | KDE Plasma 6.7, `plasma-workspace`, compositor `kwin-wayland` |
| Layar masuk | SDDM (`sddm-theme-breeze`) |
| Pemasang | Calamares (`calamares-settings-blankon`) |
| SHA256 | berkas `.sha256sum` di direktori image |
| Zsync | `zsync http://jahitan.blankonlinux.id/development/kde/release-candidate/current/blankon-live-image-kde-amd64.hybrid.iso.zsync` |

Image development ini mengarah ke `arsip-dev.blankonlinux.id`. Sesi grafis berjalan di Wayland.

## Cara mengisi hasil

Isi kolom **Hasil** dengan `PASS`, `FAIL`, atau `ON TEST`. Catat build ISO, mesin (bare metal atau VirtualBox), dan mode boot (BIOS atau UEFI) di laporan. Satu kegagalan tinggal di barisnya.

## 1. Identitas dan boot live

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| ID-01 | Unduh ISO dan bandingkan SHA256 dengan berkas `.sha256sum` | Hash sama | | |
| ID-02 | Boot medium live sampai desktop | Plymouth BlankOn tampil, lalu desktop Plasma terbuka | | |
| ID-03 | Jalankan `echo $XDG_CURRENT_DESKTOP` dan `echo $XDG_SESSION_TYPE` | Desktop memuat `KDE`. Tipe sesi `wayland` | | |
| ID-04 | Lihat panel, menu aplikasi, dan dekorasi jendela | Panel Plasma, menu aplikasi, dan KWin aktif | | |
| ID-05 | Buka menu aplikasi dan cari Calamares | Entri pemasang BlankOn ada dan bisa dibuka | | |

## 2. Instalasi

Lakukan salah satu jalur penuh, lalu jalur yang lain pada mesin atau disk bersih yang terpisah.

### Offline

Putuskan jaringan sebelum menjalankan Calamares.

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| INST-OFF-01 | Jalankan Calamares tanpa jaringan, selesaikan partisi, pengguna, dan pemasangan | Pemasangan selesai tanpa kesalahan | | |
| INST-OFF-02 | Reboot, lepas medium live | SDDM tampil | | |
| INST-OFF-03 | Masuk dengan pengguna yang dibuat di Calamares | Sesi Plasma terbuka | | |
| INST-OFF-04 | Buat berkas di Beranda, logout, login kembali | Berkas masih ada | | |
| INST-OFF-05 | Reboot dari menu sesi | Boot kembali ke SDDM, lalu sesi Plasma | | |

### Online

Sambungkan jaringan sebelum menjalankan Calamares.

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| INST-ON-01 | Jalankan Calamares dengan jaringan, selesaikan pemasangan | Pemasangan selesai tanpa kesalahan | | |
| INST-ON-02 | Reboot dan masuk ke pengguna baru | SDDM lalu sesi Plasma | | |
| INST-ON-03 | Buka Firefox ke satu situs HTTPS | Halaman termuat | | |
| INST-ON-04 | Cek bahasa dan zona waktu | Nilai yang dipilih di Calamares terbawa ke sistem terpasang | | |

## 3. Desktop KDE

Jalankan pada sistem yang sudah terpasang.

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| UI-01 | Boot sampai layar masuk | SDDM tampil | | |
| UI-02 | Masuk ke sesi | Panel Plasma, menu aplikasi, dan KWin tampil | | |
| UI-03 | `systemctl status sddm` | Service `active` | | |
| UI-04 | Buka Firefox dari menu aplikasi | Firefox terbuka | | |
| UI-05 | Buka dari ikon panel, jika ikon itu ada | Aplikasi yang sesuai terbuka | | |
| UI-06 | Tutup jendela dari tombol dekorasi, lalu beralih jendela (Alt+Tab) | Jendela tertutup. Fokus pindah ke jendela lain | | |
| UI-07 | Ubah wallpaper lewat System Settings, logout, login | Wallpaper yang dipilih tetap | | |
| UI-08 | Buka System Settings: tampilan, papan ketik, dan panel. Ubah satu nilai yang aman (misalnya resolusi yang didukung), logout, login | Nilai tersimpan | | |
| UI-09 | Ubah volume dari applet panel | Notifikasi Plasma muncul dan volume berubah | | |
| UI-10 | Keluar dari menu sesi | Kembali ke SDDM | | |
| UI-11 | Reboot dari menu sesi | Boot bersih ke SDDM | | |

## 4. Aplikasi inti

Firefox, LibreOffice, dan VLC paketnya sama dengan image Praya. Langkah dan hasil yang diharapkan sama. Isi hasil KDE di kolom Hasil. Bandingkan dengan laporan Praya bila ada.

Pemutar musik di image ini Elisa. Paket Audacious tidak ada pada build `20261207-1`.

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| APP-01 | Firefox: buka satu situs HTTPS | Halaman termuat, peringatan sertifikat tidak muncul untuk situs yang sah | | |
| APP-02 | LibreOffice Writer: ketik teks, simpan `.odt`, tutup, buka lagi | Isi utuh | | |
| APP-03 | LibreOffice Calc: isi angka, simpan `.ods`, buka lagi | Nilai yang sama | | |
| APP-04 | LibreOffice Impress: buat satu slide, simpan `.odp`, buka lagi | Slide yang sama | | |
| APP-05 | VLC: putar satu berkas video lokal | Ada gambar dan suara | | |
| APP-06 | Elisa: putar satu berkas audio lokal | Ada suara. Play dan pause bereaksi | | |

## 5. Utilitas desktop

Peran ini pada Praya memakai aplikasi GNOME. Pada KDE pakai aplikasi di kolom langkah.

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| UTIL-01 | Dolphin: buat folder, salin berkas, hapus berkas | Operasi selesai dan tampilan langsung mengikuti | | |
| UTIL-02 | Dolphin: pasang flashdisk | Volume muncul dan isinya bisa dibuka | | |
| UTIL-03 | Konsole: jalankan `sudo id` | Terminal terbuka. `sudo` meminta kata sandi, lalu selesai | | |
| UTIL-04 | Kate: simpan `.txt`, tutup, buka lagi | Isi utuh | | |
| UTIL-05 | Gwenview: buka satu berkas gambar | Gambar tampil | | |
| UTIL-06 | Okular: buka satu PDF, pindah halaman | Halaman tampil dan bisa diganti | | |
| UTIL-07 | Spectacle: ambil tangkapan layar | Berkas gambar tersimpan dan bisa dibuka | | |
| UTIL-08 | System Monitor (`plasma-systemmonitor`) | Daftar proses tampil, pemakaian CPU terlihat | | |
| UTIL-09 | Disks (`plasma-disks`) | Disk internal terlihat | | |
| UTIL-10 | Ark: buka satu arsip `.zip` | Daftar isi tampil, satu berkas bisa diekstrak | | |
| UTIL-11 | KFind: cari nama berkas yang baru dibuat | Berkas ditemukan dan bisa dibuka | | |
| UTIL-12 | System Settings, bagian Bluetooth (Bluedevil) | Adaptor terlihat. Jika mesin tidak punya adaptor, isi Hasil `ON TEST` dan catat perangkatnya | | |
| UTIL-13 | Buka Discover | Jendela Discover terbuka dan daftar perangkat lunak atau pembaruan tampil | | |

## 6. Perangkat keras dan driver

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| HW-01 | System Settings, bagian tampilan: pilih resolusi yang didukung panel | Tampilan berubah dan tetap dipakai setelah login ulang | | |
| HW-02 | Applet volume atau System Settings (plasma-pa): pilih perangkat keluaran dan putar audio | Suara keluar dari perangkat yang dipilih | | |
| HW-03 | Applet jaringan (plasma-nm): sambungkan Wi-Fi atau Ethernet | Ikon jaringan menunjukkan tersambung. Firefox membuka situs | | |
| HW-04 | Pasang dan lepas flashdisk dari Dolphin | Volume muncul saat dipasang dan hilang saat dilepas dengan aman | | |
| HW-05 | Laptop: tangguhkan sesi, lalu bangunkan | Kembali ke sesi yang sama, jaringan dan suara masih berfungsi. Pada mesin virtual, catat `ON TEST` bila tidur tidak didukung | | |

## 7. Pembaruan paket

Image development KDE sudah mengarah ke `arsip-dev.blankonlinux.id`. Tes di bawah untuk image itu.

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| PKG-01 | Buka berkas sumber APT dan catat hostnya | Host yang terpasang tercatat. Pada ISO development, host itu `arsip-dev.blankonlinux.id` | | |
| PKG-02 | `sudo apt update` | Indeks selesai diambil | | |
| PKG-03 | `sudo apt full-upgrade` | Peningkatan selesai. Tidak ada paket yang rusak (`apt-get check` bersih) | | |
| PKG-04 | Reboot, masuk kembali | Sesi Plasma tetap terbuka | | |

Setelah ISO stabil KDE terbit, ulangi jejak di [PackageUpdates.md](PackageUpdates.md): mulai dari `arsip.blankonlinux.id`, `full-upgrade`, pindah ke `arsip-dev`, lalu `full-upgrade` lagi. Perintah salinan untuk paket yang belum terpasang juga mengikuti dokumen itu. Pembaruan celah keamanan kritis dikonsultasikan ke tim OpSec.

## 8. Secure Boot

Jalankan pada firmware UEFI dengan Secure Boot aktif. Langkah ini sama dengan laporan Praya. Hasil KDE dicatat terpisah.

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| SB-01 | Boot dengan EFI dan Secure Boot aktif | GRUB tampil, desktop BlankOn Plasma terbuka | | |
| SB-02 | `mokutil --sb-state` | `SecureBoot enabled` | | |
| SB-03 | `cat /sys/kernel/security/lockdown` | Mode lockdown aktif terbaca (`integrity` atau `confidentiality`) | | |
| SB-04 | `dmesg \| grep -iE 'secure boot'` | Kernel mencatat Secure Boot aktif | | |

## 9. praya-service

Build `20261207-1` tidak memuat paket `praya-service`. Kasus `SVC-01` dan `SVC-02` di [xfce-test-scenario.md](xfce-test-scenario.md) tidak dijalankan pada image ini.

| ID | Langkah | Hasil yang diharapkan | Hasil | Catatan |
| --- | --- | --- | --- | --- |
| SVC-01 | `systemctl status praya.service` | Unit tidak ditemukan | | |
| SVC-02 | `apt-cache policy praya-service` atau cek daftar paket image | Paket tidak terpasang | | |

Jika build berikutnya memasang `praya-service`, ganti kriteria ini dengan keputusan tim desktop: service aktif dan journal bersih, atau service tidak diaktifkan dan statusnya bukan `failed`.

## Padanan Praya

Dipakai saat membandingkan laporan. Firefox, LibreOffice, dan VLC sama. Utilitas desktop mengikuti shell.

| Peran | Praya | KDE |
| --- | --- | --- |
| Layar masuk | GDM | SDDM |
| Sesi | GNOME Shell + `praya-gnome-shell-extension` | Plasma Wayland + KWin |
| Menu aplikasi | Grid aplikasi GNOME | Menu aplikasi Plasma |
| Pengaturan | gnome-control-center | System Settings |
| Berkas | Nautilus | Dolphin |
| Terminal | Ptyxis | Konsole |
| Teks | gedit | Kate |
| Gambar | Loupe | Gwenview |
| PDF | Papers | Okular |
| Tangkapan layar | gnome-snapshot | Spectacle |
| Monitor proses | gnome-system-monitor | System Monitor |
| Bluetooth | gnome-bluetooth | Bluedevil |
| Daya | Pengaturan GNOME | Powerdevil |
| Peramban | Firefox | Firefox |
| Kantor | LibreOffice | LibreOffice |
| Video | VLC | VLC |
| Audio | Audacious | Elisa |
| Disk | gnome-disk-utility | plasma-disks |
| Toko perangkat lunak | gnome-software | Discover |
