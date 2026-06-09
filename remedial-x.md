# SOAL REMEDIAL PHP

## Petunjuk Pengerjaan

1.  Tuliskan **kode program PHP** berikut secara lengkap dan rapi di **kertas polio bergaris**.
2.  Penulisan dilakukan **sebanyak 8 (delapan) kali**.
3.  Gunakan tinta berwarna biru atau hitam dan tulis dengan jelas agar mudah dibaca.
4.  Tidak diperkenankan menggunakan hasil fotokopi atau cetakan komputer.
5.  Hasil pekerjaan dikumpulkan **paling lambat tanggal 12 Juni 2026**.
6.  Keterlambatan pengumpulan akan mengikuti ketentuan yang berlaku.

---

## Soal Remedial

### Materi 1: Array Asosiatif Multidimensi (5 Data)

```php
<?php

$siswa = [
    [
        "nis" => "1001",
        "nama" => "Andi",
        "kelas" => "XI RPL 1"
    ],
    [
        "nis" => "1002",
        "nama" => "Budi",
        "kelas" => "XI RPL 1"
    ],
    [
        "nis" => "1003",
        "nama" => "Citra",
        "kelas" => "XI RPL 2"
    ],
    [
        "nis" => "1004",
        "nama" => "Dewi",
        "kelas" => "XI RPL 2"
    ],
    [
        "nis" => "1005",
        "nama" => "Eko",
        "kelas" => "XI RPL 3"
    ]
];

?>
```

### Materi 2: Menampilkan Data Array

```php
<?php

$siswa = [
    [
        "nis" => "1001",
        "nama" => "Andi",
        "kelas" => "XI RPL 1"
    ],
    [
        "nis" => "1002",
        "nama" => "Budi",
        "kelas" => "XI RPL 1"
    ],
    [
        "nis" => "1003",
        "nama" => "Citra",
        "kelas" => "XI RPL 2"
    ],
    [
        "nis" => "1004",
        "nama" => "Dewi",
        "kelas" => "XI RPL 2"
    ],
    [
        "nis" => "1005",
        "nama" => "Eko",
        "kelas" => "XI RPL 3"
    ]
];

foreach ($siswa as $data) {
    echo "NIS : " . $data['nis'] . "\n";
    echo "Nama : " . $data['nama'] . "\n";
    echo "Kelas : " . $data['kelas'] . "\n\n";
}

?>
```

### Materi 3: Menambahkan Data Array

```php
<?php

$siswa = [
    [
        "nis" => "1001",
        "nama" => "Andi",
        "kelas" => "XI RPL 1"
    ],
    [
        "nis" => "1002",
        "nama" => "Budi",
        "kelas" => "XI RPL 1"
    ],
    [
        "nis" => "1003",
        "nama" => "Citra",
        "kelas" => "XI RPL 2"
    ],
    [
        "nis" => "1004",
        "nama" => "Dewi",
        "kelas" => "XI RPL 2"
    ],
    [
        "nis" => "1005",
        "nama" => "Eko",
        "kelas" => "XI RPL 3"
    ]
];

$siswa[] = [
    "nis" => "1006",
    "nama" => "Fajar",
    "kelas" => "XI RPL 3"
];

foreach ($siswa as $data) {
    echo $data['nis'] . " - ";
    echo $data['nama'] . " - ";
    echo $data['kelas'] . "\n";
}

?>
```
