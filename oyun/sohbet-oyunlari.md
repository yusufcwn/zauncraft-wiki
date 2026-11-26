# Sohbet oyunları

Sunucuda belirli aralıklarla **sohbette mini oyunlar** çıkar. Soruyu ya da bulmacayı **ilk doğru yazan oyuncu** para kazanır.
Başlangıç sohbette duyurulur, ekranın üstünde de soru ve kalan süre görünür.

| Oyun | Ne yapılır? |
|---|---|
| **Matematik Sihirbazı** | Çıkan işlemin sonucunu yaz |
| **Bilgi Yarışması** | Minecraft ve genel kültür sorusunu cevapla |
| **Refleks Testi** | Kelime belirdiği an ilk sen yaz |
| **Bilmece Zamanı** | Bilmecenin cevabını bul |
| **Kelime Karmaşası** | Karışık harfleri doğru kelimeye diz |
| **Tersten Yaz** | Ters yazılmış kelimeyi doğru yaz |
| **Boşlukları Doldur** | Eksik harfleri bulup kelimeyi tamamla |

## Kurallar
- Cevabı **sohbete** yazman yeterli. Büyük/küçük harf ve Türkçe harf farkı (ç, ğ, ı, ö, ş, ü) önemli değildir.
- Ödüller küçüktür (yaklaşık **15-45$**) ve **Bakiye** olarak verilir. Bazı ödüllerle birlikte sezon XP'si de gelir.
- Ödül almak için sunucuda en az **10 dakika** oynamış olmalısın. Bir oyuncu **günde en fazla 15** oyun ödülü alabilir.
- Oyunlar, çevrimiçi oyuncu sayısı yetersizse başlamaz.

## Yetkililer için
| Komut | Açıklama |
|---|---|
| `/sohbetoyunu baslat <oyun>` | Bir oyunu hemen başlat (test için) |
| `/sohbetoyunu durdur` | Çalışan oyunu durdur |
| `/sohbetoyunu ac-kapat <oyun>` | Bir oyunu aç ya da kapat |
| `/sohbetoyunu liste` | Oyunların durumu ve sonraki başlama zamanı |
| `/sohbetoyunu reload` | Ayarları yenile |

Oyun adları: `matematik`, `bilgi-yarismasi`, `refleks-testi`, `bilmece-zamani`, `kelime-karmasasi`, `tersten-yaz`, `bosluklari-doldur`.
Süre, sıklık, ödül, mesajlar ve kelime/soru listeleri `plugins\ZaunSohbet\config.yml` içinden değiştirilir.
