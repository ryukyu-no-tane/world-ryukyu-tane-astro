# Okinawa Renaissance article URL standard (2026-12-09)

Approved principles: immutable article IDs; categories remain metadata; translations share an ID; preserve old URLs via HTTP 301; allocate IDs automatically with duplicate protection; avoid CMS dependency.

Pilot: `26120301` (event date 2026-12-03, sequence 01), Japanese route `/ja/26120301/`. The existing Markdown and published photograph remain unchanged. English translation is not published. `src/data/article-ids.json` is the registered mapping; do not reassign an issued ID. Use the existing mapping before allocating. The 8-digit format is provisional for future allocations: century and >99/day policy must be settled before exhaustion. Do not migrate unrelated articles without approval. Existing hostname migration remains conditional on verified custom domain. Build, preview, 301, canonical, sitemap, image and listing must be verified; code registration does not imply deployment.

Obsidian decision: `2026-12-09-沖縄ルネサンス-URL設計・情報資産管理標準.md` (sady225/obsidian, Layer 1). No private source records are copied here.
