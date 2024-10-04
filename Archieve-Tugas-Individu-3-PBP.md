## Checkpoint Tugas Individu 3
✔  Membuat input form untuk menambahkan objek model pada app sebelumnya.\
✔  Tambahkan 4 fungsi views baru untuk melihat objek yang sudah ditambahkan dalam format XML, JSON, XML by ID, dan JSON by ID.\
✔  Membuat routing URL untuk masing-masing views yang telah ditambahkan pada poin 2.\
✔  Menjawab beberapa pertanyaan berikut pada README.md pada root folder.

### 1. Jelaskan mengapa kita memerlukan data delivery dalam pengimplementasian sebuah platform?
Jawab:\
    Ada beberapa alasan mengapa kita memerlukan data delivery dalam pengimplementasian sebuah platform.\
    \
    1. **Data yang konsisten**\
    Data delivery berperan sebagai jembatan antara pengguna dan sistem untuk memastikan informasi yang dibutuhkan tersedia dengan cepat, akurat dan dapat diakses dengan mudah. XML dan JSOn adalah format yag sering digunakan untuk mentransfer data antar platform atau sistem. Data delivery yang efisien dapat memastikan bahwa data dalam format XML dan JSON selalu tersedia dan dapat diakses oleh pengguna lain secara konsisten.\
    \
    2. **Kecepatan dan efisiensi**\
    XML dan JSON mendukung pengiriman data yang cepat dan efisien karena format yang ringan dan dapat diproses dengan mudah dengan berbagai sistem misalnya langsung membukanya di browser atau menggunakan postman.\
    \
    3. **Pengolahan data skala besar**\
    Sering kali XML dan JSON digunakan untuk menangani data dalam jumlah besar. Data delivery yang baik memungkinkan pemrosesan dan pengiriman data dalam jumlah besar tanpa mengurangi kinerja platform dan efisiensi.\
    \
    4. **Skalabilitas**\
    Karena data delivery dapat menangani data skala yang besar, sistem dapat menangani skala besar tersebut dengan stabil dan lancar.

### 2. Menurutmu, mana yang lebih baik antara XML dan JSON? Mengapa JSON lebih populer dibandingkan XML?
Jawab:\
    Ada benarnya bahwa JSON dikenal lebih populer dan lebih baik namun tidak menutup kemungkinan bahwa XML adalah metode data delivery yang buruk.\
    \
    1. **JSON lebih sederhana dan ringkas**\
    JSON mempunyai struktur yang sederhana dibanding XML yag terdiri dari *key-value-pairs* yang mana mirip dictionary yang ada di python. Sedangkan XML menggunakan tag yang mirip dengan HTML dan cendedrung menghasilkan file yang lebih besar.\
    \
    2. **Mudah dibaca dan ditulis**
    Karena JSON memiliki struktur yang sederhana, JSON mudah untuk dibaca dan ditulis dibanding XML. XML lebih rumit dan memiliki banyak tag sehingga XML sulit untuk diinterpretasikan.\
    \
    3. **Parsing lebih cepat dan sederhana**\
    Karena JSON memiliki struktur yang sederhana, parsing JSON dapat lebih cepat. Struktur JSON dapat langsung mendekati objek dalam banyak bahasa pemrograman dan mempermudah konversi JSON ke struktur data asli misalnya ke array atau dictionary. Sedangkan parsing XML rumit dan lambat karena memerlukan langkah langkah yang dapat memisahkan antara satu tag dengan tag lainnya.
    
### 3. Jelaskan fungsi dari method is_valid() pada form Django dan mengapa kita membutuhkan method tersebut?
Jawab:\
    Menurut saya fungsi method `is_valid()` diperlukan karena method tersebut digunakan untuk validasi data yang telah user input ke dalam formulir `create_product_entry.html`. Method `is_valid()` juga digunakan dalam membersihkan data sekaligus menyimpan data tersebut jika mengembalikan nilai `True`. Selain kegunaan diatas `is_valid()` juga dapat digunakan untuk keamanan data seperti input yang tidak sesuai field yang ditetapkan.

### 4. Mengapa kita membutuhkan csrf_token saat membuat form di Django? Apa yang dapat terjadi jika kita tidak menambahkan csrf_token pada form Django? Bagaimana hal tersebut dapat dimanfaatkan oleh penyerang?
Jawab:\
    Menurut saya `csrf_token` digunakan untuk keamanan/security yang dapat mencegah serangan CSRF. `csrf_token` adalah token keamanan yang memastikan hanya pengguna yang sah yang bisa melakukan tindakan pada aplikasi web. Token ini ditambahkan setiap orang yang ingin mengisi form dalam setiap permintaan **POST** ke server.\
    \
    Selain itu token CSRF berguna untuk verifikasi permiataan POST yang berasal dari aplikasi atau halaman web yang sah di aplikasi tersebut dan bukan sumber lain. Maka dari itu jika kita tidak menambahkan `csrf_token`, hacker dapat membuat user yang sedadng login tanpa sadar megirimkan permintaan yang tidak diinginkan ke dalam aplikasi atau halaman web.

### 5. Jelaskan bagaimana cara kamu mengimplementasikan checklist di atas secara step-by-step (bukan hanya sekadar mengikuti tutorial).
Jawab:\
    Setelah mengerjakan Tugas Individu 2 minggu lalu, saya melanjutkannya dengan membuat folder `templates` di dalam direktori `main` dan isi folder tsb dengan `base.html` yang nantinya akan digunakan sebagai template dasar yang berfungsi sebagai kerangka umum untuk halaman web lainnya. Jadi fondasi awal html untuk website akan berada di `base.html` dan bukan lagi di `main.html`.\
    \
    Kemudian tambahkan `BASE_DIR / 'templates'` pada file `settings.py` dan pada list variable `TEMPLATES`. Langkah tsb menunjukkan bahwa folder templates yang ada di dalam BASE_DIR (direktori dasar proyek) digunakan untuk menyimpan file template dan `APP_DIRS` digunakan untuk mengaktifkan pencarian file template di dalam setiap aplikasi Django yang ada di proyek tersebut.\
    \
    Langkah selanjutnya saya mengubah kode `main.html` yang ada di folder `main/templates` dengan menambahkan `{% extends 'base.html' %}` dan `{% block content %}` di awal kode dan `{% endblock content %}` di akhir kode yang berfungsi untuk menjadikan `base.html` sebagai template utama dan `main.html` sebagai template turunan/extend dari `base.html`.\
    \
    Setelah mengubah template per-html-an ini, saya mengubah primary key pada berkas `models.py` dari integer menjadi **UUID**. **UUID** adalah rangkaian alfanumerik berisi 36 karakter yang dapat digunakan untuk mengidentifikasi informasi. UUID sering digunakan, misalnya, untuk mengidentifikasi baris data dalam tabel basis data, dengan setiap baris diberi UUID tertentu. UUID menjadi salah celah terhadap keamanan aplikasi Django karena perlu dilakukan enumerasi terhadap ID dari objek yang terdapat pada aplikasi.\
    \
    Menambahkan UUID pada `models.py` dengan cara menambahkan `import uuid` dan baris `id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)`. Penjelasan sedikit tentang baris tsb, primary_key = True adalah dimana primary yang sebelumnya integer diubah menjadi UUID. Default adalah versi terbaru dari UUID4 dan editable = False adalah dimana UUID tersebut tidak dapat diedit dan bersifat tetap. Kemudian sebelum melakukan langkah `python manage.py makemigrations` dan `python manage.py migrate`, perlu menghapus file basis data `**db.sqlite3**` karena file tersebut akan menimbulkan error jika kita melakukan *makemigration* dan *migrate*.\
    \
    Setelah langkah - langkah diatas, saya membuat `forms.py` yang akan berhubungan dengan `models.py`. Di `forms.py` ini akan berisi import `Ecommerce`, import ModelForm dan  class `EcommerceEntryForm` yang berisikan `model = Ecommerce` dan fields yang sudah di definisikan pada class `Ecommerce` pada file `models.py`. Pindah ke views.py dan buat fungsi `create_product_entry` untuk menerima parameter request dan berfungsi untuk membuat `MoodEntryForm` baru dengan memasukkan *QueryDict* berdasarkan input dari user pada `request.POST`, memvalidasi isi input dari form, membuat dan menyimpan data dari form dan melakukan redirect ke fungsi `show_main` pada views aplikasi `main` setelah data form berhasil disimpan. Setelah itu menambahkan path di `urls.py` yng ada di folder `main` dengan menambahkan `path('create-mood-entry', create_mood_entry, name='create_mood_entry'),` didalam `urlpatterns`.\
    \
    Kemudian saya membuat file `create_product_entry.html` yang digunakan untuk membuat halaman web yang berisi input nama produk, harga, kuantitas dan deskripsi dari barang yang ingin ditambahkan ke database dan di tampilkan di `main.html`.\
    \
    Lalu pada `main.html` buat conditionals dengan if else yang mana akan menampilkan produk jika sudah ditambahkan dan menampilkan tulisan `Belum ada produk yang ditambahkan ke e-commerce ini` jika belum ada barang yang ditambahkan.\
    \
    Dibagian ini setelah menambahkan data produk kedalam website, diperlukan data - data yang sudah diinput kedalam format XML dan JSON. Caranya adalah membuat fungsi `show_xml` dan `show_json`. Kedua fungsi tersebut menampilkan data yang sudah diinput user ke form yang ada di dalam website secara keseluruhan atau semuanya. Lalu buat juga fungsi `show_xml_by_id` dan `show_json_by_id`. Kedua fungsi tersebut sama dengan fungsi sebelumnya namun fungsi yang ini dapat menampilkan private key yang berbentuk UUID. Setelah semua fungsi sudah dibuat, saya menambahkan import pada `urls.py` pada folder `main` seperti ini `from main.views import show_main, create_product_entry, show_xml, show_json, show_xml_by_id, show_json_by_id` dan tambahkan path menuju XML atay JSON di `urlpatterns`.\
    \
    Sedikit perubahan dari saya adalah pada `CSRF_TRUSTED_ORIGINS` yang ada di `settings.py`. Saya hanya menambahkan link menuju local host "http://localhost" dan "http://127.0.0.1". Karena jika saya menambahkan link pws http dan https saya, build saya di pws akan error. Namun perlu membuat deploy.yml dan membuat PWS_URL pada secret and variables di github.

### Dokumentasi Postman untuk XML dan JSON
**Dokumentasi XML**\
*http://hadyan-fachri-riipedia.pbp.cs.ui.ac.id/xml/*
<img width="960" alt="xml" src="https://github.com/user-attachments/assets/6b6493af-1d45-46f9-8b28-4566c6e76436">

**Dokumentasi JSON**\
*http://hadyan-fachri-riipedia.pbp.cs.ui.ac.id/json/*
<img width="960" alt="image" src="https://github.com/user-attachments/assets/2472c4db-1047-4dc8-8e3c-f872bb0e1c2c">

**Dokumentasi XML dengan UUID**\
*http://hadyan-fachri-riipedia.pbp.cs.ui.ac.id/xml/a4c0a56b-5264-47dd-afb5-8c58312e0990/*
![image](https://github.com/user-attachments/assets/4603540d-162d-4018-9397-8fa162237851)

**Dokumentasi JSON dengan UUID**\
*http://hadyan-fachri-riipedia.pbp.cs.ui.ac.id/json/a4c0a56b-5264-47dd-afb5-8c58312e0990/*
![image](https://github.com/user-attachments/assets/434d7918-3b8b-4f23-8409-81236540bfe2)