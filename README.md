# 🎮 Haxx Hunt

Mini game arena di browser bertema *Monster Hunter*: slime mengejar, pedang menebas, gelombang makin ganas.

## 🌐 Mainkan

https://haxx-hunt.pages.dev

## ✨ Fitur

- Canvas 520×420 responsif, tanpa dependency apa pun.
- Gerak `WASD` / panah, serang `Space` atau klik, ulang `R`.
- Slime biasa dan slime boss (pink) dengan HP lebih tinggi.
- Skor, gelombang, HP, invulnerability frame, overlay game over.

## 🧪 Bukti uji (QA browser)

| Uji | Hasil |
| --- | --- |
| Gerak ke kanan | `x 260 → 412` |
| Serang | skor `0 → 2` (slime terbunuh) |
| HUD | HP `♥♥♥` → `—` saat habis |
| Restart | HP 3, skor 0, state reset |
| Error JavaScript | tidak ada |

> Catatan QA: tab headless yang `hidden` menjeda `requestAnimationFrame`; setelah `Page.bringToFront` game berjalan normal.

## 🧱 Teknologi

HTML + CSS + JavaScript (Canvas 2D), dideploy di **Cloudflare Pages**.

## 🚀 Menjalankan

Buka `index.html` langsung di browser, atau:

```bash
npx wrangler pages deploy . --project-name=haxx-hunt
```

## 📄 Lisensi

MIT
