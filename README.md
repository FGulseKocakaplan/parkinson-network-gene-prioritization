# Ağ Tabanlı Parkinson Hastalığı Geni Önceliklendirme

STRING protein etkileşim ağı üzerinde **Random Walk with Restart (RWR)** ile
Parkinson hastalığı için aday gen keşfi, değerlendirmesi ve hasta beyin dokusu
verisiyle sınanması.

 **Rapor:** [rapor.pdf](rapor.pdf)

 --**Etkileşimli sonuçlar:** [Parkinson aday gen gezgini](https://fgulsekocakaplan.github.io/parkinson-network-gene-prioritization/): bir gen adı arayıp sırasını, komşuluğunu ve hasta verisindeki değişimini görebilirsiniz.

## Öne çıkan sonuçlar
- Bilinen 54 Parkinson geni ağda bir **hastalık modülü** oluşturuyor:
  benzer bağlantı sayısına sahip rastgele genlere göre ~12 kat fazla iç bağlantı (p < 0,001).
- Birini dışarıda bırak çapraz doğrulamada RWR, gizlenen genlerin
  **%50'sini 17.472 aday arasında ilk 100'de** buldu (AUROC 0,883).
- RWR, basit bir taban yöntemini yalnızca listenin alt kısımlarında geçiyor.
  Başarı, genin hastalık modülüne bağlı olmasına dayanıyor.
- **Yolak zenginleştirme:** RWR adaylarının biyolojik profili Parkinson genlerine,
  en çok bağlantılı genlere göre ~17 kat daha fazla benziyor (otofaji öne çıkıyor).
- **Hasta verisiyle sınama (GSE7621):** İfadesi değişmiş aday sayısı beklenenin
  ~2 katı (p = 0,017). Başlangıç listesinde olmayan **DDC** ve **DRD2**
  hem ağ hem de ifade kanıtıyla öne çıkıyor.
- Yöntemin zayıf yönleri de incelendi: hub yanlılığı, az bağlantılı genlerden
  kaynaklanan yanıltıcı puanlar ve gen ailesi etkisi.

## İçerik
- `parkinson_gen_onceliklendirme.ipynb`: Tüm analiz, adım adım açıklamalı ve çıktılarıyla.
  1. Protein etkileşim ağının kurulması
  2. Hastalık modülü testi
  3. RWR algoritması
  4. Çapraz doğrulama ve taban yöntemlerle karşılaştırma
  5. Yolak zenginleştirme analizi
  6. Hasta beyin dokusu gen ifadesi verisiyle sınama
- `rapor.pdf`: Yöntem, sonuçlar, tartışma ve sınırlılıkları içeren rapor.

## Veri
- [STRING v12.5](https://string-db.org), *Homo sapiens*, güven skoru ≥ 700
- [DISEASES](https://diseases.jensenlab.org) (Jensen Lab), elle derlenmiş kanıtlar
- [GEO GSE7621](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE7621),
  Parkinson hastaları ve sağlıklı bireylerde substantia nigra gen ifadesi

Veri dosyaları not defterinin içinden otomatik olarak indiriliyor.

## Çalıştırma
Not defteri Google Colab'da hazırlandı. Colab'da açıp **Run All** ile baştan sona
çalıştırılabilir. Kullanılan kütüphaneler: pandas, NetworkX, NumPy, SciPy,
Matplotlib, GEOparse, gprofiler-official.

## Yazar
Fatma Gülse Kocakaplan, Bilgisayar Mühendisliği
