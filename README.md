Nama : Zahrah Amanda Fauziyah
Kelas : TI.24.A.2
NIM : 312410193
Mata Kuliah : Pemrograman Web 1

-PHP Dasar
<!DOCTYPE html>
<html>
<head>
    <title>Belajar PHP Dasar</title>
</head>
<body>
    <h1>Belajar PHP Dasar</h1>
    <?php
        echo "Hello World";
    ?>
</body>
</html>

<img width="419" height="153" alt="Cuplikan layar 2025-11-10 135205" src="https://github.com/user-attachments/assets/a39a7be3-b8a6-4867-80aa-9db22d3c4b16" />

Penjelasan : 🔹 Fungsi:
Menampilkan teks “Hello World” menggunakan perintah echo dalam PHP.
Ini adalah contoh paling sederhana untuk memastikan PHP berjalan dengan benar di server.

-Variabel PHP 
<!DOCTYPE html>
<html>
<head>
    <title>Belajar PHP Dasar</title>
</head>
<body>
    <h1>Belajar PHP Dasar</h1>
    <?php
        echo "Hello World NIM : 312410193<br>";
        echo "Nama : Zahrah Amanda Fauziyah";
    ?>
</body>
</html>

<img width="407" height="188" alt="Cuplikan layar 2025-11-10 135437" src="https://github.com/user-attachments/assets/08f1d4d9-df3e-4564-9129-e08ae72677f2" />

Penjelasan : 🔹 Fungsi:
Menampilkan data pribadi menggunakan PHP.
Menunjukkan bahwa PHP dapat digunakan untuk menampilkan teks dinamis (mengambil dari variabel atau input pengguna).

-Membuat form input
<!DOCTYPE html>
<html>
<head>
    <title>Form Input</title>
    <style>
        body { background-color:#ede9fe; font-family: Poppins; }
        .card { background:white; border-radius:20px; padding:30px; width:350px;
                margin:auto; margin-top:100px; box-shadow:0 0 20px rgba(0,0,0,0.1); }
        input { border:2px solid #b48cf0; padding:10px; border-radius:10px; width:100%; }
        button { background:#b48cf0; border:none; padding:10px 20px; color:white;
                 border-radius:10px; margin-top:10px; cursor:pointer; }
        button:hover { background:#9a6de0; }
        h2 { color:#7b46c5; }
    </style>
</head>
<body>
<div class="card">
    <h2>Form Input</h2>
    <form method="post">
        Nama: <br>
        <input type="text" name="nama" required><br>
        <button type="submit">Kirim</button>
    </form>
    <?php
        if($_SERVER["REQUEST_METHOD"] == "POST"){
            $nama = $_POST['nama'];
            echo "<h3>Selamat Datang $nama 💜</h3>";
        }
    ?>
</div>
</body>
</html>

<img width="829" height="603" alt="Cuplikan layar 2025-11-10 140956" src="https://github.com/user-attachments/assets/7118c5c8-0a02-46fc-9e58-bd19695063e7" />

Penjelasan : 🔹 Fungsi:
User dapat menginput nama.
PHP menangkap data dari form dan menampilkan pesan sambutan.
Desain menggunakan warna lavender aesthetic.

<h2>1️⃣ Kondisi IF</h2>
<?php
$nilai = 85;
if($nilai >= 90) echo "Grade kamu adalah: A";
elseif($nilai >= 80) echo "Grade kamu adalah: B";
else echo "Grade kamu adalah: C";
?>

<h2>2️⃣ Kondisi SWITCH</h2>
<?php
$hari = "Rabu";
switch($hari){
    case "Senin": echo "Awali minggu dengan semangat!"; break;
    case "Rabu": echo "Sudah pertengahan minggu, semangat terus!"; break;
}
?>

<h2>3️⃣ Perulangan FOR</h2>
<?php
for($i=1; $i<=5; $i++){
    echo "Perulangan ke-$i 💜<br>";
}
?>

<img width="1624" height="817" alt="Cuplikan layar 2025-11-10 150213" src="https://github.com/user-attachments/assets/b0bd8b4f-45b2-478a-a3b2-d44d712efe87" />

Penjelasan : 🔹 Fungsi:
Melatih logika dasar pemrograman PHP (kondisi dan perulangan).
Dihiasi dengan gaya warna lavender pastel agar menarik dan tidak monoton.

Pertanyaan dan Tugas
Buatlah program PHP sederhana dengan menggunakan form input yang menampilkan
nama, tanggal lahir dan pekerjaan. Kemudian tampilkan outputnya dengan menghitung
umur berdasarkan inputan tanggal lahir. Dan pilihan pekerjaan dengan gaji yang
berbeda-beda sesuai pilihan pekerjaan.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Form Biodata - Lavender Dreamy</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600&display=swap');

        body {
            font-family: "Poppins", sans-serif;
            background: linear-gradient(135deg, #E6E6FA, #D8BFD8);
            height: 100vh;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            animation: fadeIn 1s ease-in-out;
        }

        @keyframes fadeIn {
            from {opacity: 0; transform: scale(0.98);}
            to {opacity: 1; transform: scale(1);}
        }

        .container {
            background-color: #fff;
            border-radius: 25px;
            box-shadow: 0 0 25px rgba(147, 112, 219, 0.3);
            width: 420px;
            padding: 40px;
            text-align: center;
            transition: all 0.3s ease;
            animation: slideUp 1s ease;
        }

        @keyframes slideUp {
            from {opacity: 0; transform: translateY(50px);}
            to {opacity: 1; transform: translateY(0);}
        }

        h2 {
            color: #7B68EE;
            margin-bottom: 25px;
            text-shadow: 0 0 10px rgba(147, 112, 219, 0.4);
        }

        label {
            display: block;
            margin-top: 15px;
            color: #4B0082;
            font-weight: 500;
            text-align: left;
        }

        input[type="text"],
        input[type="date"],
        select {
            width: 100%;
            padding: 10px;
            margin-top: 5px;
            border-radius: 10px;
            border: 2px solid #D8BFD8;
            outline: none;
            font-size: 15px;
            transition: 0.3s;
            background-color: #faf9ff;
        }

        input[type="text"]:focus,
        input[type="date"]:focus,
        select:focus {
            border-color: #9370DB;
            box-shadow: 0 0 12px #C8A2C8;
        }

        input[type="submit"] {
            background-color: #9370DB;
            color: white;
            border: none;
            border-radius: 12px;
            padding: 12px 25px;
            margin-top: 25px;
            font-size: 16px;
            cursor: pointer;
            transition: 0.4s;
            box-shadow: 0 0 15px rgba(147, 112, 219, 0.4);
        }

        input[type="submit"]:hover {
            background-color: #8A2BE2;
            box-shadow: 0 0 25px rgba(138, 43, 226, 0.6);
            transform: translateY(-2px);
        }

        .hasil {
            margin-top: 30px;
            background-color: #F9F5FF;
            border-radius: 18px;
            padding: 20px;
            text-align: left;
            box-shadow: 0 0 20px rgba(186, 85, 211, 0.3);
            color: #4B0082;
            animation: fadeUp 0.8s ease;
        }

        @keyframes fadeUp {
            from {opacity: 0; transform: translateY(20px);}
            to {opacity: 1; transform: translateY(0);}
        }

        .hasil h3 {
            text-align: center;
            color: #8A2BE2;
            margin-bottom: 15px;
            text-shadow: 0 0 10px rgba(186, 85, 211, 0.4);
        }

        .emoji {
            font-size: 25px;
        }

        .footer {
            margin-top: 20px;
            font-size: 13px;
            color: #8B7FBF;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>💜 Form Biodata Lavender Dreamy 💜</h2>
    <form method="post">
        <label>Nama Lengkap:</label>
        <input type="text" name="nama" placeholder="Masukkan nama kamu" required>

        <label>Tanggal Lahir:</label>
        <input type="date" name="tanggal_lahir" required>

        <label>Pekerjaan:</label>
        <select name="pekerjaan" required>
            <option value="">-- Pilih Pekerjaan --</option>
            <option value="Programmer">Programmer</option>
            <option value="Desainer">Desainer</option>
            <option value="Guru">Guru</option>
            <option value="Dokter">Dokter</option>
            <option value="Mahasiswa">Mahasiswa</option>
        </select>

        <input type="submit" value="✨ Tampilkan Data ✨">
    </form>

    <?php
    if ($_SERVER["REQUEST_METHOD"] == "POST") {
        $nama = htmlspecialchars($_POST['nama']);
        $tanggal_lahir = $_POST['tanggal_lahir'];
        $pekerjaan = $_POST['pekerjaan'];

        // Hitung umur otomatis
        $tanggal_lahir_obj = new DateTime($tanggal_lahir);
        $today = new DateTime();
        $umur = $today->diff($tanggal_lahir_obj)->y;

        // Tentukan gaji berdasarkan pekerjaan
        switch ($pekerjaan) {
            case "Programmer":
                $gaji = "Rp 10.000.000 💻";
                break;
            case "Desainer":
                $gaji = "Rp 8.000.000 🎨";
                break;
            case "Guru":
                $gaji = "Rp 6.000.000 📚";
                break;
            case "Dokter":
                $gaji = "Rp 15.000.000 🩺";
                break;
            case "Mahasiswa":
                $gaji = "Belum memiliki penghasilan 🏫";
                break;
            default:
                $gaji = "Tidak diketahui";
        }

        echo "<div class='hasil'>
                <h3>💫 Hasil Data Kamu 💫</h3>
                <p><strong>Nama:</strong> $nama</p>
                <p><strong>Tanggal Lahir:</strong> " . date('d F Y', strtotime($tanggal_lahir)) . "</p>
                <p><strong>Umur:</strong> $umur tahun</p>
                <p><strong>Pekerjaan:</strong> $pekerjaan</p>
                <p><strong>Gaji:</strong> $gaji</p>
              </div>";
    }
    ?>
    <div class="footer">Dibuat dengan 💜 oleh Zahrah Amanda</div>
</div>

</body>
</html>


<img width="397" height="680" alt="Cuplikan layar 2025-11-10 151659" src="https://github.com/user-attachments/assets/727981e6-df31-432a-a68b-30549e98b284" />

Penjelasan :🔹 Fungsi:
Menampilkan form biodata interaktif.
PHP memproses input dan menghitung umur otomatis dari tanggal lahir.
Desain lembut dan dreamy dengan nuansa ungu lavender 💜
