# Restoration draft — 2026-12-24T13:10 NPT

Machine fetch only. **Do not copy into `snapshot.json` without a named public source.**

## Suggested human actions
- Northern CTGNet (AS23764) is **visible in RIS**. Keep the northern-transit chip as degraded/unknown until a named NTC source says the Galchhi–Rasuwagadhi fiber is repaired. Do **not** mark fiber `up` from BGP.
- Southern India transits (Airtel/Tata) still appear. National internet is likely still on those paths.
- Fiber, microwave, district site counts, Starlink: **no machine source**. Only update from a named NTC/news quote in `sources.json`.

## RIPEstat (AS23752)
- Prefix: `202.70.64.0/19`
- Upstreams (left): AS23764, AS6453, AS9498
- Customers (right): AS131341, AS136794, AS139022, AS14789, AS45353, AS58456
- Path observations: north 129 · south 233 · other 0
- Latest path confirm: 2026-12-24T07:25:59.480000 UTC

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
No items.

### onlinekhabar-ne (ne)
- [रास्वपाको विदेशस्थित संगठनको केन्द्रलाई पत्र : एनआरएनए आईसीसीको दर्ता खारेज गराउनू](https://www.onlinekhabar.com/2026/12/2083648/letter-to-the-center-of-the-rsvps-overseas-organization-get-the-registration-of-nrna-icc-cancelled) — Thu, 24 Dec 2026 07:04:37 +0000
- [भोटेकोशी–त्रिशूली बाढी : पुनर्निर्माणमा पुरानै गल्ती नदोहोर्‍याउन सांसद राईको आग्रह](https://www.onlinekhabar.com/2026/12/2083644/bhotekoshi-trishuli-floods-mp-rai-urges-not-to-repeat-old-mistakes-in-reconstruction) — Thu, 24 Dec 2026 06:55:32 +0000
- [स्याफ्रुबेंसी–रसुवागढी सडकको ट्र्याक ७ दिनभित्र खोल्ने विभागको तयारी](https://www.onlinekhabar.com/2026/12/2083574/department-prepares-to-open-syafrubensi-rasuwagadhi-road-track-within-7-days) — Thu, 24 Dec 2026 05:39:04 +0000
- [भोटेकोशी बाढी : राहत तथा पुनर्निर्माणका लागि २ खर्ब ४० अर्बको योजना अर्थ मन्त्रालयमा](https://www.onlinekhabar.com/2026/12/2083542/bhotekoshi-flood-ministry-of-finance-plans-rs-240-billion-for-relief-and-reconstruction) — Thu, 24 Dec 2026 04:28:20 +0000
- [भोटेकोशीमा बगेका २४ शवको पहिचान, बुझ्न आउन चितवन प्रशासनको आग्रह](https://www.onlinekhabar.com/2026/12/2083496/chitwan-administration-urges-people-to-identify-24-bodies-washed-away-in-bhotekoshi) — Thu, 24 Dec 2026 02:59:18 +0000

### rising-nepal (en)
- [Bhotekoshi mudslide: Officials to handover 13 dead bodies recovered in Chitwan](https://risingnepaldaily.com/news/90158) — Thu, 24 Dec 2026 11:03:31 +0545

### kathmandu-post (en)
- [Flood-hit pipeline leaves thousands in Bidur without regular water supply](https://kathmandupost.com/province-no-3/2026/12/24/flood-hit-pipeline-leaves-thousands-in-bidur-without-regular-water-supply) — 
- [China ‘committed’ to Kerung-Kathmandu railway despite Bhotekoshi floods](https://kathmandupost.com/national/2026/12/24/china-committed-to-kerung-kathmandu-railway-despite-bhotekoshi-floods) — 
- [Opposition motion censures government over flood rehabilitation failures](https://kathmandupost.com/national/2026/12/23/opposition-motion-censures-government-over-flood-rehabilitation-failures) — 
- [Opposition takes government to task over flood recovery](https://kathmandupost.com/national/2026/12/23/opposition-takes-government-to-task-over-flood-recovery) — 
- [India coal mine recovery stalls as flooded tunnels pose fresh challenge](https://kathmandupost.com/world/2026/12/23/india-coal-mine-recovery-stalls-as-flooded-tunnels-pose-fresh-challenge) — 

### ratopati (ne)
- [बाढी प्रभावित क्षेत्रमा वैज्ञानिक र व्यावहारिक पुनर्निर्माण गर्न सांसद राईको आग्रह](https://www.ratopati.com/story/613915/mp-rai-urges-scientific-and-practical-reconstruction-in-flood-affected-areas) — Thu, 24 Dec 2026 07:17:52 +0000
- [रसुवा, नुवाकोट र धादिङमा ३ हजार २७९ रोपनी सुरक्षित जग्गा पहिचान](https://www.ratopati.com/story/613913/3279-ropanis-of-protected-land-identified-in-rasuwa-nuwakot-and-dhading) — Thu, 24 Dec 2026 07:11:50 +0000
- [भोटेकोशी विपद् प्रभावितको दीर्घकालीन पुनर्स्थापनामा आर्थिक गतिविधि र रोजगारी जोड्न अर्थसचिवको जोड](https://www.ratopati.com/story/613911/finance-secretary-stresses-linking-economic-activity-and-employment-to-long-term-rehabilitation-of-bhotekoshi-disaster-victims) — Thu, 24 Dec 2026 07:02:53 +0000
- [भोटेकोशी–त्रिशूली बाढी प्रभावितलाई २८ करोड ५३ लाख राहत निकासा : गृह मन्त्रालय](https://www.ratopati.com/story/613909/relief-released-for-bhotekoshi-trishuli-flood-victims-ministry-of-home-affairs) — Thu, 24 Dec 2026 06:58:57 +0000
- [टिमुरे–गल्छी करिडोरलाई आर्थिक, कृषि र पर्यटन केन्द्रका रूपमा विकास गरिने](https://www.ratopati.com/story/613908/timure-galchhi-corridor-to-be-developed-as-an-economic-agricultural-and-tourism-hub) — Thu, 24 Dec 2026 06:58:27 +0000
- [बाढी प्रभावित क्षेत्रको पुनर्निर्माण : २ खर्ब ४० अर्बका ६५८ परियोजना स्वीकृतिका लागि अर्थ मन्त्रालयमा](https://www.ratopati.com/story/613906/reconstruction-of-flood-affected-areas-658-projects-worth-rs-240-billion-submitted-to-the-ministry-of-finance-for-approval) — Thu, 24 Dec 2026 06:49:16 +0000
- [स्याफ्रुबेसी–रसुवागढी सडकखण्डको बाँकी ट्रयाक सात दिनभित्र खोल्ने तयारी](https://www.ratopati.com/story/613904/preparations-to-open-remaining-tracks-of-syafrubesi-rasuwagadhi-road-section-within-seven-days) — Thu, 24 Dec 2026 06:44:57 +0000

### gnews-en (en)
- [Nepal Telecom tower in Timure, Rasuwa now powered by solar energy, 12 kW solar system installed - TechPana](https://news.google.com/rss/articles/CBMijAFBVV95cUxPUldkSTl0Sm56S0o0elBPeUZsRmZra1NWM1JWSnlNZ1NIemlLLVdVazlYbTBtZzFMeWVmazYzSktyZlFpVnVQUHdFblFha1hiZHU2d2FmWVM1VU9ocnhhOUdDeHVSOERWRmVOanFKWnRQRWlWeVgzZ19ET0YybUx1UWJqV29OYklsTTd0WQ?oc=5) — Fri, 18 Dec 2026 20:14:44 GMT
- [Nepal Telecom restores two-thirds of FTTH lines affected by Bhotekoshi flood - TechPana](https://news.google.com/rss/articles/CBMikgFBVV95cUxNVGVqOHlXZURYODYzTU4tQmViODNpUm1GOVA5MV90S2diLUd2SDVTUVpHRi1QZjE1QU0tUk05Zno2TnNHZzJ3aTlmV3U0NnhkeGk3UHFpUmREUzVQWC0zNkF3OWQ5Vl9mV1F1eUJkbVVINnoyNGVNT2QzNnlRcHhFcXNOeWhzQ2hSa3dyX3RNdWRFUQ?oc=5) — Fri, 18 Dec 2026 22:47:12 GMT
- [Nepal Telecom suffers over NPR 88 million in infrastructure damage in Bhotekoshi floods - ET Telecom](https://news.google.com/rss/articles/CBMi7AFBVV95cUxNTUNIYUV2RGFPSEVnSWJSQVZZNmxyWHluaDhsSVZRZmY4SllfbWJ2Uy1WVlpKbjhFTXRuVlFYY1RjeldnMmFWc0NfQ0xTQ0k4THlZRjZ2b29iajlKTmNnVTVuN29ta2czWkNqSFpHUzVBN1JsVWtnR1RiWFBTN3RlbVcyaS1MY1EtRDUzNWt2RUxqNmt4RnpSeDlIeFdXYnhBSjEyWFZoSlBTWEt5VmFWMHFEbHA2T1NjU1BGcVlyV3A0QnREelg2aXkybWQ1eWdIOHNESE1neWxaa0xCYTlKZGhNYldNcHowY2NIetIB8gFBVV95cUxOaFZmM01JN1E4Mm8zaUhlUG9XSlNyT1VpQkkzWm9QRVd4cXV0WTJpNE1sd1FpeTNDQV9tUFI2SENGMVliSno1TF9RM0gwYTV6MV94NXhqbGZTRFZRLWpETDVMNkg4QW9FQWxtWWJZZ0hRZHBMZU0yTGJrRlpzUnBMejBIQ2o4QVIzQmV0U3NqN1NpeTFNcW1qeEtBQTlkYmZNN1pMakRHdDVXNUdLQkNkQVltcFk4b1U5LTJVLW55cUZLYUxybnk3cVRnTHZBR2pjTkhmYmRYZDM3cTZLS0d5U2lnOWxXRW9UVjA1RTJEREtsdw?oc=5) — Fri, 02 Oct 2026 07:00:00 GMT
- [Nepal Telecom reports NPR 88 million in infrastructure damage following Bhotekoshi floods - Telecompaper](https://news.google.com/rss/articles/CBMizAFBVV95cUxNQm1IaEpqdzRtVnJCTGRuU1hOT3RvQ2tLcG9qX2dkQnloYjc2LUtwQTFKc0NIQlNTZ0xERlVrbnQ1Tm1XNzdYNjUwSlNoOVpIeHlLd0ExbEJBQVlEQVR5UGtFbDh5SnoxTXhQSW0yZjZqU0RublhSTm9mTlhmV1VIS2Q3TkNLWDhqTkVpSVdaZTdMZW53R2p6eWRjdEE2Rm45SGtWbGYta0dpWUwwNDBmNVZubGxkSEQydDVzcC1YWWRWT0l1cklqMVlKeWw?oc=5) — Thu, 01 Oct 2026 07:00:00 GMT
- [Nepal Telecom suffers Rs 88.51 million in damages from August 26 flood - myRepublica](https://news.google.com/rss/articles/CBMiwgFBVV95cUxQYVJfOTVQZFp6Z195aW9WZmtZcGdDc3ZwcGh2cUFvVTZwTWIxVTlvRFJsSmJIbzJzdVVfMmhCc0gwazYxby1ocXlyaDhxeXo4UUdXQk1sTFB4RnNnUks1LXdSMFY1S3MtcXU3VDlKcmk3UEVWdDZxeXZwRXdJYWUwdTlHeVFmak9iWThkLVpVVHRtLWsyYVpGd05yeVpiX0Ricm1Bc0NOQmR6ZEJFTVFHR2NHVEg5dUFtak9kMFJTaDUtZw?oc=5) — Wed, 30 Sep 2026 07:00:00 GMT
- [Nepal Telecom’s relief and telecom services in Bhotekoshi flood-hit areas - NepaliTelecom](https://news.google.com/rss/articles/CBMitgFBVV95cUxNRk0xdUU0QUItb2I3UnB3MHBTLXBiaThhOUZuOHlIU0JXVU8tV0xDZmpuT1FGT3M0MVJMOUFuekZkTTRVMk10VzlrTlQ3eGtvcDJvd2lfU2h0MUtKUDFvRVZDeGFDSklFWmVEekxSZkpBUFFKODJteDh6V3JBcUdGYlFFdFZKb25wOUZyNUNzZDAwVHV5UEtRT3U1V2FBTTFRUUVCY244Qm1VMXZIOVF3X3ZSWEZOZw?oc=5) — Mon, 21 Sep 2026 07:00:00 GMT
- [Bhotekoshi floods expose gaps in Nepal’s emergency communications - The Kathmandu Post](https://news.google.com/rss/articles/CBMisAFBVV95cUxQT1h4Y2ppQ2x1Z1lUbmVOMUVJZC1xOTlLWGJQWUdma1dtMU9TYTJfYVB2UmgxcTg4MVYtaTAtRzRBazdSeUZNeDk1M1VZWWEtb3psQldDb2cyUXRKdEp2UVBCMFlxTkFPZ2Rha2ZsVVctaGdJaHBUZlFhaXg3NHR2WGFwWVdGRWZsTlFPb3k2UkVVTm1yRl94U2ZSMTlMU1FVN3pfUlRTN2RMMUdweTM4UQ?oc=5) — Thu, 03 Sep 2026 07:00:00 GMT
- [Nepal Telecom restores mobile, internet services across flood-hit areas - Nepalnews.com](https://news.google.com/rss/articles/CBMivwFBVV95cUxNcm1RZjVyN3FucklXaTg0MHRUS29kUmJ5d1VmTGZxaGNuRm93SVZhcmRNNVJwc0t0XzQ0N2dmeGFIT19GUXFsNkdRNllwTmw1enIwOFZ1TjdwZ2VBOVllaUtwZUZjWGFfNDNsME5MMldxdURmOTI4OTJPWFNVc3k3TzdmMUtFLVZMd0s0VWdfMVFXTjJ6dS1tWU5UR2g2amtIbWo2VF9XWm1SdURhb25ZbXR2OE9zd0c1X1pqbnBiQQ?oc=5) — Wed, 02 Sep 2026 07:00:00 GMT
- [Nepal Telecom Services Disrupted by Flood Damage in Rasuwa and Nuwakot - Ratopati](https://news.google.com/rss/articles/CBMiwAFBVV95cUxQaS0zX3pVb25uRXFCTzZ0YTA3NTk3UkNzZHB6UnAyMVdob01hUElsMzVvc2llbzlsOG9OTzM5Z2VFTk42bzlFTzkyWTVhWHVDOW12bUJ2WTdLOGFKUjgwRWRNbm45eDJtMmFQY19aT3V6N2xYcmJFSERWTFZMbW15LTUzdDNGU0toYkNrb2hIVWdwRGhlR2tLZWxtMEs4aEozcVBNTG90MHBnS19Fd0gydjE3aHVfVG5HVXE5Y1FPNXQ?oc=5) — Wed, 26 Aug 2026 06:16:07 GMT
- [Mobile services restored in flood-affected areas - The Rising Nepal](https://news.google.com/rss/articles/CBMiUEFVX3lxTE13ckNCOGRZdmJ4a0NVakxoQVhULUVvelN6S1lBZDd4MWpRSGhscHIxSDZ6RE51dnZpUC1DeThMSWx3X2tWajh4ZGlUWHB1cm5h?oc=5) — Sat, 29 Aug 2026 00:40:00 GMT
- [Nepal Telecom provides over 180.2 million rupees in relief and support to Bhotekoshi flood victims. - TechPana](https://news.google.com/rss/articles/CBMiogFBVV95cUxQb1IxQ3JWVkF2Tk9nTTZWY3ppcEJ2MWJvLVQ0RDU5RHU3TnhiN3dRSzFIdkRCeFd4SkNPa2h1VjlTcGtMMFN5YUFqQWhWTVVmandZaDJfaVgwdGNoRnJnOXR2Q2FOUzd1cWV4MVJ0dXBsaE8tRloteklUSUg2dTh2cU9iTE1PNWhxWjhNQ1dWcGRrajEzU1VybmpBT29qWk9adFE?oc=5) — Fri, 18 Dec 2026 22:47:48 GMT
- [Nepal Telecom restores services at 80 of 120 flood-affected sites - Nepalnews.com](https://news.google.com/rss/articles/CBMiuAFBVV95cUxQbVBaY1lnQUFYcThETFBudVh1Q3piVjBnQm84c2FiSzd6UGoxYWx3M0lob2ZmN2N3ZVFyaFF0SzBuQWM4R2ZqYTY1dUZjTWQtb241U1Rld29mdEM3YTdzZGJOMGJCN29UYWpETUh4Wk1BVG1DNTJ4cmw3MzloaVlPRnJYeU1OalI5Y0hDM1pXQndibVFjd2RNUU9fMGxKTnNpcW9iSWVvbjltRWlIRS1BTWgzYTVWNVZT?oc=5) — Fri, 28 Aug 2026 07:00:00 GMT

## Open field reports
None open.

## How to apply
1. Confirm a headline against the original article.
2. Add/reuse `src/data/sources.json`.
3. Edit `snapshot.json` / `corridor.json` / `sites.json` with `as_of`.
4. Optional paired bulletin under `src/content/bulletins/{en,ne}/`.
5. `git add src && git commit && git push`.
