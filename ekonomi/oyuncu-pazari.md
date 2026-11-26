# Oyuncu pazarı (tezgah)

Kendi **pazar tezgahını** haritanın istediğin yerine kur, ürünlerini diz, fiyatını kendin belirle. Tezgahın üstünde **adın hologram**
olarak durur, oyuncular uzaktan görür. Diğer oyuncular menüden pazarları gezer, ürün arar ve satın alır.

## Pazarını kur
1. `/tezgah al` yaz. Tezgah **500 Bakiye** (tek seferlik kurulum ücreti). Bir oyuncu en fazla **3 tezgah** kurabilir (VIP'lerde daha fazla).
2. Tezgahı yere koy (kurulan blok, üstünde hologramla görünür).
3. Tezgaha **sağ tıkla**. Açılan menüde envanterindeki bir eşyaya tıkla:
   - **Sol tık:** tüm yığın, **sağ tık:** 1 adet.
4. Toplam fiyatı **sohbete yaz** (örnek: `250`, `1.500`, `2k`). İptal için `iptal` yaz.

Eşya, belirlediğin fiyatla tezgaha dizilir. Bir tezgaha en fazla **27 ürün** konabilir. İstersen elindeki eşyayı `/tezgah ekle <fiyat> [adet]` ile de koyabilirsin.

## Ara ve satın al
- `/tezgah` yaz: tüm **Oyuncu Pazarları** listelenir (sahibin kafası, ürün sayısı ve birkaç ürün görünür).
- Bir pazara tıkla, ürüne tıkla, **Satın al** ile onayla. Paran satıcıya gider.
- **Ürün ara:** menüdeki pusula ya da `/tezgah ara <kelime>`. Örneğin `elmas`, `kılıç`. Sonuçlar **en ucuzdan** sıralanır.

## Pazarlarım
`/tezgah benim` ile tüm tezgahlarını görür, yönetirsin: ürünü geri alma, kazanç ve satış sayısı, tezgahı kaldırma.
- Ürüne tıklarsan eşya geri sana döner.
- **Tezgahı kaldır:** tüm ürünlerin ve tezgah eşyası sana iade edilir.
- Envanterin doluysa eşyalar beklemeye alınır: `/tezgah teslim`.
- Satış yapınca bildirim gelir, çevrimdışıysan girişte görürsün.

## Kurallar
- Satışlarda **%5 vergi** kesilir (kazancından düşülür). Para birimi **Bakiye**'dir (ZaunCoin ile satış yoktur).
- Tezgah kırılamaz, patlamadan ve pistonlardan korunur. Kaldırmak için menüyü kullan.
- Lobide ve arena dünyasında tezgah kurulamaz. Kendi tezgahından ürün alamazsın.
- Bazı eşyalar satılamaz (komut blokları, spawner, bedrock vb.).

## Komutlar
| Komut | Açıklama |
|---|---|
| `/tezgah` | Oyuncu pazarlarını aç |
| `/tezgah al` | Tezgah satın al |
| `/tezgah benim` | Pazarlarını yönet |
| `/tezgah ara <kelime>` | Ürün ara |
| `/tezgah ekle <fiyat> [adet]` | Eldeki eşyayı tezgaha koy |
| `/tezgah teslim` | Bekleyen eşyaları al |

### Yetkililer için
| Komut | Açıklama |
|---|---|
| `/tezgah liste [oyuncu]` | Tezgahları listele |
| `/tezgah sil <id>` | Tezgahı kaldır (eşyalar sahibine gider) |
| `/tezgah reload` | Ayarları yenile |

Ücret, vergi, limitler, hologram yazısı ve yasaklı eşyalar `plugins\ZaunTezgah\config.yml` içinden değiştirilir.
Satış kayıtları `plugins\ZaunTezgah\islemler.log` dosyasında tutulur.
