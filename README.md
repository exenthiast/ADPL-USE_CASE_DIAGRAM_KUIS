# ADPL-USE_CASE_DIAGRAM_KUIS

flowchart LR
  %% Aktor
  M([Mahasiswa]):::actor
  D([Dosen Wali]):::actor

  subgraph S[SiKoA]
    UC1[(Cari Slot Kosong)]
    UC2[(Filter Slot\n(tanggal/waktu/dosen))]
    UC3[(Pilih Mode\n(Online/Tatap Muka))]
    UC4[(Pesan Sesi)]
    UC5[(Reschedule Sesi)]
    UC6[(Batalkan Sesi)]
    UC7[(Lihat Riwayat Sesi)]
    UC8[(Lihat Ringkasan Hasil)]
    UC9[(Sinkron ke Kalender)]
    UC10[(Terima Notifikasi)]

    UC11[(Atur Ketersediaan Slot)]
    UC12[(Tetapkan Mode Slot)]
    UC13[(Kelola Permintaan Jadwal\n(terima/tolak/minta ubah))]
    UC14[(Catat Ringkasan Hasil Sesi)]
  end

  %% Relasi aktor -> use case
  M --> UC1
  M --> UC2
  M --> UC3
  M --> UC4
  M --> UC5
  M --> UC6
  M --> UC7
  M --> UC8
  M --> UC9
  M --> UC10

  D --> UC11
  D --> UC12
  D --> UC13
  D --> UC14

  %% "include" (digambar sebagai panah bantu)
  UC4 -. include .-> UC9
  UC5 -. include .-> UC9
  UC1 -. include .-> UC2

  %% Ketergantungan antar use case lintas peran
  UC4 -. notifikasi .-> UC13
  UC5 -. butuh persetujuan .-> UC13
  UC14 -. tampilkan ringkasan .-> UC8

  classDef actor fill:#fff,stroke:#333,stroke-width:1px;
  classDef uc fill:#efefef,stroke:#333,stroke-width:1px;
  class UC1,UC2,UC3,UC4,UC5,UC6,UC7,UC8,UC9,UC10,UC11,UC12,UC13,UC14 uc;
