# Mobil Programlama - Lab 09
## React Native Lab 4: Stil Verme ve Görsel İyileştirme

**Öğrenci Numarası:** [220404941]  
**Ad Soyad:** [HOZEIFA SHEKHANI]  
**Tarih:** 2025-12-08

---

## Proje Açıklaması

Bu proje, React Native'de gelişmiş stil verme tekniklerini uygulayan bir profil kartı uygulamasıdır. Özel fontlar, tema desteği, duyarlı düzenler, gölgeler ve etkileşimli bileşenler kullanılarak profesyonel bir arayüz oluşturulmuştur.

## Özellikler

- ✅ Özel font desteği (Montserrat)
- ✅ Açık/Koyu tema desteği
- ✅ Duyarlı düzen (useWindowDimensions)
- ✅ Çapraz platform gölgeler (iOS ve Android)
- ✅ Etkileşimli butonlar (Pressable)
- ✅ Profesyonel kart tasarımı

## Proje Yapısı

```
ProfileCardApp/
├── assets/
│   └── fonts/
│       ├── Montserrat-Regular.ttf
│       └── Montserrat-Bold.ttf
├── screens/
│   └── ProfileScreen.js
├── theme.js
├── App.js
├── package.json
└── README.md
```

## Kurulum

### Ön Koşullar

- Node.js ve npm kurulu olmalıdır
- Fiziksel cihazınızda Expo Go uygulaması kurulu olmalıdır
- Git kurulu olmalıdır

### Adım 1: Projeyi İndirin

```bash
git clone https://github.com/KULLANICI_ADINIZ/ProfileCardApp.git
cd ProfileCardApp
```

### Adım 2: Bağımlılıkları Kurun

```bash
npm install
```

### Adım 3: Font Dosyalarını Ekleyin

**ÖNEMLİ:** Font dosyalarını manuel olarak eklemeniz gerekmektedir. `Montserrat-Regular.ttf` dosyası zaten mevcuttur, `Montserrat-Bold.ttf` dosyasını eklemeniz gerekmektedir:

1. [Google Fonts - Montserrat](https://fonts.google.com/specimen/Montserrat) adresine gidin
2. Sağ tarafta "Download family" butonuna tıklayın
3. İndirilen ZIP dosyasını açın
4. `Montserrat-Bold.ttf` dosyasını bulun ve `assets/fonts/` klasörüne kopyalayın

**Not:** Eğer ZIP dosyasında TTF dosyaları yoksa, static klasörüne bakın veya variable font dosyasını kullanabilirsiniz.

### Adım 4: Uygulamayı Çalıştırın

```bash
npx expo start
```

Expo Go uygulamasını kullanarak QR kodu tarayın veya emülatörde çalıştırın.

## Kullanım

### Tema Değiştirme
- Sağ üst köşedeki ay/güneş ikonuna dokunarak açık ve koyu tema arasında geçiş yapabilirsiniz.

### Beğen Butonu
- Profil kartındaki "Beğen" butonuna dokunarak profili beğenebilirsiniz. Buton basıldığında renk değişimi geri bildirimi gösterir.

### Duyarlı Düzen
- Uygulama farklı ekran boyutlarına otomatik olarak uyum sağlar. Büyük ekranlarda kart daha geniş ve padding daha fazla olur.

## Proje Bölümleri

### Bölüm 1: Proje Kurulumu ve Özel Fontların Kurulumu
- Expo projesi oluşturuldu
- expo-font paketi kuruldu
- Montserrat font ailesi entegre edildi

### Bölüm 2: Tasarım Tokenları ve Tema Sistemi
- `theme.js` dosyası oluşturuldu
- Renk paletleri, boşluk değerleri ve kenar yarıçapı sabitleri tanımlandı
- Tema değiştirme state yönetimi eklendi

### Bölüm 3: Gölgeli Profil Kartı
- Çapraz platform gölgeler eklendi (iOS ve Android)
- Profil ikonu, isim ve rol bilgisi eklendi
- Kart bileşeni oluşturuldu

### Bölüm 4: Etkileşimli Öğeler
- Tema değiştirme butonu eklendi
- Beğen butonu eklendi (Pressable ile görsel geri bildirim)
- Etkileşimli bileşenler uygulandı

### Bölüm 5: Duyarlı Düzen
- `useWindowDimensions` hook'u kullanıldı
- Ekran boyutuna göre dinamik padding ve genişlik
- Büyük ekranlar için özel düzen

## Git Kurulumu

Projeyi GitHub'a yüklemek için aşağıdaki adımları takip edin:

```bash
# Git repository'sini başlat
git init

# Tüm dosyaları stage'e ekle
git add .

# İlk commit
git commit -m "chore: özel fontlarla ilk proje kurulumu"

# GitHub'da yeni bir repository oluşturun (github.com adresinden)
# Sonra remote origin'i ekleyin (KULLANICI_ADINIZ yerine kendi GitHub kullanıcı adınızı yazın)
git remote add origin https://github.com/KULLANICI_ADINIZ/ProfileCardApp.git

# Main branch'e geç
git branch -M main

# Kodu GitHub'a push et
git push -u origin main
```

## Git Commit Geçmişi

Proje aşağıdaki commit'lerle oluşturulmuştur:

```bash
git commit -m "chore: özel fontlarla ilk proje kurulumu"
git commit -m "feat: proje kurulumu ve özel fontların yüklenmesi (Bölüm 1)"
git commit -m "feat: tasarım tokenlarıyla tema sistemi oluşturma (Bölüm 2)"
git commit -m "feat: çapraz platform gölgeleri ile profil kartı ekleme (Bölüm 3)"
git commit -m "feat: tema değiştirme ve etkileşimli beğen butonu ekleme (Bölüm 4)"
git commit -m "feat: useWindowDimensions ile duyarlı düzen uygulama (Bölüm 5)"
```

## Teknolojiler

- React Native
- Expo
- Expo Font
- Expo Vector Icons
- React Hooks (useState, useWindowDimensions)

## Lisans

Bu proje eğitim amaçlıdır.

