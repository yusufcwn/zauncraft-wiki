# Market

`/market` (kısa yol `/pazar`) sunucu pazarını açar. Pazar **sadece satış** içindir: topladığın eşyaları sabit fiyattan
sunucuya satarsın. Sunucudan eşya satın alınmaz (oyuncular birbirinden alışveriş yapar, bkz. [Oyuncu mağazaları](oyuncu-magazalari.md),
[İhale](ihale.md)).

## Kategoriler

| Kategori | İçerik |
|---|---|
| Bloklar | Taş, toprak, kum, çakıl, odunlar, obsidyen... |
| Madenler | Kömür, demir, altın, elmas, zümrüt, ametist... |
| Tarım | Buğday, havuç, patates, şeker kamışı, kabak, kakao... |
| Yiyecek | Pişmiş etler, elma... |
| Yaratık Ganimeti | Kemik, ip, barut, ender incisi, blaze çubuğu... |
| Kasa Anahtarları | Madenci, Savaşçı ve Servet kasası anahtarları (Bakiye ile alınır) |
| ZaunCoin Mağazası | Spawner, özel aletler ve Zaun Kasası anahtarı (sadece ZaunCoin ile) |

## Günlük satış limiti

Her eşya için **günlük satış limiti** vardır. Menüde eşyanın altında "Bugün kalan limit" görünür; limit **her gece**
sıfırlanır. Bu sayede makine ve farm ile tek eşyadan sınırsız para kazanılamaz, çeşitli eşya toplamak karlı olur.

Örnek fiyatlar (fiyatlar zamanla dengelenebilir, menüdeki güncel fiyata bak):

| Eşya | Fiyat | Günlük limit |
|---|---|---|
| Kırıktaş | 0,03$ | 2048 |
| Buğday | 0,15$ | 512 |
| Demir külçesi | 1,50$ | 384 |
| Elmas | 16$ | 32 |

## Altın Fırsat

Her hafta rastgele bir ürünün satış kazancı **2 katı** olur ([Altın Fırsat](altin-firsat.md)). /firsat ile bu haftanın ürününü gör.

Cumartesi akşamları **Çift Para Saati** etkinliğinde tüm eşyaların satış kazancı 1 saat boyunca 2 katı olur ([Etkinlikler](../oyun/etkinlikler.md)).

## Rütbe bonusu

**MVIP, ZVIP ve ZVIP+** rütbeleri pazara eşya satarken **%5 / %15 / %25 fazla** para alır ([VIP avantajları](../topluluk/rutbeler.md)).
Bonus Bakiye ile yapılan satışlara uygulanır.

## ZaunCoin Mağazası {#zauncoin-magazasi}

Sadece **ZaunCoin** ile alınır: spawner'lar, [özel aletler](../oyun/spawner-ve-aletler.md) ve **Zaun Kasası anahtarı**. Fiyatlar mağaza menüsünde yazar.
