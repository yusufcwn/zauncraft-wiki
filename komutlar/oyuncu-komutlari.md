# Oyuncu komutları

Herkesin kullanabildiği komutlar. `<...>` zorunlu, `[...]` isteğe bağlı değerdir.

## Işınlanma ve ev

| Komut | Açıklama |
|---|---|
| `/rtp` | Rastgele ışınlanma menüsü: **Dünya, Nether, End** (3 sn bekleme, hareket/hasarla iptal olur). `/rtp nether` ve `/rtp end` ile doğrudan |
| `/spawn`, `/lobi` | Lobiye git |
| `/home`, `/ev`, `/evler` | Ev menüsünü aç. `/home <isim>` o eve ışınlar |
| `/sethome <isim>`, `/evayarla` | Bulunduğun yeri ev yap (Oyuncu 1 ev, VIP ve üstü daha fazla) |
| `/delhome <isim>`, `/evsil` | Ev sil |
| `/tpa <oyuncu>`, `/tpahere <oyuncu>` | Işınlanma isteği gönder |
| `/tpaccept`, `/tpdeny` | İsteği kabul et / reddet |
| `/back` | Önceki konumuna dön |

## Ekonomi

| Komut | Açıklama |
|---|---|
| `/bakiye` | Bakiyeni göster |
| `/ode <oyuncu> <miktar>` | Para gönder |
| `/siralama`, `/zenginler` | Sıralama menüsü: en zenginler, en çok oynayanlar, avcılar... (kafalı menü) |
| `/unvan` | Şu anki unvan sahiplerini listele |
| `/zauncoin`, `/zc` | ZaunCoin bakiyen |

## Alışveriş ve ticaret

| Komut | Açıklama |
|---|---|
| `/market`, `/pazar` | Eşya sat, ZaunCoin mağazası |
| `/firsat` | Bu haftanın Altın Fırsat ürünü (satışta 2x kazanç) |
| `/odul`, `/gunluk` | Günlük giriş ödülü ve 7 günlük seri |
| `/oy` | Oy ver, para ve kasa anahtarı kazan |
| `/gorev` | Günlük 3 görev ve haftalık görev |
| `/etkinlik` | Etkinlik takvimi: çift para, çift görev, boss avı |
| `/sezon` | Sezon kartı (battle pass): XP, seviye, ücretsiz ve premium ödüller |
| `/kozmetik` | ZaunCoin ile parçacık izleri ve etiketler |
| `/rapor <oyuncu> <sebep>` | Bir oyuncuyu yetkililere bildir |
| `/ihale`, `/ah` | Oyuncu ihalesi (satış ve açık artırma) |
| `/ihale sat <fiyat> [bakiye\|zauncoin]` | Elindeki eşyayı sabit fiyatla sat |
| `/ihale artirma <başlangıç> [hemen al]` | Elindeki eşyayı açık artırmaya koy |
| `/ihale teklif <ilan no> <tutar>` | Açık artırmaya teklif ver |
| `/ihale ara <metin>` | İhalede eşya ara |
| `/siparis`, `/siparisler` | Eşya siparişi ver / siparişlere teslimat yap |
| `/siparis ver <adet> <fiyat>` | Elindeki eşya için hızlı sipariş |
| `/takas <oyuncu>` | Güvenli takas isteği. `/takas kabul`, `/takas red`, `/takas para <miktar>` |
| `/teslimat` | Günlük siparişler ve haftalık yarışma |
| `/dukkan` | Oyuncu mağazası (QuickShop) |
| `/pazaralani`, `/parsel` | Kiralık pazar alanı: parsel kirala, uzat, gez |

## Meslek, arena ve kasa

| Komut | Açıklama |
|---|---|
| `/meslek` | Meslek seç, bırak, istatistiklere bak |
| `/duello <oyuncu> [miktar]` | Düello isteği (bahisli ya da bahissiz) |
| `/izle <oyuncu>` | Süren bir düelloyu izle |
| `/keys` | Kaç kasa anahtarın olduğunu göster (kasalar lobidedir, anahtarla sağ tıkla) |
| `/mezar` | Ölüm mezarların: `/mezar list` ile koordinatlarını gör |
| `/kafa`, `/odulkoy <oyuncu> <miktar>` | Kafa sat, ödül avı: oyuncunun başına ödül koy |

## Diğer

| Komut | Açıklama |
|---|---|
| `/ec`, `/enderchest` | Ender sandığını her yerden aç (**MVIP ve üstü**; sandığa sağ tıklamak herkese açık) |
| `/workbench`, `/craft` | Taşınabilir çalışma tezgâhı (**VIP ve üstü**) |
| `/vip` | VIP rütbelerini ve ayrıcalıklarını gör |
| `/menu`, `/zaun` | Ana menü |
| `/sb` | Skor tablosunu aç/kapat |
| `/msg <oyuncu> <mesaj>`, `/r` | Özel mesaj, son yazana cevap |
| `/mail`, `/ignore <oyuncu>` | Mesaj bırak, oyuncuyu engelle |
| `/afk`, `/list`, `/rules`, `/help` | AFK ol, çevrimiçi liste, kurallar, yardım |
| `/voicechat` | Sesli sohbet ayarları |
| `/discord` | Discord hesabını eşleştir (kod al), `/discord unlink` ile kaldır |

{% hint style="info" %}
`/sell`, `/worth` ve `/tpr` gibi bazı varsayılan komutlar bilerek kapalıdır; yerlerine yukarıdaki sunucuya özel
komutlar kullanılır (örneğin `/market`, `/rtp`).
{% endhint %}
