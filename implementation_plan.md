# Implementation Plan: Clipp Master Mix

## Overview
`clipp-master-mix` is a local-first, single-user AI content & video production workspace combining Opus Clip workflows (video clipping, virality scoring, 9:16 preview, dynamic captions) and SOVI workflows (Brand Vault, Creative Studio, 30-Day Planner, Ads Brief Lab, Performance Audit) into one Express + React + SQLite application.

## Monorepo Folder Structure
```text
clipper/
├── package.json                 # Root scripts (npm run dev runs client + server via concurrently)
├── .env.example                 # Template for local GEMINI_API_KEY and PORT
├── DESIGN.md                    # Visual direction and WCAG AA palette
├── implementation_plan.md       # Architecture and SQLite schema
├── data/                        # Local runtime persistence (gitignored)
│   ├── clipp_master_mix.db      # SQLite database (better-sqlite3)
│   ├── config.json              # Local app config (selected models)
│   ├── uploads/                 # Uploaded brand logos, local videos, product photos
│   └── exports/                 # Rendered 9:16 MP4 clips and generated assets
├── server/
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── index.ts             # Express server entry (port 3001)
│       ├── db/
│       │   └── database.ts      # SQLite connection & schema migrations
│       ├── prompts/             # Modular strict-JSON prompt definitions
│       │   ├── brand.ts
│       │   ├── clipper.ts
│       │   ├── studio.ts
│       │   ├── planner.ts
│       │   └── audit.ts
│       ├── services/
│       │   ├── configService.ts # .env + data/config.json management
│       │   ├── geminiService.ts # @google/genai wrapper (text JSON, image, TTS)
│       │   ├── systemCheck.ts   # ffmpeg, ffprobe, yt-dlp, Gemini connectivity check
│       │   └── mediaWorker.ts   # yt-dlp download + ffmpeg 9:16 crop & caption burn + SRT builder
│       └── routes/
│           ├── settings.ts
│           ├── brands.ts
│           ├── clipper.ts
│           ├── studio.ts
│           ├── planner.ts
│           └── audit.ts
└── client/
    ├── package.json
    ├── tsconfig.json
    ├── vite.config.ts
    ├── index.html
    └── src/
        ├── main.tsx
        ├── App.tsx
        ├── index.css
        ├── types/
        │   └── index.ts
        ├── api/
        │   └── client.ts
        ├── components/
        │   ├── Layout.tsx
        │   └── StatusPill.tsx
        └── modules/
            ├── BrandVault/
            ├── VideoClipper/
            ├── CreativeStudio/
            ├── PlannerAdsLab/
            ├── PerformanceAudit/
            └── Settings/
```

## SQLite Schema (`data/clipp_master_mix.db`)
1. `brands`:
   - `id` TEXT PK, `name` TEXT, `niche` TEXT, `product_info` TEXT, `archetype` TEXT, `positioning` TEXT, `target_audience_json` TEXT (painPoints, desires), `tone_of_voice` TEXT, `forbidden_words_json` TEXT, `content_pillars_json` TEXT, `primary_color` TEXT, `accent_color` TEXT, `caption_font` TEXT, `caption_highlight_color` TEXT, `caption_position` TEXT, `logo_path` TEXT, `show_logo` INTEGER, `copilot_rules_json` TEXT (injected from Performance Audit), `created_at` TEXT, `updated_at` TEXT.
2. `clip_projects`:
   - `id` TEXT PK, `brand_id` TEXT FK, `title` TEXT, `source_type` TEXT (`youtube` | `upload` | `transcript`), `source_url` TEXT, `video_path` TEXT, `transcript_text` TEXT, `filter_instructions` TEXT, `target_duration` TEXT, `created_at` TEXT.
3. `clips`:
   - `id` TEXT PK, `project_id` TEXT FK, `brand_id` TEXT FK, `title` TEXT, `start_time` REAL, `end_time` REAL, `duration` REAL, `virality_score` INTEGER, `hook_score` INTEGER, `hook_reason` TEXT, `pacing_score` INTEGER, `pacing_reason` TEXT, `coherence_score` INTEGER, `coherence_reason` TEXT, `relevance_score` INTEGER, `relevance_reason` TEXT, `out_of_context_flag` INTEGER, `out_of_context_note` TEXT, `recommended_layout` TEXT, `hook_text` TEXT, `transcript_excerpt` TEXT, `captions_json` TEXT, `power_words_json` TEXT, `broll_suggestions_json` TEXT, `exported_mp4_path` TEXT, `created_at` TEXT.
4. `studio_assets`:
   - `id` TEXT PK, `brand_id` TEXT FK, `tab_type` TEXT (`model_product` | `image_thumb` | `video_prompt` | `voiceover`), `title` TEXT, `prompt_en` TEXT, `usage_notes_id` TEXT, `vo_script_id` TEXT, `source_clip_id` TEXT, `aspect_ratio` TEXT, `output_media_path` TEXT, `metadata_json` TEXT, `created_at` TEXT.
5. `calendar_items`:
   - `id` TEXT PK, `brand_id` TEXT FK, `day_number` INTEGER, `pillar` TEXT, `format` TEXT, `hook` TEXT, `caption` TEXT, `cta` TEXT, `status` TEXT (`Ide` | `Produksi` | `Siap Post` | `Tayang`), `linked_clip_id` TEXT, `linked_asset_id` TEXT, `created_at` TEXT.
6. `ads_briefs`:
   - `id` TEXT PK, `brand_id` TEXT FK, `title` TEXT, `funnel_stage` TEXT (`TOFU` | `MOFU` | `BOFU`), `creative_angle` TEXT, `pain_point` TEXT, `hooks_json` TEXT, `shot_list_json` TEXT, `primary_copy` TEXT, `headline` TEXT, `source_clip_id` TEXT, `created_at` TEXT.
7. `performance_logs`:
   - `id` TEXT PK, `brand_id` TEXT FK, `title` TEXT, `format` TEXT, `pillar` TEXT, `views` INTEGER, `hold_rate_3s` REAL, `avg_watch_time` REAL, `likes` INTEGER, `comments` INTEGER, `shares` INTEGER, `saves` INTEGER, `created_at` TEXT.
8. `audit_reports`:
   - `id` TEXT PK, `brand_id` TEXT FK, `winning_patterns_json` TEXT, `dropoff_causes_json` TEXT, `concrete_rules_json` TEXT, `applied_to_brand` INTEGER, `created_at` TEXT.

## Build Phases
- **Phase 1**: Root monorepo, SQLite database & schema, Express config/system check/brands routes, Brand Blueprint Gemini prompt, Editorial UI shell (Sidebar, Top Bar with Brand Switcher, Theme toggle), Module 1 (Brand Vault), and Settings & System Check page.
- **Phase 2**: Video Clipper engine (`/server/prompts/clipper.ts`, `mediaWorker.ts` wrapping `yt-dlp` and `ffmpeg` with HTML5 fallback), Interactive 9:16 Workbench (Safe-Zone overlay, Dynamic Caption editor, Virality Score cards, SRT & CapCut blueprint export), and Synergy Bridge ("Kirim ke Campaign & Studio").
- **Phase 3**: Creative Studio (4 tabs: Model & Produk, Gambar & Thumbnail, Director Prompt Video, Studio Suara TTS), 30-Day Planner (Table + Kanban) & Ads Brief Lab, Performance Audit + Retention Feedback Loop to Brand Vault, and final `README.md`.
