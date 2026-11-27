# Totarium paketleri / Totarium packs

Bu depo, **Totarium** Android uygulamasının ilk kullanımda indirdiği çevrimdışı veri paketlerini barındırır.
Uygulama kodu burada değildir; depo yalnız paket dosyaları ve kaynak atıfları içindir.

This repository hosts the offline data packs that the **Totarium** Android app downloads on first use.
It contains no app code, only the pack files (as release assets) and their source attributions.

## Sözlük paketi / Dictionary pack

| Sürüm / Release | Dosya / File | Boyut / Size | SHA-256 |
|---|---|---|---|
| `sozluk-v1` | `dict_v1.sqlite.gz` (gzip → `dict_v1.sqlite`, 59,9 MB) | 25,8 MB | `6f2173c033d94b7a3298bfe53da82778a92abbfcfa941d805654526576b95149` |

İçerik / Contents: 156 508 İngilizce madde, 108 213 Türkçe madde, 345 320 anlam, 143 933 çeviri çifti
(`manifest.json` sürüm notunda / in the release).

### Kaynaklar ve lisanslar / Sources and licences

Paket aşağıdaki açık veri kaynaklarından türetilmiştir. Türetilmiş veri tabanı **CC BY-SA 4.0** ile dağıtılır.
The pack is derived from the open data sources below; the derived database is distributed under **CC BY-SA 4.0**.

- **Open English WordNet 2025** — CC BY 4.0 — https://github.com/globalwordnet/english-wordnet
- **English Wiktionary, Turkish entries** (via kaikki.org, dump 2026-10-01) — CC BY-SA 4.0 — https://kaikki.org/dictionary/Turkish/
- **Turkish Wiktionary** (via kaikki.org, dump 2026-10-02) — CC BY-SA 4.0 — https://kaikki.org/trwiktionary/

Wiktionary içeriği Wikimedia Vakfı katkıcıları tarafından yazılmıştır ve https://creativecommons.org/licenses/by-sa/4.0/
koşullarıyla paylaşılır. Wiktionary content is written by Wikimedia contributors and shared under
https://creativecommons.org/licenses/by-sa/4.0/ ; kaikki.org (Tatu Ylonen, wiktextract) provides the machine-readable extracts.

## Lisans / Licence

Bu depodaki paket dosyaları: **CC BY-SA 4.0** (bkz. `LICENSE`). / Pack files in this repository: **CC BY-SA 4.0** (see `LICENSE`).
