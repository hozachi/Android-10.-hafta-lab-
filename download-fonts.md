# Font Dosyalarını İndirme Talimatları

Montserrat Bold font dosyasını eklemek için:

## Yöntem 1: Google Fonts'tan İndirme

1. [Google Fonts - Montserrat](https://fonts.google.com/specimen/Montserrat) adresine gidin
2. "Download family" butonuna tıklayın
3. ZIP dosyasını açın
4. `Montserrat-Bold.ttf` dosyasını bulun
5. Dosyayı `assets/fonts/` klasörüne kopyalayın

## Yöntem 2: GitHub'dan İndirme (Eğer mevcut ise)

Aşağıdaki linklerden direkt indirebilirsiniz:
- https://github.com/google/fonts/tree/main/ofl/montserrat

## Yöntem 3: Python Script ile İndirme (Deneysel)

```bash
cd ProfileCardApp
python -c "import urllib.request; urllib.request.urlretrieve('https://raw.githubusercontent.com/google/fonts/main/ofl/montserrat/static/Montserrat-Bold.ttf', 'assets/fonts/Montserrat-Bold.ttf')"
```

**Not:** Bu script çalışmazsa, Yöntem 1'i kullanın.

