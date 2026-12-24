---
name: mikroskop-kilavuzu
description: >-
  Bir mikroskop (veya benzer bir laboratuvar cihazı) için parça parça, adım adım
  Türkçe kullanım kılavuzu hazırlar ve kullanıcının çektiği fotoğrafta parçaları
  numaralı etiketlerle işaretler. Kullanıcı bir cihazın marka ve model numarasını
  verip "parçaları ne işe yarıyor", "kılavuz hazırla", "fotoğrafta parçaları
  göster" dediğinde kullan. Sadece tek bir parça hakkında hızlı bir soru
  sorulduğunda kullanma; o zaman kısa bir cevap yeter.
---

# Mikroskop kılavuzu

Amaç: kullanıcı cihazını ilk kez eline alsa bile, kılavuzu okuyarak her parçayı
tanıyabilmeli ve cihazı güvenle kullanabilmeli.

## 1. Modeli doğrula

- Marka ve model numarasını web'de ara. Satıcı sayfası yerine üreticinin broşürünü
  ya da teknik veri sayfasını tercih et.
- Cihazın türünü belirle: biyolojik, polarizasyon, metalurji, stereo vb. Tür,
  kılavuzun içeriğini değiştirir. Örneğin polarizasyon mikroskobunda analizör,
  Bertrand merceği ve kompansatörler mutlaka anlatılmalıdır.
- Kaynaklarda bulunmayan bir değeri uydurma. Emin olmadığın bir şeyi "genellikle"
  diye yaz ya da kullanıcıya nasıl kontrol edeceğini söyle.

## 2. Kılavuzun bölümleri

Sırayla şu bölümleri yaz:

1. **Bu cihaz nedir:** İki üç cümlelik özet ve bir teknik özellik tablosu.
   Toplam büyütmeyi hesapla: objektif × oküler × varsa ara tüp çarpanı.
2. **Fotoğraf üzerinde parçalar:** Numaralı fotoğraf ve "No | Parça | Ne işe yarar"
   tablosu.
3. **Optik parçalar**, 4. **Mekanik parçalar**, 5. **Aydınlatma:** Her biri
   "Parça | Nerede | Ne işe yarar" tablosu olarak.
6. **Adım adım kullanım:** Numaralı listeler. Önce hazırlık ve ilk netleme,
   ardından ışık ayarı, ardından cihaza özel işlemler.
7. **Bakım ve dikkat edilecekler**, ardından **Kaynaklar**.

## 3. Fotoğrafı işaretle

- Kullanıcıdan cihazı yandan ya da önden, sade bir arka planla çekmesini iste.
  İnternetteki ürün fotoğraflarını kullanma.
- Pillow ile her parçanın üstüne küçük bir nokta koy. Numarayı parçanın üstüne
  değil, boş alana büyük bir daire içinde yaz ve noktayla bir çizgiyle bağla.
- İşaretli görüntüyü kaydettikten sonra kendin aç ve kontrol et. Noktalar
  parçanın tam üzerinde mi, çizgiler numaraları kapatıyor mu?
- Fotoğraftan kesin olarak tanınamayan bir parçayı tahminle etiketleme. O parçayı
  tabloda "nasıl ayırt edilir" notuyla açıkla.

## Tuzaklar

- Parlaklık ayarı ile iris diyaframını karıştırma. Parlaklık lambadan, kontrast
  irisle ayarlanır.
- Satıcılar ara tüp çarpanını çoğu zaman yazmaz. Toplam büyütmeyi kendin hesapla
  ve bu farkı kılavuzda belirt.
- Kullanıcı mobildeyse cevapları kısa tut ve ayrıntıları kılavuza bırak.
