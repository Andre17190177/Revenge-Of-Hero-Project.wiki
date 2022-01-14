## Content Version History <br>
<table border="1" width="100">
 <tr>
  <th>Time</th>
  <th>Version</th>
  <th>Author</th>
  <th>Changes</th>
 </tr>
 <tr>
  <td>15-11-2021</td>
  <td>1.0</td>
  <td>Andreas Setiawan</td>
  <td>Initial Document</td>
 </tr>
 <tr>
  <td>10-12-2021</td>
  <td>1.1</td>
  <td>Andreas Setiawan</td>
  <td>Add Main Menu <br>
      Add Prologue <br>
      Add Character Movement <br> 
      Add Combo Attack <br>
      Add Enemy AI <br>
      Add Health Bar & Mana Bar <br>
      Add Parallax Background <br>
      Add Midground <br>
      Add BGM & SFX</td>
 </tr>
 <tr>
  <td>21-12-2021</td>
  <td>1.2</td>
  <td>Andreas Setiawan</td>
  <td>Gameplay background asset change <br>
      Prologue bug fix <br>
      New environtment asset <br>
      UI bug fix</td>
 </tr>
<tr>
  <td>22-12-2021</td>
  <td>1.3</td>
  <td>Andreas Setiawan</td>
  <td>Add dash & jump to UI button</td>
 </tr>
<tr>
  <td>23-12-2021</td>
  <td>1.4</td>
  <td>Andreas Setiawan</td>
  <td>Add Pause Menu <br>
      Enemy AI change to patrolling</td>
 </tr>
<tr>
  <td>24-12-2021</td>
  <td>1.5</td>
  <td>Andreas Setiawan</td>
  <td>Enemies positioning <br>
      Add Stage Clear Menu</td>
 </tr>
<tr>
  <td>3-1-2022</td>
  <td>1.6</td>
  <td>Andreas Setiawan</td>
  <td>Gameplay Polishing <br>
      Minor bug fix <br>
      Add Health Orb <br>
      Add Boss Fight <br></td>
 </tr>
<tr>
  <td>4-1-2022</td>
  <td>1.7</td>
  <td>Andreas Setiawan</td>
  <td>Add Credits <br>
      New dash button </td>
 </tr>
<tr>
  <td>6-1-2022</td>
  <td>1.8</td>
  <td>Andreas Setiawan</td>
  <td>Add blood effect <br>
      UI polish <br>
      Harder Boss Fight <br>
      Add Prologue indicator <br>
      New Boss Health Bar </td>
 </tr>
<tr>
  <td>6-1-2022</td>
  <td>1.9</td>
  <td>Andreas Setiawan</td>
  <td>New Credit Animation <br>
      Add Stage Clear Animation <br>
      Main Character sprite change </td>
 </tr>
<tr>
  <td>7-1-2022</td>
  <td>2.0</td>
  <td>Andreas Setiawan</td>
  <td>Minor Bug Fix </td>
 </tr>
<tr>
  <td>10-1-2022</td>
  <td>2.1</td>
  <td>Andreas Setiawan</td>
  <td>Add Select Stage  <br>
      Add hit effect <br>
      Minor bug fix <br>
      UI polish <br>
      Finishing</td>
 </tr>
</table>

## Table of Content
<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#content-version-history-">Content Version History</a><br>
<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#1-introduction">1. Introduction</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#11-purpose--objective">1.1 Purpose & Objective</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#12-project-scope">1.2 Project Scope</a><br>
<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#2-technical-overview">2. Technical Overview</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#21-target-system-requirements">2.1 Target System Requirements</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#22-tools-used">2.2 Tools Used</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#23-engines--middleware">2.3 Engines & Middleware</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#24-file-format">2.4 File Format</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#25-technical-code">2.5 Technical Code</a><br>
<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#3-technical-feature">3. Technical Feature</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#31-gold-bertambah-setiap-detik-dan-setiap-klik">3.1 Gold bertambah setiap detik dan setiap klik</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#32-jumlah-gold-bertambah-sesuai-dengan-level-jenis-resource-yang-diupgrade">3.2 Jumlah Gold bertambah sesuai dengan level jenis resource yang diupgrade</a><br>
<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#4-technical-design">4. Technical Design</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#41-class-diagram">4.1 Class Diagram</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#42-activity-diagram">4.2 Activity Diagram</a><br>
<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#5-administrative-data">5. Administrative Data</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#51-google-firebase">5.1 Google Firebase</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#52-github">5.2 Github</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#53-storage-bucket">5.3 Storage Bucket</a><br>
<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#6-reusable-codes">6. Reusable Code</a><br>
&emsp;<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#61-saveload-user-progress-local--cloud-module">6.1 Save/Load User Progress (Local & Cloud) Module</a><br>

## 1. Introduction
Incremental Game adalah clicker game dimana player mengklik koin yang terdapat dalam gameplay untuk mendapatkan gold yang dapat digunakan untuk mengupgrade resources yang ada. Jumlah gold yang didapat meningkat sesuai dengan jenis resource yang diupgrade. Game ini menggunakan script time yang membuat gold bertambah setiap detiknya. Progress permainan secara otomatis tersimpan dalam penyimpanan lokal maupun cloud dan player bisa memilih untuk load progress dari penyimpanan lokal maupun cloud.

### 1.1 Purpose & Objective
Incremental Game ditargetkan bagi para penggemar clicker game untuk dimainkan di waktu senggang mereka. Tujuan utama dari game ini adalah mengumpulkan gold sebanyak banyaknya untuk mengupgrade resource yang ada. Pemain menklik koin yang terdapat dalam gameplay untuk mendapatakan gold yang digunakan untuk mengupgrade resource yang ada. Semakin tinggi level resource, semakin besar jumlah gold yang didapat tiap klik dan tiap detiknya.

### 1.2 Project Scope
Fitur - fitur yang terdapat dalam game ini antara lain:
* Menambahkan gold per klik
* Background music
* Sound Effect
* Mengupgrade resource
* Menambahkan gold per detik
* Load/save progress (Local & Cloud)

## 2. Technical Overview
### 2.1 Target System Requirements
<b>Platform/OS :</b> Android 4.1 API level 16 <br>
<b>RAM &emsp;&emsp;&emsp;&ensp;:</b> 1GB

### 2.2 Tools Used
<table border="1">
 <tr>
  <th>Users</th>
  <th>Tool</th>
  <th>Use</th>
 </tr>
 <tr>
  <td>Programmer</td>
  <td>Android SDK Build Tool</td>
  <td>Ver 28.0.3</td>
 </tr>
 <tr>
  <td>Programmer</td>
  <td>Unity</td>
  <td>Ver 2018.3.3f1</td>
 </tr>
</table>

### 2.3 Engines & Middleware
Game ini akan dibuat menggunakan Unity 2D game engine, seluruh komponen dalam game ini ditampilkan pada UI Panel dan digenerate menggunakan script dan prefabs

### 2.4 File Format
<table border="1">
 <tr>
  <td>Sprite</td>
  <td>.png</td>
  <td>Sprites used in game</td>
 </tr>
 <tr>
  <td>Sounds</td>
  <td>.wav</td>
  <td>Background music & sfx used in game</td>
 </tr>
 <tr>
  <td>Code Script</td>
  <td>.cs</td>
  <td>Game script</td>
 </tr>
</table>

### 2.5 Technical Code
<b> 2.5.1 Technical Specification</b> <br>
<table border="1">
 <tr>
  <td>Platform :</td>
  <td>Android Mobile</td>
 </tr>
 <tr>
  <td>Programming Language :</td>
  <td>C#</td>
 </tr>
</table>

## 3. Technical Feature
### 3.1 Gold bertambah setiap detik dan setiap klik
Gold yang player dapatkan bertambah setiap detik dan setiap klik <br><br>
<b>3.1.1 Implementation 1 - Collect Per Second & Collect by Tap</b> <br>
Membuat script dengan fungsi menambahkan gold setiap detik dan menambahkan gold setiap klik <br><br>
<b>3.1.2 Selected Implementation</b> <br>
Script dengan fungsi menambahkan gold tiap detik dan tiap klik akan digunakan untuk mengupdate jumlah gold yang dimiliki sesuai dengan waktu dan jumlah klik yang telah dilakukan
### 3.2 Jumlah Gold bertambah sesuai dengan level jenis resource yang diupgrade
Jumlah Gold yang player dapatkan setiap detik dan setiap klik dipengaruhi oleh jenis resource yang player upgrade dan akan terus meningkat sesuai dengan levelnya <br><br>
<b>3.2.1 Implementation 1 - Resource Controller</b> <br>
Membuat script untuk menambahkan jenis resource dengan fungsi yang mengatur besarnya output gold dikalikan dengan level resource <br><br>
<b>3.2.2 Selected Implementation</b> <br>
Script untuk menambahkan jenis resource dengan fungsi yang mengatur besarnya output gold dikalikan dengan level resource akan digunakan untuk menambahkan gold sesuai dengan jenis resources yang diupgrade, yang nantinya akan ditambahkan ke dalam komponen resource prefabs yang ada

## 4. Technical Design
### 4.1 Class Diagram
![Class Diagram](https://user-images.githubusercontent.com/89960244/136142285-8ef94ad5-45bd-4bed-97a7-8200a9601fb1.jpg)

### 4.2 Activity Diagram
![Activity Diagram](https://user-images.githubusercontent.com/89960244/136023859-8ad61528-c31e-48ed-b571-b92350309ee9.jpg)

## 5. Administrative Data
### 5.1 Google Firebase
<table border="1">
 <tr>
  <th>Item</th>
  <th>Value</th>
  <th>Note</th>
 </tr>
 <tr>
  <td>Domain name</td>
  <td>firebase.google.com</td>
  <td></td>
 </tr>
 <tr>
  <td>Username</td>
  <td>andreas1439setiawan@gmail.com</td>
  <td></td>
 </tr>
 <tr>
  <td>Password</td>
  <td>*********</td>
  <td></td>
 </tr>
</table>

### 5.2 Github
<table border="1">
 <tr>
  <th>Item</th>
  <th>Value</th>
  <th>Note</th>
 </tr>
 <tr>
  <td>Domain name</td>
  <td>github.com</td>
  <td></td>
 </tr>
 <tr>
  <td>Username</td>
  <td>andre17190177</td>
  <td></td>
 </tr>
 <tr>
  <td>Password</td>
  <td>*********</td>
  <td></td>
 </tr>
</table>

### 5.3 Storage Bucket
<table border="1">
 <tr>
  <th>Item</th>
  <th>Value</th>
  <th>Note</th>
 </tr>
 <tr>
  <td>Domain name</td>
  <td>dilo---incremental-game-9819d.appspot.com</td>
  <td></td>
 </tr>
</table>

## 6. Reusable Codes
### 6.1 Save/Load User Progress (Local & Cloud) Module
<b>6.1.1 Description</b><br>
Modul ini digunakan untuk save dan load progress permainan dari user sehingga user bisa melanjutkan permainan tanpa perlu mengulang dari awal lagi. Data dari progress permainan user akan disimpan secara otomatis dalam penyimpanan lokal dan penyimpanan cloud. User bisa memilih untuk load game progress dari penyimpanan lokal maupun cloud. Modul ini terdiri dari beberapa buah class, yaitu :
 
* UserDataManager.cs
* UserProgressData.cs
* LoadingController.cs
* AnalyticsManager.cs <br>

<b>6.1.2 How to Use</b><br>
Tambahkan class UserProgressData ke dalam class UserDataManager sebagai atribut, lalu tambahkan class UserDataManager ke dalam class yang memerlukan penyimpanan maupun pemanggilan data. Kemudian panggil method yang diperlukan dari class UserDataManager. Tambahkan class LoadingController ke dalam game object pada scene Loading, kemudian asign button Load from Local dan Load from Cloud ke dalam script LoadingController.
