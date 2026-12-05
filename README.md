# Harcama Takip PWA

Gıda, diğer harcamalar ve kredi kartı hareketlerini aylık olarak takip etmek için hazırlanmış, çevrimdışı çalışan bir PWA.

## Özellikler

- Parola koruması ve desteklenen Android/Chrome cihazlarında WebAuthn biyometrik açma
- Gıda, Diğer ve Kredi Kartı için 12 aylık kayıt ekranları
- Kayıt ekleme, düzeltme, silme, not ve arama filtresi
- Aylık genel toplam ve filtreli toplam
- Kategori bazında yıllık grafik, en yüksek/en düşük ay ve PDF yazdırma raporu
- JSON yedekleme ve geri yükleme
- Gece, gündüz ve sistem teması
- Uygulama ikonu ve favicon
- Veriler cihazdaki `localStorage` alanında saklanır

## GitHub Pages ile yayınlama

1. Bu klasörü GitHub repository olarak yükleyin.
2. Repository içinde **Settings → Pages** bölümünü açın.
3. Kaynak olarak `Deploy from a branch`, branch olarak `main` ve klasör olarak `/root` seçin.
4. Birkaç dakika sonra oluşan GitHub Pages adresini Redmi telefonunuzda Chrome ile açın.
5. Chrome menüsünden **Ana ekrana ekle** seçeneğiyle uygulamayı yükleyin.

Giriş sayfası `index.html`, parola doğrulamasından sonraki uygulama sayfası `app.html` dosyasıdır. Uygulamada yıl alanından farklı yıllara geçebilirsiniz.

Parmak izi/WebAuthn için GitHub Pages adresi gibi HTTPS kullanan bir adres tercih edilmelidir. Uygulama ilk açılışta parola belirletir; parola kaybolursa cihazdaki uygulama verileri temizlenmeden yeni parola kurtarılamaz.

## Yerel test

```powershell
python -m http.server 8080
```

Ardından `http://localhost:8080` adresini açın.
