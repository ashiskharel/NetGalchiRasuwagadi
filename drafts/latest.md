# Restoration draft — 2026-12-12T21:20 NPT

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
- Latest path confirm: 2026-12-12T15:35:27.880000 UTC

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
- `AS34927 → AS57463 → AS9498 → AS23752` ×3 (south)
- `AS3214 → AS9498 → AS23752` ×3 (south)
- `AS271253 → AS9498 → AS23752` ×3 (south)
- `AS49544 → AS9498 → AS23752` ×3 (south)

## News headlines (publisher RSS; Google News is optional and often blocked from Actions)

### onlinekhabar-en (en)
- [Panel Bridge opens over Trishuli River, restoring connectivity after August floods](https://english.onlinekhabar.com/panel-bridge-opens-over-trishuli-river-restoring-connectivity-after-august-floods.html) — Fri, 11 Dec 2026 10:18:03 +0000
- [Video circulating as Karnali flood footage actually shows Budhi Gandaki flood](https://english.onlinekhabar.com/video-circulating-as-karnali-flood-footage-actually-shows-budhi-gandaki-flood.html) — Fri, 11 Dec 2026 10:06:39 +0000

### onlinekhabar-ne (ne)
- [भोटेकोशी बाढी प्रभावित क्षेत्रको पुन:निर्माणसँगै पर्यटन प्रवर्द्धन गर्ने निर्णय](https://www.onlinekhabar.com/2026/12/2075964/decision-to-promote-tourism-along-with-reconstruction-of-bhotekoshi-flood-affected-areas) — Sat, 12 Dec 2026 14:33:24 +0000

### rising-nepal (en)
- [Manaslu tourism rebounds after floods](https://risingnepaldaily.com/news/89680) — Sat, 12 Dec 2026 09:07:45 +0545

### kathmandu-post (en)
No items.

### ratopati (ne)
- [भोटेकोशी बाढीप्रभावित क्षेत्रको पुनःनिर्माण र पर्यटन प्रवर्द्धनका लागि पाँचबुँदे निर्णय](https://www.ratopati.com/story/611365/five-point-decision-for-reconstruction-of-bhotekoshi-flood-affected-areas-and-promotion-of-tourism) — Sat, 12 Dec 2026 14:51:32 +0000

### gnews-en (en)
Fetch failed: 503 https://news.google.com/rss/search?q=Nepal+Telecom+Rasuwa+OR+Rasuwagadhi+OR+Galchhi+OR+Bhotekoshi&hl=en-US&gl=US&ceid=US:en

## Open field reports
GitHub API: 403 https://api.github.com/repos/ashiskharel/NetGalchiRasuwagadi/issues?labels=field-report&state=open&per_page=20

## How to apply
1. Confirm a headline against the original article.
2. Add/reuse `src/data/sources.json`.
3. Edit `snapshot.json` / `corridor.json` / `sites.json` with `as_of`.
4. Optional paired bulletin under `src/content/bulletins/{en,ne}/`.
5. `git add src && git commit && git push`.
