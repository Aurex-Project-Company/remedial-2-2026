# CRUD Menggunakan MySQLi Prosedural

## Petunjuk Pengerjaan

1.  Tuliskan **kode program PHP** berikut secara lengkap dan rapi di **kertas polio bergaris**.
2.  Penulisan dilakukan **sebanyak 5 (lima) kali**.
3.  Gunakan tinta berwarna biru atau hitam dan tulis dengan jelas agar mudah dibaca.
4.  Tidak diperkenankan menggunakan hasil fotokopi atau cetakan komputer.
5.  Hasil pekerjaan dikumpulkan **paling lambat tanggal 12 Juni 2026**.
6.  Keterlambatan pengumpulan akan mengikuti ketentuan yang berlaku.

---

## Soal Remedial

Salin kembali kode program PHP berikut sesuai materi yang telah dipelajari:

### **Koneksi Database (MySQLi Prosedural)**

```php
<?php
$koneksi = mysqli_connect("localhost", "root", "", "db_sekolah");

if (!$koneksi) {
    die("Koneksi gagal: " . mysqli_connect_error());
}
?>
```

### **Proses Tambah Data (Create)**

```php
<?php
include "koneksi.php";

$nama = $_POST['nama'];
$kelas = $_POST['kelas'];

$query = "INSERT INTO siswa(nama, kelas)

          VALUES('$nama', '$kelas')";

mysqli_query($koneksi, $query);

header("Location: index.php");
?>
```

### **Proses Membaca Data (Read)**

```php
<?php
include "koneksi.php";

$query = mysqli_query($koneksi, "SELECT * FROM siswa");

while ($data = mysqli_fetch_assoc($query)) {
    echo $data['id'];
    echo $data['nama'];
    echo $data['kelas'];
}
?>
```

### **Proses Mengubah Data (Update)**

```php
<?php
include "koneksi.php";

$id = $_POST['id'];
$nama = $_POST['nama'];
$kelas = $_POST['kelas'];

$query = "UPDATE siswa
          SET nama='$nama', kelas='$kelas'
          WHERE id='$id'";

mysqli_query($koneksi, $query);

header("Location: index.php");
?>
```

### **Proses Menghapus Data (Delete)**

```php
<?php
include "koneksi.php";

$id = $_GET['id'];

mysqli_query($koneksi, "DELETE FROM siswa WHERE id='$id'");

header("Location: index.php");
?>
```
