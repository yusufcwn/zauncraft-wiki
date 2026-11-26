# Mevsimler

Ana dünyada **gerçek zamanlı mevsimler** döner: **İlkbahar → Yaz → Sonbahar → Kış → İlkbahar...** Her mevsim yaklaşık **7 gün** sürer.
Mevsim değişince ekranda başlık çıkar ve sana **mevsim hediyesi** verilir (çevrimdışıysan girince alırsın).
Kalan süreyi görmek için `/mevsim` yaz. Nether ve End'de mevsim yoktur.

| Mevsim | Ne olur? |
|---|---|
| **İlkbahar** | Haritada rastgele **özel çiçekler** açar. Kırarsan rastgele bir **buff** (hız, acele, zıplama, güç...) kazanırsın. Kırılmayan çiçek 5 dakika sonra solar. Yağmurda ekinler daha hızlı büyür. |
| **Yaz** | Geceleri doğal doğan canavarlar **daha güçlü** olur (can, hasar, hız). Yaz ürünleri (karpuz, kabak, şeker kamışı, kakao) daha hızlı büyür. |
| **Sonbahar** | Yapraklardan **ekstra eşya** düşebilir (elma, çubuk, nadiren altın elma ve XP şişesi). Patates, pancar, havuç hızlı büyür. |
| **Kış** | **Buğday, havuç, patates, pancar, karpuz, kabak, meşale çiçeği ve sürahi bitkisi büyümez** (cehennem siğili, yosun, tatlı meyve ve bambu ise hızlı büyür). Açıkta uzun kalırsan **üşürsün** (yavaşlarsın, yarım yarım can kaybedersin ama ölmezsin). Canavarlar nadiren **Kış Kristali** bırakır. |

## Kışta nasıl ısınırım?
- İçeri gir ya da **ateşin, kamp ateşinin, ocağın, lavın** yanına yaklaş. Soğuk sayacı hızla düşer.
- **Deri zırh** giy: her parça üşüme süresini uzatır, **4 parça** takarsan hiç üşümezsin. Kış hediyesi deri zırh setidir.
- **Kış Kristali**: elinde tutup **sağ tıkla**, 15 dakika soğuğa bağışıklık kazan.

## Komutlar
| Komut | Açıklama |
|---|---|
| `/mevsim` | **Mevsim menüsünü** aç: şu anki mevsim, kalan süre ve her mevsimin hızlı büyüyen ekinleri (mevsim ikonlarına tıklayıp diğer mevsimlere bak) |
| `/mevsim bilgi` | Mevsimi ve kalan süreyi sohbette göster |
| `/mevsim liste` | Tüm dünyaların mevsimlerini göster |

### Yetkililer için
| Komut | Açıklama |
|---|---|
| `/mevsim ayarla <ilkbahar\|yaz\|sonbahar\|kis> [dünya\|hepsi]` | Mevsimi anında değiştir |
| `/mevsim sonraki [dünya\|hepsi]` | Bir sonraki mevsime geç |
| `/mevsim dunya <ad> ac\|kapat` | Bir dünyada mevsim sistemini aç/kapat |
| `/mevsim cicek` | Yakınında özel çiçek oluştur (ilkbaharda) |
| `/mevsim hediye [oyuncu]` | Mevsim hediyesini ver |
| `/mevsim kristal [oyuncu]` | Kış Kristali ver |
| `/mevsim reload` | Ayarları yenile |

Mevsim süreleri, hediyeler, efektler, ekin hızları ve mesajlar `plugins\ZaunMevsim\config.yml` içinden değiştirilir.
