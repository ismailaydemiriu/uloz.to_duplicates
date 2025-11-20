# Uloz.to Çift (Find and delete duplicates) Kayıtlı Dosya Temizleme Scripti

## 📋 Açıklama
Bu Python scripti, Rclone kullanarak Uloz.to bulut depolama hesabınızdaki çift kayıtlı MP4 ve MKV video dosyalarını otomatik olarak tespit eder ve siler. Script, aynı isme sahip dosyaları gruplar ve her gruptan en büyük boyutlu dosyayı koruyarak diğerlerini siler.

## ✨ Özellikler
- ✅ Rclone entegrasyonu ile güvenli dosya yönetimi
- ✅ MP4 ve MKV dosyalarını otomatik filtreleme
- ✅ Aynı isme sahip dosyaları tespit etme
- ✅ En büyük dosyayı koruma, küçükleri silme
- ✅ Detaylı raporlama ve ilerleme göstergesi
- ✅ Güvenli onay mekanizması (silmeden önce kullanıcı onayı)
- ✅ Streaming modunda çalışma (büyük dosya listeleri için optimize)
- ✅ Unicode karakter desteği (Windows uyumlu)

## 📦 Gereksinimler
- Python 3.6 veya üzeri
- Rclone v1.69.1+ ([İndir](https://rclone.org/downloads/))
- Uloz.to hesabı ve geçerli API token

## 🚀 Kurulum

### 1. Rclone Kurulumu
```bash
# Windows
winget install Rclone.Rclone
# veya https://rclone.org/downloads/ adresinden indirin
```

### 2. Rclone Yapılandırması
```bash
rclone config
```
- `n` (new remote) seçin
- Remote adı girin (örn: `ulozDB`)
- Storage type: `ulozto` seçin
- API token'ınızı girin

### 3. Script Yapılandırması
`find_and_delete_duplicates_rclone.py` dosyasını açın ve `RCLONE_REMOTE` değişkenini kendi remote adınızla güncelleyin:
```python
RCLONE_REMOTE = 'ulozDB'  # Kendi remote adınızla değiştirin
```

## 💻 Kullanım

```bash
python find_and_delete_duplicates_rclone.py
```

Script çalıştığında:
1. Rclone kurulumunu kontrol eder
2. Remote yapılandırmasını doğrular
3. Tüm dosyaları listeler (ilerleme gösterir)
4. MP4 ve MKV dosyalarını filtreler
5. Çift kayıtları bulur ve gösterir
6. Silmeden önce onay ister
7. En büyük dosyayı koruyarak diğerlerini siler

## ⚠️ Güvenlik ve Uyarılar

- **Silme işlemi geri alınamaz!** Script silmeden önce mutlaka onay ister
- Her gruptan **en büyük dosya korunur**, diğerleri silinir
- İşlem öncesi mutlaka yedek alın
- Token'ınızı güvende tutun ve paylaşmayın

## 🔧 Sorun Giderme

### Token Hatası
Eğer "Invalid authorization token" hatası alırsanız:
```bash
rclone config password ulozDB: token
# Token'ı girin
```

### Timeout Hatası
Çok fazla dosya varsa işlem zaman alabilir. Script streaming modunda çalışır ve ilerleme gösterir.

### Remote Bulunamadı
```bash
rclone listremotes  # Mevcut remote'ları gösterir
rclone config show ulozDB  # Remote yapılandırmasını gösterir
```

## 📝 Dosya Yapısı

```
uloz.to_duplicates/
├── README.md                              # Bu dosya
├── find_and_delete_duplicates_rclone.py  # Ana script (Rclone ile)
└── find_and_delete_duplicates.py         # API versiyonu (kullanılmıyor)
```

## 📊 Örnek Çıktı

```
============================================================
Uloz.to Çift Kayıtlı Dosya Temizleme (Rclone ile)
============================================================

🔍 Rclone kurulumu kontrol ediliyor...
✓ Rclone yüklü: v1.71.2
✓ Remote 'ulozDB' bulundu

📥 Dosyalar getiriliyor...
⏳ Dosyalar getiriliyor (bu işlem biraz zaman alabilir, lütfen bekleyin)...
  ⏳ 150 dosya bulundu (devam ediyor...)
✓ 250 dosya bulundu.

🔍 Çift kayıtlar aranıyor...

============================================================
Toplam 5 grup çift kayıtlı dosya bulundu:
============================================================

📁 film.mp4
   Kopya sayısı: 3
   En büyük dosya: 1250.45 MB (korunacak)
   [1] Path: Movies/film.mp4, Boyut: 1250.45 MB ✓ KORUNACAK
   [2] Path: Movies/film.mp4, Boyut: 850.20 MB ✗ SİLİNECEK
   [3] Path: Movies/film.mp4, Boyut: 450.10 MB ✗ SİLİNECEK
```

## 📄 Lisans
Bu proje MIT lisansı altında lisanslanmıştır.

## 🤝 Katkıda Bulunma
Hata bulursanız veya öneriniz varsa issue açabilirsiniz.

## 📅 Tarih
Oluşturulma: 2025  
Versiyon: 1.0

## 🔗 Bağlantılar
- [Rclone Dokümantasyonu](https://rclone.org/docs/)
- [Uloz.to](https://uloz.to/)
- [Rclone GitHub](https://github.com/rclone/rclone)

