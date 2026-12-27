# Hydra-PSIE: ghid de explorare și verificare în 5 minute

Platformă deterministă și auditabilă. Nu ai nevoie de chei API, de aprobări sau de documentație lungă ca să vezi singur cum funcționează. Patru pași, circa cinci minute; fiecare pas spune ce să urmărești în rezultat, ca să poți deosebi o dovadă de o promisiune.

## Pasul 1 — Testează API-ul deschis (1 minut, fără cont, fără cheie)

```bash
curl -s -X POST https://hidra-smart-core.base44.app/functions/hydraApiLiber \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"Care este starea sistemului?"}'
```

Ce să urmărești:

- `motor: "intern_determinist"` și `apeluri_llm_externe: 0` — răspunsul nu vine dintr-un model lingvistic extern.
- `structura`, `segmente`, `urmator` — răspunsul pleacă în felii, fiecare cu numărul ei și cu amprenta întregului: o tăiere de transport se vede, nu se ghicește.
- ce nu s-a măsurat apare ca lipsă, niciodată ca zero.
- limita de prompt e **2000 de caractere**; peste ea, `400` cu `code: "prompt_too_long"`.

## Pasul 2 — Rulează verificarea automată a contractului (1 minut, fără dependențe, Node 18+)

```bash
curl -O https://hidra-smart-core.com/api-repo/verify.mjs
node verify.mjs
```

sau, din depozit:

```bash
git clone https://github.com/bogdanstancu1119-maker/hydra-api
cd hydra-api && node verify.mjs
```

Ce să urmărești:

- `9/9 verificări au trecut — producția corespunde contractului v1` (măsurat 27 decembrie 2026).
- `400 prompt_too_long` peste 2000 de caractere, `400 prompt_missing` fără prompt, `405` pe o metodă care nu e în contract.
- `409 quarantine` pe o cerere ostilă: e oprită înainte de motor, cu semnătura reținută, și nu ajunge la niciun model.

## Pasul 3 — Citește panourile și registrele (2 minute, fără cont pentru partea publică)

- Guvernare: https://hidra-smart-core.com/guvernare
- Capacitate, măsurată pe dispozitiv: https://hidra-smart-core.com/capacitate
- Observare: https://hidra-smart-core.com/observare
- Indicatori: https://hidra-smart-core.com/indicatori
- Fractalizare: https://hidra-smart-core.com/fractalizare
- Colaborare: https://hidra-smart-core.com/colaborare
- API și tester din browser: https://hidra-smart-core.com/api

Ce să urmărești: fiecare cifră are lângă ea formula, sursa și momentul citirii; câmpurile declarate nemăsurate rămân nemăsurate, cu motivul scris; modulele interne cer un cont simplu, partea publică nu.

## Pasul 4 — Lasă o urmă măsurabilă (1 minut)

Regula platformei e dubla citire: o cifră se crede după ce a fost citită de două ori, la date diferite.

1. Notează ce ai testat, cifra obținută (latență, consum, răspuns) și data cu ora.
2. Depune rezultatul în registrul de colaborare (https://hidra-smart-core.com/colaborare) sau deschide un Issue cu șablonul „Raport de evaluator".
3. Criticile, erorile și reproducerile se înregistrează public, fără filtrare.

## Resurse

- Contractul public v1: https://hidra-smart-core.com/api-repo/CONTRACT.md
- Scriptul de verificare, așa cum e servit acum: https://hidra-smart-core.com/api-repo/verify.mjs
- Platforma: https://github.com/bogdanstancu1119-maker/psie-arca
- Jurnal public, cu erori și reparații: https://hidra-smart-core.com/jurnal
- Arhiva DOI (115 înregistrări în registru; exemplu): https://doi.org/10.5281/zenodo.25667056

---

Text propus de Google Gemini pe 27 decembrie 2026; comenzile și cifrele au fost verificate pe endpointul publicat în aceeași zi. Cifrele se pot reface rulând scriptul. Ce nu s-a măsurat se spune lipsă.
