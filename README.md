# Lab4Web
## HTML
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Layout Sederhana</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div id="container">
        <header>
            <h1>Layout Sederhana</h1>
        </header>

        <nav>
            <a href="home.html" class="active">Home</a>
            <a href="artikel.html">Artikel</a>
            <a href="about.html">About</a>
            <a href="kontak.html">Kontak</a>
        </nav>

        <section id="hero">
            <h1>Hello World!</h1>
            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum lorem elit,
            iaculis in nisl volutpat, malesuada tincidunt arcu. Proin in leo fringilla,
            vestibulum mi porta, faucibus felis.</p>
            <a href="#" class="btn btn-large">Learn more &raquo;</a>
        </section>

        <section id="wrapper">
            <section id="main">
                <div class="row">
                    <div class="box">
                        <img src="https://dummyimage.com/120/db7d25/fff.png" alt="" class="image-circle">
                        <h3>Heading</h3>
                        <p>Donec sed odio dui. Etiam porta sem malesuada magna mollis euismod.</p>
                        <a href="#" class="btn btn-default">View detail</a>
                    </div>
                    <div class="box">
                        <img src="https://dummyimage.com/120/3e73e6/fff.png" alt="" class="image-circle">
                        <h3>Heading</h3>
                        <p>Donec sed odio dui. Etiam porta sem malesuada magna mollis euismod.</p>
                        <a href="#" class="btn btn-default">View detail</a>
                    </div>
                    <div class="box">
                        <img src="https://dummyimage.com/120/71e6d4/fff.png" alt="" class="image-circle">
                        <h3>Heading</h3>
                        <p>Donec sed odio dui. Etiam porta sem malesuada magna mollis euismod.</p>
                        <a href="#" class="btn btn-default">View detail</a>
                    </div>
                </div>

                <hr class="divider" />
                <article class="entry">
                    <h2>First featurette heading.</h2>
                    <img src="https://dummyimage.com/150/7b8a70/fff.png" alt="">
                    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum lorem
                    elit, iaculis in nisl volutpat, malesuada tincidunt arcu. Proin in leo fringilla,
                    vestibulum mi porta, faucibus felis.</p>
                </article>

                <hr class="divider" />
                <article class="entry">
                    <h2>Second featurette heading.</h2>
                    <img src="https://dummyimage.com/150/7b8a70/fff.png" alt="" class="right-img">
                    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum lorem
                    elit, iaculis in nisl volutpat, malesuada tincidunt arcu. Proin in leo fringilla,
                    vestibulum mi porta, faucibus felis.</p>
                </article>
            </section>

            <aside id="sidebar">
                <div class="widget-box">
                    <h3 class="title">Widget Header</h3>
                    <ul>
                        <li><a href="#">Widget Link</a></li>
                        <li><a href="#">Widget Link</a></li>
                        <li><a href="#">Widget Link</a></li>
                        <li><a href="#">Widget Link</a></li>
                        <li><a href="#">Widget Link</a></li>
                    </ul>
                </div>

                <div class="widget-box">
                    <h3 class="title">Widget Text</h3>
                    <p>Vestibulum lorem elit, iaculis in nisl volutpat, malesuada tincidunt arcu. Proin
                    in leo fringilla, vestibulum mi porta, faucibus felis.</p>
                </div>
            </aside>
        </section>

        <footer>
            <p>&copy; 2025 - Universitas Pelita Bangsa</p>
        </footer>
    </div>
</body>
</html>
```
# Output
```
Screenshot 2025-10-17 000125.png

## CSS 
```css
/* Import Google Font */
@import url('file:///C:/Kuliah/.vscode/Pratikum4.html');

/* Reset CSS */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Open Sans', sans-serif;
    color: #5a5a5a;
}

#container {
    width: 980px;
    margin: 0 auto;
    box-shadow: 0 0 1em #ccc;
}

/* Header */
header {
    padding: 20px;
}

header h1 {
    color: #777;
}

/* Navigasi */
nav {
    background-color: #1f5faa;
}

nav a {
    display: inline-block;
    padding: 15px 30px;
    color: #fff;
    text-decoration: none;
    font-weight: bold;
}

nav a.active, nav a:hover {
    background-color: #2b83ea;
}

/* Hero Panel */
#hero {
    background-color: #e4e4e5;
    padding: 50px 20px;
    margin-bottom: 20px;
}

#hero h1 {
    font-size: 35px;
    margin-bottom: 20px;
}

#hero p {
    font-size: 18px;
    margin-bottom: 20px;
    line-height: 25px;
}

/* Wrapper */
#wrapper {
    margin: 0;
}

/* Main Content */
#main {
    float: left;
    width: 640px;
    padding: 20px;
}

/* Sidebar */
#sidebar {
    float: left;
    width: 260px;
    padding: 20px;
}

/* Widget */
.widget-box {
    border: 1px solid #eee;
    margin-bottom: 20px;
}

.widget-box .title {
    background-color: #428bca;
    color: #fff;
    padding: 10px 16px;
}

.widget-box ul {
    list-style-type: none;
}

.widget-box li {
    border-bottom: 1px solid #eee;
}

.widget-box li a {
    display: block;
    padding: 10px 16px;
    text-decoration: none;
    color: #333;
}

.widget-box li a:hover {
    background-color: #eee;
}

.widget-box p {
    padding: 15px;
    line-height: 25px;
}

/* Box */
.box {
    float: left;
    width: 33.333%;
    text-align: center;
    padding: 0 10px;
}

.box img {
    border-radius: 50%;
}

.box h3 {
    margin: 15px 0;
}

.box p {
    font-size: 14px;
    margin-bottom: 15px;
}

/* Divider */
.divider {
    border: 0;
    border-top: 1px solid #eee;
    margin: 40px 0;
}

/* Entry */
.entry img {
    float: left;
    border-radius: 5px;
    margin-right: 15px;
}

.entry .right-img {
    float: right;
}

.entry h2 {
    margin-bottom: 20px;
}

.entry p {
    line-height: 25px;
}

/* Footer */
footer {
    clear: both;
    background-color: #1d1d1d;
    color: #eee;
    padding: 20px;
    text-align: center;
}

# Menambahkan Layout About Dan Kontak
## About
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About - Layout Sederhana</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div id="container">
        <header>
            <h1>Tentang Kami</h1>
        </header>

        <nav>
            <a href="home.html">Home</a>
            <a href="artikel.html">Artikel</a>
            <a href="about.html" class="active">About</a>
            <a href="kontak.html">Kontak</a>
        </nav>

        <section id="wrapper">
            <section id="main">
                <article class="entry">
                    <h2>Deskripsi Singkat</h2>
                    <p>Website ini dibuat sebagai latihan dalam memahami pembuatan layout web
                    sederhana menggunakan HTML5 dan CSS3. Tujuan dari praktikum ini adalah agar
                    mahasiswa mampu membuat struktur layout yang baik dan rapi menggunakan elemen
                    semantik HTML.</p>
                </article>

                <hr class="divider" />

                <article class="entry">
                    <h2>Portfolio</h2>
                    <div class="row">
                        <div class="box">
                            <img src="https://dummyimage.com/150/0099ff/fff.png" class="image-circle" alt="">
                            <h3>Desain Web</h3>
                            <p>Membuat tampilan website dengan HTML, CSS, dan JavaScript.</p>
                        </div>
                        <div class="box">
                            <img src="https://dummyimage.com/150/ff6600/fff.png" class="image-circle" alt="">
                            <h3>Fotografi</h3>
                            <p>Mengambil dan mengedit foto untuk kebutuhan konten digital.</p>
                        </div>
                        <div class="box">
                            <img src="https://dummyimage.com/150/33cc33/fff.png" class="image-circle" alt="">
                            <h3>UI/UX Design</h3>
                            <p>Merancang antarmuka aplikasi agar mudah digunakan dan menarik.</p>
                        </div>
                    </div>
                </article>
            </section>

            <aside id="sidebar">
                <div class="widget-box">
                    <h3 class="title">Tentang Kami</h3>
                    <p>Kami adalah mahasiswa Universitas Pelita Bangsa yang sedang belajar
                    pemrograman web dasar untuk memahami konsep layout, CSS, dan elemen semantik
                    HTML5.</p>
                </div>
            </aside>
        </section>

# Lanjutan
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kontak - Layout Sederhana</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div id="container">
        <header>
            <h1>Hubungi Kami</h1>
        </header>

        <nav>
            <a href="home.html">Home</a>
            <a href="artikel.html">Artikel</a>
            <a href="about.html">About</a>
            <a href="kontak.html" class="active">Kontak</a>
        </nav>

        <section id="wrapper">
            <section id="main">
                <article class="entry">
                    <h2>Formulir Kontak</h2>
                    <p>Silakan isi form berikut untuk menghubungi kami:</p>
                    <form action="#" method="post" class="contact-form">
                        <label for="nama">Nama:</label><br>
                        <input type="text" id="nama" name="nama" placeholder="Masukkan nama Anda" required><br><br>

                        <label for="email">Email:</label><br>
                        <input type="email" id="email" name="email" placeholder="Masukkan email Anda" required><br><br>

                        <label for="pesan">Pesan:</label><br>
                        <textarea id="pesan" name="pesan" rows="5" placeholder="Tulis pesan Anda..." required></textarea><br><br>

                        <button type="submit" class="btn btn-default">Kirim</button>
                    </form>
                </article>
            </section>

            <aside id="sidebar">
                <div class="widget-box">
                    <h3 class="title">Informasi Kontak</h3>
                    <p>Email: info@universitaspb.ac.id</p>
                    <p>Alamat: Jl. Inspeksi Kalimalang No.9, Cibatu, Kec. Cikarang Pusat</p>
                    <p>Telepon: (021) 28518181</p>
                </div>
            </aside>
        </section>

        <footer>
            <p>&copy; 2025 - Universitas Pelita Bangsa</p>
        </footer>
    </div>
</body>
</html>
        <footer>
            <p>&copy; 2025 - Universitas Pelita Bangsa</p>
        </footer>
    </div>
</body>
</html>
