# 1 Introduction
### Incremental Game atau yang biasa disebut dengan Clicker Game atau Tap Game merupakan sebuah game yang mempunyai gameplay ringkas sederhana yang dapat dimainkan hanya dengan satu jari. Player berusaha memperbanyak point dengan cara upgrade dan melakukan grinding.
## 1.1 Purpose & Objective
### Dalam Incremental Game, player diharuskan mendapatkan point/ score dengan cara tap atau click pada tempat yang tersedia, dan melakukan upgrade seiring dengan pertambahan point untuk melipat gandakan point/ score yang diterima tiap tap/ click.
##  1.2 Project Scope
### Pada game ini akan diimplementasikan fitur-fitur berikut:
1.	Tap/ click layar untuk mendapatkan score.
2.	Button upgrade point per tap/ click.
3.	Load local data dan Load Cloud Data
# 2 Technical Overview
## 2.1	Target System Requirements
### Platform/OS: Android OS
## 2.2 Tools Used
| User | Tools | Use |
| --- | --- | --- |
| Ikhsan | Unity | 2018.3.3f1 |
| Ikhsan | Android SDK | 31.0.0 |
| Ikhsan | Firebase SDK | 8.3.0 |
## 2.3 Engines & Middleware
### Game ini dibuat dengan menggunakan 2D Unity game engine. Database cloud untuk load data menggunakan Firebase Storage.
## 2.4 File Format
| | | |
| --- | --- | --- |
| Assets | .png | Image used in game|
| Code Script | .cs | Game script |
## 2.5 Technical Code
| | |
| --- | --- |
| Platform: | Android Mobile |
| Programming Language | C# |
# 3 Technical Feature
## 3.1 Earning point using tap
### Mendapatkan point dengan cara tap pada layar yang sudah disediakan
## 3.2 Auto Collecting Point
### Otomatis mendapatkan point saat game dibiarkan dalam keadaan idle dengan menunggu beberapa detik
## 3.3 Point Collecting Upgrade
### Menambahkan nilai pada tiap tap setelah mengupgrade sistem collection
## 3.4 Achievment
### Mendapatkan reward tiap kali upgrade 
# 4 Technical Design
## 4.1 Class Diagram
![](https://github.com/Ikhsanarya/Chapter8-Muhamad-Ikhsan-Arya-Wibowo/blob/main/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f6578706f72743d766965772669643d316d784a4677775035305a64657841616b6b696872645f6f75705f653332576f68.png)
# 5 Administrative Data
## 5.1 Database
| Item| Value | Note |
| --- | --- | --- |
| Storage Number| 340477217988| |
| Storage ID | DILo - Incremental Game| |
| Storage bucket| gs://dilo---incremental-game-deea1.appspot.com | |
| Server location| nam5 (us-central) | |
## 5.2 Client Data
| Item| Value | Note |
| --- | --- | --- |
| Package Name | com.dilo.incrementalgame | |





