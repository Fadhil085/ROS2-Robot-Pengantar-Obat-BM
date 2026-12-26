# Anggota Kelompok

- Reyhand Shevanco      — NIM: 123430114 — Peran: Konfigurasi ROS 2 Lyrical, Pixi, dan `keyboard_publisher`
- M Fadhil Ananta Putra — NIM: 123430085 — Peran: Pengembangan `robot_subscriber` dan integrasi `turtlesim`
- Suci Aulia Rahmi      — NIM: 123430092 — Peran: Dokumentasi pengujian, `rqt_graph`, dan GitHub Pages
  
## Dokumentasi UAS Sistem Robot Medis — Robot Pengantar Obat (ROS 2)

> **Akses Web Dokumentasi Utama (GitHub Pages)**: *https://fadhil085.github.io/ROS2-Robot-Pengantar-Obat-BM/*
> 
> **[Buka Web Dokumentasi UAS] : https://github.com/Fadhil085/ROS2-Robot-Pengantar-Obat-BM/commit/accd03205ef076d15b7b6c0b61bf4b897def0f7d**
>
> *Panduan singkat: silakan klik tautan di atas untuk membuka halaman HTML lengkap (tampilan visual, penjelasan sistem, catatan kendala, dan galeri 10 screenshot yang bisa diperbesar). Tidak perlu mengklik file `index.html` secara langsung di GitHub.*

---

## Tentang Projek

Simulasi teleoperasi 2D **Robot Pengantar Obat (*Medical Delivery Robot*)** berbasis **ROS 2 Lyrical** dengan environment **Pixi** pada Windows 10. Sistem ini mensimulasikan kendali jarak jauh robot pengantar obat menuju ruang isolasi menggunakan simulator `turtlesim`, dilengkapi dua mode kecepatan adaptif (**Koridor** dan **Ruang Pasien/ICU**), pencatatan status misi, serta fitur **rem darurat**.

## Arsitektur Komunikasi ROS 2

Sistem terdiri dari 3 node aktif dan 2 topik utama (package Python: `robot_medis_pkg`):

| Komponen | Jenis | Peran | Topik Terkait |
| :--- | :--- | :--- | :--- |
| `/keyboard_publisher` | Node (Publisher) | Menerima input perintah keyboard operator (aman di Windows via `input()`) | Publish ke `/perintah_robot` (`std_msgs/msg/String`) |
| `/robot_subscriber` | Node (Subscriber & Publisher) | Memproses mode kecepatan, status pengantaran, rem darurat, dan log terminal | Subscribe `/perintah_robot`, publish ke `/turtle1/cmd_vel` (`geometry_msgs/msg/Twist`) |
| `/turtlesim` | Node (Simulator) | Menampilkan pergerakan dan jejak lintasan robot 2D | Subscribe `/turtle1/cmd_vel` |

## Pemetaan Tombol Kendali

| Tombol | Perintah (`/perintah_robot`) | Respon Robot |
| :--- | :--- | :--- |
| `w` / `s` | `MAJU` / `MUNDUR` | Bergerak lurus sesuai kecepatan mode aktif |
| `a` / `d` | `BELOK_KIRI` / `BELOK_KANAN` | Memutar arah hadap di tempat (`angular.z = ±1.5`) |
| `1` | `MODE_KORIDOR` | Mode kecepatan normal (`v = 2.0`) |
| `2` | `MODE_ICU` | Mode kecepatan aman/pelan (`v = 0.8`) |
| `m` / `t` | `MULAI_ANTAR` / `OBAT_TIBA` | Mencatat status misi pengantaran di log terminal |
| `x` | `DARURAT` | Rem darurat (`0.0`) disertai log `WARN` |
| `q` | `BERHENTI` | Menghentikan robot lalu menutup node publisher |

## Isi Repository

```text
.
├── README.md        # Ringkasan & tautan utama menuju web dokumentasi
├── index.html       # Halaman utama web dokumentasi UAS
├── style.css        # Styling responsif (Sage Green) & pop-up Lightbox
└── images/          # 10 tangkapan layar pengujian sistem
    ├── cmd 1 aktifkan turtle.png
    ├── cmd 2 robot subscriber.png
    ├── cmd 3 menggerakan turtle.png
    ├── demo turtle 1.png
    ├── demo turtle 2.png
    ├── error kendala 1.png
    ├── error kendala 2.png
    ├── hasil rqt 1.png
    ├── hasil rqt 2.png
    └── tree package.png
```

## Dokumentasi Lengkap di Halaman Web

Detail lebih lengkap tersedia pada tautan GitHub Pages di bagian atas, mencakup:
- Profil anggota kelompok dan pembagian peran
- Latar belakang dan langkah pembuatan sistem dari instalasi Pixi/ROS 2 hingga `colcon build`
- Galeri interaktif 10 screenshot (klik gambar untuk memperbesar via Lightbox)
- Catatan kendala & troubleshooting (`RTI Connext DDS warning`, `LoadLibrary error: 126`, path `local_setup.bat`, error `colcon_core.output_style`, dan `turtlesim` mentok dinding)
- Timeline pengerjaan hingga pengumpulan **31 Desember 2026**

## Cara Menjalankan Sistem Singkat (Lokal Windows)

Pada workspace `C:\ros2_ws` (setelah mengaktifkan `pixi shell` dan `local_setup.bat` di masing-masing terminal), jalankan keempat komponen di jendela CMD terpisah:

1. `ros2 run turtlesim turtlesim_node`
2. `ros2 run robot_medis_pkg robot_subscriber`
3. `ros2 run robot_medis_pkg keyboard_publisher`
4. `ros2 run rqt_graph rqt_graph`

*(Untuk CMD 2 dan CMD 3, panggil juga `call C:\ros2_ws\install\local_setup.bat` sebelum menjalankan node.)*

---

*Dokumentasi UAS ROS 2 Lyrical • Simulasi Robot Pengantar Obat • 2026*
