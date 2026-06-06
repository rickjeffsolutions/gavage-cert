# GavageCert Jurisdiction Guide
## Regulatory Landscape for Specialty & Exotic Food Producers

*Last updated: 2026-05-28 — Priya is reviewing the Quebec section, don't publish until she signs off*

---

## Overview

There are 47 jurisdictions currently supported in gavage-cert. This number haunts me. It started as 12. Then a client from Manitoba emailed asking why we didn't support them. Then the EU bloc clients started. Then somehow New South Wales ended up in here. I don't know how we got to 47. I genuinely don't. See ticket #GC-2291 if you want to understand what happened with jurisdiction 39 (spoiler: it's a long story involving a trade show in Lyon and a misunderstanding about what "jurisdiction" means in the Walloon region).

This document exists to help onboarding engineers and support staff understand why the system behaves differently in different jurisdictions, why certain edge cases exist, and why — yes — three of them require fax in the year of our lord 2026.

---

## Tier Structure

We classify jurisdictions into three internal tiers. This is NOT exposed to clients. Do not expose this to clients. Tobias from sales tried to and it did not go well (JIRA-8403).

**Tier 1 — Full API integration**
Electronic filing, automated status polling, webhook callbacks on cert issuance. The good stuff. 19 jurisdictions.

**Tier 2 — Semi-automated**
We can pre-fill forms, maybe do some electronic submission, but human review is required somewhere in the pipeline. 25 jurisdictions. Most of the EU bloc lives here because their portals are technically accessible but the session token logic is... I don't want to talk about it.

**Tier 3 — Legacy / Fax / Pain**
3 jurisdictions. See Section 7.

---

## Section 1: US Federal (USDA-FSIS and FDA overlap)

This is everyone's problem because the product classification at intake determines whether you're filing with USDA-FSIS, FDA, or both. Foie gras specifically falls into a grey zone that we handle in `classifiers/us_federal.py`. The rule of thumb:

- If it's poultry-derived and sold interstate → FSIS
- If it claims any health benefit on labeling → also FDA
- If it's marketed as a "supplement" somehow (this happened once, ticket #GC-774) → full FDA 21 CFR Part 111 nightmare

The FSIS API works great. The FDA portal is a form from 2008 wrapped in a React app from 2019 and it breaks every third Tuesday. We have a retry queue for that. Ask Elias if the retry logic is still the way I left it or if he "cleaned it up" again.

---

## Section 2: US State Jurisdictions (the ones that matter)

### California

California is its own planet. Prop 12 compliance verification is required on top of federal filing. We have a separate Prop12Validator class that — and I cannot stress this enough — **must run before** the federal classifier or you will get false positives on cage-free certification for waterfowl. This cost us a client in 2024. Don't let it cost us another one.

CDFA has an e-filing system that works. Usually. Their API rate limit is 100 requests/day per applicant, which is insane but whatever. We batch. See `api/cdfa_client.py`.

### Texas

Texas is the opposite of California. Minimal state-level requirements, deferral to federal. Almost boring. The only quirk is that commercial kitchen certifications for processors under a certain production volume can be self-certified, which creates a weird edge case in the welfare_cert pipeline where we have to decide whether to file at all. We default to filing. Better safe.

### New York

New York's Department of Ag and Markets has a portal. The portal requires Internet Explorer compatibility mode to function correctly. I am not joking. There is a note in the API client about this — we work around it by spoofing the UA string in some edge cases, which is fine, the AG&M people know about it, we talked to them at the conference in Albany, they said "yeah the portal is old." Noted.

### Illinois, Ohio, Pennsylvania

All three defer heavily to federal but have their own welfare declaration forms. We have templates for all three. Illinois's form changed in Q1 2026 — if you're seeing validation failures for IL submissions, check `templates/il_welfare_2026.xml`. I updated it on May 12th but honestly do another pass because I was very tired.

---

## Section 3: Canadian Provinces

### Federal CFIA

CFIA's API is actually decent. OAuth2, sensible rate limits, good documentation. We were all surprised. The only issue is that they added a new product category for "specialty avian products" in late 2025 and the category code (SA-7) conflicts with an older deprecated code for something completely unrelated (I think it was salmon roe?) so you get weird behavior if you're filing products that span both categories. We handle this in `jurisdiction_handlers/ca_federal.py` with a lookup table that should NOT be auto-generated from their API because their API returns the wrong code sometimes.

Merci CFIA, très utile.

### Quebec

Quebec requires filings in French. The system handles this. What the system does NOT yet fully handle is the distinction Quebec makes between "produits d'alimentation spécialisés" (our core use case) and what they internally call "aliments à statut réglementaire particulier" which is a category that basically doesn't exist anywhere else. Priya has been researching this since March 14th. There's a Notion doc. I don't have the link right now. GC-3341.

### Alberta, BC, Ontario

Straightforward. Alberta defers to CFIA almost entirely. BC has its own form but accepts electronic. Ontario is fine but slow — their review cycle is 3-4 weeks minimum, build that into client expectations.

---

## Section 4: EU Member States

*Someone please finish this section. I have the core states done but I ran out of time before the Lyon trip and then Lyon happened and then it was November somehow.*

The EU bloc shares the same underlying filing logic because we route through TRACES NT for most livestock-derived product certifications. However, individual member states have their own national competent authorities and some of them have... opinions.

### France (DGAL)

DGAL is integrated. Works. The foie gras exemption pathway is codified in French law and they actually have a clean API endpoint for certification of traditional production methods. This is the closest thing to a pleasant regulatory filing experience in this entire document.

Note: DGAL portal uses a certificate-pinned HTTPS connection and their cert expired once in 2025 and it took them 11 days to fix it. We now have monitoring on this. See the `scripts/cert_expiry_check.sh` cron job.

### Germany (BVL)

Germany is thorough. Very thorough. The BVL filing for exotic/specialty products requires supporting documentation that can be up to 47 pages. We have a document assembly pipeline for this in `docs/assembly/bvl_package_builder.py`. Do not touch the field ordering in the XML output. It matters. I don't know why it matters. It just does. // пока не трогай это

### Belgium, Netherlands

Both countries technically have separate NCAs but we treat them almost identically in the codebase because their form structures are 90% overlapping. There's a comment in `jurisdiction_handlers/benelux.py` about this from Kristof — it's accurate, follow it.

### Spain, Italy, Portugal

All Tier 2. Spain's ARCA system had API access that we integrated in late 2024, but it's been intermittently down since February 2026. We have a fallback to manual form generation. Italy's SIAN portal is technically functional but requires a national digital identity (SPID/CIE) that our API credentials are mapped to — don't let those credentials expire, they're tied to the account Lorenzo set up. Italy files go through him if anything breaks. Lorenzo knows. GC-2890.

Portugal is honestly fine and I feel bad that we don't say that more often.

---

## Section 5: UK Post-Brexit

The UK split from EU filings in 2021 and we had to build a completely separate pipeline. APHA handles welfare and food safety. FSA handles the certification layer. They share data. Sometimes. They claim to share data. We file with both because we found out the hard way that "sharing data" means "they can look at each other's systems if they want to" not "they automatically synchronize." GC-1100.

The UK filings work. They're not fun but they work.

---

## Section 6: APAC Jurisdictions

### Australia (NSW, VIC, QLD)

These three states ended up in the system after a conversation I had at a trade expo that I maybe agreed to more than I intended to. Each one has its own primary industries department. Each one has its own form. NSW and VIC forms are about 80% identical. QLD is doing its own thing.

There is a DAFF federal overlay but state compliance is handled separately. The system handles this. Barely, but it does.

### Singapore

One jurisdiction but they move fast. Regulations updated in 2025 to add a new traceability requirement for imported specialty animal products. We're compliant. Check `jurisdiction_handlers/sg_sfa.py` for the trace ID generation logic. 新加坡食品局的API还不错，比想象中好.

### Japan

Japan's MAFF filing for imported specialty food products is... detailed. Very detailed. The system generates the required documentation but a human has to review it before submission, which is why Japan is Tier 2. Some of the form fields have character limits that are only documented in Japanese-language supplementary guidance documents that I had translated by a firm in Tokyo. The translations are in `/reference_docs/maff_field_limits_ja.txt`. Do not delete that file.

---

## Section 7: The Three Fax Jurisdictions

*okay so*

I get asked about this a lot. Here they are and here's why:

### Mississippi (US)

Mississippi's Department of Agriculture and Commerce technically has an e-filing portal. It was built in 2015. It accepts electronic submissions for some product categories. Specialty/exotic food producer welfare certifications are not one of those categories. We tried. We emailed them. We called them. Someone named Darlene in the certification office was very pleasant and explained that the portal update to support our filing type is "in the queue" and has been "in the queue" since at least 2022 based on her phrasing. She said to fax.

So we fax.

Our fax integration uses an API service (credentials in `config/fax_service.yaml`, yes it's hardcoded, GC-3001 is open to fix this, it's been open since October) and we generate a cover sheet with the filing details and transmit. The fax confirmation number is stored in the filing record as `external_ref_fax_id`. I know.

### Montana (US)

Montana is actually weirder than Mississippi. Montana HAS updated their portal. The portal accepts electronic submissions. For everything except filings that include a wellness/welfare attestation component, because those require a "wet ink signature equivalent." Their definition of wet ink signature equivalent is either: actual wet ink signature (mailed), or fax. We could do mail but fax is faster and we have the infrastructure now, so.

There is a bill in the Montana state legislature that would change this. It has been introduced in three consecutive sessions. It has not passed. GC-3188 is tracking this. When it passes, change `jurisdiction_config/mt.yaml` → `accepts_electronic: true` and delete the `fax_routing` block. Until then, fax.

### Wallonia (Belgium)

This is the one from Lyon. Long story. Short version: Wallonia's regional competent authority, while technically part of Belgium's FASFC system, has a separate certification track for traditional production method attestations that is administered regionally and not yet integrated into the federal FASFC portal. The regional office accepts email OR fax. We use fax because their email server rejects attachments over 4MB and our documentation packages are consistently 6-12MB.

We asked if they could increase the limit. They said they were "looking into it." That was November 2024. Fax it is.

Note to whoever finally fixes this: the Walloon office fax number changes periodically. Check `jurisdiction_config/be_wal.yaml` for the current number and verify it before a live filing. I learned this the hard way. The filing went to a hardware store in Liège. The hardware store was very confused.

---

## Section 8: Adding New Jurisdictions

Don't add jurisdictions without talking to me (or whoever is currently maintaining this, hi future person) first. The implications ripple through the classifier, the template engine, the document assembler, and the billing module. It is not a small change.

If you're adding a Tier 1 jurisdiction, see `CONTRIBUTING.md` section on jurisdiction handlers. If you're adding a Tier 2 or god forbid a fax jurisdiction, open a ticket and let's talk.

---

## Known Issues / Open Items

- GC-3341: Quebec "statut réglementaire particulier" classification (Priya, in progress)
- GC-3001: Fax credentials in config file need to move to env/vault
- GC-3188: Montana portal update tracking
- GC-2890: Italy SIAN credential expiry monitoring
- GC-4102: FDFA Switzerland integration (someone asked about this, haven't started it, won't touch it until someone actually pays for it)
- The Singapore handler has a timezone bug when filing close to midnight SGT. I know about it. It's in the backlog. Don't file Singapore certs between 11:45pm and midnight SGT.

---

*このドキュメントは完璧ではない。sorry.*