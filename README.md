# Perancangan

![Teks Alternatif](./IMG/main.png)

### 1️⃣ : SUMBERDAYA

Blok ini berisi 5 komponen utama untuk ekstraksi dan penyimpanan energi fisik.

* **1. Sepeda:**
  * Satu unit sepeda statis (bisa dari sepeda bekas).
  * Sistem mekanik  *custom* : rantai atau v-belt,  *pulley* , dan dudukan khusus untuk menyambungkan putaran roda/pedal ke as motor DC.
* **2. Motor DC:**
  * Motor DC Magnet Permanen (PMDC) berkapasitas 250W - 350W (biasanya copotan sepeda listrik atau  *treadmill* ).
  * Dioda *Blocking* (misal: Dioda Schottky 10A-20A) dipasang di kabel positif (+) output motor untuk mencegah arus balik.
* **3. Step Down:**
  * Modul *High Power Buck Converter* (Step Down Adjustable).
  * Spesifikasi disarankan: 20A / 300W. Digunakan untuk membatasi tegangan liar dari motor DC menjadi tegangan stabil (misal maksimal 15V) sebelum masuk ke  *controller* .
* **4. Charge Controller:**
  * Modul *Solar Charge Controller* (SCC) tipe PWM atau MPPT berkapasitas 10A atau 20A. Berfungsi mengatur pengisian arus ke aki agar awet.
* **5. Baterai & Inverter:**
  * **Baterai:** Aki VRLA ( *Deep Cycle* ) 12V (kapasitas 20Ah hingga 50Ah) atau baterai Lithium yang setara.
  * **Inverter:** *Inverter DC to AC Pure Sine Wave (PSW)* dengan kapasitas 300W atau 500W (mengubah tegangan baterai 12V DC menjadi 220V AC untuk keperluan stopkontak/beban berat).

### 2️⃣ : KONTROLER

Blok ini berisi 4 komponen untuk pemrosesan data di dalam *dashboard* sepeda.

* **1. Sensor Tegangan dan Arus:**
  * Modul **INA219** (maksimal 26V / 3.2A) atau **INA226** (maksimal 36V / lebih akurat). Dipasang untuk membaca tegangan dan arus yang dihasilkan gowesan.
* **2. Kontroler (Mikrokontroler):**
  * Modul **ESP32** (Sangat disarankan) atau Arduino Nano. Sebagai "otak" untuk mengambil data dari sensor dan mengirimkannya ke jalur komunikasi.
* **3. Display:**
  * Layar LCD atau OLED lokal pada sepeda. Disarankan **OLED 0.96 inch (I2C)** atau **LCD 16x2 (I2C)** untuk menampilkan instruksi sederhana (seperti "Silakan Colok USB-C").
* **4. Komunikasi Serial:**
  * Modul **USB-to-TTL Converter** (misal: tipe CH340 atau CP2102).
  * *Port/Socket* tipe **USB Type-C Panel Mount** (Female) yang ditanam pada *dashboard* sepeda agar mudah dicolok oleh kabel dari *handphone* pengguna.

### 3️⃣ : PENGGUNA

Blok ini mewakili sisi pengguna yang berinteraksi dengan sistem.

* **1. User:**
  * Masyarakat atau pengguna sepeda yang melakukan gowesan.
* **2. Handphone:**
  * *Smartphone* Android yang dimiliki oleh pengguna.
  * Kabel Data USB Type-C ke Type-C (atau kabel OTG yang mendukung transfer data Serial).
* **3. APP (Aplikasi):**
  * Aplikasi berbasis Web ( *Progressive Web App* ) atau aplikasi *Native* Android.
  * Syarat mutlak: Aplikasi ini harus diprogram menggunakan **Web Serial API** (jika web) untuk dapat membaca *stream* data langsung dari kabel USB.

### 4️⃣ : SERVER

Blok *cloud* untuk menyimpan dan merekap data semua aktivitas sepeda.

* **1. Server:**
  * Layanan *Cloud VPS* (Virtual Private Server) atau layanan *Hosting* biasa.
  * Berisi kode *Backend* (API) yang ditulis dalam Node.js, Python, atau PHP untuk menerima kiriman data dari Handphone (App).
* **2. Database (My):**
  * Sistem manajemen basis data **MySQL** atau MariaDB. Digunakan untuk menyimpan *log* riwayat gowesan, ID Pengguna, total watt yang dihasilkan, dan cap waktu ( *timestamp* ).

### 5️⃣ : MANFA'AT DAYA

Blok luaran ( *output* ) tempat energi listrik disalurkan (beban listrik).

* **1. Penerangan Jalan dan Fasilitas Umum Lainnya:**
  * Lampu sorot LED atau lampu jalan DC 12V (lebih efisien tanpa  *inverter* ) atau AC 220V.
* **2. Pos Pengisian Daya Perangkat:**
  * Modul Step Down USB QC 3.0 (Fast Charging) yang ditanam pada pilar khusus, mengambil daya langsung dari baterai 12V untuk pengisian daya *smartphone* warga secara gratis.
* **3. Fasilitas Energi untuk UMKM atau Pedagang:**
  * Stopkontak atau colokan listrik yang bersumber dari *Inverter* (220V AC), bisa digunakan untuk lampu tenda pedagang atau alat elektronik berdaya kecil.
* **4. Sumberdaya Energi Taman (seperti kolam dan lainnya):**
  * Pompa celup air DC 12V untuk sirkulasi atau aerator kolam ikan di taman sekitar.
