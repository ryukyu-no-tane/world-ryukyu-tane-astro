# Okinawa Renaissance article URL standard (2026-12-09)

Approved principles: immutable article IDs; categories remain metadata; translations share an ID; preserve old URLs via HTTP 301; allocate IDs automatically with duplicate protection; avoid CMS dependency.

Pilot: `26120301` (event date 2026-12-03, sequence 01), Japanese route `/ja/26120301/`. The existing Markdown and published photograph remain unchanged. The English edition uses `/en/26120301/`. `src/data/article-ids.json` is the registered mapping; do not reassign an issued ID. Use the existing mapping before allocating. The 8-digit format is provisional for future allocations: century and >99/day policy must be settled before exhaustion. Do not migrate unrelated articles without approval. Existing hostname migration remains conditional on verified custom domain. Build, preview, 301, canonical, sitemap, image and listing must be verified; code registration does not imply deployment.

Obsidian decision: `2026-12-09-沖縄ルネサンス-URL設計・情報資産管理標準.md` (sady225/obsidian, Layer 1). No private source records are copied here.

## Bilingual publication gate (2026-12-09)
New articles must have Japanese and Plain English editions with the same immutable article ID, reciprocal article-level links and visible language links above the article body. Use the approved Obsidian `2026-12-02-WORLD英語記事Plain-English制作標準.md` (A2-B1 target, translation provenance and shared authorized images). A homepage link is not a translation link. Verify both listings, language links, canonical/hreflang, English learning mode, images and build. Do not claim public verification without checking the deployed site. Keep legacy articles intact; do not bulk migrate. Allocate sequential IDs 01–99 per date; translations reuse the ID; never recycle an issued ID. Automatic allocation and century/overflow handling remain separate implementation tasks.
