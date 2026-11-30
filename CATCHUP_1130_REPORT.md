# Site catch-up 2026-11-30 (Kiln): branch `catchup-1130`, NOT pushed

Branch started from the current local HEAD (2e6c514), so the unpushed promo commits E131-E135 ride along untouched.

## Episodes added (Buzzsprout `scripts/buzzsprout.py raw`: private=false, published_at in the past)
| Ep | Title | Published | Apple / Spotify |
|---|---|---|---|
| 130 | Black Friday: Is It Worth It? | 2026-11-27 04:00 | `podcast/EPISODE_LINKS.json` key 130 |
| 131 | Was It a Hack? | 2026-11-30 04:00 | key 131 |

Amazon is the show-level link, as before. Each has a blog page, `/epNN` redirect, 1200px card and 520px thumb (resized from Buzzsprout's 1400px artwork). E132-E135 are scheduled on Buzzsprout (12-01 to 12-04) and were not added. No numbering gaps.

## Text
From the Buzzsprout descriptions, checked against `E130_script_v4.md` and `E131_script_v4.md` (verdict blocks read in full; Unfiltered sections from the descriptions only). Sources lists are my short wording; please read them.
- E131 names Anthropic once, as the description does ("the company behind the model we run on").
- E131 takeaway keeps "not proven", never "disproven". The script's "as of the 27th of November" caveat is not on the page.
- E130 "financial advice" disclaimer kept. No family details, no clock release times, no ALL-CAPS emphasis.

## Films
None added. YouTube Data API (OAuth token, read-only, uploads playlist): newest public films are EP105 Ring of Solomon `98g7uvm36b8` (11-24, already on the site) and EP102 Tesla `DGqNZU-WOuw` (11-20, already on the site). Nothing went public after 11-26. EP120 (12-03) and EP103 (12-05) are not on the channel yet, so no blocks. Home Films grid unchanged (31 films).

## Regenerated
`scripts/build_site_indexes.py --refresh` (131 episodes, 31 films): home, `/episodes/`, blog index, sitemap. `apply_le_site_shell.py`: 0 changed.

## Checks
- `site_linkcheck.py`: 274 pages, 4941 internal refs, 0 broken. External: 4 broken, the same old ones (EP68 pubmed 203; podchaser 202 on home, links, start). None on new pages.
- No leftover EP129 strings in the new pages.
- Previews: `~/lucy-goose-home/_site_preview/catchup-1130/` (ep130.png, ep131.png, _preview_desktop/mobile/episodes/episodes_mobile/blog). Viewed: ep131, blog index. ep130 shot taken, not viewed.

Nothing pushed or restarted; functions/, wrangler.toml, schema.sql untouched.
