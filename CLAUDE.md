# Trikot Shop

Statik, tek sayfalık forma (trikot) satış vitrini. Build adımı yok, framework yok.

## Yapı
- `index.html` — tüm site: CSS, HTML ve JS tek dosyada.
- `img/` — site görselleri, sadece `.webp` (küçültülmüş). Orijinaller (`images/`, `stokta-olanlar/`, `kalanlar/`, `kalanlar.zip`) `.gitignore`'da, repoya girmez.
- `sold.json` — eski satılanlar takibi (`{"sold":[]}`), artık stok Firebase'de tutuluyor.

## index.html içinde önemli parçalar
- `WHATSAPP` — siparişlerin gittiği numara; "WhatsApp'tan sor" ve sepet butonları `wa.me` linki üretir.
- `T` — çeviri sözlüğü: `de` (varsayılan), `tr`, `en`. Seçilen dil `localStorage["trikot-lang"]`.
- `jerseys` dizisi — her forma: `id`, `name`, `detail`, `size`, `category`, `images[]`, opsiyonel `arda: true` (ARD rozeti).
  - Kategoriler: `spanisch`, `national`, `turkiye`, `deutsch`, `english`, `italian`, `kids`, `andere`.
  - İlk görsel isim/numara (nameset) fotoğrafı olmalı.
- Fiyat sabit: kart şablonunda `19 €`.
- Stok: Firebase Realtime DB (`replicatrikot-default-rtdb`, `stock.json`). Kayıt yoksa `STOCK_DEFAULTS[id] ?? 1`. Firebase'e erişilemezse `localStorage` yedeği.
- Admin modu: URL'ye `?admin` eklenir → stok +/- kontrolleri görünür, satılmışlar da listelenir. (Kimlik doğrulama yok.)

## Sıralama kuralları (`init()`)
1. Stokta olanlar önce, tükenenler sonra (sadece admin görür).
2. Yıldız oyuncular (Ronaldo, Messi, Yamal) en üstte; milli takım formaları önce.
3. `turkiye` kategorisi listenin en altında.

## Kurallar / alışkanlıklar
- Aynı forma birden fazla adetse ayrı ilan açılmaz; tek ilan + `STOCK_DEFAULTS` ile adet.
- Yeni görseller WebP'ye çevrilip `img/` altına konur.
- Commit mesajları Türkçe, kısa ve emir kipinde (ör. "Türkiye formalarını listenin en altına al").
- Geniş ekranda satır başına 4, mobilde 2 sütun grid.
