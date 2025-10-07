- Nama : Muhamad Nikmal Wahid
- kelas : TI 24 a3
- Pemrograman Web


# Pratikum 3: HTML Lanjutan

## Intruksi Praktikum 
- Siapkan Text editor seperti VScode
- Buat file baru
- Buat struktur dasar dari dokumen HTML
- Mengikuti langkah-langkah yang tertera
- Lakukan validasi dokumen CSS

# Membuat List
## Langkah-langkah pratikum 
Membuat dokumen HTML seperti berikut: 
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Lanjutan</title>
</head>
<body>
    <header>
        <h1>Membuat List</h1>
    </header>
</body>
</html>
```
## Membuat Ordered List
```
<section id="Order-list">
         <h2>Ordered List</h2>
         <ol>
            <li>Pemrograman Web</li>
            <li>Sistem Informasi</li>
            <li>Basis data 2</li>
         </ol>
    </section>
```
![Step1](ss1.png)
## Membuat Unordered List 
```
<section>
        <h2>Unordered List</h2>
        <ul type="square">
            <li>Jaringan Komputer</li>
            <li>Struktur Data</li>
            <li>Algoritma & Pemrograman</li>
        </ul>
    </section>
```
![Step2](ss2.png)
## Membuat Description List
```
<section id="unorder-list">
        <h2>Description List</h2>
        <dl>
            <dt>Fakultas Teknik</dt>
            <dd>Teknik Industri</dd>
            <dd>Teknik Informatika</dd>
            <dd>Teknik Lingkungan</dd>
            <dt>Fakultas Ekonomi dan Bisnis</dt>
            <dd>Akuntasi</dd>
            <dd>Manajemen</dd>
            <dd>Bisnis Digital</dd>
        </dl>
    </section>
```
![Step3](ss3.png)

# Membuat Tabel 
## Membuat pratikum
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Lanjutan</title>
</head>
<body>
    <header>
        <h1>Membuat List</h1>
    </header>
</body>
</html>
```
## Menambahkan kode 
```
<table border="1" cellpadding="4" cellspacing="0">
    <thead>
        <tr>
            <th>No.</th>
            <th>Fakultas</th>
            <th>Program Studi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1.</td>
            <td>Teknik</td>
            <td>Teknik Informatika</td>
        </tr>
        <tr>
            <td>2.</td>
            <td>Teknik</td>
            <td>Teknik Industri</td>
        </tr>
        <tr>
            <td>3.</td>
            <td>Teknik</td>
            <td>Teknik Lingkungan</td>
        </tr>
    </tbody>
</table>

```
![Step4](ss4.png)

## Mengatur Margin dan Padding
```
 <table border="1" cellpadding="4" cellspacing="0">
```
## Menggabungkan Sel Data 
```
<table border="1" cellpadding="6" cellspacing="0">
    <thead>
        <tr>
            <th>No.</th>
            <th>Fakultas</th>
            <th>Program Studi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1.</td>
            <td rowspan="3">Teknik</td>
            <td>Teknik Informatika</td>
        </tr>
        <tr>
            <td>2.</td>
            <td>Teknik Industri</td>
        </tr>
        <tr>
            <td>3.</td>
            <td>Teknik Lingkungan</td>
        </tr>
    </tbody>
</table>
```
![Step5](ss5.png)
# Membuat Form 
## Membuat File baru
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Lanjutan</title>
</head>
<body>
    <header>
        <h1>Membuat List</h1>
    </header>
</body>
</html>
```

## Menambahkan kode untuk membuat tabel sederhana
```
<form action="proses.php" method="Post">
        <fieldset>
            <legend>Data Pelanggan</legend>
            <p>
                <label for="nama">Nama</label>
                <input type="text" id="nama" name="nama">
            </p>
            <p>
                <label for="alamat">Alamat</label>
                <textarea id="alamat" name="alamat" cols="20" rows="3"></textarea>
            </p>
            <p>
                <label>Jenis Kelamin</label>
                <input id="jk_l" type="radio" name="kelamin" value="L" /><label for="jk_l">Laki-laki</label>
                <input id="jk_p" type="radio" name="kelamin" value="L" /><label for="jk_">Perempuan</label>
            </p>
            <p><input type="submit" value="login"></p>
        </fieldset>
    </form>
```
![Step6](ss6.png)
## Menambahkan Style pada Form 
```
<style>
        form p > label {
            display: inline-block;
            width: 100px;
        }

        form input [type="text"], form textarea {
            border: 1px solid #197a43;
        }
        form input[type="submit"] {
            border: 1px solid #197a43;
            background: #197a43;
            color: #fff;
            font-weight: bold;
            padding: 5px 15px;
        }
    </style>
```
![Step7](ss7.png)

# Pertanyaan dan Tugas
1. Buatlah form yang menampilkan dropdown menu dan listbox dengan multiple selection.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Data Mahasiswa</title>
</head>
<body>
    <header>
        <h1>Form Data Mahasiswa</h1>
    </header>

    <form action="proses.php" method="Post">
        <fieldset>
            <legend>Data Mahasiswa</legend>

            <p>
                <label for="nama">Nama</label>
                <input type="text" id="nama" name="nama" placeholder="Masukkan nama lengkap">
            </p>

            <p>
                <label for="nim">NIM</label>
                <input type="text" id="nim" name="nim" placeholder="Masukkan NIM">
            </p>

            <p>
                <label>Jenis Kelamin</label>
                <input id="jk_l" type="radio" name="kelamin" value="L">
                <label for="jk_l">Laki-laki</label>
                <input id="jk_p" type="radio" name="kelamin" value="P">
                <label for="jk_p">Perempuan</label>
            </p>

            <p>
                <label for="prodi">Program Studi</label>
                <select id="prodi" name="prodi">
                    <option value="ti">Teknik Informatika</option>
                    <option value="si">Sistem Informasi</option>
                    <option value="mi">Manajemen Informatika</option>
                    <option value="tl">Teknik Lingkungan</option>
                </select>
            </p>

            <p>
                <label for="minat">Bidang Minat</label>
                <select id="minat" name="minat[]" size="3" multiple>
                    <option value="web">Web Development</option>
                    <option value="mobile">Mobile Development</option>
                    <option value="ai">Artificial Intelligence</option>
                    <option value="data">Data Science</option>
                    <option value="network">Computer Network</option>
                </select>
            </p>


            <p>
                <input type="submit" value="Kirim Data">
            </p>
        </fieldset>
    </form>

    <style>
        form p > label {
            display: inline-block;
            width: 120px;
        }

        form input[type="text"],
        form textarea,
        form select {
            border: 1px solid #197a43;
            padding: 4px;
            border-radius: 3px;
        }

        form input[type="submit"] {
            border: 1px solid #197a43;
            background: #197a43;
            color: #fff;
            font-weight: bold;
            padding: 5px 15px;
            cursor: pointer;
        }

        form input[type="submit"]:hover {
            background: #145a32;
        }
    </style>
</body>
</html>
```
![Step8](ss8.png)


   


