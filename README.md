# Ağ Tabanlı Parkinson Hastalığı Geni Önceliklendirme

STRING protein etkileşim ağı üzerinde **Random Walk with Restart (RWR)**
ile Parkinson hastalığı için aday gen keşfi ve değerlendirmesi.

## Öne çıkan sonuçlar
- Bilinen 54 Parkinson geni ağda bir **hastalık modülü** oluşturuyor:
  derece eşleşmiş rastgele gruplara göre ~12 kat fazla iç bağlantı (p < 0,001).
- Birini dışarıda bırak çapraz doğrulamada RWR, saklanan genlerin
  **%50'sini 17.472 aday arasında ilk 100'de** buldu (AUROC 0,883).
- RWR basit bir taban yöntemini yalnızca listenin derinlerinde geçiyor.
  Başarı, genin hastalık modülüne bağlı olmasına dayanıyor.
- Hub yanlılığı ölçüldü: yalnızca dereceye göre sıralama bile AUROC 0,72 veriyor.

## İçerik
- `parkinson_gen_onceliklendirme.ipynb`: Tüm analiz (ağ kurulumu, modül testi,
  RWR, değerlendirme), açıklamalı ve çıktılarıyla birlikte.

## Veri
- [STRING v12.5](https://string-db.org), *Homo sapiens*, güven skoru ≥ 700
- [DISEASES](https://diseases.jensenlab.org) (Jensen Lab), elle derlenmiş kanıtlar

Veri dosyaları not defterinin içinden otomatik olarak indiriliyor.

## Çalıştırma
Not defteri Google Colab'da hazırlandı. Colab'da açıp **Run All** ile
baştan sona çalıştırılabilir. Kullanılan kütüphaneler: pandas, NetworkX,
NumPy, SciPy, Matplotlib.

## Yazar
Fatma Gülse Kocakaplan, Bilgisayar Mühendisliği
