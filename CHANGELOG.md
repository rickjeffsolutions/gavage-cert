# Changelog

All notable changes to GavageCert are documented here.

---

## [2.4.1] - 2026-05-19

- Hotfix for EU DG SANTE XML schema validation that was rejecting foie gras welfare declarations with non-ASCII characters in producer address fields (#1337)
- Fixed expiry alert emails getting swallowed when the SMTP relay was configured with TLS but the cert check was failing silently — you'd just never get the 30-day warning
- Minor fixes

---

## [2.4.0] - 2026-04-02

- Added support for the updated Japanese prefecture-level import attestation format that came into effect March 2026; the old templates were still generating fine but customs in Osaka started rejecting them in February so this was overdue (#1291)
- Reworked the intake form field mapping for multi-jurisdiction batch filings — previously if you had overlapping labeling rules between a US state and an EU member state the form would sometimes drop the organic certification clause entirely (#1204)
- USDA FSIS export certificate auto-population now pulls the correct establishment number from the producer profile instead of defaulting to the primary facility in ambiguous cases
- Performance improvements

---

## [2.3.2] - 2026-01-14

- Patched a regression where the certification expiry tracker was calculating shelf life windows in calendar days instead of business days for CITES-adjacent species documentation, which was causing false "expired" flags (#892)
- Updated DG SANTE Chapter II health attestation boilerplate to reflect the January 2026 revision; previous wording was still technically accepted but I kept getting questions about it

---

## [2.2.0] - 2025-08-30

- First pass at multi-producer account management — you can now invite a second user to a filing workspace without giving them full admin access, which was the number one support request by a wide margin (#441)
- Rewrote the PDF generation layer for USDA export certificates because the old one was built on a library that hadn't been updated in three years and was producing documents that some inspection offices couldn't open reliably
- Added jurisdiction conflict detection that warns you during intake if two of your selected jurisdictions have mutually exclusive labeling requirements (e.g. certain raw milk cheese designations that the EU accepts but specific US states prohibit)
- Performance improvements