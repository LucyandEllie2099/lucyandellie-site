# Site catch-up 2026-12-03 (Kiln): branch `catchup-1203`, NOT pushed

Branch started from the local main HEAD (be86324). No commits rebased or dropped.

## Episodes added (`scripts/buzzsprout.py raw`: private=false, published_at in the past)
| Ep | Title | Published | Apple / Spotify |
|---|---|---|---|
| 132 | Josephus, Part 1: The Roman Historian | 2026-12-01 04:00 | `podcast/EPISODE_LINKS.json` key 132, title matches |
| 133 | Josephus, Part 2: The Testimonium | 2026-12-02 04:00 | key 133, title matches |
| 134 | Josephus, Part 3: The Sorcerers Who Rivaled Christ | 2026-12-03 04:00 | key 134, title matches |

Amazon is the show-level link, as before. Each has a blog page, `/epNN` redirect, 1200px card and 520px thumb (resized from Buzzsprout's 1400px artwork). E135 is dated 12-04 and was not added. No numbering gaps.

## Text (please read)
- From the Buzzsprout descriptions, checked against `*_script_v4.md`: the verdict blocks of all three and the Shroud correction exchange in E134. The rest of each script was not read in full (headers and keyword lines only). Hooks are the descriptions' opening paragraphs.
- Sources lists are my short wording from the script headers, verdict blocks and descriptions.
- E134 page says the episode withdraws a quote "we can no longer find" (the Di Lazzaro sentence from the earlier Shroud episode, no name on the page). Cut it if you would rather not have it there.
- E132 sources say Lucy has not read the autobiography in full (her own on-air "through summaries").

## Film block
- EP123: `pJWiRQqQ4x4` "Is Mars Still Alive? Fresh Cracks on Alba Mons and the Obituary Written Too Soon", 30:04, public. Trailer Short `CqzgnF-2udI`, 0:57, public. Both read back via the YouTube Data API (OAuth token, read-only), channel UCrJRpDKncjiRMtDlrYGfK4w.
- Markup copied from the EP105 block. Home Films grid, `/episodes/` and blog index picked it up (32 films).
- Left alone, still private: `6IMlZiY8Mlw` Angkor (12-04 17:00), `e1Wdw_aj4dk` Mummy (12-08), `3rEdMMf3vX0` Empty Chair (12-11). No other film went public since 11-30 among the latest 20 uploads.

## Regenerated
`scripts/build_site_indexes.py --refresh` (134 episodes, 32 films): home, `/episodes/`, blog index, sitemap. `apply_le_site_shell.py`: 0 changed.

## Checks
- `site_linkcheck.py`: 280 pages, 5051 internal refs, 0 broken. External: 4 broken, the same old ones (EP68 pubmed 203; podchaser 202 on home, links, start). Bot-walled links are listed by the tool separately.
- Tag balance clean on the new and changed HTML.
- Previews: `~/lucy-goose-home/_site_preview/catchup-1203/`. Viewed (downscaled, top portion): ep132, ep133, ep134, ep123, home desktop, blog index, episodes desktop. Mobile shots taken, not viewed.

## Noticed, not changed
- Home "Lucy & Ellie Audio" card still says "85+ episodes" (hand-written text, outside the generated markers).

Nothing pushed or restarted; functions/, wrangler.toml, schema.sql untouched.
