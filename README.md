# projectUnknown

Uzay temalı, başı ve sonu olan bir incremental oyun. Godot 4 ile geliştiriliyor.

Oyuncu cevher toplar, gemi ve upgrade alır, beş sektörü sırayla açar ve Galaktik Kapı'yı inşa ederek oyunu bitirir. Prestij yok, ilerleme hiç sıfırlanmaz. Hedef oynanış süresi ortalama 10 saat.

| Sektör | Yeni kaynak | Yeni mekanik |
| --- | --- | --- |
| 1. Asteroid Kuşağı | Cevher | Tıklama, ilk gemiler, kredi |
| 2. Gaz Devi | Gaz | Rafineri |
| 3. Buzlu Uydular | Kristal | Otomasyon modülleri |
| 4. Yıldız Fabrikası | Plazma | Üretim zincirleri |
| 5. Galaktik Çekirdek | Antimadde | Galaktik Kapı (final) |

## Durum

Aşama 0: Kurulum. Hedef çıkış: Aralık 2027, Steam.

## Klasör yapısı

```
scenes/    Sahneler (.tscn)
scripts/   GDScript dosyaları (.gd)
data/      Denge değerleri: maliyetler, üretim hızları (JSON / Resource)
assets/
  sprites/ Görseller
  audio/   Ses ve müzik
  fonts/   Yazı tipleri
```

## Çalıştırma

1. Godot 4'ü indir: https://godotengine.org
2. Godot'da **İçe Aktar** ile bu klasördeki `project.godot` dosyasını aç.
3. F5 ile oyunu başlat.
