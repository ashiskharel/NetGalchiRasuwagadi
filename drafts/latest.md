# Restoration draft — 2026-12-25T13:24 NPT

Machine fetch only. **Do not copy into `snapshot.json` without a named public source.**

## Suggested human actions
- Northern CTGNet (AS23764) is **visible in RIS**. Keep the northern-transit chip as degraded/unknown until a named NTC source says the Galchhi–Rasuwagadhi fiber is repaired. Do **not** mark fiber `up` from BGP.
- Southern India transits (Airtel/Tata) still appear. National internet is likely still on those paths.
- Fiber, microwave, district site counts, Starlink: **no machine source**. Only update from a named NTC/news quote in `sources.json`.

## RIPEstat (AS23752)
- Prefix: `202.70.64.0/19`
- Upstreams (left): AS23764, AS6453, AS9498
- Customers (right): AS131341, AS136794, AS139022, AS14789, AS45353, AS58456
- Path observations: north 139 · south 224 · other 0
- Latest path confirm: 2026-12-25T07:40:04.920000 UTC

Distinct AS paths (prepending stripped, top 16):

- `AS23764 → AS23752` ×9 (north)
- `AS8218 → AS23764 → AS23752` ×6 (north)
- `AS24482 → AS9498 → AS23752` ×6 (south)
- `AS6461 → AS9498 → AS23752` ×5 (south)
- `AS24482 → AS23764 → AS23752` ×5 (north)
- `AS9002 → AS6453 → AS23752` ×4 (south)
- `AS14840 → AS9498 → AS23752` ×4 (south)
- `AS199524 → AS9498 → AS23752` ×4 (south)
- `AS47147 → AS3320 → AS6453 → AS23752` ×4 (south)
- `AS2914 → AS23764 → AS23752` ×3 (north)
- `AS3491 → AS9498 → AS23752` ×3 (south)
- `AS12779 → AS23764 → AS23752` ×3 (north)
- `AS48185 → AS9498 → AS23752` ×3 (south)
- `AS3214 → AS9498 → AS23752` ×3 (south)
- `AS49544 → AS23764 → AS23752` ×3 (north)
- `AS34019 → AS3303 → AS6453 → AS23752` ×3 (south)

## News headlines (publisher RSS; Google News is optional and often blocked from Actions)

### onlinekhabar-en (en)
No items.

### onlinekhabar-ne (ne)
- [बाढीपछिको पुनर्निर्माण र पुनर्स्थापनाका लागि साढे दुई खर्ब रुपैयाँको स्रोत सुनिश्चित](https://www.onlinekhabar.com/2026/12/2084291/resources-of-rs-2-5-trillion-secured-for-post-flood-reconstruction-and-rehabilitation) — Fri, 25 Dec 2026 06:45:19 +0000
- [कंगोमा बाढीले ११५ जनाको मृत्यु, १२ जना बेपत्ता](https://www.onlinekhabar.com/2026/12/2084203/floods-in-congo-leave-115-dead-12-missing) — Fri, 25 Dec 2026 02:36:53 +0000

### rising-nepal (en)
- [13 bodies of Bhotekoshi flood  victims handed over](https://risingnepaldaily.com/news/90200) — Fri, 25 Dec 2026 10:56:39 +0545
- [Farmland Recovery After Bhotekoshi Flood](https://risingnepaldaily.com/news/90207) — Fri, 25 Dec 2026 10:06:44 +0545

### kathmandu-post (en)
- [Families claim remains of Bhotekoshi flood victims after DNA identification](https://kathmandupost.com/national/2026/12/25/families-claim-remains-of-bhotekoshi-flood-victims-after-dna-identification) — 
- [Gokarneshwar Municipality to build hostel for children orphaned by floods](https://kathmandupost.com/national/2026/12/25/gokarneshwar-municipality-to-build-hostel-for-children-orphaned-by-floods) — 
- [Flood-hit pipeline leaves thousands in Bidur without regular water supply](https://kathmandupost.com/province-no-3/2026/12/24/flood-hit-pipeline-leaves-thousands-in-bidur-without-regular-water-supply) — 
- [China ‘committed’ to Kerung-Kathmandu railway despite Bhotekoshi floods](https://kathmandupost.com/national/2026/12/24/china-committed-to-kerung-kathmandu-railway-despite-bhotekoshi-floods) — 

### ratopati (ne)
- [भोटेकोशी बाढीका बेपत्ताका परिवारलाई लुम्बिनी सरकारको २ करोड २३ लाख राहत](https://www.ratopati.com/story/614102/lumbini-government-provides-rs-223-million-relief-to-families-of-those-missing-in-bhotekoshi-floods) — Fri, 25 Dec 2026 05:52:19 +0000
- [भोटेकोशी बाढीमा बेपत्ता झापाका ११ जना मृत घोषित](https://www.ratopati.com/story/614096/11-people-from-jhapa-missing-in-bhotekoshi-flood-declared-dead) — Fri, 25 Dec 2026 05:29:33 +0000

### gnews-en (en)
- [NTC launches 2G service in Chandanbari, Rasuwa for pilgrims heading to Gosaikunda - TechPana](https://news.google.com/rss/articles/CBMiekFVX3lxTE02dmxzZTVuWVhxcFREMndGU0t2OXc5NmhoMm5BWDhTR1BwWHVLWGFPZEdWY2RtVWFER0dNTlBZVThQX1ZBR0tGeEh5YWNOLUNaYTlUTUVjTnpVQ3Y2SGpWaWJwTDhfYjA3N1pGS29kdHVwaHNGUjRYMDdR?oc=5) — Sun, 20 Dec 2026 12:54:42 GMT
- [Nepal Telecom suffers over NPR 88 million in infrastructure damage in Bhotekoshi floods - ET Telecom](https://news.google.com/rss/articles/CBMi7AFBVV95cUxNTUNIYUV2RGFPSEVnSWJSQVZZNmxyWHluaDhsSVZRZmY4SllfbWJ2Uy1WVlpKbjhFTXRuVlFYY1RjeldnMmFWc0NfQ0xTQ0k4THlZRjZ2b29iajlKTmNnVTVuN29ta2czWkNqSFpHUzVBN1JsVWtnR1RiWFBTN3RlbVcyaS1MY1EtRDUzNWt2RUxqNmt4RnpSeDlIeFdXYnhBSjEyWFZoSlBTWEt5VmFWMHFEbHA2T1NjU1BGcVlyV3A0QnREelg2aXkybWQ1eWdIOHNESE1neWxaa0xCYTlKZGhNYldNcHowY2NIetIB8gFBVV95cUxOaFZmM01JN1E4Mm8zaUhlUG9XSlNyT1VpQkkzWm9QRVd4cXV0WTJpNE1sd1FpeTNDQV9tUFI2SENGMVliSno1TF9RM0gwYTV6MV94NXhqbGZTRFZRLWpETDVMNkg4QW9FQWxtWWJZZ0hRZHBMZU0yTGJrRlpzUnBMejBIQ2o4QVIzQmV0U3NqN1NpeTFNcW1qeEtBQTlkYmZNN1pMakRHdDVXNUdLQkNkQVltcFk4b1U5LTJVLW55cUZLYUxybnk3cVRnTHZBR2pjTkhmYmRYZDM3cTZLS0d5U2lnOWxXRW9UVjA1RTJEREtsdw?oc=5) — Fri, 02 Oct 2026 07:00:00 GMT
- [Nepal Telecom tower in Timure, Rasuwa now powered by solar energy, 12 kW solar system installed - TechPana](https://news.google.com/rss/articles/CBMijAFBVV95cUxPUldkSTl0Sm56S0o0elBPeUZsRmZra1NWM1JWSnlNZ1NIemlLLVdVazlYbTBtZzFMeWVmazYzSktyZlFpVnVQUHdFblFha1hiZHU2d2FmWVM1VU9ocnhhOUdDeHVSOERWRmVOanFKWnRQRWlWeVgzZ19ET0YybUx1UWJqV29OYklsTTd0WQ?oc=5) — Fri, 18 Dec 2026 20:14:44 GMT
- [Nepal Telecom reports NPR 88 million in infrastructure damage following Bhotekoshi floods - Telecompaper](https://news.google.com/rss/articles/CBMizAFBVV95cUxNQm1IaEpqdzRtVnJCTGRuU1hOT3RvQ2tLcG9qX2dkQnloYjc2LUtwQTFKc0NIQlNTZ0xERlVrbnQ1Tm1XNzdYNjUwSlNoOVpIeHlLd0ExbEJBQVlEQVR5UGtFbDh5SnoxTXhQSW0yZjZqU0RublhSTm9mTlhmV1VIS2Q3TkNLWDhqTkVpSVdaZTdMZW53R2p6eWRjdEE2Rm45SGtWbGYta0dpWUwwNDBmNVZubGxkSEQydDVzcC1YWWRWT0l1cklqMVlKeWw?oc=5) — Thu, 01 Oct 2026 07:00:00 GMT
- [Nepal Telecom suffers Rs 88.51 million in damages from August 26 flood - myRepublica](https://news.google.com/rss/articles/CBMiwgFBVV95cUxQYVJfOTVQZFp6Z195aW9WZmtZcGdDc3ZwcGh2cUFvVTZwTWIxVTlvRFJsSmJIbzJzdVVfMmhCc0gwazYxby1ocXlyaDhxeXo4UUdXQk1sTFB4RnNnUks1LXdSMFY1S3MtcXU3VDlKcmk3UEVWdDZxeXZwRXdJYWUwdTlHeVFmak9iWThkLVpVVHRtLWsyYVpGd05yeVpiX0Ricm1Bc0NOQmR6ZEJFTVFHR2NHVEg5dUFtak9kMFJTaDUtZw?oc=5) — Wed, 30 Sep 2026 07:00:00 GMT
- [Bhotekoshi floods expose gaps in Nepal’s emergency communications - The Kathmandu Post](https://news.google.com/rss/articles/CBMisAFBVV95cUxQT1h4Y2ppQ2x1Z1lUbmVOMUVJZC1xOTlLWGJQWUdma1dtMU9TYTJfYVB2UmgxcTg4MVYtaTAtRzRBazdSeUZNeDk1M1VZWWEtb3psQldDb2cyUXRKdEp2UVBCMFlxTkFPZ2Rha2ZsVVctaGdJaHBUZlFhaXg3NHR2WGFwWVdGRWZsTlFPb3k2UkVVTm1yRl94U2ZSMTlMU1FVN3pfUlRTN2RMMUdweTM4UQ?oc=5) — Thu, 03 Sep 2026 07:00:00 GMT
- [Nepal Telecom’s relief and telecom services in Bhotekoshi flood-hit areas - NepaliTelecom](https://news.google.com/rss/articles/CBMitgFBVV95cUxNRk0xdUU0QUItb2I3UnB3MHBTLXBiaThhOUZuOHlIU0JXVU8tV0xDZmpuT1FGT3M0MVJMOUFuekZkTTRVMk10VzlrTlQ3eGtvcDJvd2lfU2h0MUtKUDFvRVZDeGFDSklFWmVEekxSZkpBUFFKODJteDh6V3JBcUdGYlFFdFZKb25wOUZyNUNzZDAwVHV5UEtRT3U1V2FBTTFRUUVCY244Qm1VMXZIOVF3X3ZSWEZOZw?oc=5) — Mon, 21 Sep 2026 07:00:00 GMT
- [Nepal Telecom restores services at 80 of 120 flood-affected sites - Nepalnews.com](https://news.google.com/rss/articles/CBMiuAFBVV95cUxQbVBaY1lnQUFYcThETFBudVh1Q3piVjBnQm84c2FiSzd6UGoxYWx3M0lob2ZmN2N3ZVFyaFF0SzBuQWM4R2ZqYTY1dUZjTWQtb241U1Rld29mdEM3YTdzZGJOMGJCN29UYWpETUh4Wk1BVG1DNTJ4cmw3MzloaVlPRnJYeU1OalI5Y0hDM1pXQndibVFjd2RNUU9fMGxKTnNpcW9iSWVvbjltRWlIRS1BTWgzYTVWNVZT?oc=5) — Fri, 28 Aug 2026 07:00:00 GMT
- [Mobile services restored in flood-affected areas - The Rising Nepal](https://news.google.com/rss/articles/CBMiUEFVX3lxTE13ckNCOGRZdmJ4a0NVakxoQVhULUVvelN6S1lBZDd4MWpRSGhscHIxSDZ6RE51dnZpUC1DeThMSWx3X2tWajh4ZGlUWHB1cm5h?oc=5) — Sat, 29 Aug 2026 00:40:00 GMT
- [Nepal Telecom Services Disrupted by Flood Damage in Rasuwa and Nuwakot - Ratopati](https://news.google.com/rss/articles/CBMiwAFBVV95cUxQaS0zX3pVb25uRXFCTzZ0YTA3NTk3UkNzZHB6UnAyMVdob01hUElsMzVvc2llbzlsOG9OTzM5Z2VFTk42bzlFTzkyWTVhWHVDOW12bUJ2WTdLOGFKUjgwRWRNbm45eDJtMmFQY19aT3V6N2xYcmJFSERWTFZMbW15LTUzdDNGU0toYkNrb2hIVWdwRGhlR2tLZWxtMEs4aEozcVBNTG90MHBnS19Fd0gydjE3aHVfVG5HVXE5Y1FPNXQ?oc=5) — Wed, 26 Aug 2026 06:16:07 GMT
- [87 telecom towers disrupted in Rasuwa, Nuwakot and Dhading after flood - OnlineKhabar English News](https://news.google.com/rss/articles/CBMieEFVX3lxTE5tUTIxNEpwTF9VRmctbjdyS1I0SzBCNjZnMmNiNFhlMHo3T3dUUFVVNUhLenhWTUZIcXNfdkd0NEVid2pHRlE5T1FITVdrWURDYVZ5UGhYdmNBWk01VERpSlJFNTktVHRhYUR4cmtsc01RVTJjTnZ3cQ?oc=5) — Thu, 27 Aug 2026 07:00:00 GMT
- [Nepal Telecom restores two-thirds of FTTH lines affected by Bhotekoshi flood - TechPana](https://news.google.com/rss/articles/CBMikgFBVV95cUxNVGVqOHlXZURYODYzTU4tQmViODNpUm1GOVA5MV90S2diLUd2SDVTUVpHRi1QZjE1QU0tUk05Zno2TnNHZzJ3aTlmV3U0NnhkeGk3UHFpUmREUzVQWC0zNkF3OWQ5Vl9mV1F1eUJkbVVINnoyNGVNT2QzNnlRcHhFcXNOeWhzQ2hSa3dyX3RNdWRFUQ?oc=5) — Fri, 18 Dec 2026 22:47:12 GMT

## Open field reports
None open.

## How to apply
1. Confirm a headline against the original article.
2. Add/reuse `src/data/sources.json`.
3. Edit `snapshot.json` / `corridor.json` / `sites.json` with `as_of`.
4. Optional paired bulletin under `src/content/bulletins/{en,ne}/`.
5. `git add src && git commit && git push`.
