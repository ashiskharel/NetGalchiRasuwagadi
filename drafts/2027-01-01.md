# Restoration draft — 2027-01-01T14:02 NPT

Machine fetch only. **Do not copy into `snapshot.json` without a named public source.**

## Suggested human actions
- Northern CTGNet (AS23764) is **visible in RIS**. Keep the northern-transit chip as degraded/unknown until a named NTC source says the Galchhi–Rasuwagadhi fiber is repaired. Do **not** mark fiber `up` from BGP.
- Southern India transits (Airtel/Tata) still appear. National internet is likely still on those paths.
- Fiber, microwave, district site counts, Starlink: **no machine source**. Only update from a named NTC/news quote in `sources.json`.

## RIPEstat (AS23752)
- Prefix: `202.70.64.0/19`
- Upstreams (left): AS23764, AS6453, AS9498
- Customers (right): AS131341, AS136794, AS139022, AS142008, AS14789, AS45353, AS58456
- Path observations: north 127 · south 223 · other 0
- Latest path confirm: 2027-01-01T08:17:07.050000 UTC

Distinct AS paths (prepending stripped, top 16):

- `AS23764 → AS23752` ×8 (north)
- `AS8218 → AS23764 → AS23752` ×6 (north)
- `AS24482 → AS9498 → AS23752` ×6 (south)
- `AS6461 → AS9498 → AS23752` ×5 (south)
- `AS24482 → AS23764 → AS23752` ×5 (north)
- `AS9002 → AS6453 → AS23752` ×4 (south)
- `AS14840 → AS9498 → AS23752` ×4 (south)
- `AS199524 → AS9498 → AS23752` ×4 (south)
- `AS47147 → AS3320 → AS6453 → AS23752` ×4 (south)
- `AS2914 → AS23764 → AS23752` ×3 (north)
- `AS12779 → AS23764 → AS23752` ×3 (north)
- `AS48185 → AS9498 → AS23752` ×3 (south)
- `AS3214 → AS9498 → AS23752` ×3 (south)
- `AS49544 → AS23764 → AS23752` ×3 (north)
- `AS34019 → AS3303 → AS6453 → AS23752` ×3 (south)
- `AS48362 → AS9498 → AS23752` ×3 (south)

## News headlines (publisher RSS; Google News is optional and often blocked from Actions)

### onlinekhabar-en (en)
- [US diplomat urges urgency in search for Americans missing in August floods](https://english.onlinekhabar.com/us-diplomat-urges-urgency.html) — Fri, 01 Jan 2027 07:37:38 +0000

### onlinekhabar-ne (ne)
- [स्वास्थ्य विज्ञान प्रतिष्ठानको कुलपति र सभाको अध्यक्ष स्वास्थ्य मन्त्रीलाई बनाऔं : सभापति शेरचन](https://www.onlinekhabar.com/2027/01/2088807/lets-make-the-health-minister-the-chancellor-of-the-academy-of-health-sciences-and-the-speaker-of-the-assembly-chairman-sherchan) — Fri, 01 Jan 2027 07:51:49 +0000
- [रामराजाप्रसाद स्वास्थ्य विज्ञान प्रतिष्ठानको कुलपति स्वास्थ्य मन्त्रीलाई बनाउन मन्त्रालय सहमत](https://www.onlinekhabar.com/2027/01/2088803/ministry-agrees-to-make-health-minister-the-chancellor-of-ramraja-prasad-academy-of-health-sciences) — Fri, 01 Jan 2027 07:45:38 +0000
- [भूकम्पले खुट्टा खोस्यो, बाढीले परिवार र सहारा : १२ वर्षीया सञ्जुमायाको उपचारमा राज्य बेखबर](https://www.onlinekhabar.com/2027/01/2088675/earthquake-took-away-legs-flood-took-away-family-and-support-state-indifferent-to-12-year-old-sanjumayas-treatment) — Fri, 01 Jan 2027 04:37:58 +0000

### rising-nepal (en)
No items.

### kathmandu-post (en)
No items.

### ratopati (ne)
- [बाढी र भूकम्पको पुनर्निर्माण : स्रोत जुटाउन मार्च महिनाभित्रै लगानी सम्मेलन हुने](https://www.ratopati.com/story/615623/flood-and-earthquake-reconstruction-investment-conference-to-be-held-within-march-to-raise-resources) — Fri, 01 Jan 2027 08:04:39 +0000
- [स्वास्थ्य विज्ञान प्रतिष्ठानको कुलपति स्वास्थ्य मन्त्रीलाई बनाउन मन्त्रालय सहमत](https://www.ratopati.com/story/615614/ministry-agrees-to-make-health-minister-the-chancellor-of-health-sciences-academy) — Fri, 01 Jan 2027 07:29:30 +0000
- [स्वास्थ्य विज्ञान प्रतिष्ठानको कुलपति र सभाको अध्यक्ष स्वास्थ्य मन्त्रीलाई बनाऔँ : सभापति शेरचन](https://www.ratopati.com/story/615611/lets-make-the-health-minister-the-chancellor-of-the-academy-of-health-sciences-and-the-speaker-of-the-assembly-chairman-sherchan) — Fri, 01 Jan 2027 07:27:11 +0000

### gnews-en (en)
- [Nepal Telecom suffers over NPR 88 million in infrastructure damage in Bhotekoshi floods - ET Telecom](https://news.google.com/rss/articles/CBMi7AFBVV95cUxNTUNIYUV2RGFPSEVnSWJSQVZZNmxyWHluaDhsSVZRZmY4SllfbWJ2Uy1WVlpKbjhFTXRuVlFYY1RjeldnMmFWc0NfQ0xTQ0k4THlZRjZ2b29iajlKTmNnVTVuN29ta2czWkNqSFpHUzVBN1JsVWtnR1RiWFBTN3RlbVcyaS1MY1EtRDUzNWt2RUxqNmt4RnpSeDlIeFdXYnhBSjEyWFZoSlBTWEt5VmFWMHFEbHA2T1NjU1BGcVlyV3A0QnREelg2aXkybWQ1eWdIOHNESE1neWxaa0xCYTlKZGhNYldNcHowY2NIetIB8gFBVV95cUxOaFZmM01JN1E4Mm8zaUhlUG9XSlNyT1VpQkkzWm9QRVd4cXV0WTJpNE1sd1FpeTNDQV9tUFI2SENGMVliSno1TF9RM0gwYTV6MV94NXhqbGZTRFZRLWpETDVMNkg4QW9FQWxtWWJZZ0hRZHBMZU0yTGJrRlpzUnBMejBIQ2o4QVIzQmV0U3NqN1NpeTFNcW1qeEtBQTlkYmZNN1pMakRHdDVXNUdLQkNkQVltcFk4b1U5LTJVLW55cUZLYUxybnk3cVRnTHZBR2pjTkhmYmRYZDM3cTZLS0d5U2lnOWxXRW9UVjA1RTJEREtsdw?oc=5) — Fri, 02 Oct 2026 07:00:00 GMT
- [Nepal Telecom’s damaged fibre network restored in Rasuwagadhi, Betrawati - radionepalonline.com](https://news.google.com/rss/articles/CBMiZEFVX3lxTE9Na01wQlBFUDlHNVE0SmRYTUEwdldOU3Vmc1MtdXB1eVpqWnN5aGV2YW5maGY4T3V6MFhIYkhTeTdpLWFENkdKMmV4SFh5N3FtOUJNSmQ1bmtZekEyZjlYbmowZlA?oc=5) — Wed, 09 Sep 2026 07:00:00 GMT
- [Nepal Telecom's 2G mobile service reaches Gosaikunda in Rasuwa - TechPana](https://news.google.com/rss/articles/CBMibEFVX3lxTE5taENrYlhpTkRfdWYtcXc3dzYxc1RUa1Vwa2hOeXFkUFNrUUk3TmxOZktaRGJYMzZrTFUwdXFNY0FleDUwSURaQlpOT1lrZlRpRE1jZkpOMWZjU2dCZ0NHQWxiOHNuUDZjWERlbg?oc=5) — Mon, 21 Dec 2026 08:00:00 GMT
- [Nepal Telecom reports NPR 88 million in infrastructure damage following Bhotekoshi floods - Telecompaper](https://news.google.com/rss/articles/CBMizAFBVV95cUxNQm1IaEpqdzRtVnJCTGRuU1hOT3RvQ2tLcG9qX2dkQnloYjc2LUtwQTFKc0NIQlNTZ0xERlVrbnQ1Tm1XNzdYNjUwSlNoOVpIeHlLd0ExbEJBQVlEQVR5UGtFbDh5SnoxTXhQSW0yZjZqU0RublhSTm9mTlhmV1VIS2Q3TkNLWDhqTkVpSVdaZTdMZW53R2p6eWRjdEE2Rm45SGtWbGYta0dpWUwwNDBmNVZubGxkSEQydDVzcC1YWWRWT0l1cklqMVlKeWw?oc=5) — Thu, 01 Oct 2026 07:00:00 GMT
- [Nepal Telecom suffers Rs 88.51 million in damages from August 26 flood - myRepublica](https://news.google.com/rss/articles/CBMiwgFBVV95cUxQYVJfOTVQZFp6Z195aW9WZmtZcGdDc3ZwcGh2cUFvVTZwTWIxVTlvRFJsSmJIbzJzdVVfMmhCc0gwazYxby1ocXlyaDhxeXo4UUdXQk1sTFB4RnNnUks1LXdSMFY1S3MtcXU3VDlKcmk3UEVWdDZxeXZwRXdJYWUwdTlHeVFmak9iWThkLVpVVHRtLWsyYVpGd05yeVpiX0Ricm1Bc0NOQmR6ZEJFTVFHR2NHVEg5dUFtak9kMFJTaDUtZw?oc=5) — Wed, 30 Sep 2026 07:00:00 GMT
- [Bhotekoshi floods expose gaps in Nepal’s emergency communications - The Kathmandu Post](https://news.google.com/rss/articles/CBMisAFBVV95cUxQT1h4Y2ppQ2x1Z1lUbmVOMUVJZC1xOTlLWGJQWUdma1dtMU9TYTJfYVB2UmgxcTg4MVYtaTAtRzRBazdSeUZNeDk1M1VZWWEtb3psQldDb2cyUXRKdEp2UVBCMFlxTkFPZ2Rha2ZsVVctaGdJaHBUZlFhaXg3NHR2WGFwWVdGRWZsTlFPb3k2UkVVTm1yRl94U2ZSMTlMU1FVN3pfUlRTN2RMMUdweTM4UQ?oc=5) — Thu, 03 Sep 2026 07:00:00 GMT
- [Nepal Telecom Services Disrupted by Flood Damage in Rasuwa and Nuwakot - Ratopati](https://news.google.com/rss/articles/CBMiwAFBVV95cUxQaS0zX3pVb25uRXFCTzZ0YTA3NTk3UkNzZHB6UnAyMVdob01hUElsMzVvc2llbzlsOG9OTzM5Z2VFTk42bzlFTzkyWTVhWHVDOW12bUJ2WTdLOGFKUjgwRWRNbm45eDJtMmFQY19aT3V6N2xYcmJFSERWTFZMbW15LTUzdDNGU0toYkNrb2hIVWdwRGhlR2tLZWxtMEs4aEozcVBNTG90MHBnS19Fd0gydjE3aHVfVG5HVXE5Y1FPNXQ?oc=5) — Wed, 26 Aug 2026 06:16:07 GMT
- [Nepal Telecom’s relief and telecom services in Bhotekoshi flood-hit areas - NepaliTelecom](https://news.google.com/rss/articles/CBMitgFBVV95cUxNRk0xdUU0QUItb2I3UnB3MHBTLXBiaThhOUZuOHlIU0JXVU8tV0xDZmpuT1FGT3M0MVJMOUFuekZkTTRVMk10VzlrTlQ3eGtvcDJvd2lfU2h0MUtKUDFvRVZDeGFDSklFWmVEekxSZkpBUFFKODJteDh6V3JBcUdGYlFFdFZKb25wOUZyNUNzZDAwVHV5UEtRT3U1V2FBTTFRUUVCY244Qm1VMXZIOVF3X3ZSWEZOZw?oc=5) — Mon, 21 Sep 2026 07:00:00 GMT
- [Nepal Telecom restores services at 80 of 120 flood-affected sites - Nepalnews.com](https://news.google.com/rss/articles/CBMiuAFBVV95cUxQbVBaY1lnQUFYcThETFBudVh1Q3piVjBnQm84c2FiSzd6UGoxYWx3M0lob2ZmN2N3ZVFyaFF0SzBuQWM4R2ZqYTY1dUZjTWQtb241U1Rld29mdEM3YTdzZGJOMGJCN29UYWpETUh4Wk1BVG1DNTJ4cmw3MzloaVlPRnJYeU1OalI5Y0hDM1pXQndibVFjd2RNUU9fMGxKTnNpcW9iSWVvbjltRWlIRS1BTWgzYTVWNVZT?oc=5) — Fri, 28 Aug 2026 07:00:00 GMT
- [Mobile services restored in flood-affected areas - The Rising Nepal](https://news.google.com/rss/articles/CBMiUEFVX3lxTE13ckNCOGRZdmJ4a0NVakxoQVhULUVvelN6S1lBZDd4MWpRSGhscHIxSDZ6RE51dnZpUC1DeThMSWx3X2tWajh4ZGlUWHB1cm5h?oc=5) — Sat, 29 Aug 2026 00:40:00 GMT
- [Nepal Telecom tower in Timure, Rasuwa now powered by solar energy, 12 kW solar system installed - TechPana](https://news.google.com/rss/articles/CBMijAFBVV95cUxPUldkSTl0Sm56S0o0elBPeUZsRmZra1NWM1JWSnlNZ1NIemlLLVdVazlYbTBtZzFMeWVmazYzSktyZlFpVnVQUHdFblFha1hiZHU2d2FmWVM1VU9ocnhhOUdDeHVSOERWRmVOanFKWnRQRWlWeVgzZ19ET0YybUx1UWJqV29OYklsTTd0WQ?oc=5) — Sat, 19 Dec 2026 08:00:00 GMT
- [Nepal Telecom restores mobile, internet services across flood-hit areas - Nepalnews.com](https://news.google.com/rss/articles/CBMivwFBVV95cUxNcm1RZjVyN3FucklXaTg0MHRUS29kUmJ5d1VmTGZxaGNuRm93SVZhcmRNNVJwc0t0XzQ0N2dmeGFIT19GUXFsNkdRNllwTmw1enIwOFZ1TjdwZ2VBOVllaUtwZUZjWGFfNDNsME5MMldxdURmOTI4OTJPWFNVc3k3TzdmMUtFLVZMd0s0VWdfMVFXTjJ6dS1tWU5UR2g2amtIbWo2VF9XWm1SdURhb25ZbXR2OE9zd0c1X1pqbnBiQQ?oc=5) — Wed, 02 Sep 2026 07:00:00 GMT

## Open field reports
None open.

## How to apply
1. Confirm a headline against the original article.
2. Add/reuse `src/data/sources.json`.
3. Edit `snapshot.json` / `corridor.json` / `sites.json` with `as_of`.
4. Optional paired bulletin under `src/content/bulletins/{en,ne}/`.
5. `git add src && git commit && git push`.
