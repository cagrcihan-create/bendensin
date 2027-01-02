# dibs (eski adı BENDENSİN) — proje notları

Bu dosya, bu projede çalışacak Claude oturumları için. Depo herkese açık:
buraya e-posta, telefon, kullanıcı kimliği ya da gizli anahtar yazma.

## Ürün

Müşteri bulunduğu yerden, kafelerin menü fiyatları üzerinden indirim talebi açar.
Kafeler kabul eder ya da karşı teklif verir, müşteri bir teklifi seçer ve
6 karakterlik bir kod alır. Kafe kodu kasada panele girerek onaylar.
Kafe sahibi teknik bilgisi az olan biri; açıklamalar Türkçe, sade ve adım adım olmalı.

## Nerede ne var

- Uygulamanın adı 31 Aralık 2026'da **dibs** oldu. Depo, site adresi ve veritabanı adı eski (`bendensin`) kaldı;
  adres değişirse telefona eklenmiş uygulamalar kırılır.
- Görünüm: beyaz zemin, siyah yazı, limon yeşili vurgu (`--limon:#D2F23C`). Başlık/logo Outfit 800, metin Plus Jakarta Sans.
  Limon yeşili yazı rengi olarak kullanılmaz (beyazda okunmaz); yalnızca zemin, düğme ve vurgu çizgisi.
- `giris-gorsel.jpg`: giriş ekranındaki görsel, kullanıcının gönderdiği tasarım örneğinden kesildi.

- Site: https://cagrcihan-create.github.io/bendensin (GitHub Pages, `main` dalı, kök klasör)
- Depo: `cagrcihan-create/bendensin`
- Veritabanı ve giriş: Supabase projesi `oeapprlxcipkjbfoilcm` (eu-central-1)
- Uygulama tek dosya: `index.html` (HTML + CSS + JS). Derleme adımı yok.
- `manifest.webmanifest` ve simgeler: telefonda "Ana Ekrana Ekle" için.
- Kütüphaneler sabit sürümlü: supabase-js 2.45.4 (jsDelivr), Leaflet 1.9.4 (cdnjs). Harita: OpenStreetMap.
- QR: qrcode-generator 1.4.4 (QR çizme) ve jsQR 1.4.0 (kamerayla okuma), jsDelivr'dan yalnızca gerektiğinde yüklenir.
- `index.html` içindeki Supabase adresi ve yayınlanabilir anahtar herkese açık olacak şekilde tasarlandı;
  güvenlik veritabanındaki satır kuralları (RLS) ve işlemlerle sağlanıyor.

## Yayınlama

1. `index.html` içinde `SURUM` değerini artır (örn. `2026-11-18-2` → `2026-11-18-3`).
   Açık uygulamalar yeni sürümü buna bakarak fark eder ve "Yeni sürüm hazır" düğmesi gösterir.
2. JS sözdizimini kontrol et: son `<script>` bloğunu ayıklayıp `node --check` ile çalıştır.
3. Commit ve `main`'e push. GitHub Pages 2-3 dakikada yayınlar.

## Veritabanı

Tablolar (`public`): `profiles`, `kafeler`, `kafe_gizli` (vergi no), `menu_urunleri`,
`otomatik_kurallar`, `talepler`, `teklifler`, `kodlar`, `kampanyalar` (reklamlar).

Depolama: herkese açık `kampanya` klasörü (reklam fotoğrafları, en fazla 2 MB). Her kafe yalnızca
`<kafe id>/` klasörüne yükleyebilir/silebilir. Fotoğraflar telefonda 1400 px'e küçültülüp JPEG yüklenir.

Kurallar istemcide değil, veritabanında zorunlu. Önemli iş akışları `security definer` işlemlerle yapılır:
`talep_ac`, `talep_iptal`, `teklif_ver`, `teklif_sec`, `son_kodum`, `kod_kullan`,
`kod_vazgec`, `musteri_onay`, `plan_sec`, `yonetici_kafe_onay`.
Yardımcılar `private` şemasında (API'ye açık değil): `menzil_m`, `mesafe_m`,
`gunluk_yanit_siniri`, `saat_dilimi_siniri`, `kural_plan_kontrol` (tetik) vb.

- `kodlar.kod` sütunu istemciye kapalı; müşteri kodunu yalnızca `son_kodum()` ile görür.
- `kafeler.onayli` ve `kafeler.plan` doğrudan güncellenemez; yönetici onayı ve `plan_sec` ile değişir.
- Değişiklikleri migration olarak uygula, ardından güvenlik danışmanını (advisors) kontrol et.
- Test ederken gerçek kayıtları bozma: `do $$ ... raise exception ... $$` bloğuyla deneyip geri al.

## Kararlaştırılan iş kuralları

- Kod başı ücret: 10 TL (yalnızca kasada onaylanan kodlar sayılır). Ödeme altyapısı henüz yok.
- Üyelik planları (işletme):
  - Ücretsiz: günde 5 talebe yanıt, otomatik kabul yok
  - Gümüş 1.000 TL/ay: sınırsız yanıt, 1 açık otomatik kabul saat dilimi
  - Altın 1.500 TL/ay: sınırsız yanıt ve saat dilimi
  - Platin 3.000 TL/ay: Altın + ileride gelecek özel özellikler
  - Ücretli plana ilk geçişte 1 ay ücretsiz deneme, işletme başına bir kez.
  - Henüz çalışmayanlar: haftalık rapor, düşük kod ücreti, haritada üst sıra, kampanya bildirimleri, Platin özellikleri.
- İndirim oranı: müşteri kaydırma çubuğuyla %10–%60; işletme karşı teklifi açılır listeden %5–%60.
- Kapsam: müşteri ve işletme Yemek / İçecek / Tatlı kartlarından bir ya da birkaçını seçer (veya Tüm menü).
  Seçim tek bir ada çevrilip saklanır: Yemek, İçecek, Tatlı, Yemek + içecek, Yemek + tatlı, İçecek + tatlı, Tüm menü (üçü birden).
  Alkol hiçbir teklife dahil değil.
- Müşteri talep formu: kapsam kartları, kişi sayısı +/−, oran kaydırma çubuğu (%10–%60, 5'er), altta "Talebin" özeti.
- Müşterinin aynı anda tek isteği olur: aktif kodu varken yeni talep açamaz, başka teklif seçemez.
- Talep 15 dakika, kod 30 dakika açık kalır.
- Kullanılmayan kod uyarı yazar; 7 gün içinde 2 uyarıda 24 saat talep açılamaz.
  Müşteri günde en fazla 10 talep açar. Yönetici hesapları bu iki sınırdan muaf (deneme için).
- İşletme en düşük hesap tutarı belirleyebilir (müşteri teklifte görür).
- Reklamlar: işletme panelinde Reklam sekmesi (fotoğraf, başlık, açıklama, oran, kapsam; en fazla 5 açık).
  Müşteri ana ekranında kayan afiş; `REKLAM_YARICAP` (25 km) içindeki kafelerin reklamları, yakından uzağa.
  "Fırsatı Gör" kafe sayfasını açar; "Bu fırsatla teklif iste" talep formunu o oran ve kapsamla doldurur.
  Reklam bir taahhüt değil; talep yine bütün kafelere gider. Reklam şimdilik planlardan bağımsız (ücretsiz).
- Müşteri kod ekranında QR ve yazılı kod birlikte görünür. QR içeriği `DIBS:` + kod (eski `BENDENSIN:` da okunur).
  İşletme "Kamerayla QR okut" ile okutur; kamera açılmazsa kodu elle yazar (elle giriş her zaman kalır).

## Yayından önce yapılacaklar

- Mesafe sınırı şimdilik kapalı (deneme için). Geri açmak için ikisini birlikte değiştir:
  `index.html` → `YARICAP = 1500`, veritabanı → `private.menzil_m()` 1500 döndürsün.
- Supabase Auth ayarlarında Site URL ve yönlendirme adresi siteye çevrilmeli;
  şu an e-posta onay bağlantısı `localhost:3000`'e gidiyor (onay yine de işliyor).
- Konum izni verilmezse haritaya dokunarak yer seçilebiliyor; yayında kapatılmalı.
- Deneme sırasında kullanılan Gümüş deneme hakkı gerekirse sıfırlanmalı.
- KVKK aydınlatma metni ve açık rıza; alkol ve indirim kuralları için hukuki kontrol.

## Çalışma şekli

- Ekran değişikliklerini kullanıcı kendi telefonunda dener; ekran görüntüsü atar.
- Telefonda denenmemiş değişikliği "çalışıyor" diye bildirme; ne denendiğini açıkça söyle.
- Her ekranda geri ya da çıkış yolu olmalı.
