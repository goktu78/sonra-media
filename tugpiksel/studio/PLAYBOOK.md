# tugpiksel — günlük "pratik bilgi" videosu

Her gün 2 video (farklı alanlardan iki konu): Göktuğ'un pixel art avatarı altta ortada konuşur, arkada konuyla ilgili gerçek stok
fotoğraflar ve kodla çizilmiş hareketli grafikler oynar. Ses, Göktuğ'un ElevenLabs klonu. Videolar 13:00 ve 19:00'da
tugpiksel Buffer hesabındaki TikTok + Instagram + YouTube kanallarına gider.

## Sabitler
- ElevenLabs ses: `Göktuğ` — voice_id `QS6dpDGyikBW7Tj1qltx`, model `eleven_v4`, generations_count 1. Tek seslendirme ≈ 500–600 kredi (günde 2); görsel/video ÜRETME (kredi yetmez).
- Buffer (tugpiksel konnektörü): organizasyon `6b153cb2ce16925a772d1601`
  - TikTok `6b153d355ead0a865d3070f8`, Instagram `6b153d125ead0a865d307027` (reel, shouldShareToFeed true), YouTube `6b153d265ead0a865d30709f` (short, categoryId 28 teknoloji / 26 nasıl yapılır-ev-mutfak)
- Medya barındırma: public repo `goktu78/sonra-media`, klasör `tugpiksel/`, dosyalar `YYYY-MM-DD-1.mp4` (13:00) ve `YYYY-MM-DD-2.mp4` (19:00); URL `https://raw.githubusercontent.com/goktu78/sonra-media/main/tugpiksel/<dosya>`. Dosya < 50 MB olmalı.
- Fontlar: sistemdeki Inter / Inter Display. Ses efektleri: `sfx/` (Kenney CC0 + sentez).

## Adımlar
0. Bu adımları iki konu için uygula (2–9), sonra log'a iki satır yaz.
1. **Konu seç** — `tugpiksel/log.md`'ye bak, tekrar etme. Alanlar dönüşümlü: telefon/teknoloji, ev, mutfak, para/tasarruf, sağlık-güvenlik (sadece genel, doğrulanmış bilgi), yol/araba, resmi işlemler (e-Devlet vb.), iş/okul verimliliği. Bilgiyi web aramasıyla doğrula; yanlış ya da abartılı iddia yok.
2. **Senaryo (28–38 sn, ~70–95 kelime)**
   - 0–2 sn güçlü kanca (izleyicinin hatası / şaşırtıcı sonuç), sonra "Sebebi şu:", ortada merak sorusu ("Peki …?"), net uygulanabilir adım, en sonda:
     "Hemen … . Bu videoyu da Sonra'ya kaydet, senin yerine otomatik kategorilesin."
   - `work/script.txt` = altyazı metni (doğru yazım: Ayarlar'a, Sonra'ya, %80 yerine "yüzde seksen" yaz — sayıları yazıyla yaz).
   - Seslendirme metni = aynı metin ama kesme işaretleri kaldırılmış: Ayarlar'a→Ayarlara, Pil'e→Pile, Sonra'ya→Sonraya. Kelime sayısı aynı kalmalı.
3. **Seslendir** — creative_generate_speech (yukarıdaki ses/model, 1 take). creative_get_generations ile preview_url'i al, `curl` ile `work/voice.mp3`'e indir.
4. **Stok görsel** — `python3 scripts/stock.py "<ingilizce sorgu>" work/q1 8` (Wikimedia Commons, CC0/PD/CC BY/BY-SA). `sheet.jpg`'ye bakıp en iyi 1–3 görseli seç; `credits.json`'dan yazar + lisansı not et. Logo/marka baskın, kötü ya da alakasız görsel kullanma. Yeterli görsel yoksa grafik sahneleriyle devam et.
5. **Spec yaz** (`work/spec.json`, örnek: `example_spec.json`). Alanlar: `audio`, `script`, `topic` (sol üst başlık, kısa), `tail` 2.2, `beats`.
   Sahne tipleri (`at` = sahnenin başladığı kelime, sırayla):
   - `photo` {path, pan:[a,b], py, zoom, chip}
   - `slam` {lines:[[metin, renk|null]], size, icon:"warn", sfx}  — kanca/vurgu
   - `range` {mode:"ends"|"ideal", title, head}  — pil barı tarzı aralık
   - `question` {lines, answer_at, answer, answer_color, answer_sfx}  — damga (varsayılan "HAYIR" kırmızı/wrong; olumlu cevap için örn. "DONDUR", [61,220,151], "confirm")
   - `bars` {title, head, items:[[etiket, alt etiket, 0–1 değer, "bad"|"good"|null, at_kelime|null]], tags:{bad, good}}  — karşılaştırma çubukları
   - `steps` {title, head, items:[[metin, at_kelime]]}  — numaralı adımlar, söylendikçe açılır
   - `phone` {label, steps:[{title, rows, tap, tap_at}, {title, rows:[[ad,"toggle"]], toggle, toggle_at}]}
   - `chart` {hold_at, top_at}  — gece şarj eğrisi (konuya özel; gerekirse engine.py'ye yeni tip ekle)
   - `cta` {lines, save_at}
   - `sonra_cta` {more_at, save_at, cat_at, category}  — HER videonun son sahnesi. category: İzle / Git / Oku / Satın Al / Dinle / Yap (pratik bilgi için genelde "Yap" ya da "Oku").
   Her 2–4 sn'de sahne değişsin. Konu yeni bir grafik istiyorsa (karşılaştırma, sayaç, liste) engine.py'ye aynı tasarım diliyle yeni Beat sınıfı ekle (renkler INK/PAPER/YEL/RED/GRN, Inter Display, her olaya bağlı bir sfx) ve repo'ya geri yaz.
6. **Render** — `STUDIO=$PWD python3 scripts/engine.py work/spec.json work/out.mp4` (~1 dk). Kelime zamanları `work/out.mp4.json`'da.
7. **Kontrol** — en kalabalık 4–6 anı ffmpeg ile kare olarak al, gerçekten bak: taşan yazı, üst üste binen öğe, yanlış zamanlanmış sahne yok. Sorun varsa düzelt, tekrar render.
8. **Yükle** — `cp work/out.mp4 ../YYYY-MM-DD-1.mp4`, commit, `git -c push.negotiate=true push`. raw URL'nin 200 döndüğünü kontrol et. Buffer'a commit SHA'lı adresi ver (`https://raw.githubusercontent.com/goktu78/sonra-media/<git rev-parse HEAD>/tugpiksel/<dosya>`) — main adresi push sonrası birkaç dakika önbellekten 404 dönebiliyor. Push reddedilirse: `git fetch --depth=50 origin main && git rebase origin/main` sonra tekrar push.
9. **Paylaş** — her video 3 kanala aynı anda `customScheduled`: 1. video 13:00, 2. video 19:00 (+03:00); saat geçtiyse sıradaki boş saat ya da şimdi+15 dk. `isAiGenerated: false` (Göktuğ'un tercihi: AI etiketi yok). Buffer ücretsiz plan en fazla 10 zamanlanmış gönderi tutar.
   - Metin: kanca cümlesi + 1–2 cümle özet + "Kaydet, lazım olacak 📌" + 4–8 Türkçe hashtag (#pratikbilgi her zaman). Instagram ve YouTube açıklamasına görsel kredisi: "Görseller: <yazar> (<lisans>) / Wikimedia Commons".
   - YouTube başlığı: konu + emoji + #shorts.
10. **Log** — `tugpiksel/log.md`'ye satır ekle (tarih, konu, kategori, görseller+lisans, Buffer post id'leri), commit + push.
