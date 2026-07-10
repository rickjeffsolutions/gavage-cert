# Changelog

All notable changes to GavageCert will be documented here. Roughly follows keepachangelog.com format — "roughly" because I started maintaining this in 2022 and my earlier self had different opinions about structure.

<!-- last updated by hand, I keep forgetting to automate this. TODO: hook into CI, ask Benedikt about the pipeline -->

## [Unreleased]

- probably something with the PT authority endpoint, it keeps timing out
- need to look at why NL filings sometimes get classified under DE jurisdiction (see issue #GCERT-1182, opened March 14)

---

## [1.7.3] - 2026-07-10

### Fixed

- **Jurisdiction mapping**: Corrected incorrect region assignment for filings originating from border establishments in BE/NL/DE tri-border zones. The lookup table was falling through to a catch-all that mapped everything to DE — this has been wrong since at least v1.6.0, honestly embarrassing that it took this long to catch. Thanks to Fatima for the prod report
- **Jurisdiction mapping**: FR overseas territories (Martinique, Guadeloupe, Réunion, Mayotte) now correctly route to the FR-DGAL integration rather than the legacy third-country endpoint. Ce n'était pas du tout logique before this fix
- Removed stale ES jurisdiction codes from the active registry — ES_CAT_7 and ES_GAL_3 were deprecated by TRACES-NT in Q1 2025 and we were still sending them, which caused silent acceptance failures (DG SANTE just drops them, no error, thanks for that)
- Fixed a race condition in `JurisdictionResolver.resolve()` where concurrent filings for the same establishment could overwrite each other's cached authority mapping. Rare in prod but Sven managed to reproduce it every time in his load tests (#GCERT-1179)

### Changed

- **Expiry notifications**: Overhauled the notification scheduling logic. Previously we were calculating expiry windows from `issued_at` timestamp without accounting for timezone of the issuing authority — so certifications issued by authorities in EET (UTC+2/+3) were triggering 90-day warnings up to 3 hours early. Small, annoying, caused support tickets
- **Expiry notifications**: Added configurable grace period per-authority. Default is still 5 calendar days but some MS authorities have agreed to 10. Config is in `config/authority_grace_periods.yml` — do NOT hardcode these, I had to go fix three places where someone (me, in 2023) had hardcoded 5
- Notification email subjects now include the establishment's country code prefix. Before this the subjects were ambiguous and Alicja's team was manually triaging which country a "Certification Expiry Warning" email belonged to. Lo siento, should have done this years ago
- Bumped expiry check interval from every 6h to every 4h in the cron config. Discussed with ops, the DB load is negligible

### Added

- **EU DG SANTE filing templates**: New template `TRACES_EXPORT_V3_2026` to comply with the updated DG SANTE XML schema rolled out April 2026. Old V2 template still works for now but DG SANTE confirmed deprecation end-of-year. Both templates coexist during transition — see `templates/traces/` directory
- **EU DG SANTE filing templates**: Added `ProductCategoryExtension` field support in the SANTE template builder. The field is optional per spec but DE and AT authorities have been rejecting filings without it since February. Filed as #GCERT-1101, ignored for too long, finally fixed
- `EstablishmentValidator` now warns (non-blocking) when a vet number doesn't match the expected format for its declared country. Was completely silent before, caused confusing downstream errors. Format patterns are in `validators/vet_number_patterns.json` — these will need updating when IT rolls out their new numbering scheme (Tommaso said Q4 2026, so… eventually)
- `AuditLog` entries for jurisdiction mapping decisions now include the raw input fields that drove the decision. Debugging jurisdiction issues without this was miserable — you just got the output, not the why

### Deprecated

- `JurisdictionMapper.legacyResolve()` — this method has had a big warning comment since v1.5.0 and I'm making it officially deprecated now. Will remove in 1.9.x or 2.0 depending on how the Türkiye integration goes. If you're calling this method: please stop, `JurisdictionMapper.resolve()` does the same thing but correctly

### Known Issues

- PT authority certificate download endpoint still intermittently returns 503. This is on their side, not ours. I have sent three emails. #GCERT-1188

---

## [1.7.2] - 2026-04-03

### Fixed

- Hotfix: TRACES auth token refresh was broken after the EU Login migration in late March. Tokens were expiring mid-session and the refresh flow was hitting the old endpoint. Deployed at 23:40 on a Thursday because of course
- Null pointer in `FilingTemplate.render()` when `establishment.secondaryAddress` is absent — only affected ~4% of filings but those 4% were getting cryptic stack traces logged to Sentry instead of a clean validation error

---

## [1.7.1] - 2026-02-18

### Fixed

- CZ authority integration: certificate numbers over 14 chars were getting silently truncated. CZ uses 15-char format since January, nobody told us. (See also: #GCERT-1147)
- Fixed sorting in the jurisdiction dashboard — was sorting lexicographically on the country code instead of by filing volume. Looked ridiculous

### Added

- Basic rate limiting on outbound calls to ES authority API. They started rejecting us for too many concurrent requests in December and we were just… not handling that. Added exponential backoff. Funciona ahora

---

## [1.7.0] - 2025-11-29

### Added

- Full support for the 2025 DG SANTE composite product filing requirements
- Notification digest mode — establishments can now opt into a single daily summary instead of per-event emails. Long overdue feature, was #2 on the roadmap since forever
- AT (Austria) authority integration (finally — this was blocked since March 2025 waiting on their API documentation, which arrived in October, which was incomplete, which required four clarification emails)

### Changed

- Jurisdiction mapping engine rewritten from the old decision-tree XML config to a proper rule engine. The XML was a nightmare to maintain and nobody fully understood it anymore. New system is in `engine/jurisdiction/` — it's not perfect but at least it's readable
- Minimum Python version bumped to 3.11

### Removed

- Removed the old IPAFFS integration shim. UK is fully on their own system now, the shim was dead code since Brexit transition ended. RIP

---

## [1.6.4] - 2025-09-01

### Fixed

- Expiry date parsing failed for certifications using the ISO week-date format (YYYY-Www-D). Rare but it existed. Shoutout to Benedikt for somehow finding this in the wild

---

## [1.6.3] - 2025-07-22

### Fixed

- Security: sanitized establishment name field before inserting into XML templates. Was possible to inject arbitrary XML. Nobody did, but still. (#GCERT-1089 — reported internally by Alicja, who was poking around, gracias Alicja)

---

## [1.6.0] - 2025-04-14

### Added

- Multi-language notification templates (DE, FR, PL, NL, ES to start — others coming, I keep saying this)
- Webhook support for filing status changes

### Changed

- Complete overhaul of notification scheduling. Old system was a cron job pointing at a stored procedure which was fine for 2022 but not for 2025

---

<!-- everything before 1.6.0 was tracked in a Google Doc that Sven had on his personal Drive. I do not have access to it anymore. He left in 2024. If you need history before April 2025, good luck -->

[Unreleased]: https://github.com/gavage-cert/gavage-cert/compare/v1.7.3...HEAD
[1.7.3]: https://github.com/gavage-cert/gavage-cert/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/gavage-cert/gavage-cert/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/gavage-cert/gavage-cert/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/gavage-cert/gavage-cert/compare/v1.6.4...v1.7.0
[1.6.4]: https://github.com/gavage-cert/gavage-cert/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/gavage-cert/gavage-cert/compare/v1.6.0...v1.6.3
[1.6.0]: https://github.com/gavage-cert/gavage-cert/compare/v1.5.0...v1.6.0