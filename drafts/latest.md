# Restoration draft — 2026-12-14T21:23 NPT

Machine fetch only. **Do not copy into `snapshot.json` without a named public source.**

## Suggested human actions
- Northern CTGNet (AS23764) is **visible in RIS**. Keep the northern-transit chip as degraded/unknown until a named NTC source says the Galchhi–Rasuwagadhi fiber is repaired. Do **not** mark fiber `up` from BGP.
- Southern India transits (Airtel/Tata) still appear. National internet is likely still on those paths.
- Fiber, microwave, district site counts, Starlink: **no machine source**. Only update from a named NTC/news quote in `sources.json`.

## RIPEstat (AS23752)
- Prefix: `202.70.64.0/19`
- Upstreams (left): AS23764, AS4755, AS6453, AS9498
- Customers (right): AS131341, AS136794, AS139022, AS14789, AS45353, AS58456
- Path observations: north 0 · south 346 · other 0
- Latest path confirm: 2026-12-14T15:38:05.920000 UTC

Distinct AS paths (prepending stripped, top 16):

- `AS24482 → AS9498 → AS23752` ×10 (south)
- `AS8218 → AS9498 → AS23752` ×6 (south)
- `AS6461 → AS9498 → AS23752` ×5 (south)
- `AS199524 → AS9498 → AS23752` ×5 (south)
- `AS13030 → AS9498 → AS23752` ×4 (south)
- `AS9002 → AS6453 → AS23752` ×4 (south)
- `AS12779 → AS9498 → AS23752` ×4 (south)
- `AS14840 → AS9498 → AS23752` ×4 (south)
- `AS47147 → AS3320 → AS6453 → AS23752` ×4 (south)
- `AS2914 → AS9498 → AS23752` ×3 (south)
- `AS3491 → AS9498 → AS23752` ×3 (south)
- `AS48185 → AS9498 → AS23752` ×3 (south)
- `AS3214 → AS9498 → AS23752` ×3 (south)
- `AS271253 → AS9498 → AS23752` ×3 (south)
- `AS49544 → AS9498 → AS23752` ×3 (south)
- `AS34019 → AS3303 → AS6453 → AS23752` ×3 (south)

## News headlines (publisher RSS; Google News is optional and often blocked from Actions)

### onlinekhabar-en (en)
No items.

### onlinekhabar-ne (ne)
- [कानुनले नचिन्ने पीआरसी परीक्षा खारेजीको फाइल दुई वर्षदेखि मन्त्रालयमा](https://www.onlinekhabar.com/2026/12/2077165/the-file-for-the-cancellation-of-the-prc-exam-which-is-not-recognized-by-law-has-been-with-the-ministry-for-two-years) — Mon, 14 Dec 2026 13:56:28 +0000
- [त्रिविमा पढ्दै कमाउँदै कार्यक्रम : उपकुलपति कार्यालयले माग्यो इन्टर्नमा ४ जना](https://www.onlinekhabar.com/2026/12/2077099/studying-while-earning-at-tu-vice-chancellors-office-seeks-4-people-in-erinton) — Mon, 14 Dec 2026 10:17:57 +0000

### rising-nepal (en)
- [Minister Badi for integration of resources for post-Bhotekoshi flood recovery](https://risingnepaldaily.com/news/89770) — Mon, 14 Dec 2026 20:19:25 +0545
- [PDNA on Bhotekoshi flash flood: Rs 472.66 billion incurred in loss and damages](https://risingnepaldaily.com/news/89762) — Mon, 14 Dec 2026 17:11:08 +0545

### kathmandu-post (en)
No items.

### ratopati (ne)
- [भोटेकोशी बाढीपछिको पुनःलाभ र पुनःनिर्माणमा स्रोतसाधन एकीकृत गर्न मन्त्री वादीको आग्रह](https://www.ratopati.com/story/611757/minister-badi-urges-to-integrate-resources-for-recovery-and-reconstruction-after-bhotekoshi-flood) — Mon, 14 Dec 2026 13:26:59 +0000

### gnews-en (en)
- [Nepal Telecom reports NPR 88 million in infrastructure damage following Bhotekoshi floods - Telecompaper](https://news.google.com/rss/articles/CBMizAFBVV95cUxNQm1IaEpqdzRtVnJCTGRuU1hOT3RvQ2tLcG9qX2dkQnloYjc2LUtwQTFKc0NIQlNTZ0xERlVrbnQ1Tm1XNzdYNjUwSlNoOVpIeHlLd0ExbEJBQVlEQVR5UGtFbDh5SnoxTXhQSW0yZjZqU0RublhSTm9mTlhmV1VIS2Q3TkNLWDhqTkVpSVdaZTdMZW53R2p6eWRjdEE2Rm45SGtWbGYta0dpWUwwNDBmNVZubGxkSEQydDVzcC1YWWRWT0l1cklqMVlKeWw?oc=5) — Thu, 01 Oct 2026 07:00:00 GMT
- [Nepal Telecom suffers Rs 88.51 million in damages from August 26 flood - myRepublica](https://news.google.com/rss/articles/CBMiwgFBVV95cUxQYVJfOTVQZFp6Z195aW9WZmtZcGdDc3ZwcGh2cUFvVTZwTWIxVTlvRFJsSmJIbzJzdVVfMmhCc0gwazYxby1ocXlyaDhxeXo4UUdXQk1sTFB4RnNnUks1LXdSMFY1S3MtcXU3VDlKcmk3UEVWdDZxeXZwRXdJYWUwdTlHeVFmak9iWThkLVpVVHRtLWsyYVpGd05yeVpiX0Ricm1Bc0NOQmR6ZEJFTVFHR2NHVEg5dUFtak9kMFJTaDUtZw?oc=5) — Wed, 30 Sep 2026 07:00:00 GMT
- [Nepal Telecom Services Disrupted by Flood Damage in Rasuwa and Nuwakot - Ratopati](https://news.google.com/rss/articles/CBMiwAFBVV95cUxQaS0zX3pVb25uRXFCTzZ0YTA3NTk3UkNzZHB6UnAyMVdob01hUElsMzVvc2llbzlsOG9OTzM5Z2VFTk42bzlFTzkyWTVhWHVDOW12bUJ2WTdLOGFKUjgwRWRNbm45eDJtMmFQY19aT3V6N2xYcmJFSERWTFZMbW15LTUzdDNGU0toYkNrb2hIVWdwRGhlR2tLZWxtMEs4aEozcVBNTG90MHBnS19Fd0gydjE3aHVfVG5HVXE5Y1FPNXQ?oc=5) — Wed, 26 Aug 2026 06:16:07 GMT
- [Nepal Telecom restores mobile, internet services across flood-hit areas - Nepalnews.com](https://news.google.com/rss/articles/CBMivwFBVV95cUxNcm1RZjVyN3FucklXaTg0MHRUS29kUmJ5d1VmTGZxaGNuRm93SVZhcmRNNVJwc0t0XzQ0N2dmeGFIT19GUXFsNkdRNllwTmw1enIwOFZ1TjdwZ2VBOVllaUtwZUZjWGFfNDNsME5MMldxdURmOTI4OTJPWFNVc3k3TzdmMUtFLVZMd0s0VWdfMVFXTjJ6dS1tWU5UR2g2amtIbWo2VF9XWm1SdURhb25ZbXR2OE9zd0c1X1pqbnBiQQ?oc=5) — Wed, 02 Sep 2026 07:00:00 GMT
- [Nepal Telecom Offers Free Voice, Data Until Further Notice for Rasuwa Flood-Hit Areas - NepaliTelecom](https://news.google.com/rss/articles/CBMiwAFBVV95cUxNZzdCMnMyX1NRV1VHUjRZNG52T3JzVVE5aUVSQ2FMcVpTaVRRX2xNVmxRV0xodU9iejl1MzUzVjhZTlR3THhEYk5aZ0pmZjVERG10Zk5LTnRwVUhEYk5ENmhnbXlYeHEzWFJwVlFnaWxVeUJyRnZiOGUwblgxb1BVajNCcElMNU1DX3c5QnpjWjlqdzFwVnZYMHdINXZPZnFxTUlGRVVSZXdOYkktMm1kaWJ2X2FuT01sZWduVXlvT2g?oc=5) — Sun, 30 Aug 2026 07:00:00 GMT
- [Mobile services restored in flood-affected areas - The Rising Nepal](https://news.google.com/rss/articles/CBMiUEFVX3lxTE13ckNCOGRZdmJ4a0NVakxoQVhULUVvelN6S1lBZDd4MWpRSGhscHIxSDZ6RE51dnZpUC1DeThMSWx3X2tWajh4ZGlUWHB1cm5h?oc=5) — Sat, 29 Aug 2026 00:40:00 GMT
- [Bhotekoshi floods expose gaps in Nepal’s emergency communications - The Kathmandu Post](https://news.google.com/rss/articles/CBMisAFBVV95cUxQT1h4Y2ppQ2x1Z1lUbmVOMUVJZC1xOTlLWGJQWUdma1dtMU9TYTJfYVB2UmgxcTg4MVYtaTAtRzRBazdSeUZNeDk1M1VZWWEtb3psQldDb2cyUXRKdEp2UVBCMFlxTkFPZ2Rha2ZsVVctaGdJaHBUZlFhaXg3NHR2WGFwWVdGRWZsTlFPb3k2UkVVTm1yRl94U2ZSMTlMU1FVN3pfUlRTN2RMMUdweTM4UQ?oc=5) — Thu, 03 Sep 2026 07:00:00 GMT
- [87 telecom towers disrupted in Rasuwa, Nuwakot and Dhading after flood - OnlineKhabar English News](https://news.google.com/rss/articles/CBMieEFVX3lxTE5tUTIxNEpwTF9VRmctbjdyS1I0SzBCNjZnMmNiNFhlMHo3T3dUUFVVNUhLenhWTUZIcXNfdkd0NEVid2pHRlE5T1FITVdrWURDYVZ5UGhYdmNBWk01VERpSlJFNTktVHRhYUR4cmtsc01RVTJjTnZ3cQ?oc=5) — Thu, 27 Aug 2026 07:00:00 GMT
- [Nepal Telecom contributes Rs 100 million to PM Natural Disaster Relief Fund - Nepalnews.com](https://news.google.com/rss/articles/CBMitgFBVV95cUxObnp0bzdfRURUa2toTEFXNENwb3ZWVHBjUlp4UHQySE0yOWM1ZW83Vl82Rm1yMS1IM2lMUVp3em43aHFNWm0tYmo5d2ZXUnVJWEFBN1B6TWF0NnU3amNqSXd6cXV5ZDk0ZGtHMFU0aDRiV1RQZU44MkFMdFFhTHFPbzJqY1pxT1Z6LVZiRzM5WEtxSktEeEd4ZF81d0NXQ1VDSXg4VDZJYnhWMFlzdDJTUGZpbEhvQQ?oc=5) — Wed, 09 Sep 2026 07:00:00 GMT
- [Nepal Telecom employees contribute over Rs 20 million to disaster relief fund - myRepublica](https://news.google.com/rss/articles/CBMizwFBVV95cUxQWFF0elV3ZE5MYUhhRTBLTDBJOWdreHZXTXNZazVjNkxaM2g0Ui1iYWJXUU1vdU5TN1lfQTNscUh1ckx5S3FpUHhOcnlJekhNSHBOZ2JjLVpBMXM0YlBfdWNSWEFnVlU3U2oxNlA5NEhLUWFsUzVTb0g5M3hMODFjZUNkR0c5b2U5WUlpMUlscHZhYUZyLXJKRGtsQnBvMjJaT3ZMUkhIR0tpeUlacVNQblhqSHZNM1h4V1ZvRVNnY1JJS0sybXRCY1ktU3gtVm8?oc=5) — Tue, 08 Sep 2026 07:00:00 GMT
- [Bhotekoshi floods cause damages worth Rs 45 crore on telecom infra - NepaliTelecom](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQZ3FFS0FUY1pxbjhHVjUzWXVYS0FWVjJhLWtiaXlVYmpMeHZjS0NHSmdFYXB0THVPRWRWVGEzWmJuNDdlVHdPbEJCbU81YW5JVnFZLXNHNnpBNV9WNXE4cHp3SmtQU2k4MkFUTkpRQVJnNENhUGFLUHB0MUVKUkxoMTJFYnppX3lfQkZCcFV1QnJSY3RSMWdZOTBDQl9aa29IeW9hX2h2YTBzbG1EQTN2dmpoUTVrSzhscDBaVTZ2cFpKZjQ?oc=5) — Sun, 06 Sep 2026 07:00:00 GMT
- [NTC provides free telephone, SMS and internet service in flood-hit areas - The Rising Nepal](https://news.google.com/rss/articles/CBMiUEFVX3lxTE56LUplMEYyaVNVNWxIZnR3RVc2a282WGZDcEpQejRhS1o2V0h2S0x5d0FGVVp5REl0Mzd1cmVzNFNCekt2ektsdGktb0xrZ1B3?oc=5) — Wed, 26 Aug 2026 08:13:12 GMT

## Open field reports
None open.

## How to apply
1. Confirm a headline against the original article.
2. Add/reuse `src/data/sources.json`.
3. Edit `snapshot.json` / `corridor.json` / `sites.json` with `as_of`.
4. Optional paired bulletin under `src/content/bulletins/{en,ne}/`.
5. `git add src && git commit && git push`.
