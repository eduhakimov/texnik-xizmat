# texnik-xizmat — sifat nazorati (QA) jurnali

Topilmalar agentlar tomonidan aniqlanib, qo‘lda tekshirilib tuzatildi. Manba: `darslar/*.html`.

## 2026-11-28 · texnik-xizmat_m1.jsonl
- m05 · med · vidjet · TUZATILDI: In the heat simulator (fan stopped, defaults, 100% load) the shutdown condition Pm<IDLE+5 is never met; the widget shows 'Kuchli throttling' (about 1.9 GHz, 99 C), so the trial result text contradicts
- m06 · low · vidjet · TUZATILDI: Preset uses 38 500 power-on hours, which the widget itself prints as about 4.4 years, not 5.
- m01 · low · til · TUZATILDI: Abbreviation inconsistent with m08 and the Uzbek term (MFQ = ko‘p funksiyali qurilma); MFU is the Russian form.
- m01 · low · til · TUZATILDI: Same abbreviation inconsistency (MFU vs MFQ used in m08).
- m08 · low · til · TUZATILDI: Likely typo: standard Uzbek word is 'taglik' (base/pad), 'tagliq' is not a word.
- m08 · low · til · TUZATILDI: Same typo 'tagliq' -> 'taglik' in the true/false explanation.
- m08 · vidjet · TUZATILDI: diagnostika daraxtida eskirgan tugma bosilsa (boshqa qurilmaga o‘tilgach) «Cannot read properties of undefined (reading 'q')» — tugun topilmasa yo‘l boshidan boshlanadi (brauzer sinovi).

## 2026-11-28 · texnik-xizmat_m2.jsonl
- m11 · low · til · TUZATILDI: "to‘plovchi" is an unnatural calque for a USB storage stick; use flesh-xotira/fleshka
- m11 · low · vidjet · TUZATILDI: The "TPM xatosi" achievement is unlocked also when only Secure Boot or Legacy BIOS caused the Windows 11 failure (TPM was on)
- m12 · low · boshqa · TUZATILDI: The startup simulator in the same lesson lists 12 programs, not 11
- m13 · low · til · TUZATILDI: "toksiz" reads like 'non-toxic' (toksik); the meaning is unpowered/offline storage
- m14 · til · RAD ETILDI: "DHCP pul" (pool) is used 5+ times (e.g. 'DHCP pulidan tashqari', 'DHCP pul, jurnal', 'pulini tekshirish'); in Uzbek 'pul' means money, so the term is confusing — atama («DHCP pul» = pool) kontekstda tushunarli, o‘zgartirilmadi
- m14 · low · vidjet · TUZATILDI: Wrong-gateway scenario: DNS 8.8.8.8 is off-subnet, so nslookup/ping-by-name should not succeed through a wrong gateway; use local router DNS (and change nslookup 'dns.google' server name to 'UnKnown' 
- m15 · low · til · TUZATILDI: Spelling inconsistent with the rest of the course (stansiya)
- m15 · low · til · TUZATILDI: Spelling inconsistent with the rest of the course (stansiya)
- m14 · vidjet · TUZATILDI: noto‘g‘ri shlyuz holatida nslookup server nomi «dns.google» edi, DNS endi 192.168.1.1 — «UnKnown» qilib moslandi.
- m13 · vidjet · TUZATILDI: 3-2-1 rejalashtiruvchida «Shu SSD dagi boshqa papka» mustaqil nusxa sifatida sanalardi — nusxalar sonidan chiqarildi.
- m09 · til · TUZATILDI: «sokket» → «soket» (kurs bo‘yicha yagona imlo).
