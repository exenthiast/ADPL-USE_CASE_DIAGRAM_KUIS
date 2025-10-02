# ADPL-USE_CASE_DIAGRAM_KUIS

flowchart TB
  %% Aktor
  M([Mahasiswa])
  D([Dosen Wali])

  subgraph S[SiKoA - Sistem Layanan Konseling Akademik]
    UC1((Cari Slot Kosong))
    UC2((Filter Slot))
    UC3((Pilih Mode))
    UC4((Pesan Sesi))
    UC5((Reschedule Sesi))
    UC6((Batalkan Sesi))
    UC7((Lihat Riwayat Sesi))
    UC8((Lihat Ringkasan Hasil))
    UC9((Sinkron ke Kalender))
    UC10((Terima Notifikasi))

    UC11((Atur Ketersediaan Slot))
    UC12((Tetapkan Mode Slot))
    UC13((Kelola Permintaan Jadwal))
    UC14((Catat Ringkasan Hasil Sesi))
  end

  %% Relasi Mahasiswa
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

  %% Relasi Dosen
  D --> UC11
  D --> UC12
  D --> UC13
  D --> UC14

  %% Hubungan antar use case
  UC4 -.-> UC9
  UC5 -.-> UC9
  UC1 -.-> UC2
  UC4 -.-> UC13
  UC5 -.-> UC13
  UC14 -.-> UC8
oke-width:1px;
  classDef uc fill:#efefef,stroke:#333,stroke-width:1px;
  class UC1,UC2,UC3,UC4,UC5,UC6,UC7,UC8,UC9,UC10,UC11,UC12,UC13,UC14 uc;
  
  <img width="3840" height="1083" alt="ADPL-UseCase-Kuis-543220" src="https://github.com/user-attachments/assets/93a3be88-aee9-4d58-92d8-5de6df589e22" />



