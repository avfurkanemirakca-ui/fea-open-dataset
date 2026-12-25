# FEA Açık Veri Seti, sürüm 1.2

Yazar: Furkan Emir Akca (ORCID 0009-0003-6428-4516)
Tarih: 25 Aralık 2026
Adres: https://furkanemirakca.com/veri/
DOI: https://doi.org/10.5281/zenodo.25635424
Lisans: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/deed.tr)

furkanemirakca.com’daki 196 araştırma dosyasının ortak tablosu: tarih, yer, mahkeme, karar, AİHM ve AYM bilgisi, kanıt seviyesi.

## Dosyalar

Dosyalar `data/` klasöründedir.

- fea-dataset-en.csv: İngilizce alan adları ve değerlerle kısaltılmış tablo
- fea-veri-seti.json: bütün alanlar, iç içe yapı
- fea-veri-seti.csv: UTF-8, virgülle ayrılmış
- fea-veri-seti.xlsx: Excel tablosu

## Okurken

- Tablo Türkiye’deki bütün olayları değil, yalnızca bu sitede dosyası olan olayları içerir. Sayılardan ülke geneli için sonuç çıkarılamaz.
- Boş alan, bilginin dosyada bulunmadığını veya henüz doğrulanmadığını anlatır. Eksikler “dogrulanacak” alanında yazılıdır.
- Aynı olayı anlatan dosyalar aynı “olay_id” kodunu taşır. Olay sayarken aynı koddan yalnızca birini sayın.
- Koordinatların çoğu il veya ilçe merkezidir.
- Hakkında kesinleşmiş mahkûmiyet olmayan sanık ve şüphelilerin adı yazılmadı, yalnızca rolü belirtildi.

## Alanlar

- id: Kayıt numarası. DN Dönüm Noktaları, FM Faili Meçhul, BD Büyük Davalar, SO Sınır Ötesi, IT İstihbarat Tarihi, TK tekil dosya.
- baslik, bolum, kategori, url: Dosyanın adı, sitedeki bölümü, alt kategorisi ve adresi.
- kayit_turu: olay, dava, mevzuat, kurum, belge-rapor veya süreç-tema.
- olay_id: Aynı olayı anlatan dosyaların ortak kodu. Olayları sayarken aynı koddan yalnızca birini sayın.
- tarih_baslangic, tarih_bitis: Yıl-ay-gün. Gün veya ay bilinmiyorsa yazılmaz.
- tarih_hassasiyeti: gün, ay, yıl veya dönem.
- ulke, il, ilce, enlem, boylam: Olayın yeri. Koordinat çoğu kayıtta il veya ilçe merkezidir.
- konum_hassasiyeti: olay yeri, ilçe veya il.
- olay_turu: silahlı saldırı, bombalı saldırı, kayıp / zorla kaybetme, gözaltında ölüm, şüpheli ölüm, toplu şiddet, askerî müdahale, rehin alma, diğer.
- konu_kisi, konu_rol: Dosyanın konusu olan mağdur veya kişi ve mesleği. Sanık adı yazılmaz.
- can_kaybi, can_kaybi_notu: Kaynakların üzerinde birleştiği sayı ve açıklaması. Sayılar çelişiyorsa alan boştur.
- davalar: Dava adı, mahkeme, esas ve karar numarası, tarih, sonuç.
- dava_durumu: sürüyor, kesinleşti, beraat, düştü (zamanaşımı), düştü (diğer), soruşturma aşamasında, dava yok, uygulanmaz.
- fail_durumu: kesinleşmiş mahkûmiyet var, kısmen aydınlandı, belirlenmedi, uygulanmaz.
- kesinlesme_tarihi: Son hükmün kesinleştiği tarih.
- aihm, aym: Avrupa İnsan Hakları Mahkemesi ve Anayasa Mahkemesi kararı: başvuru, tarih, sonuç.
- ana_kanit_seviyesi: Dosyanın temel olgusunun kanıt seviyesi: BELGELENDİ, AKTARILDI, İDDİA EDİLDİ, DOĞRULANAMADI, ÇELİŞKİLİ.
- etiket_sayilari: Dosya metninde her kanıt etiketinin kaç kez geçtiği.
- ilgili_dosyalar, kaynaklar: Bağlı dosyaların numaraları ve Kaynak Arşivi’ndeki K numaraları.
- belgeler: Belge Kütüphanesi numaraları. Bu bölüm hazırlanıyor, alan şimdilik boş.
- dogrulanacak: Doğrulanmamış veya eksik bilginin açık notu.
- son_guncelleme: Kaynak dosyanın sitedeki son güncelleme tarihi.

## Sürüm 1.2’de değişenler

- Altı yeni kayıt eklendi: BD-20 ile BD-24 arası ve SO-13. Toplam 196 kayıt oldu.
- Önceki beş kayıtta dava bilgileri düzeltildi veya tamamlandı: BD-07, BD-14, DN-030, FM-08 ve FM-22.
- Etiket sayıları ve güncelleme tarihleri yenilendi.
- Sürüm 1.1: https://doi.org/10.5281/zenodo.25616393
- Sürüm 1.0: https://doi.org/10.5281/zenodo.25596974

## Atıf

Akca, F. E. (2026). FEA Açık Veri Seti (Sürüm 1.2) [Veri seti]. Zenodo. https://doi.org/10.5281/zenodo.25635424
