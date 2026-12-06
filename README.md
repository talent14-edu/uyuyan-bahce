# Uyuyan Bahçe: AI-LA eşleştirme oyunu motoru

Büyülü bir sera uykuya dalmış: çiçekler kapanmış, çeşme susmuş, ışık solgun. Öğrenci üst sıradan bir kavramı, alt sıradan onun eşini seçiyor. Her doğru eşleştirmede iki karttan çıkan ışık tohumları sahneye uçuyor ve bahçenin o köşesi uyanıyor: solgun resmin üstünde çiçek açmış resim yumuşak bir daireyle açılıyor. Bölüm bitince bütün köşe çiçeğe duruyor, kuşlar ötmeye başlıyor. Dört bölüm seranın dört yerinde geçiyor: Sera Kapısı, Nilüfer Havuzu, Kelebek Evi, Büyük Kubbe.

Bu motor **eşleştir** şemasını kullanıyor: kavram ⟷ tanım, terim ⟷ örnek, olay ⟷ sonuç, kelime ⟷ anlam, ülke ⟷ başkent. Her derse uyuyor.

Neden 2D: Asıl iş, iki satırdaki kartları okuyup karşılaştırmak. Görsel ödül, resim gibi bir sahnenin uyanması. Bu ikisi en iyi el çizimi resimle ve okunaklı kartlarla oluyor.

## Görseller ve sesler
- `assets/img/b{1-4}u.webp` (uyanık) ve `b{1-4}s.webp` (uyuyan): Google Flow, Nano Banana 2.1, 1376x768. Önce uyanık hâl üretildi, sonra aynı resim referans verilip "aynı kompozisyon, bahçe uykuda" diye düzenlendi. Bu sayede iki kare üst üste oturuyor. Bölüm 2-4, bölüm 1 stil referansı verilerek üretildi.
- `assets/ses`: ses kütüphanesinden Mixkit sesleri. Ortam sesi olarak rüzgâr çalıyor. Bahçe uyandıkça kuşların sesi yükseliyor, nilüfer bölümünde su sesi de var. Seçme, doğru, yanlış, bölüm ve final için ayrı efektler var.
- Parçacıklar: polen tozu ve kıvılcım. Sahneye göre yaprak, su parıltısı, kelebek ya da çiçek yaprağı ekleniyor.
- `_flow/`: Flow'dan inen bütün varyantlar (repoda yok).

## Oynanış
- Bir bölümde 3-6 çift var. İki sıra da ayrı ayrı karıştırılır. Seçim sırası fark etmez.
- Yanlış eşleştirmede iki kart sallanır. Aynı kavram iki kez yanlış eşleştirilirse doğru eşi parlar.
- Yıldız puanı: hatasız 3, en çok 2 hata 2, daha fazlası 1.
- Bölüm sonunda bütün çiftler ve kısa bir not (`not`) gösterilir.
- **Tek Başına** modunda süre çift başına 22 sn (en az 3, en çok 10 dk). Süre biterse bahçe yeniden uykuya dalar.
- **Sınıfla Oyna** modunda süre yok ve yazılar %25 daha büyük.
- Dar ekranda kartlar iki sütuna diziliyor. Eşleşen kartlar kaldırılıyor.

## AI çıktısı (ince HTML)
```html
<!DOCTYPE html><html lang="tr"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"></head><body><script type="application/json" id="oyun">{"baslik":"...","hikaye":"...","bolumler":[{"ad":"Hâl Değişimleri","ciftler":[{"a":"Erime","b":"Katının ısı alarak sıvı hâle geçmesi","e":"🧊"}],"not":"..."}]}</script><script src="https://talent14-edu.github.io/uyuyan-bahce/boot.js"></script></body></html>
```

| alan | kural |
|---|---|
| `baslik` | ≤ 40 karakter |
| `hikaye` | isteğe bağlı, ≤ 220 karakter |
| `bolumler` | 4 bölüm önerilir (4 sahne). 2-6 arası kabul edilir, sahneler döner |
| `ad` | bölüm konusu, ≤ 40 karakter |
| `ciftler` | 5 çift önerilir (3-6). `a`: kavram, ≤ 40 karakter. `b`: eşi, ≤ 80 karakter. `e`: kavramın emojisi (isteğe bağlı) |
| `not` | bölüm sonu kısa notu, ≤ 200 karakter |
| `dil` | `"en"` verilirse arayüz İngilizce olur |

Aynı metin iki kez geçerse ikinci çift atılır. 2'den az geçerli bölüm gelirse oyun örnek içerikle açılır.

## Güvenlik
`sandbox="allow-scripts"` iframe'de çalışır. Alert, confirm, fullscreen ve localStorage kullanılmaz. Canvas'tan piksel okunmadığı için başka adresten gelen görseller sorun çıkarmaz. Bütün metinler `textContent` ile basılır.

## Test
`_test/ornek.html`: 6. sınıf madde ve ısı konusunda 4 bölüm.
