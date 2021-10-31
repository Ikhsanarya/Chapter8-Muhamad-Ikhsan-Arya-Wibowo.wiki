# Content Version History
| Time | Ver | Author | Changes |
| --- | --- | --- | --- |
| 13 September 2021 | v1.0 | Muhamad Ikhsan Arya Wibowo | Upload Full Game |
| 6 Oktober 2021 | v1.0 | Muhamad Ikhsan Arya Wibowo | Initial Technical Design Document |
| 31 Oktober 2021 | v1.0 | Muhamad Ikhsan Arya Wibowo | Initial Revision Technical Design Document |
# Introduction
Incremental Game atau yang biasa disebut dengan Clicker Game atau Tap Game merupakan sebuah game yang mempunyai gameplay ringkas sederhana yang dapat dimainkan hanya dengan satu jari. Player berusaha memperbanyak point dengan cara upgrade dan melakukan grinding.
## Purpose & Objective
Dalam Incremental Game, player diharuskan mendapatkan point/ score dengan cara tap atau click pada tempat yang tersedia, dan melakukan upgrade seiring dengan pertambahan point untuk melipat gandakan point/ score yang diterima tiap tap/ click.
## Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
1.	Tap/ click layar untuk mendapatkan score.
2.	Button upgrade point per tap/ click.
3.	Load local data dan Load Cloud Data
# Technical Overview
## Target System Requirements
Platform/OS: Android OS
## Tools Used
| User | Tools | Use |
| --- | --- | --- |
| Ikhsan | Unity | 2018.3.3f1 |
| Ikhsan | Android SDK | 31.0.0 |
| Ikhsan | Firebase SDK | 8.3.0 |
## Engines & Middleware
Game ini dibuat dengan menggunakan 2D Unity game engine. Database cloud untuk load data menggunakan Firebase Storage.
## File Format
| | | |
| --- | --- | --- |
| Assets | .png | Image used in game|
| Code Script | .cs | Game script |
## Technical Code
| | |
| --- | --- |
| Platform: | Android Mobile |
| Programming Language | C# |
# Technical Feature
## Earning point using tap
Mendapatkan point dengan cara tap pada layar yang sudah disediakan
## Auto Collecting Point
Otomatis mendapatkan point saat game dibiarkan dalam keadaan idle dengan menunggu beberapa detik
## Point Collecting Upgrade
Menambahkan nilai pada tiap tap setelah mengupgrade sistem collection
## Achievment
Mendapatkan reward tiap kali upgrade 
# Technical Design
## Class Diagram
![](https://github.com/Ikhsanarya/Chapter8-Muhamad-Ikhsan-Arya-Wibowo/blob/main/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f6578706f72743d766965772669643d316d784a4677775035305a64657841616b6b696872645f6f75705f653332576f68.png)
## Activity Diagram
![](https://github.com/Ikhsanarya/Chapter8-Muhamad-Ikhsan-Arya-Wibowo/blob/main/Blank%20diagram.png)
# Administrative Data
## Database
| Item| Value | Note |
| --- | --- | --- |
| Storage Number| 340477217988| |
| Storage ID | DILo - Incremental Game| |
| Storage bucket| gs://dilo---incremental-game-deea1.appspot.com | |
| Server location| nam5 (us-central) | |
## Client Data
| Item| Value | Note |
| --- | --- | --- |
| Package Name | com.dilo.incrementalgame | |
# Reusable Codes
## Object Spawn Method
Dalam game development, object spawning mengacu pada istilah pembuatan suatu objek baru ketika game sedang berlangsung. Di Unity sendiri object spawning bisa dilakukan dengan cara memanggil method Instantiate() menggunakan template dari suatu objek yang bisa berupa game object maupun prefab.
# Other Notes




