# Aynı fikir, iki prompt

Aynı küçük oyun fikri, iki farklı prompt, yan yana beş oyun. **Demo / deneme çalışmasıdır.**

> Gece ormanında küçük bir tilki, fırtına gelmeden ateş böceklerini toplayıp yuvasına ışık taşıyor.

**Sonuç:** Uzun prompt istenen görünüşü verdi ama iyi oynanan bir oyunu garanti etmedi. Tilki yavaştı, görüntü bulanıktı, zıplaması tuhaftı. Ajan bunu kendi testlerinde fark etmedi; bir insan oynayınca görüldü ve tek cümlelik geri bildirimle düzeltildi.

## Temiz deney: iki bağımsız ajan

| | Kısa prompt | Uzun prompt |
|---|---|---|
| Uzunluk | 21 kelime | 165 kelime |
| Dosya | [`kisa-temiz.html`](kisa-temiz.html) | [`dolu-temiz.html`](dolu-temiz.html) |
| Görünüş | Ajan seçti: 3D gece ormanı | İstendi: suluboya masal kitabı |
| Oynanış | Koş, zıpla, sarıl | Tek hareket: basılı tut, nişan al, bırak |
| Ajanın çalışması | Yaklaşık 23 dakika, 129 adım | Yaklaşık 41 dakika, 92 adım |

![Kısa promptla yapılan oyun](kisa-temiz.jpg)
![Uzun promptla yapılan oyun](dolu-temiz.jpg)

## Oynadıktan sonra: düzeltilmiş sürüm

[`dolu-duzeltilmis.html`](dolu-duzeltilmis.html), uzun promptla yapılan oyunun geri bildirimden sonraki hâli. Tilki artık koşuyor, orman tam çözünürlükte çiziliyor, zıplama yerçekimine uyuyor.

Sonra bir fikir eklendi: orman siyah beyaz başlıyor, tilki geçtiği yeri suluboyayla boyuyor. Fırtına önce varırsa yağmur renkleri siliyor.

Bu sürüm bağımsız ajanın işi değildir; asıl hâli karşılaştırma için duruyor.

![Düzeltilmiş oyun](dolu-duzeltilmis.jpg)

## Bütün denemeler tek sayfada, kodla yapılan filmle

[`denemelerim/`](denemelerim/) beş oyunu ve 47 saniyelik kısa film "Ormanı Boyayan Tilki"yi bir sayfada topluyor.

**Aç:** https://perihangozukara.github.io/ayni-fikir-iki-prompt/denemelerim/

Film, oyunun ormanında kodla çekildi; hiçbir kare video üreten bir yapay zekâdan çıkmadı. Anlatıcı gerçek bir kişi değil, sesi VoxCPM2 ile üretildi. Müzik ve yağmur sesi kodla yapıldı.

![Ormanı Boyayan Tilki filminin afişi](denemelerim/film-afis.jpg)

## İlk deneme neden yanılttı?

İlk iki oyun ([`kisa.html`](kisa.html), [`dolu.html`](dolu.html)) aynı sohbette yapıldı. Kısa olan ilk hâliyle bırakıldı, uzun olan üç kez açılıp düzeltildi. Aradaki büyük fark yalnız prompttan gelmiyordu.

## Nasıl açılır?

**Tarayıcıda oyna:** https://perihangozukara.github.io/ayni-fikir-iki-prompt/

Ya da dosyaları indir, `index.html` dosyasını tarayıcıda aç. Kurulum yok, internet bağlantısı gerekir (three.js ve yazı tipleri internetten gelir).

İki promptun tam metni ve hangi cümlenin neyi getirdiği `index.html` sayfasında.

## Sonucu okurken

- Beş oyunu da Claude Opus 5.6 yaptı. Her promptla tek temiz deneme var; bu bir demo, bilimsel bir test değil.
- İki ajana da aynı teknik not verildi (nereye kaydedeceği, tarayıcıyı nasıl kullanacağı). Bu, kısa promptlu ajanı oyununu denemeye yöneltmiş olabilir.
- Oyunlar bilgisayarda ve telefon boyutunda ekranda denendi. Gerçek telefonda denenmedi.
- Süre ölçümleri, oyunu kendi oynayan küçük bir test programından geliyor.

## Kullanılanlar

- [three.js](https://threejs.org) 0.169.0, 0.180.0 ve 0.184.0 (MIT)
- [VoxCPM2](https://github.com/OpenBMB/VoxCPM): filmin anlatıcı sesi
- Caveat Brush, Mali, Bellota ve Atkinson Hyperlegible yazı tipleri (Google Fonts)
- Oyunlarda resim ve ses dosyası yok; içlerindeki her şey kodla üretildi.

---

**English:** The same small game idea, built with Claude from a 21-word prompt and from a 165-word prompt. In the clean run, two agents that could not see each other each got one prompt. The long prompt gave the look I asked for, but not good play: the fox was slow, the picture blurry and the jump odd. The agent missed this in its own tests; a person playing it did not, and one sentence of feedback fixed it. A later idea was added on top: the forest starts in black and white, and the fox paints it in watercolour as it runs. Open `index.html` to play all five games (in Turkish). The `denemelerim` folder adds a 47-second film shot in the game's forest with code; its narrator is a synthetic voice made with VoxCPM2. This is a demo, not a controlled experiment.
