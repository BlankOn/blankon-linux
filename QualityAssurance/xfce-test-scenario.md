# Skenario Tes XFCE — BlankOn Linux Sinambung

Varian XFCE memakai aplikasi inti yang sama dengan Praya. Antarmuka desktop dan utilitas yang menempel pada shell memakai paket XFCE.

Dokumen ini dijalankan pada image XFCE. Kasus aplikasi inti (Firefox, LibreOffice, VLC, Audacious) hasilnya dibandingkan dengan Praya. Kasus UI hanya berlaku untuk XFCE.

Daftar paket mengacu pada ISO harian 26 Desember 2026:

`https://jahitan.blankonlinux.id/development/xfce/release-candidate/current/blankon-live-image-xfce-amd64.packages`

## Image

| Item        | Nilai                                                                                                                            |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Berkas      | `blankon-live-image-xfce-amd64.hybrid.iso`                                                                                       |
| Arsitektur  | amd64                                                                                                                            |
| Desktop     | XFCE 4.20, window manager `xfwm4`, sesi `xfce4-session`                                                                          |
| Layar masuk | LightDM + `lightdm-gtk-greeter`                                                                                                  |
| Pemasang    | Calamares (`calamares-settings-blankon`)                                                                                         |
| SHA256      | berkas `.sha256sum` di direktori image                                                                                           |
| Zsync       | `zsync http://jahitan.blankonlinux.id/development/xfce/release-candidate/current/blankon-live-image-xfce-amd64.hybrid.iso.zsync` |

Image development ini mengarah ke `arsip-dev.blankonlinux.id`.

## Cara mengisi hasil

Isi kolom **Hasil** dengan `PASS`, `FAIL`, atau `ON TEST`. Catat build ISO, mesin (bare metal atau VirtualBox), dan mode boot (BIOS atau UEFI) di laporan. Satu kegagalan tinggal di barisnya.

## 1. Identitas dan boot live

| ID    | Langkah                                                    | Hasil yang diharapkan                              | Hasil | Catatan |
| ----- | ---------------------------------------------------------- | -------------------------------------------------- | ----- | ------- |
| ID-01 | Unduh ISO dan bandingkan SHA256 dengan berkas `.sha256sum` | Hash sama                                          |       |         |
| ID-02 | Boot medium live sampai desktop                            | Plymouth BlankOn tampil, lalu desktop XFCE terbuka |       |         |
| ID-03 | Jalankan `echo $XDG_CURRENT_DESKTOP`                       | Keluaran memuat `XFCE`                             |       |         |
| ID-04 | Lihat panel, menu aplikasi, dan dekorasi jendela           | Whisker Menu, panel XFCE, dan `xfwm4` aktif        |       |         |
| ID-05 | Buka Whisker Menu dan cari Calamares                       | Entri pemasang BlankOn ada dan bisa dibuka         |       |         |

## 2. Instalasi

Lakukan salah satu jalur penuh, lalu jalur yang lain pada mesin atau disk bersih yang terpisah.

### Offline

Putuskan jaringan sebelum menjalankan Calamares.

| ID          | Langkah                                                                         | Hasil yang diharapkan                   | Hasil | Catatan |
| ----------- | ------------------------------------------------------------------------------- | --------------------------------------- | ----- | ------- |
| INST-OFF-01 | Jalankan Calamares tanpa jaringan, selesaikan partisi, pengguna, dan pemasangan | Pemasangan selesai tanpa kesalahan      |       |         |
| INST-OFF-02 | Reboot, lepas medium live                                                       | LightDM tampil                          |       |         |
| INST-OFF-03 | Masuk dengan pengguna yang dibuat di Calamares                                  | Sesi XFCE terbuka                       |       |         |
| INST-OFF-04 | Buat berkas di Beranda, logout, login kembali                                   | Berkas masih ada                        |       |         |
| INST-OFF-05 | Reboot dari menu sesi                                                           | Boot kembali ke LightDM, lalu sesi XFCE |       |         |

### Online

Sambungkan jaringan sebelum menjalankan Calamares.

| ID         | Langkah                                                   | Hasil yang diharapkan                                       | Hasil | Catatan |
| ---------- | --------------------------------------------------------- | ----------------------------------------------------------- | ----- | ------- |
| INST-ON-01 | Jalankan Calamares dengan jaringan, selesaikan pemasangan | Pemasangan selesai tanpa kesalahan                          |       |         |
| INST-ON-02 | Reboot dan masuk ke pengguna baru                         | LightDM lalu sesi XFCE                                      |       |         |
| INST-ON-03 | Buka Firefox ke satu situs HTTPS                          | Halaman termuat                                             |       |         |
| INST-ON-04 | Cek bahasa dan zona waktu                                 | Nilai yang dipilih di Calamares terbawa ke sistem terpasang |       |         |

## 3. Desktop XFCE

Jalankan pada sistem yang sudah terpasang.

| ID    | Langkah                                                                                                                             | Hasil yang diharapkan                                | Hasil | Catatan |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ----- | ------- |
| UI-01 | Boot sampai layar masuk                                                                                                             | LightDM GTK greeter tampil                           |       |         |
| UI-02 | Masuk ke sesi                                                                                                                       | Panel XFCE, Whisker Menu, dan `xfwm4` tampil         |       |         |
| UI-03 | `systemctl status lightdm`                                                                                                          | Service `active`                                     |       |         |
| UI-04 | Buka aplikasi dari Whisker Menu (Firefox)                                                                                           | Firefox terbuka                                      |       |         |
| UI-05 | Buka dari ikon panel, jika ikon itu ada                                                                                             | Aplikasi yang sesuai terbuka                         |       |         |
| UI-06 | Tutup jendela dari tombol dekorasi, lalu beralih jendela (Alt+Tab)                                                                  | Jendela tertutup. Fokus pindah ke jendela lain       |       |         |
| UI-07 | Ubah wallpaper lewat pengaturan desktop, logout, login                                                                              | Wallpaper yang dipilih tetap                         |       |         |
| UI-08 | Buka `xfce4-settings`: tampilan, papan ketik, dan panel. Ubah satu nilai yang aman (misalnya resolusi yang didukung), logout, login | Nilai tersimpan                                      |       |         |
| UI-09 | Ubah volume dari plugin panel                                                                                                       | Notifikasi `xfce4-notifyd` muncul dan volume berubah |       |         |
| UI-10 | Keluar dari menu sesi                                                                                                               | Kembali ke LightDM                                   |       |         |
| UI-11 | Reboot dari menu sesi                                                                                                               | Boot bersih ke LightDM                               |       |         |

## 4. Aplikasi inti

Aplikasi di bagian ini paketnya sama dengan image Praya. Langkah dan hasil yang diharapkan sama. Isi hasil XFCE di kolom Hasil. Bandingkan dengan laporan Praya bila ada.

| ID     | Langkah                                                         | Hasil yang diharapkan                                                    | Hasil | Catatan |
| ------ | --------------------------------------------------------------- | ------------------------------------------------------------------------ | ----- | ------- |
| APP-01 | Firefox: buka satu situs HTTPS                                  | Halaman termuat, peringatan sertifikat tidak muncul untuk situs yang sah |       |         |
| APP-02 | LibreOffice Writer: ketik teks, simpan `.odt`, tutup, buka lagi | Isi utuh                                                                 |       |         |
| APP-03 | LibreOffice Calc: isi angka, simpan `.ods`, buka lagi           | Nilai yang sama                                                          |       |         |
| APP-04 | LibreOffice Impress: buat satu slide, simpan `.odp`, buka lagi  | Slide yang sama                                                          |       |         |
| APP-05 | VLC: putar satu berkas video lokal                              | Ada gambar dan suara                                                     |       |         |
| APP-06 | Audacious: putar satu berkas audio lokal                        | Ada suara. Play dan pause bereaksi                                       |       |         |

## 5. Utilitas desktop

Peran ini pada Praya memakai aplikasi GNOME. Pada XFCE pakai aplikasi di kolom langkah.

| ID      | Langkah                                         | Hasil yang diharapkan                                                                        | Hasil | Catatan |
| ------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------- | ----- | ------- |
| UTIL-01 | Thunar: buat folder, salin berkas, hapus berkas | Operasi selesai dan tampilan langsung mengikuti                                              |       |         |
| UTIL-02 | Thunar: pasang flashdisk                        | Volume muncul dan isinya bisa dibuka                                                         |       |         |
| UTIL-03 | xfce4-terminal: jalankan `sudo id`              | Terminal terbuka. `sudo` meminta kata sandi, lalu selesai                                    |       |         |
| UTIL-04 | Mousepad: simpan `.txt`, tutup, buka lagi       | Isi utuh                                                                                     |       |         |
| UTIL-05 | Ristretto: buka satu berkas gambar              | Gambar tampil                                                                                |       |         |
| UTIL-06 | Atril: buka satu PDF, pindah halaman            | Halaman tampil dan bisa diganti                                                              |       |         |
| UTIL-07 | xfce4-screenshooter: ambil tangkapan layar      | Berkas gambar tersimpan dan bisa dibuka                                                      |       |         |
| UTIL-08 | xfce4-taskmanager                               | Daftar proses tampil, pemakaian CPU terlihat                                                 |       |         |
| UTIL-09 | gnome-disk-utility                              | Disk internal terlihat                                                                       |       |         |
| UTIL-10 | File Roller: buka satu arsip `.zip`             | Daftar isi tampil, satu berkas bisa diekstrak                                                |       |         |
| UTIL-11 | Catfish: cari nama berkas yang baru dibuat      | Berkas ditemukan dan bisa dibuka                                                             |       |         |
| UTIL-12 | Blueman: buka pengelola Bluetooth               | Adaptor terlihat. Jika mesin tidak punya adaptor, isi Hasil `ON TEST` dan catat perangkatnya |       |         |

## 6. Perangkat keras dan driver

| ID    | Langkah                                                 | Hasil yang diharapkan                                                                                                        | Hasil | Catatan |
| ----- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ----- | ------- |
| HW-01 | Pengaturan tampilan: pilih resolusi yang didukung panel | Tampilan berubah dan tetap dipakai setelah login ulang                                                                       |       |         |
| HW-02 | pavucontrol: pilih perangkat keluaran dan putar audio   | Suara keluar dari perangkat yang dipilih                                                                                     |       |         |
| HW-03 | nm-applet: sambungkan Wi-Fi atau Ethernet               | Ikon jaringan menunjukkan tersambung. Firefox membuka situs                                                                  |       |         |
| HW-04 | Pasang dan lepas flashdisk dari Thunar                  | Volume muncul saat dipasang dan hilang saat dilepas dengan aman                                                              |       |         |
| HW-05 | Laptop: tangguhkan sesi, lalu bangunkan                 | Kembali ke sesi yang sama, jaringan dan suara masih berfungsi. Pada mesin virtual, catat `ON TEST` bila tidur tidak didukung |       |         |

## 7. Pembaruan paket

Image development XFCE sudah mengarah ke `arsip-dev.blankonlinux.id`. Tes di bawah untuk image itu.

| ID     | Langkah                                  | Hasil yang diharapkan                                                                    | Hasil | Catatan |
| ------ | ---------------------------------------- | ---------------------------------------------------------------------------------------- | ----- | ------- |
| PKG-01 | Buka berkas sumber APT dan catat hostnya | Host yang terpasang tercatat. Pada ISO development, host itu `arsip-dev.blankonlinux.id` |       |         |
| PKG-02 | `sudo apt update`                        | Indeks selesai diambil                                                                   |       |         |
| PKG-03 | `sudo apt full-upgrade`                  | Peningkatan selesai. Tidak ada paket yang rusak (`apt-get check` bersih)                 |       |         |
| PKG-04 | Reboot, masuk kembali                    | Sesi XFCE tetap terbuka                                                                  |       |         |

Setelah ISO stabil XFCE terbit, ulangi jejak di [PackageUpdates.md](PackageUpdates.md): mulai dari `arsip.blankonlinux.id`, `full-upgrade`, pindah ke `arsip-dev`, lalu `full-upgrade` lagi. Perintah salinan untuk paket yang belum terpasang juga mengikuti dokumen itu. Pembaruan celah keamanan kritis dikonsultasikan ke tim OpSec.

## 8. Secure Boot

Jalankan pada firmware UEFI dengan Secure Boot aktif. Langkah ini sama dengan laporan Praya. Hasil XFCE dicatat terpisah.

| ID    | Langkah                               | Hasil yang diharapkan                                            | Hasil | Catatan |
| ----- | ------------------------------------- | ---------------------------------------------------------------- | ----- | ------- |
| SB-01 | Boot dengan EFI dan Secure Boot aktif | GRUB tampil, desktop BlankOn XFCE terbuka                        |       |         |
| SB-02 | `mokutil --sb-state`                  | `SecureBoot enabled`                                             |       |         |
| SB-03 | `cat /sys/kernel/security/lockdown`   | Mode lockdown aktif terbaca (`integrity` atau `confidentiality`) |       |         |
| SB-04 | `dmesg \| grep -iE 'secure boot'`     | Kernel mencatat Secure Boot aktif                                |       |         |

## 9. praya-service

Paket `praya-service` 1.4.0 ikut terpasang di ISO XFCE ini. Pada Praya, service ini punya kasus race boot (`#150`).

| ID     | Langkah                                               | Hasil yang diharapkan                                            | Hasil | Catatan |
| ------ | ----------------------------------------------------- | ---------------------------------------------------------------- | ----- | ------- |
| SVC-01 | Setelah sesi grafis, `systemctl status praya.service` | Catat `active`, `inactive`, atau `failed`                        |       |         |
| SVC-02 | `journalctl -b -u praya.service --no-pager`           | Catat ada atau tidaknya jejak race, crash, atau restart berulang |       |         |

Kriteria lulus belum dikunci. Tim desktop perlu menetapkan salah satu dari dua ini sebelum rilis:

- service aktif dan journal bersih, atau
- service tidak diaktifkan pada sesi XFCE, dan statusnya bukan `failed`

Sampai keputusan itu ada, Hasil `SVC-01` dan `SVC-02` diisi `ON TEST` plus status yang terbaca.

## Padanan Praya

Dipakai saat membandingkan laporan. Aplikasi inti sama. Utilitas desktop mengikuti shell.

| Peran           | Praya                                       | XFCE                      |
| --------------- | ------------------------------------------- | ------------------------- |
| Layar masuk     | GDM                                         | LightDM GTK greeter       |
| Sesi            | GNOME Shell + `praya-gnome-shell-extension` | `xfce4-session` + `xfwm4` |
| Menu aplikasi   | Grid aplikasi GNOME                         | Whisker Menu              |
| Pengaturan      | gnome-control-center                        | xfce4-settings            |
| Berkas          | Nautilus                                    | Thunar                    |
| Terminal        | Ptyxis                                      | xfce4-terminal            |
| Teks            | gedit                                       | Mousepad                  |
| Gambar          | Loupe                                       | Ristretto                 |
| PDF             | Papers                                      | Atril                     |
| Tangkapan layar | gnome-snapshot                              | xfce4-screenshooter       |
| Monitor proses  | gnome-system-monitor                        | xfce4-taskmanager         |
| Bluetooth       | gnome-bluetooth                             | Blueman                   |
| Daya            | Pengaturan GNOME                            | xfce4-power-manager       |
| Peramban        | Firefox                                     | Firefox                   |
| Kantor          | LibreOffice                                 | LibreOffice               |
| Video           | VLC                                         | VLC                       |
| Audio           | Audacious                                   | Audacious                 |
| Disk            | gnome-disk-utility                          | gnome-disk-utility        |
