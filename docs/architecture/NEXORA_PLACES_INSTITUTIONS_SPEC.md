# NEXORA Places & Institutions — Product/Architecture Specification

## Purpose
A map-first, source-attributed directory of places of worship and educational institutions. It must combine verified institution profiles with a well-organized archive of statements and materials published by, or explicitly attributed to, those institutions.

## Institution categories
- Places of worship: mosques, madrasas' prayer facilities, temples, churches, pagodas, and other locally relevant worship places.
- Education: schools, colleges, madrasas, universities, technical/vocational institutes, and other recognized learning institutions.

Categories must be extensible and locally configurable. Do not assume every institution is formally registered.

## Map and discovery
- Browse pins on an interactive map; search by country, division/state, district, sub-district/upazila, locality, institution name, category, and subject.
- Support list/map toggle, filters, distance sorting when location permission is granted, and accessible text alternatives.
- Every location record must carry coordinate provenance, geocoding source, verification status, and last-checked timestamp.
- Never publish a private residence or sensitive location as an institution location without a legitimate public basis.

## Institution profile
Store name and alternate names, institution type, public address, coordinates, contact channels, official website/social links, public opening/visiting hours where applicable, founding information (only when sourced), description, facilities/programs, language(s), and verification status.
Allow an authorized institution representative to request ownership/claim verification. Claims require review; claiming does not automatically grant admin privileges.

## Statements, announcements, talks and media
A chronological, searchable institution timeline may contain:
- Official announcements and notices.
- Public speeches, lectures, sermons/khutbahs, educational talks, event recordings, interviews, and public videos.
- Published institutional positions or statements.
Each item must distinguish the original publisher/speaker from the institution it is associated with. Store title, summary, publication/event date, capture date, language, media type, original source URL, publisher/author, transcript or caption where legally permitted, and provenance/verification status.
Do not imply that an individual speaker represents the institution unless the source explicitly establishes that relationship. Clearly label third-party reports, user submissions, unverified claims, AI-generated summaries, and edited excerpts. Preserve source links and timestamps; do not fabricate quotations or transcripts.

## Trust, moderation, privacy and legal controls
- Use public, lawfully accessible sources or authorized submissions. Respect copyright, platform terms, privacy, and applicable local law.
- No covert recording, private-message ingestion, doxxing, or bulk exposure of personal data.
- Provide report, correction, takedown, and appeal workflows with an audit trail.
- AI may classify, translate, transcribe, or summarize only with source traceability; label AI-generated outputs and require human review for sensitive or disputed content.
- Religious content must be handled neutrally and respectfully; no ranking or endorsement of beliefs or institutions.
- Institution verification, content verification, and source authenticity are separate statuses.

## Data model (initial)
Institution, InstitutionCategory, GeoLocation, InstitutionClaim, Source, Publication, MediaAsset, TranscriptSegment, Statement, Event, VerificationRecord, CorrectionRequest, ModerationCase, UserSubmission, AuditEvent.
Use stable IDs, timestamps, locale/language fields, provenance links, and soft deletion/takedown states. Keep raw source material separate from derived summaries/translations.

## Product placement and repository boundary
- Education-facing discovery, map UI, public institution profiles, educational institution content, saved places, and learning-related discovery belong in NEXORA EDUCATION.
- Shared identity, source/provenance policy, moderation primitives, audit, security, data governance, and privileged administration belong behind NEXORA CORE APIs.
- No direct CORE database credentials or privileged admin capabilities in the EDUCATION client.
- Final service/API ownership and repository placement must be documented in versioned contracts before implementation.

## Delivery phases (estimates; dependent on data access and staffing)
1. Requirements, taxonomy, legal/source policy, and data schema: 3–5 working days.
2. Read-only map/list prototype using a small, openly licensed or manually verified sample dataset: 1–2 weeks.
3. Institution profiles, search/filtering, claim/review flow: 2–3 weeks.
4. Source-attributed publication timeline and moderation/correction workflow: 2–4 weeks.
5. Localization, accessibility, privacy/security, QA and pilot: 2–3 weeks.
These are planning estimates, not delivery guarantees. A nationwide complete directory cannot be promised without reliable datasets, licensing, verification capacity, and ongoing maintenance.

## Acceptance criteria
- Map pins and list entries resolve to the same institution record.
- Every public statement/media item has a visible source and attribution status.
- Unverified user submissions are visibly marked and cannot appear as verified facts.
- Institution verification is not conflated with content/source verification.
- Users can report inaccurate locations and request corrections/takedowns.
- AI summaries/translations are labelled and traceable to source items.
- No paid API, data licensing, hosting, or service is activated without Project Owner approval.
- No production deployment or merge is implied by this specification.
