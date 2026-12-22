# Aynı fikir, iki prompt

Aynı küçük oyun fikri, iki farklı prompt, yan yana iki oyun. **Demo / deneme çalışmasıdır.**

> Gece ormanında küçük bir tilki, fırtına gelmeden ateş böceklerini toplayıp yuvasına ışık taşıyor.

| | Kısa prompt | Dolu prompt |
|---|---|---|
| Uzunluk | 21 kelime | 165 kelime |
| Dosya | [`kisa.html`](kisa.html) | [`dolu.html`](dolu.html) |
| Oynanış | Klavye | Klavye, fare, parmak |
| Ses | Yok | Kodla üretiliyor |
| İnceleme turu | Yok, ilk hâli | Üç tur "aç, bak, düzelt" |

![Kısa promptla yapılan oyun](kisa.jpg)
![Dolu promptla yapılan oyun](dolu.jpg)

## Nasıl açılır?

**Tarayıcıda oyna:** https://perihangozukara.github.io/ayni-fikir-iki-prompt/

Ya da dosyaları indir, `index.html` dosyasını tarayıcıda aç. Kurulum yok, internet bağlantısı gerekir (three.js ve yazı tipleri internetten gelir).

İki promptun tam metni ve hangi cümlenin neyi getirdiği `index.html` sayfasında.

## Sonucu okurken

- İki oyunu da aynı Claude (Opus 5.6) aynı sohbette yaptı. Kör bir deney değil, gösterimdir.
- Oyunlar bilgisayarda ve telefon boyutunda ekranda denendi. Gerçek telefonda denenmedi.
- Süre ölçümleri, oyunu kendi oynayan küçük bir test programından geliyor.

## Kullanılanlar

- [three.js](https://threejs.org) 0.184.0 (MIT)
- Caveat Brush ve Mali yazı tipleri (Google Fonts)
- Resim ve ses dosyası yok; oyunların içindeki her şey kodla üretildi.

---

**English:** The same small game idea built twice with Claude: once from a 21-word prompt, once from a 165-word prompt. Open `index.html` to play both side by side and read the two prompts (in Turkish). This is a demo, not a controlled experiment.
