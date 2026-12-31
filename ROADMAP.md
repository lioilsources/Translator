# ROADMAP — Translator

Tlumočník (pracovní název): telefon na stole pozná mluvčího, přeloží a řekne druhému; Go orchestrátor, Whisper ASR + XTTS-v2 workery, Flutter appka.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: aktivní (po fázi 0, běží na SPARKu a L40S)
- Poslední commit 2026-12-19
- Sdílené balíčky: telemetrie, žádost o hodnocení; chybí Ol1n Pass

## Zbývá

- [ ] Latence: konec promluvy → první klip 1,4–2,7 s proti cíli ~2 s; TTS brzdí `time.sleep(1.0)` v AiStack audio službě (`README.md` „Naměřeno 31. 10. 2026“)
- [ ] Fáze 4 billing a účty (Postgres + sqlc); do té doby server bez databáze (`README.md` „Odchylky od plánu“)
- [ ] Klon hlasu: XTTS-v2 je pod nekomerční licencí CPML, do placeného provozu ho musí nahradit komerčně čistý model přes rozhraní `Engine` (`README.md`, `CLAUDE.md`)
- [ ] Silero VAD místo energetického VAD s adaptivním prahem (`README.md` „Odchylky od plánu“)
- [ ] Rozhodnout název appky (`CLAUDE.md`)
- [ ] Původní plán fází není v repu (lokální, ignorovaný `Prompts/`), kompletní seznam zbývajícího proto neověřen

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
