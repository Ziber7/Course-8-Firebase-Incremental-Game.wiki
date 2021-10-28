Content Version History

| Time           | Version           | Author            | Changes/Improvement |
| ------------- |:-------------:| -----:| -----:|
| 12 September 2021 |1.1                | Naufal Jundi Abyan| First Build Project Build  |
| 2 Oktober 2021 |1.2                | Naufal Jundi Abyan| Add Local Save      |
| 3 Oktober 2021 |1.3                | Naufal Jundi Abyan| Add Cloud Save      |

## 1 Introduction
Incremental Game adalah game yang biasa juga disebut clicker game. Pada game ini player diharuskan untuk memainkan game dengan cara sederhana yaitu dengan tap pada coin yang tersedia untuk mengumpulkan score sebanyak-banyaknya. Game ini sudah mengimplementasikan firebase, jadi progress dari player akan tersimpan.

### 1.1 Purpose & Objective
Incremental Game berupa game casual, game ini targetkan pada player yang ingin bermain game pada waktu-waktu luang. Tujuan utama dalam game ini adalah mengumpulkan score sebanyak-banyaknya dengan cara tap pada layar untuk mendapatkan score dan player dapat mengupgrade score yang didapat dengan unlock dan menaikan level resource yang ada.


### 1.2 Project Scope
Game Incremental ini mengimplementasikan fitur-fitur berikut :
* Terdapat Auto Collect-System
* Fitur Upgrade level
* Fitur Unlock resource
* Fitur achievement
* Fitur penyimpanan local dan cloud

## 2 Technical Overview

### 2.1 Target System Requirements
Platform/OS: Android 4.1 API level 16

RAM: 512MB

### 2.2 Tools Used
| Users        | Tool           | Use  |
| ------------- |:-------------:| -----:|
| Prog      | Unity | ver 2018.3.3f1 |
| Prog      | Java SDK      |   ver 1.8.0_152 |
| Prog      | Firebase      |   ver 8.3 |

### 2.3 Engines & Middleware
Game ini dibuat dengan UNITY3D versi 2018.3.3f1, dengam menggunakan firebase sebagai cloud storage.

### 2.4 File Format
| File Type        | Extension           | Description  |
| ------------- |:-------------:| -----:|
| Assets      | .png | Image used in game |
| Code Script    | .cs      | C# Script |


### 2.5 Technical Code
| Platform:      | Android Mobile      |
| ------------- |:-------------:|
| Programming Language:       | C#|

## 3.1 Auto Collect-System
Setiap detiknya pemain akan mendapatkan sejumlah gold yang jumlahnya terdapat pada gold / second. 

### 3.1.1 Pembuatan fungsi CollectPerSecond()
Pada GameManager akan dibuat fungsi CollectPerSecond(), yang mana akan menambahkan jumlah variabel gold yang telah dideklarasikan sebagai variabel double kemudian menampilkannya. Fungsi ini dipanggil pada saat update() agar selalu terpanggil setiap saat.

### 3.1.2 Solution 2 - PlayerPref dan IEnumerator
Variabel dideklarasikan dengan PlayerPref kemudian membuat fungsi dengan IEnumerator yield wait 1 second. Kemudian panggil fungsi ini pada fungsi update.

### 3.1.3 Selected Implementation
Fungsi CollectPerSecond() akan digunakan pada game. Pada GameManager fungsi ini akan dipanggil setiap satu detik, untuk menambahkan sejumlah gold pada jumlah gold milik pemain.


***
## 3.2 Unlock Resource
Pembuatan config dengan tujuan untuk menambahkan sistem Unlock ketika Resource UI diclick pada waktu resource belum di-unlock.

### 3.2.1 UnlockResource dengan function
Pembuatan fungsi UnlockResource, untuk memeriksa apakah jumlah gold cukup melakukan unlock resource. Dengan menggunakan if, memeriksa jika TotalGold > UnlockCost. Kemudian menampilkan resource selanjutnya jika TotalGold menncukupi untuk unlock.

### 3.2.2 Pembuatan if yang diletakan pada update()
Membuat fungsi if yang semua pemeriksaan apakah TotalGold > UnlockCost nya dilakukan semua pada fungsi update.

### 3.2.3 Selected Implementation
Dengan penggunaan pembuatan function UnlockResource dirasa lebih praktis dan lebih baik, jadi code yang terdapat pada fungsi update() tidak terlalu padat.

***

## 3.3 Fitur Upgrade Level

### 3.3.1 Menyediakan button untuk Upgrade Level
Membuat button, kemudian buat fungsi untuk memeriksa apakah jumlah gold mencukupi untuk upgrade level. Dan jika jumlah cukup, maka saat button diclick akan upgrade level.

### 3.3.2 Solution 2 - Button yang mucul hanya saat Gold cukup
Membuat fungsi untuk memeriksa apakah jumlah gold saat ini, kemudian jika jumlah gold mencukupi, maka akan menampilkan button upgrade level dengan cara GameObject.SetActive(True) dan GameObject.SetActive(False) saat jumlah gold < jumlah minimal gold untuk upgrade.

### 3.3.3 Selected Implementation
Membuat button yang tersedia setiap saat dan dapat diclick saat jumlah mencukupi merupakan solusi yang tepat, karena lebih praktis dan lebih ramah secara UI kepada player.

***

## 3.4 Database Penyimpanan

### 3.4.1 Penyimpanan secara cloud dengan firebase
Membuat project firebase pada console, merubah rules menjadi allow read, write; agar semua player dapat mengakses secara public. Import dengan using Firebase.Storage; , kemudian buat function untuk load data dari cloud dan function upload to cloud.

### 3.4.2 Penyimpanan secara local dengan PlayerPref
Menyimpan variabel pada local dengan menggunakan PlayerPref dengan cara PlayerPref.SetInt(“ ”); , kemudian load variabel dari local dengan cara PlayerPref.GetInt(“ “);.

### 3.4.3 Selected Implementation
Implementasi yang dipilih adalah penyimpanan secara cloud dengan firebase. Penyimpanan dengan cara ini lebih aman dan terjaga secara real-time. Sedangkan penyimpanan dengan penggunaan PlayerPref dapat dengan mudah dimanipulasi.

## 4 Technical Design
### 4.1 Class Diagram
![](https://i.ibb.co/5hY6h36/as-drawio-1.png)
[Gambar Fullscreen](https://camo.githubusercontent.com/6409f6bcbe2fb93acc4b040a95a88c324497fb45dc4bcbbf41763c3f397fa389/68747470733a2f2f692e6962622e636f2f356859366833362f61732d64726177696f2d312e706e67)

### 4.2 Activity Diagram
![](https://i.ibb.co/vh93hcw/Screenshot-4.png)

## 5 Administrative Data
### 5.1 Server
|Item        | Vakue | Note|
| ------------- |:-------------:| -----:|
| Host IP|- |- |
| Domain Name     |- |- |
| Username     |- |- |
| Password     |- |- |

### 5.2 Database
|Item        | Vakue | Note|
| ------------- |:-------------:| -----:|
| Host IP|- |- |
| Domain Name     |- |- |
| Server Username     |- |- |
| Server Password |- |- |
| Database Username     |- |- |
| Database Password |- |- |

### 5.3 Other
|Item        | Vakue | Note|
| ------------- |:-------------:| -----:|
| Google Firebase Account |ziber.naufal@gmail.com |Owner |
||mentordga@gmail.com |Editor|
| Project ID    |incremental-game-agate |- |
| Package name     |com.agate.incrermentalgame |- |

## 6 Reusable Codes
### Tidak ada modul yang menggunakan reusable code pada project ini

## 7 Other Notes
Notes lain yang perlu dicatat dalam project yang ada.






