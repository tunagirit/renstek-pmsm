<p align="center"><img src="assets/icon.svg" width="72" alt="Renstek PMSM"></p>
<h1 align="center">renstek pmsm</h1>

<p align="center">
  <b>The hotel staff app.</b><br/>
  Housekeeping, maintenance, minibar and lost &amp; found on the phone — the front desk sees it instantly in Renstek PMS.
</p>

<p align="center">
  <a href="https://tunagirit.github.io/renstek-pmsm/"><img src="https://img.shields.io/badge/▶_Try_the_live_demo-F26B1F?style=for-the-badge" alt="Live demo"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/version-v1.0.2-455a64?style=for-the-badge" alt="v1.0.2">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/design-Renstek%20·%20Inter-F26B1F" alt="Corporate design">
  <img src="https://img.shields.io/badge/lang-TR-546e7a" alt="TR">
  <img src="https://img.shields.io/badge/license-All%20rights%20reserved-b71c1c" alt="All rights reserved">
</p>

<p align="center"><a href="#english">English</a> · <a href="#türkçe">Türkçe</a></p>

<p align="center">
  <img src="docs/odalar.png" width="24%" alt="Rooms">
  <img src="docs/oda.png" width="24%" alt="Room">
  <img src="docs/arizalar.png" width="24%" alt="Maintenance">
  <img src="docs/giris.png" width="24%" alt="Login">
</p>

---

<a id="english"></a>
## 🇬🇧 English

### What is it?
**Renstek PMSM** is the mobile companion of [Renstek PMS](https://github.com/tunagirit/renstek-pms) for the people who keep the hotel running: room attendants, the housekeeping supervisor, maintenance and the front desk. It works on the same data as the PMS through [Renstek Server](https://github.com/tunagirit/renstek-server), so every change shows up at the front desk within a second.

### 🧩 Features
| | |
|---|---|
| 🔐 **Login** | Pick your name, enter your 4-digit PIN. Staff, roles and PINs are defined on the server's setup page. |
| 🛏️ **Rooms** | A room attendant sees the floors assigned to them, in cleaning order: rooms with an arrival today first, then vacated rooms, then stay-overs. Clean / dirty / being cleaned / waiting for inspection / do not disturb. |
| 🧹 **Cleaning** | *Start cleaning* → *Done*. The room goes to the supervisor for inspection (or straight to clean if there is no supervisor); who cleaned it and how long it took is recorded. |
| ✅ **Inspection** | The housekeeping supervisor sees the rooms waiting for inspection and approves them, or sends them back. Assigns floors to attendants. |
| 🔧 **Maintenance** | Anyone can report a fault from the room (category, priority, description). Maintenance staff take it over and close it with a note; the room shows as *under maintenance* in the PMS meanwhile. |
| 🥤 **Minibar** | Consumed items are posted to the guest's folio in the PMS. |
| 📦 **Lost &amp; found** | Items found in rooms are logged; the front desk marks them as returned. |

### ▶️ Live demo
**https://tunagirit.github.io/renstek-pmsm/** — demo PIN **1234**. Best on a phone.

### 📲 Install
**Android app (APK):** download `renstek-pmsm-<version>.apk` from the Renstek Server home page (*Cihaz uygulamaları*) or from [Releases](https://github.com/tunagirit/renstek-pmsm/releases/latest). **iPhone:** open it in Safari → Share → **Add to Home Screen**.

---

<a id="türkçe"></a>
## 🇹🇷 Türkçe

### Nedir?
**Renstek PMSM**, [Renstek PMS](https://github.com/tunagirit/renstek-pms)'in otel personeli için mobil uygulamasıdır: oda görevlileri, kat şefi, teknik servis ve resepsiyon. [Renstek Server](https://github.com/tunagirit/renstek-server) üzerinden PMS ile aynı veriyi kullanır; telefonda yapılan her değişiklik resepsiyonda bir saniye içinde görünür.

### 🧩 Özellikler
| | |
|---|---|
| 🔐 **Giriş** | Adına dokun, 4 haneli PIN'ini gir. Personel, görevleri ve PIN'ler sunucunun kurulum sayfasındaki **Otel personeli** adımında tanımlanır. |
| 🛏️ **Odalar** | Oda görevlisi kendisine atanmış katları temizlik sırasıyla görür: önce bugün giriş olan kirli odalar, sonra boşalan odalar, sonra konaklama temizliği. Temiz / kirli / temizleniyor / kontrol bekliyor / rahatsız etmeyin. |
| 🧹 **Temizlik** | *Temizliğe başla* → *Temizlik bitti*. Oda kat şefinin kontrolüne düşer (kat şefi yoksa doğrudan temize geçer); kimin temizlediği ve kaç dakika sürdüğü kaydedilir. |
| ✅ **Kontrol** | Kat şefi kontrol bekleyen odaları görür, onaylar ya da yeniden temizlenmeye gönderir. Katları oda görevlilerine atar. |
| 🔧 **Arıza** | Herkes odadan arıza bildirebilir (konu, öncelik, açıklama). Teknik servis arızayı üstlenir ve notla kapatır; bu sürede oda PMS'te *bakımda* görünür. |
| 🥤 **Minibar** | Tüketilen ürünler PMS'te misafirin hesabına (folyo) yazılır. |
| 📦 **Kayıp eşya** | Odada bulunan eşyalar kaydedilir; resepsiyon teslim edildi olarak işaretler. |

### ▶️ Canlı demo
**https://tunagirit.github.io/renstek-pmsm/** — demo PIN **1234**. En iyi telefonda; bilgisayarda telefon boyutunda bir çerçevede açılır. Aynı tarayıcıda Renstek PMS demosu açıldıysa onun odalarını kullanır.

### 📲 Kurulum
**Android uygulaması (APK):** `renstek-pmsm-<sürüm>.apk` dosyasını Renstek Server ana sayfasından (*Cihaz uygulamaları*) ya da [Releases](https://github.com/tunagirit/renstek-pmsm/releases/latest) sayfasından indirip kurun. İlk açılışta sunucu Wi-Fi'da otomatik bulunur ya da IP adresi yazılır; yeni sürüm gelince uygulama kendisi haber verir.

**iPhone:** Safari'de açıp Paylaş → **Ana Ekrana Ekle**.

### 🖥️ Yerel sunucu
**[Renstek Server](https://github.com/tunagirit/renstek-server)** kurulu olmalı. Sunucunun **kurulum** sayfasında (`http://<sunucu>:3000/kurulum`) **Otel personeli** adımında çalışanları, görevlerini ve PIN'lerini ekleyin; hangi katın hangi oda görevlisinde olduğu PMS'te **Kat hizmetleri** sayfasından ya da PMSM'de kat şefinin **Profil → Kat görevlendirme** bölümünden seçilir.

---

<p align="center">
  © 2026 Renstek · <b>All rights reserved / Tüm hakları saklıdır.</b><br/>
  The source is public for viewing only — see <a href="LICENSE">LICENSE</a>. · Kaynak kodu yalnızca incelenmek için açıktır — <a href="LICENSE">LICENSE</a>.
</p>
