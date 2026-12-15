# Restoration draft — 2026-12-16T02:03 NPT

Machine fetch only. **Do not copy into `snapshot.json` without a named public source.**

## Suggested human actions
- Northern CTGNet (AS23764) is **visible in RIS**. Keep the northern-transit chip as degraded/unknown until a named NTC source says the Galchhi–Rasuwagadhi fiber is repaired. Do **not** mark fiber `up` from BGP.
- Southern India transits (Airtel/Tata) still appear. National internet is likely still on those paths.
- Fiber, microwave, district site counts, Starlink: **no machine source**. Only update from a named NTC/news quote in `sources.json`.

## RIPEstat (AS23752)
- Prefix: `202.70.64.0/19`
- Upstreams (left): AS23764, AS6453, AS9498
- Customers (right): AS131341, AS136794, AS139022, AS14789, AS45353, AS58456
- Path observations: north 131 · south 230 · other 0
- Latest path confirm: 2026-12-15T20:18:50.150000 UTC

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
- `AS3491 → AS9498 → AS23752` ×3 (south)
- `AS12779 → AS23764 → AS23752` ×3 (north)
- `AS48185 → AS9498 → AS23752` ×3 (south)
- `AS3214 → AS9498 → AS23752` ×3 (south)
- `AS49544 → AS23764 → AS23752` ×3 (north)
- `AS34019 → AS3303 → AS6453 → AS23752` ×3 (south)

## News headlines (publisher RSS; Google News is optional and often blocked from Actions)

### onlinekhabar-en (en)
- [MP Acharya urges government to finalise new Rasuwagadhi border crossing and highway alignment](https://english.onlinekhabar.com/mp-acharya-urges-government-to-finalise-new-rasuwagadhi-border-crossing-and-highway-alignment.html) — Tue, 15 Dec 2026 08:10:23 +0000
- [Beni Bazaar Protection Project moves forward after flood damage](https://english.onlinekhabar.com/beni-bazaar-protection-project-moves-forward-after-flood-damage.html) — Tue, 15 Dec 2026 08:02:03 +0000

### onlinekhabar-ne (ne)
- [रोल्पाबाट हर्क साम्पाङको प्रश्न- भोटेकोशी बाढीपीडितले राहत पाउनुपर्दैन ?](https://www.onlinekhabar.com/2026/12/2077962/hark-sampangs-question-from-rolpa-shouldnt-the-bhotekoshi-flood-victims-receive-relief) — Tue, 15 Dec 2026 14:26:29 +0000

### rising-nepal (en)
No items.

### kathmandu-post (en)
- [Three months after Bhotekoshi floods, families face a winter in makeshift shelters](https://kathmandupost.com/national/2026/12/15/three-months-after-bhotekoshi-floods-families-face-a-winter-in-makeshift-shelters) — 

### ratopati (ne)
- [राहत नपाएको गुनासोपछि प्राधिकरणको एक्सन : बाढीपीडितलाई तत्काल रकम दिन निर्देशन](https://www.ratopati.com/story/611977/neas-action-after-complaints-of-lack-of-relief-instructions-to-immediately-provide-funds-to-flood-victims) — Tue, 15 Dec 2026 14:13:55 +0000

### gnews-en (en)
- [Nepal Telecom suffers over NPR 88 million in infrastructure damage in Bhotekoshi floods | Hindustan Times - Hindustan Times](https://news.google.com/rss/articles/CBMi7wFBVV95cUxPdUVpNkRWTHpDcFk4S1JnS1A1T1ZoVjlRUmQ0a2lLcFkyVS1mcm4wbU5pSzR5b3IyWUd4aDZEUUwtLTJCUTFoaWYtR1V5SVNKeHg2RlpGanh0MnFVdXFWWVp1Y0RqXzNWZ1BzTDZaU1JybnNRcmY1c3hvUzhRUjVkb1Z4cHlmamlTd2NLQzRHc3dvVUtkdlZveHY5TEFoaXFnX3JSdk53TDhmd2toelVXTkhWU0RsdjNOcGxXa2k4bjFfQ21fRW13UXFpN3VWd1k4M3RoNUZFc19WOEg1YUVweDM5RTlzWW92dlZjN2pVMNIB9AFBVV95cUxNN01sQ2FOQmpCTWJKUFozWlZ6Ymcyd21SUE9QWXQyQzg0S2RCWWw3SHpMRTVQdUptRmlkWVpiNlVYdWppU0tDaDZ6V2tONWdJblNWUTVzcTRaMUttRVNkQTE0dFlMWXkxdXdBQ0JsazgtNW10LTZaTEdjaGdmT3FDM1JPRmRIdjA1TUhwWVgtMnV6M3VlZk5vaTBqbFdiSU9DSG9zUTRlNHRtNTk4bjl3MXlPTWhuODd0NVdfVkhUbGxtWWIybkZfTkVPbjlsVlNJdU4yYmtWYmhBTkEway1NLU42UDQ2Vmc0d3FNUFYxMkk2UUEt?oc=5) — Thu, 01 Oct 2026 07:00:00 GMT
- [Nepal Telecom reports NPR 88 million in infrastructure damage following Bhotekoshi floods - Telecompaper](https://news.google.com/rss/articles/CBMizAFBVV95cUxNQm1IaEpqdzRtVnJCTGRuU1hOT3RvQ2tLcG9qX2dkQnloYjc2LUtwQTFKc0NIQlNTZ0xERlVrbnQ1Tm1XNzdYNjUwSlNoOVpIeHlLd0ExbEJBQVlEQVR5UGtFbDh5SnoxTXhQSW0yZjZqU0RublhSTm9mTlhmV1VIS2Q3TkNLWDhqTkVpSVdaZTdMZW53R2p6eWRjdEE2Rm45SGtWbGYta0dpWUwwNDBmNVZubGxkSEQydDVzcC1YWWRWT0l1cklqMVlKeWw?oc=5) — Thu, 01 Oct 2026 07:00:00 GMT
- [Nepal Telecom Restores 1,093 FTTH Lines Damaged by Bhotekoshi Flood - TechPana](https://news.google.com/rss/articles/CBMilgFBVV95cUxQVkkwVDJPV0JZeW5EalhlMHAyVU5zYnM2VkFjX1hFWFZXZmI0WDBsSXVHbVVDbjV4ZlB0dXZ0YkFOTFM3R1QxRzRuekNXdEtDOEhnS05xS3dnVWo2Z2hBSzA1aGg0Mm1zVEh0OUVkTHJUYjZNM1pYMXRaWHBuc0tPdmNjVEpGN09JLUhLckh6SExhUlFzeXc?oc=5) — Thu, 10 Sep 2026 07:00:00 GMT
- [Nepal Telecom’s relief and telecom services in Bhotekoshi flood-hit areas - NepaliTelecom](https://news.google.com/rss/articles/CBMitgFBVV95cUxNRk0xdUU0QUItb2I3UnB3MHBTLXBiaThhOUZuOHlIU0JXVU8tV0xDZmpuT1FGT3M0MVJMOUFuekZkTTRVMk10VzlrTlQ3eGtvcDJvd2lfU2h0MUtKUDFvRVZDeGFDSklFWmVEekxSZkpBUFFKODJteDh6V3JBcUdGYlFFdFZKb25wOUZyNUNzZDAwVHV5UEtRT3U1V2FBTTFRUUVCY244Qm1VMXZIOVF3X3ZSWEZOZw?oc=5) — Mon, 21 Sep 2026 07:00:00 GMT
- [Nepal Telecom employees contribute over Rs 20 million to disaster relief fund - myRepublica](https://news.google.com/rss/articles/CBMizwFBVV95cUxQWFF0elV3ZE5MYUhhRTBLTDBJOWdreHZXTXNZazVjNkxaM2g0Ui1iYWJXUU1vdU5TN1lfQTNscUh1ckx5S3FpUHhOcnlJekhNSHBOZ2JjLVpBMXM0YlBfdWNSWEFnVlU3U2oxNlA5NEhLUWFsUzVTb0g5M3hMODFjZUNkR0c5b2U5WUlpMUlscHZhYUZyLXJKRGtsQnBvMjJaT3ZMUkhIR0tpeUlacVNQblhqSHZNM1h4V1ZvRVNnY1JJS0sybXRCY1ktU3gtVm8?oc=5) — Tue, 08 Sep 2026 07:00:00 GMT
- [Nepal Telecom contributes Rs 100 million to PM Natural Disaster Relief Fund - Nepalnews.com](https://news.google.com/rss/articles/CBMitgFBVV95cUxObnp0bzdfRURUa2toTEFXNENwb3ZWVHBjUlp4UHQySE0yOWM1ZW83Vl82Rm1yMS1IM2lMUVp3em43aHFNWm0tYmo5d2ZXUnVJWEFBN1B6TWF0NnU3amNqSXd6cXV5ZDk0ZGtHMFU0aDRiV1RQZU44MkFMdFFhTHFPbzJqY1pxT1Z6LVZiRzM5WEtxSktEeEd4ZF81d0NXQ1VDSXg4VDZJYnhWMFlzdDJTUGZpbEhvQQ?oc=5) — Wed, 09 Sep 2026 07:00:00 GMT
- [Bhotekoshi floods expose gaps in Nepal’s emergency communications - The Kathmandu Post](https://news.google.com/rss/articles/CBMisAFBVV95cUxQT1h4Y2ppQ2x1Z1lUbmVOMUVJZC1xOTlLWGJQWUdma1dtMU9TYTJfYVB2UmgxcTg4MVYtaTAtRzRBazdSeUZNeDk1M1VZWWEtb3psQldDb2cyUXRKdEp2UVBCMFlxTkFPZ2Rha2ZsVVctaGdJaHBUZlFhaXg3NHR2WGFwWVdGRWZsTlFPb3k2UkVVTm1yRl94U2ZSMTlMU1FVN3pfUlRTN2RMMUdweTM4UQ?oc=5) — Thu, 03 Sep 2026 07:00:00 GMT
- [Nepal Telecom’s damaged fibre network restored in Rasuwagadhi, Betrawati - Khabarhub](https://news.google.com/rss/articles/CBMiWEFVX3lxTE40MUU0OF8za1RtVXRLOUtvSjhfTVBkZExaeGxPcjlsSTY0N2YtZElSd1VwdVJ1cHo2UVFNUkxscjlTa2ZwTjlIMG4tWkxBSjJEY2lfNlZpS3Q?oc=5) — Wed, 09 Sep 2026 07:00:00 GMT
- [Nepal Telecom Services Disrupted by Flood Damage in Rasuwa and Nuwakot - Ratopati](https://news.google.com/rss/articles/CBMiwAFBVV95cUxQaS0zX3pVb25uRXFCTzZ0YTA3NTk3UkNzZHB6UnAyMVdob01hUElsMzVvc2llbzlsOG9OTzM5Z2VFTk42bzlFTzkyWTVhWHVDOW12bUJ2WTdLOGFKUjgwRWRNbm45eDJtMmFQY19aT3V6N2xYcmJFSERWTFZMbW15LTUzdDNGU0toYkNrb2hIVWdwRGhlR2tLZWxtMEs4aEozcVBNTG90MHBnS19Fd0gydjE3aHVfVG5HVXE5Y1FPNXQ?oc=5) — Wed, 26 Aug 2026 06:16:07 GMT
- [Mobile services restored in flood-affected areas - The Rising Nepal](https://news.google.com/rss/articles/CBMiUEFVX3lxTE13ckNCOGRZdmJ4a0NVakxoQVhULUVvelN6S1lBZDd4MWpRSGhscHIxSDZ6RE51dnZpUC1DeThMSWx3X2tWajh4ZGlUWHB1cm5h?oc=5) — Sat, 29 Aug 2026 00:40:00 GMT
- [87 telecom towers disrupted in Rasuwa, Nuwakot and Dhading after flood - OnlineKhabar English News](https://news.google.com/rss/articles/CBMieEFVX3lxTE5tUTIxNEpwTF9VRmctbjdyS1I0SzBCNjZnMmNiNFhlMHo3T3dUUFVVNUhLenhWTUZIcXNfdkd0NEVid2pHRlE5T1FITVdrWURDYVZ5UGhYdmNBWk01VERpSlJFNTktVHRhYUR4cmtsc01RVTJjTnZ3cQ?oc=5) — Thu, 27 Aug 2026 07:00:00 GMT
- [Nepal Telecom restores mobile, internet services across flood-hit areas - Nepalnews.com](https://news.google.com/rss/articles/CBMivwFBVV95cUxNcm1RZjVyN3FucklXaTg0MHRUS29kUmJ5d1VmTGZxaGNuRm93SVZhcmRNNVJwc0t0XzQ0N2dmeGFIT19GUXFsNkdRNllwTmw1enIwOFZ1TjdwZ2VBOVllaUtwZUZjWGFfNDNsME5MMldxdURmOTI4OTJPWFNVc3k3TzdmMUtFLVZMd0s0VWdfMVFXTjJ6dS1tWU5UR2g2amtIbWo2VF9XWm1SdURhb25ZbXR2OE9zd0c1X1pqbnBiQQ?oc=5) — Wed, 02 Sep 2026 07:00:00 GMT

## Open field reports
None open.

## How to apply
1. Confirm a headline against the original article.
2. Add/reuse `src/data/sources.json`.
3. Edit `snapshot.json` / `corridor.json` / `sites.json` with `as_of`.
4. Optional paired bulletin under `src/content/bulletins/{en,ne}/`.
5. `git add src && git commit && git push`.
