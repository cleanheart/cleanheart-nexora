# NEXORA Education — Widgets & Live Wallpapers Product/Technical Specification

**Status:** Draft for Project Owner review  
**Owner:** Project Owner  
**Architecture lead:** ChatGPT  
**Education implementation lead:** Khushi  
**Budget constraint:** BDT 0 initial budget; free tiers only unless explicitly approved.

## 1. Product intent

Add an education-focused personalization layer to NEXORA. Widgets and live wallpapers should make learning visible and habitual without turning the app into a distraction, collecting unnecessary data, draining batteries, or publishing unreviewed AI content.

This specification belongs to NEXORA CORE as an architecture/product contract. The actual user-facing implementation belongs only in the separate NEXORA EDUCATION repository.

## 2. Widget catalogue

### MVP candidates
1. **Today's Learning** — today's timetable, next lesson and a user-configured reminder.
2. **Learning Streak** — consecutive active learning days, with no shame-based messaging.
3. **Daily Goal** — progress toward a user-selected study-time or lesson goal.
4. **Word of the Day** — vocabulary with definition, pronunciation/transliteration where appropriate, and source/provenance.
5. **Quick Quiz** — one short, age-appropriate question; answer opens the app for explanation.
6. **Course Progress** — progress for a course the user explicitly follows.
7. **Study Reminder** — local, user-configured reminder; notifications are opt-in.
8. **AI Study Tip** — only sourced or clearly labelled generated content, moderated and approval-controlled.

### Widget principles
- User chooses which widgets to add, remove, resize or configure.
- Show minimal information on lock/home screens; do not expose private grades, messages or sensitive learning records by default.
- No ads in the initial MVP.
- Avoid streak-loss pressure, manipulative notifications and dark patterns.
- Provide text alternatives, readable contrast, scalable typography and localization-ready strings.
- Widgets should degrade gracefully when offline or when data refresh is unavailable.

## 3. Live wallpaper catalogue

### Initial themes
- Space and astronomy: planets, orbits, constellations and calm celestial scenes.
- Mathematics: subtle geometric patterns and formula-inspired visuals.
- Science: atom-inspired and physics/chemistry educational motifs.
- Language learning: rotating vocabulary or script-inspired visual motifs, with correctness review.
- Nature and environment: educational ecological cycles and biodiversity themes.

### Interaction and performance
- Start with calm, low-motion scenes; user controls animation intensity.
- Provide static mode, pause mode and reduced-motion support.
- Prefer local assets and deterministic animations; do not require continuous network access.
- No continuous AI generation on-device or in the background for the MVP.
- Respect system battery saver and platform lifecycle callbacks; stop rendering when not visible.
- Keep download size bounded and offer Wi-Fi-only asset downloads.
- No microphone, contacts, location or unrelated permissions.

## 4. Platform capability matrix

| Capability | Android | iOS | Web/PWA |
|---|---|---|---|
| Home-screen widgets | Native App Widgets | WidgetKit | Installable PWA shortcuts/limited platform surfaces; in-app widgets |
| Live wallpaper | Native live wallpaper service on supported Android versions/devices | No equivalent general-purpose third-party live wallpaper API | Animated in-app/PWA backgrounds only; not OS-level wallpaper |
| Notifications | Opt-in local/push | Opt-in local/push | Permission- and browser-dependent |
| Offline | Local cache and widget snapshots | Timeline/cache constraints | Service worker/cache constraints |

Do not market Android live wallpapers as available on iOS. Keep platform-specific adapters behind a shared education-widget data model.

## 5. Suggested architecture

- packages/education-widget-contracts: versioned schemas for widget payloads and wallpaper metadata.
- apps/web: responsive app and in-app/PWA widgets.
- apps/android: native Android widgets and live wallpaper integration.
- apps/ios: WidgetKit integration; no Android-style live wallpaper promise.
- services/education-content: approved schedules, vocabulary, quiz and course summaries.
- services/ai-content: generated study tips behind moderation and human approval.
- CORE exposes only documented, authenticated APIs. EDUCATION receives no CORE secrets or direct database credentials.

Suggested widget payload fields:
- schemaVersion
- widgetType
- userScopedSubject
- title
- body
- displayValue
- updatedAt
- expiresAt
- sourceLabel
- contentStatus (approved, stale, offline)
- deepLink

Never include credentials, private messages, full student records or hidden moderation metadata in widget payloads.

## 6. Privacy, safety and child protection

- Collect the minimum data required for the selected widget.
- Private-by-default display for student-specific information.
- Guardian/age-appropriate safeguards must be designed before enabling social or AI features for minors.
- AI-generated learning material must be labelled, checked for provenance where applicable, moderated and human-approved before broad distribution.
- Provide report, hide and disable controls.
- Do not infer sensitive traits or use educational performance for ad targeting.
- Keep audit events for administrative approvals and content changes without exposing audit internals to public clients.

## 7. Delivery sequence and estimates

Estimates are planning ranges, not promises. They assume focused work, timely owner decisions, repository access and no major integration blockers.

| Stage | Deliverable | Estimate |
|---|---|---:|
| 0 | Owner approves product scope and repository boundaries | 1–2 days |
| 1 | Education PRD, user journeys, accessibility and safety requirements | 3–5 working days |
| 2 | Private education repo, branch protection, CI and project skeleton | 2–4 working days |
| 3 | Responsive education web prototype | 1–2 weeks |
| 4 | Auth/profile/feed/community/course MVP and API integration | 2–4 weeks |
| 5 | Education AI teacher profiles and moderated approval workflow | 2–3 weeks |
| 6 | Web/PWA widget MVP and widget contract | 1–2 weeks |
| 7 | Android native widgets | 1–2 weeks |
| 8 | Android live wallpaper prototype | 2–4 weeks |
| 9 | iOS WidgetKit adaptation | 1–2 weeks after Apple build/signing access |
| 10 | Security, accessibility, performance, device QA and release readiness | 2–3 weeks |

A focused MVP estimate is approximately 10–16 weeks, with platform-native wallpaper and iOS distribution potentially extending the schedule. Work can overlap only where contracts are stable and independent.

## 8. Acceptance criteria

- No widget or wallpaper feature reads CORE databases directly.
- All API contracts are versioned and documented.
- User can disable each widget, notification category and animation.
- Offline, stale-data and permission-denied states are handled.
- Android live wallpaper stops work when not visible and respects battery-saving settings.
- iOS scope is accurately described as WidgetKit widgets, not Android-style live wallpapers.
- No unreviewed AI-generated content is shown as verified fact.
- Automated tests cover schema validation, privacy boundaries and platform-specific lifecycle behavior.
- Manual QA is recorded by device/OS version; no PASS is claimed without evidence.

## 9. Immediate next actions

1. Project Owner creates cleanheart/nexora-education as a Private repository because the currently connected GitHub toolset does not expose repository creation.
2. Khushi starts only after access is granted, on feat/education-m001-foundation; no direct commits to main.
3. Khushi delivers the responsive education UI prototype and documents widget entry points; native widget/wallpaper work follows after the data contract is approved.
4. ChatGPT maintains the CORE-side API/security contract and independently reviews integration.
5. No paid service, public visibility change, merge, release or production deployment without explicit owner approval.
