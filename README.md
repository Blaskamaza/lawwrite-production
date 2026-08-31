# LawWrite — Legal English Lab

Independent production frontend for the LawWrite Legal English writing platform.

## Architecture
- Static SPA frontend
- Supabase Auth + Postgres/RLS
- Supabase Edge Function `evaluate-writing`
- Gemini evaluation: `gemini-3.5-flash-lite` primary, `gemini-3.7-flash` fallback
- Server-side writing score validation
- `ai_review_jobs`, `writing_attempts`, `academic_integrity_flags`

## Current production scope
- Authentication
- Dashboard
- 15-module course map
- 5 writing document types × A/B/C levels
- AI evaluation via Supabase Edge Function
- Verified History
- Final Test and Certificate remain locked pending authoritative assessment/eligibility completion

No Gemini or service-role secret is present in this repository.
