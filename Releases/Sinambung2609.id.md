# BlankOn Sinambung 26.09

Halaman ini untuk Anda yang ingin mengunduh dan memasang BlankOn. BlankOn Sinambung 26.09 adalah berkas pemasangan (berkas ISO) BlankOn Linux saat ini, diterbitkan pada 21 September 2026. Halaman ini menjelaskan arti nama berkas, tempat mengunduh, cara memeriksa bahwa unduhan lengkap dan benar, dan cara memulai pemasangan.

## Arti nama

Nama berkasnya `blankon-sinambung-26.09-verbeek-amd64.iso`. Setiap bagian punya arti:

- **Sinambung** adalah distribusi BlankOn. Ini adalah rilis bergulir (rolling release) berbasis Debian Sid: sistem mendapat paket baru dalam kelompok yang sudah diuji, sehingga tidak ada peningkatan versi besar.
- **26.09** adalah tanggal berkas ini: tahun 2026, bulan September.
- **Verbeek** adalah nama kode berkas ISO BlankOn.
- **amd64** berarti berkas ini untuk PC 64-bit dengan prosesor Intel atau AMD.

Setelah Anda memasang BlankOn, sistem Anda mendapat pembaruan dari Arsip, repositori paket BlankOn. Anda tidak perlu mengunduh berkas ISO baru untuk memperbarui sistem. Lihat [Managing Repository](../UserGuides/ManagingRepository.md).

## Unduh

Unduh berkas ISO dari Jahitan, server berkas ISO BlankOn:

https://jahitan.blankonlinux.id/releases/praya/current/

Direktori ini selalu berisi berkas terbaru. Jika ada berkas yang lebih baru, nama berkasnya memakai tanggal yang lebih baru dari `26.09`.

| Berkas | Isinya |
|---|---|
| [`blankon-sinambung-26.09-verbeek-amd64.iso`](https://jahitan.blankonlinux.id/releases/praya/current/blankon-sinambung-26.09-verbeek-amd64.iso) | Berkas pemasangan, sekitar 3,3 GB |
| [`blankon-sinambung-26.09-verbeek-amd64.iso.sha256sum`](https://jahitan.blankonlinux.id/releases/praya/current/blankon-sinambung-26.09-verbeek-amd64.iso.sha256sum) | Checksum SHA-256 dari berkas ISO |

Direktori yang sama juga berisi berkas `.packages`, `.files`, dan `.contents`. Berkas-berkas itu berisi daftar isi berkas ISO. Anda tidak membutuhkannya untuk memasang BlankOn.

## Periksa hasil unduhan

Checksum menunjukkan bahwa berkas terunduh lengkap dan tidak berubah. Unduh berkas checksum ke direktori yang sama dengan berkas ISO, lalu jalankan perintah untuk sistem Anda.

Di Linux:

```
sha256sum -c blankon-sinambung-26.09-verbeek-amd64.iso.sha256sum
```

Hasilnya harus `blankon-sinambung-26.09-verbeek-amd64.iso: OK`. Jika hasilnya `FAILED`, unduh ulang berkas ISO.

Di Windows, pada PowerShell:

```
Get-FileHash blankon-sinambung-26.09-verbeek-amd64.iso -Algorithm SHA256
```

Bandingkan hash pada hasilnya dengan kode panjang di berkas checksum. Keduanya harus sama. Huruf besar dan huruf kecil tidak berpengaruh.

## Pasang

1. Tulis berkas ISO ke flash disk USB berkapasitas 4 GB atau lebih. Di Linux Anda dapat memakai Diska (GNOME Disks), dengan menu "Pulihkan Citra Diska…" ("Restore Disk Image"). Di Windows Anda dapat memakai alat seperti Rufus atau balenaEtcher. Jika Rufus menanyakan mode yang dipakai, pilih mode "DD Image". Semua data di flash disk akan terhapus.
2. Matikan Secure Boot di pengaturan firmware komputer Anda. Anda dapat menyalakannya lagi setelah pemasangan selesai. Lihat [Secure Boot](../UserGuides/SecureBoot.md).
3. Nyalakan komputer, lalu boot dari flash disk USB. BlankOn berjalan sebagai sistem live, yang dapat Anda coba tanpa memasangnya.
4. Jalankan pemasang dari sistem live, lalu ikuti langkah-langkahnya.

Jika Anda menemukan masalah, laporkan di https://github.com/BlankOn/blankon-linux/issues.
