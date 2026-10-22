# Kafa ve ödül avı

PvP'de rakibini öldürmenin bir ödülü vardır.

## Oyuncu kafası
Bir oyuncuyu öldürünce onun **kafası** envanterine gelir (envanter doluysa yere düşer). `/kafa` menüsünden ya da `/kafa sat` ile
kafaları sunucuya **150$** karşılığında satarsın. Kafa, öldürdüğün oyuncunun adını taşır.

Kafa vermemek için bazı kurallar vardır (kasmayı önlemek için):
- Aynı oyuncudan **1 saatte bir** kafa alabilirsin.
- Öldürdüğün oyuncunun sunucuda en az **60 dakika** oynamış olması gerekir.
- **Aynı ağdaki (IP)** hesaplar birbirinden kafa ya da ödül alamaz.
- **Lobi ve düello arenasında** kafa ve ödül yoktur.

## Ödül avı (bounty)
Bir oyuncuyu sevmedin mi? Başına **ödül koy**. Onu öldüren oyuncu ödülü kazanır.

| Komut | Açıklama |
|---|---|
| `/odulkoy <oyuncu> <miktar>` | Oyuncunun başına ödül koy (en az 500$, en fazla 50.000$) |
| `/kafa odul` | Başına ödül konan oyuncuları gör |

- Ödül koyduğunda paran **hemen** çekilir ve **geri alınamaz**.
- Birden fazla kişi ödül koyarsa ödüller **toplanır**.
- Öldüren, toplam ödülün **%90'ını** alır, %10'u vergi olarak kesilir.
- Kendi koyduğun ödülü kendin alamazsın; oyuncuyu sen öldürürsen paran **iade** edilir.
- Ödül koyulduğunda ve alındığında sohbette duyurulur.
