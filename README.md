# Math Wizard Studio

https://math-wizard-ten.vercel.app/

Tarayıcıda çalışan etkileşimli bir matematik ve geometri çizim stüdyosu. Nokta, doğru, çember ve çokgenler oluşturun; fonksiyonları inceleyin ve çalışmalarınızı farklı formatlarda dışa aktarın.

## Özellikler

- Geometri araçları: noktalar, doğru parçaları, doğrular, çemberler, çokgenler, kesişimler ve temel geometrik inşalar
- Fonksiyon grafikleri ve türev/integral görselleştirmeleri
- Hazır şablonlar ve hızlı araç/komut paleti
- Açık, koyu ve mor temalar
- GeoGebra Script ve LaTeX/TikZ kod çıktısı
- Sahneyi JSON, çizimi PNG olarak dışa aktarma
- Klavye kısayolları: `Ctrl+K` komut paleti, `Ctrl+Z` geri al, `Esc` etkin aracı/iletişim kutusunu kapat

## Başlarken

Uygulama tek bir HTML dosyasından oluşur; kurulum veya derleme adımı gerekmez. [Math-Wizard-Studio.html](./Math-Wizard-Studio.html) dosyasını tarayıcıda açarak kullanabilirsiniz.

Yerel bir web sunucusuyla çalıştırmak isterseniz proje klasöründe:

```bash
npx serve .
```

## Vercel'de yayınlama

1. Depoyu GitHub'a gönderin ve Vercel'de **Add New Project** ile GitHub deposunu içe aktarın.
2. Framework algılanmazsa **Other** seçin; build komutu ve output directory için özel bir değer girmeyin.
3. **Deploy**'a tıklayın.

`vercel.json`, sitenin kök adresini (`/`) uygulama sayfasına yönlendirir.

## Teknoloji

Vanilla HTML, CSS ve JavaScript. Harici çalışma zamanı bağımlılığı veya derleme aracı yoktur.

## Lisans

MIT lisansı altında sunulur. Ayrıntılar için [LICENSE](./LICENSE) dosyasına bakın.
