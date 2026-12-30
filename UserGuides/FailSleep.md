# Intelskylake Prob with kernel 7.1
## Incorrect sleep behaviour on Intel Skylake laptop

# Perbaikan Suspend/Hibernate di BlankOn 26.0 (Reboot Saat Bangun)

> Catatan praktis: komputer berhasil tidur, tetapi saat dibangunkan melakukan
> **boot ulang penuh** (GRUB/logo boot muncul, uptime reset, pekerjaan hilang).
> Berlaku untuk semua pemicu: idle otomatis, menu power GNOME, tutup lid, dan
> `systemctl suspend` / `systemctl hibernate`.

---

## Gejala

- Layar mati / sistem masuk tidur Normal.
- Saat tombol ditekan atau lid dibuka → muncul boot awal, bukan desktop.
- `uptime -p` kembali ke hitungan menit.
- `journalctl --list-boots` menunjukkan BOOT ID baru setiap kali.

---

## Diagnosa singkat

| Pemeriksaan | Hasil | Kesimpulan |
|---|---|---|
| `cat /sys/power/mem_sleep` | `s2idle [deep]` | Kernel memakai **S3 deep**, yang gagal resume di mesin ini |
| `cat /sys/power/disk` | `[platform] shutdown reboot ...` | Hibernate memakai mode firmware `platform` |
| `cat /proc/cmdline` | `resume=UUID=1283ea60-...` | Perangkat resume sudah benar (`/dev/sda1`, swap 16 GB) |
| `/proc/swaps` | zram prio 100, sda1 prio -1 | initramfs-tools otomatis menolak zram → pilih sda1 (sudah benar) |
| GNOME idle | blank 5 menit, suspend 15 menit | Bukan salah setting GNOME |

Karena **semua** metode tidur berujung reboot, masalahnya di jalur resume
kernel/firmware — bukan di GNOME.

---

## Perbaikan

Simpan sebagai `/home/mandex/fix-sleep-blankon.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

RESUME_UUID=1283ea60-1502-425b-9f13-7ebbae7be703

sudo mkdir -p /etc/systemd/sleep.conf.d
sudo tee /etc/systemd/sleep.conf.d/10-sleep-fix.conf >/dev/null <<'EOF'
[Sleep]
MemorySleepMode=s2idle
HibernateMode=shutdown
EOF

sudo mkdir -p /etc/initramfs-tools/conf.d
echo "RESUME=UUID=${RESUME_UUID}" | sudo tee /etc/initramfs-tools/conf.d/resume >/dev/null

sudo update-initramfs -u
sudo systemctl daemon-reload
```

Jalankan:

```bash   
sudo bash /home/mandex/fix-sleep-blankon.sh
```

### Penjelasan

- **`MemorySleepMode=s2idle`** → systemd menulis `s2idle` ke
  `/sys/power/mem_sleep` saat suspend, melewati S3 `deep` yang bermasalah.
- **`HibernateMode=shutdown`** → hibernate tidak memakai mode firmware
  `platform`, melainkan `shutdown` + image ditulis ke swap; lebih handal.
- **`RESUME=UUID=...`** → initramfs diberi tahu secara eksplisit harus
  restore dari swap `/dev/sda1` saat boot setelah hibernate.
- `update-initramfs -u` → membangun ulang initramfs agar aturan resume aktif.
- `systemctl daemon-reload` → memuat ulang sleep.conf tanpa reboot.

---

## Verifikasi

```bash
cat /sys/power/mem_sleep     # harus: [s2idle] deep
uptime -p                    # catat sebelum tidur
sudo systemctl suspend
# bangunkan, lalu:
uptime -p                    # harus tidak reset
```

Lalu uji hibernate:

```bash
sudo systemctl hibernate
# nyalakan lagi, lalu cek uptime dan jendela aplikasi
```

> Catatan: `cat /sys/power/mem_sleep` bisa menampilkan `s2idle [deep]`
> sebelum perbaikan, lalu `[s2idle] deep` setelah systemd sempat menulis
> mode `s2idle` (yakni setelah perintah suspend pertama). Tanda `[ ]`
> menunjukkan mode yang sedang aktif.

---

## Trade-off

`s2idle` (suspend-to-idle) sedikit lebih boros baterai dibanding `deep` (S3),
karena CPU tetap dalam C-state dangkal. Sebagai gantinya, resume jauh lebih
handal di mesin ini.

---

## Cara kembali ke pengaturan awal

```bash
sudo rm /etc/systemd/sleep.conf.d/10-sleep-fix.conf
sudo rm /etc/initramfs-tools/conf.d/resume
sudo update-initramfs -u
sudo systemctl daemon-reload
```

---

## Jika masih reboot

Ambil log kernel dari boot sebelum reboot:

```bash
sudo journalctl -k -b -1 --no-pager | tail -100
sudo journalctl -b -1 --no-pager | grep -iE 'suspend|resume|panic|watchdog' | tail -60
```

Perhatikan baris terakhir sebelum kegagalan — biasanya terlihat driver yang
memicu panic saat resume (mis. i915, USB, atau Wi-Fi).

