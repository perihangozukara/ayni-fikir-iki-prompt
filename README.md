# Aynı fikir, iki prompt

Aynı küçük oyun fikri, iki farklı prompt, yan yana dört oyun. **Demo / deneme çalışmasıdır.**

> Gece ormanında küçük bir tilki, fırtına gelmeden ateş böceklerini toplayıp yuvasına ışık taşıyor.

**Sonuç:** Birbirini görmeyen iki ajandan ikisi de iyi bir oyun yaptı. Uzun prompt oyunun iyi olup olmayacağını değil, nasıl bir oyun olacağını belirledi.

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

## İlk deneme neden yanılttı?

İlk iki oyun ([`kisa.html`](kisa.html), [`dolu.html`](dolu.html)) aynı sohbette yapıldı. Kısa olan ilk hâliyle bırakıldı, uzun olan üç kez açılıp düzeltildi. Aradaki büyük fark yalnız prompttan gelmiyordu.

## Nasıl açılır?

**Tarayıcıda oyna:** https://perihangozukara.github.io/ayni-fikir-iki-prompt/

Ya da dosyaları indir, `index.html` dosyasını tarayıcıda aç. Kurulum yok, internet bağlantısı gerekir (three.js ve yazı tipleri internetten gelir).

İki promptun tam metni ve hangi cümlenin neyi getirdiği `index.html` sayfasında.

## Sonucu okurken

- Dört oyunu da Claude Opus 5.6 yaptı. Her promptla tek temiz deneme var; bu bir demo, bilimsel bir test değil.
- İki ajana da aynı teknik not verildi (nereye kaydedeceği, tarayıcıyı nasıl kullanacağı). Bu, kısa promptlu ajanı oyununu denemeye yöneltmiş olabilir.
- Oyunlar bilgisayarda ve telefon boyutunda ekranda denendi. Gerçek telefonda denenmedi.
- Süre ölçümleri, oyunu kendi oynayan küçük bir test programından geliyor.

## Kullanılanlar

- [three.js](https://threejs.org) 0.169.0, 0.180.0 ve 0.184.0 (MIT)
- Caveat Brush, Mali ve Bellota yazı tipleri (Google Fonts)
- Resim ve ses dosyası yok; oyunların içindeki her şey kodla üretildi.

---

**English:** The same small game idea, built with Claude from a 21-word prompt and from a 165-word prompt. In the clean run, two agents that could not see each other each got one prompt, and both made a good game: the long prompt decided what kind of game it was, not whether it was good. Open `index.html` to play all four games (in Turkish). This is a demo, not a controlled experiment.
