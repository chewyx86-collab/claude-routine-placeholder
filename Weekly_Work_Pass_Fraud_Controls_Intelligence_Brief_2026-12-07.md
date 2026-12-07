# Weekly Work Pass Fraud & Controls Intelligence Brief

**Coverage period:** Monday 30 November 2026 – Monday 7 December 2026 (prepared 7 December 2026)

> **Method note:** This week direct page retrieval from regulator sites (mom.gov.sg, immd.gov.hk, oig.dol.gov and several media sites) was blocked by the network settings of the environment that generates this brief. Coverage relied on about 35 targeted web searches across all eight jurisdictions and five themes, using search-indexed copies of official releases where available. The Singapore and Hong Kong press-release indexes could not be scanned directly, so an item published late in the window may have been missed. Confidence levels are stated where they matter.

---

## 1. Executive Summary

- **A fairly quiet week, with one significant US development.** On 4 December the US Department of Labor's Office of Inspector General (DOL OIG) opened a nationwide audit of the H‑1B and PERM labour-certification programmes. The audit tests whether the certifying agency's controls actually protect local workers or simply "rubber-stamp" employer attestations. It is the closest analogue this week to MOM's own reliance on employer declarations.
- **Insider risk at a peer regulator (Netherlands).** The Dutch immigration service (IND) dismissed a staff member after an internal investigation found fraud in a regular residence-permit application, likely one for work, study or a partner. This follows a separate 2026 case at the Dutch tax authority involving manipulation of visa forms. Expect more attention on case-handling integrity controls.
- **More biometric exit confirmation (US).** On 2 December US Customs and Border Protection (CBP) launched "Verify My Exit", a voluntary selfie-plus-geolocation departure confirmation in its CBP Link app for non-citizens leaving by the southern land border. It is a working example of mobile biometric evidence feeding immigration status records.
- **Graph analytics procurement (US, unconfirmed).** USCIS's fraud directorate (Fraud Detection and National Security, FDNS) planned to award a contract around 4 December for a corporate-ownership network-analytics platform (Sayari). The award has **not** been confirmed. If it goes ahead, it shows network analysis of beneficial ownership being built into immigration fraud casework.
- **No material developments found** for Singapore (no new MOM press release found in the window; the latest found was dated 20 November), Hong Kong, Canada, Australia or the UAE. Several large background stories from mid- to late November are flagged below so they are not mistaken for this week's news.

---

## 2. Key Developments by Theme

### 2.1 Work pass / employment-related fraud

#### US DOL Inspector General opens nationwide audit of H‑1B and PERM certification
- **Jurisdiction:** United States
- **Source:** DOL OIG press release, 4 Dec 2026 — https://www.oig.dol.gov/public/Press%20Releases/OIG-Press-Release-120426.htm ; reporting by Deccan Herald — https://www.deccanherald.com/world/us/us-launches-aggressive-foreign-labour-visa-fraud-audit-of-h-1b-perm-programmes-4243672 and IBTimes UK — https://www.ibtimes.co.uk/us-labour-department-h1b-visa-recruitment-audit-1836967
- **What happened:** The DOL OIG announced a nationwide audit of the H‑1B and PERM (permanent labour certification) programmes run by the Office of Foreign Labor Certification within DOL's Employment and Training Administration. A key question is whether US workers could fairly compete for PERM vacancies that DOL certified for foreign workers already holding H‑1B status. According to IBTimes, the scope is set out in a 2 December memo from the acting assistant inspector general for audit. The audit does not suspend any visas or cancel any approvals, but its findings could lead to enforcement action.
- **What is new vs. background:** The **audit** is new this week. It builds on an OIG criminal and administrative *investigation* opened in July 2026, field checks in Dallas in August, PERM processing suspensions for named firms in September and October, and a DOL proposed rule of 17 November 2026 to overhaul the PERM labour-market test. That rule is background and is open for comment until 19 January 2027 (Federal Register — https://www.federalregister.gov/documents/2026/11/17/2026-23370/modernizing-the-labor-market-test-and-improving-protections-for-us-workers-in-the-perm-immigrant).
- **Why it matters:** This is an audit of how the *certifying agency* controls its work, not only of employer behaviour. It asks whether attestation-based approval (the employer declares it tested the market and will pay the required wage) is backed by any real verification. The same structural weakness sits behind sham advertising, pre-selected candidates and salary misrepresentation.
- **Implications for MOM-style operations:**
  - The question applies directly to job-advertising and fair-consideration obligations, and to declared-salary and job-role attestations in Employment Pass and S Pass applications. Is there an evidence trail showing that the attestations are sampled and verified after approval, or are they accepted at face value?
  - Useful audit-style tests for an internal review: (i) how often an advertised local vacancy ends in a foreign hire whose identity was known before the advert ran; (ii) whether advert duration and channels match the employer's normal practice for local hires; (iii) the rate of post-approval salary or CPF mismatches by employer and by agent.
  - The US approach of suspending an employer's *processing privileges*, rather than prosecuting first, is a proportionate interim lever similar to curtailing work pass privileges.
- **Suggested watchpoints:** (1) publication of OIG audit findings and any recommended control changes for labour certification; (2) any further PERM processing suspensions and the indicators cited; (3) the final PERM rule, particularly the proposed requirement to submit a recruitment report with each application.

### 2.2 Immigration controls and border enforcement

#### CBP launches "Verify My Exit" mobile biometric departure confirmation
- **Jurisdiction:** United States
- **Source:** Reporting on the CBP launch, 2–4 Dec 2026 — VisaVerge https://www.visaverge.com/visa/cbp-launches-voluntary-verify-my-exit-app-feature-southwest/ ; Rustourismnews https://www.rustourismnews.com/2026/12/04/us-introduces-new-biometric-departure-verification-for-travelers-crossing-into-mexico/ (CBP's own release was not directly retrievable)
- **What happened:** On 2 December CBP added "Verify My Exit" to its CBP Link app. Non-citizens leaving through the US–Mexico land border can submit a selfie with geolocation within 24 hours of departure, from at least about three miles outside the US, as evidence of exit. Use is voluntary and free, and sign-in is through Login.gov. It does not change a person's authorised stay. Coverage differs on eligibility: some reports say visa holders, while CBP's FAQ reportedly says any non-citizen.
- **Why it matters:** Land borders have long been a gap in exit records, which matters for overstay detection and status checks. This is a **proven, live deployment** that moves biometric capture onto the traveller's own device, verified against a government identity account.
- **Implications for MOM-style operations:** Exit and presence records matter for post-approval checks, such as whether a pass holder is actually in the country and working, and for dormant-pass detection. Self-submitted device biometrics carry the risk of injection attacks (see Section 4), so any similar design would need liveness checks and protection against virtual-camera feeds. For Singapore, the relevant point is the data-sharing model, where exit data enriches status records, rather than the app itself, given ICA's automated clearance at checkpoints.
- **Suggested watchpoints:** (1) take-up and error and false-match rates, if CBP publishes them; (2) any reported spoofing or abuse; (3) extension to air or northern-border exits.

### 2.3 Document verification and credential fraud

#### UK: Court of Appeal reportedly confirms an endorsement does not stop Home Office genuineness checks — *low confidence on details*
- **Jurisdiction:** United Kingdom
- **Source:** Free Movement headline listing (around 4 Dec 2026) — https://freemovement.org.uk/ ; summarised in an HJT Training news update, 4 Dec 2026 — https://hjt-training.co.uk/uk-immigration-news/4-december-2026/
- **What happened:** Specialist immigration-law media reported a Court of Appeal decision that an endorsement from a designated body does not prevent the Home Office from carrying out its own genuineness assessment. The case name, route (probably a business or talent route) and reasoning **could not be verified** this week because the judgment and article text could not be retrieved.
- **Why it matters (provisional):** If confirmed, the ruling backs the principle that a third-party attestation from an accredited endorser, assessor or certifier supports, but does not replace, the regulator's own credibility assessment.
- **Implications for MOM-style operations:** The principle carries over to reliance on accredited bodies, such as qualification verification providers, professional bodies, and programme sponsors or endorsers for talent passes. Policy and legal guidance should keep MOM's discretion to run independent genuineness checks explicit, even where a trusted third party has endorsed the applicant.
- **Suggested watchpoint:** Obtain the judgment (National Archives Find Case Law) to confirm the route and the reasoning before relying on it.

#### UK: EU Settlement Scheme stops accepting BRPs as identity evidence from 9 December
- **Jurisdiction:** United Kingdom
- **Source:** Legal 500 employer guide, Dec 2026 — https://www.legal500.com/intelligence/united-kingdom/immigration/december-2026-uk-immigration-rule-changes-for-employers
- **What happened:** From 9 December 2026, Biometric Residence Permits (BRPs) will no longer be accepted as identity and nationality evidence in EU Settlement Scheme applications. This is a scheduled step in the UK's move to eVisas only (secondary source; confirm on GOV.UK).
- **Why it matters:** Retiring a legacy physical card removes a document type that is often forged or recycled, but it pushes verification onto online status checks and identity providers. That raises the importance of controls on those digital channels.
- **Implications:** Useful reference for any phase-out of physical pass cards in favour of digital passes: plan for a transition window in which old cards are still presented, and for fraud moving to share-code or account-takeover methods.

---

## 3. Technology and Regulatory Technology Watch

| Item | Jurisdiction | Status | Notes / relevance |
|---|---|---|---|
| CBP "Verify My Exit" selfie-plus-geolocation exit confirmation (live 2 Dec) | US | **Proven deployment** (voluntary) | Mobile biometrics feeding immigration status records; see 2.2. |
| USCIS FDNS acquisition of Sayari corporate-ownership graph platform (forecast award 4 Dec; US$2–5m; via the NASA SEWP V contract vehicle) | US | **Planned procurement — award unconfirmed** | Network analysis of beneficial ownership behind EB‑5 investor petitions. ICE HSI already bought Sayari licences in Sept 2026. Source: DHS acquisition forecast https://apfs-era.dhs.gov/public-view/74201 ; Biometric Update https://www.biometricupdate.com/202611/uscis-turns-to-sayari-to-trace-financial-ties-in-immigration-fraud-investigations . The forecast predates this week; the expected award date falls inside it. **Relevance:** the same technique (linking directors, shareholders, addresses and agents) applies to detecting shell or sham employers and to employer profiling. |
| DHS Remote Identity Validation (RIVR) testing intake for presentation-attack detection and a new deepfake-detection category opens in December | US | **Government test programme** (announced Sept 2026; intake now opening) | Independent government benchmarks of liveness and deepfake detection are a better procurement reference than vendor claims. Biometric Update https://www.biometricupdate.com/202609/dhs-expands-rivr-testing-to-deepfakes-ai-generated-ids |
| 8th Border Management and Identity Conference (BMIC8), Bangkok, 2–4 Dec (IOM/APSCA) | Regional (Asia-Pacific) | Event held; **no outcomes published yet** | Watch for published session material on document examination and identity management. APSCA https://www.apsca.org/events/bmic8/info |
| Entrust 2027 Identity Fraud Report (released 17 Nov — **not new this week**) | Cross-jurisdictional | **Vendor claim** | Reports that injection attacks rose 224% and that "sophisticated" document fraud rose sharply while overall document fraud fell 19%. These figures come from Entrust's own customer traffic and were not independently verified. https://www.entrust.com/company/newsroom/2027-identity-fraud-report |

---

## 4. Emerging Fraud Typologies

**4.1 Insider-facilitated permit fraud (Netherlands) — new this week**
- **What changed:** The IND announced it had ended the employment of a Den Haag staff member after an internal investigation found fraud in a regular residence-permit application. It has not said what the employee did or whether it will file a criminal complaint. This follows the dismissal in May 2026 of a Dutch tax authority employee suspected of tampering with visa and residence-permit forms. Source: IND — https://ind.nl/nl/nieuws/ind-beeindigt-dienstverband-na-schending-integriteitsregels ; NieuwRechts (around 4 Dec) — https://nieuwrechts.nl/114767-ind-ontslaat-eigen-medewerker-om-fraude-met-verblijfsvergunning
- **Likely operational indicators:** one officer handling an unusual share of a particular agent's or employer's cases; approvals that override system risk flags; record edits after a decision; logins to case files outside the officer's assignment; cases approved unusually fast compared with similar cases.
- **Possible control responses:** analytics on officer–case–agent links using existing audit logs; random second-level review of overrides; separation of duties for high-risk approvals; a clear channel for whistleblower reports. In 2024, Dutch media reported that the IND had not investigated strong fraud signals from whistleblowers.

**4.2 Attestation gaming in labour-market tests (US) — reinforced this week**
- **What changed:** The DOL OIG audit (2.1) puts attestation-based labour-market tests under formal audit for the first time in this enforcement cycle.
- **Indicators:** adverts placed only in low-visibility channels or for the minimum period; job requirements tailored to the pre-selected foreign candidate; no record of local applicants being interviewed; the same agent or law firm behind clusters of near-identical adverts.
- **Control responses:** sample and verify fair-consideration evidence after approval; check for text similarity across adverts; compare advert requirements with the hired person's CV.

**4.3 Injection and deepfake attacks on remote identity checks — background, no new official data this week**
- Vendor reports (Entrust, 17 Nov) describe virtual-camera injection overtaking presentation attacks. The new CBP self-capture exit feature shows how fast government workflows are taking on that exposure. For any remote onboarding or self-capture step in work pass processes, confirm that injection-attack detection, not only liveness, is in scope of testing.

---

## 5. Jurisdictional Scan

| Jurisdiction | Material developments this week | Relevance to work pass fraud controls |
|---|---|---|
| **Singapore** | No material development identified this week. The latest MOM press release found was dated 20 Nov; enforcement releases on 17 and 19 Nov (false salary and job-role declarations, Employment Pass/S Pass) predate the window. The myMOM Work Permit eServices expansion went live on 29 Nov, one day before the window. The MOM index could not be scanned directly. | Background only. Re-check the MOM newsroom next week to make up for this week's access gap. |
| **United Kingdom** | Reported Court of Appeal ruling that an endorsement does not stop genuineness checks (details unverified); EU Settlement Scheme stops accepting BRPs from 9 Dec. | Principle of third-party reliance versus regulator discretion; risks when phasing out physical identity documents. |
| **United States** | DOL OIG nationwide H‑1B/PERM audit (4 Dec); CBP Verify My Exit (2 Dec); USCIS Sayari award expected 4 Dec (unconfirmed). | Audit of attestation controls; mobile biometric status evidence; graph analytics for sham-employer detection. |
| **Canada** | No material development identified this week. IRCC fee increases and the 2027 study-permit cap (1 Dec) are not fraud-control developments. | — |
| **Australia** | No material development identified this week. The latest Prohibited Employer Register additions (around 25 Nov) predate the window. | — |
| **Hong Kong** | No material development identified this week. The ImmD press index could not be scanned directly; no December release on forgery or talent-scheme fraud was found through search. | Re-check next week; Top Talent Pass forgery prosecutions are an ongoing background issue. |
| **UAE** | No material development identified this week. MOHRE's GITEX AI showcase covers career guidance, not compliance; the H1 2026 fake-Emiratisation figures are background. | — |
| **Netherlands** | IND dismissed an employee for fraud in a residence-permit application (around 3–4 Dec). | Insider-threat typology; integrity controls on case handling. |

---

## 6. Implications for MOM-style Operations

**(a) Pre-approval controls**
- Review whether fair-consideration and job-advertising attestations are verified or simply accepted. The DOL OIG audit is a ready-made template for this kind of self-assessment.
- Keep MOM's discretion to run independent genuineness checks explicit where a third party has endorsed or verified the applicant or employer.

**(b) Post-approval controls**
- Sample approved cases to compare actual pay (CPF data) and actual role against what was declared, prioritising employers whose adverts look perfunctory.
- Consider whether exit and presence data are being used fully to detect dormant passes and passes held by people no longer in the country.

**(c) Data and analytics**
- Build or extend graph analytics linking employers, directors, shareholders, registered addresses, agents and officers. The US is buying commercial ownership-network data for exactly this purpose.
- Add officer–agent–case link analytics to detect insider facilitation.

**(d) Policy and communications**
- No public communications change is warranted this week.
- If digital passes or remote identity steps expand, plan for fraud shifting to digital channels and specify injection-attack resistance in procurement.

---

## 7. Recommended Follow-up Actions

**Immediate watchpoints**
- Confirm whether the USCIS–Sayari award was made (USAspending.gov) and what it covers.
- Retrieve the UK Court of Appeal endorsement and genuineness judgment and confirm the route and reasoning.
- Re-scan the MOM and Hong Kong ImmD press indexes covering 30 Nov – 7 Dec next week, since direct access failed this week.

**Operational review**
- Run a short internal check, modelled on the DOL OIG audit, of how fair-consideration attestations and declared salaries are verified after approval (sampling rate, hit rate, follow-up actions).

**Data-analytics opportunity**
- Pilot officer–agent–case link analytics on existing audit logs to look for insider-facilitation patterns (proportionate, low-cost, uses data MOM already holds).

**Policy or inter-agency consideration**
- None warranted this week beyond keeping an eye on ICA and MOM exit-data sharing for post-approval presence checks.

---

## 8. Source List

| # | Source | Date | Title | Link |
|---|---|---|---|---|
| 1 | US DOL Office of Inspector General | 4 Dec 2026 | Press release on nationwide audit of H‑1B and PERM programmes | https://www.oig.dol.gov/public/Press%20Releases/OIG-Press-Release-120426.htm |
| 2 | Deccan Herald | Dec 2026 | US launches 'aggressive foreign labour visa fraud audit' of H‑1B, PERM programmes | https://www.deccanherald.com/world/us/us-launches-aggressive-foreign-labour-visa-fraud-audit-of-h-1b-perm-programmes-4243672 |
| 3 | IBTimes UK | Dec 2026 | H‑1B Visa Crackdown: U.S. Labour Department Launches Audit to End 'Rubber-Stamping Certifications' | https://www.ibtimes.co.uk/us-labour-department-h1b-visa-recruitment-audit-1836967 |
| 4 | Federal Register (US DOL) | 17 Nov 2026 (background) | Modernizing the Labor Market Test and Improving Protections for U.S. Workers in the PERM Immigrant Visa Program | https://www.federalregister.gov/documents/2026/11/17/2026-23370/modernizing-the-labor-market-test-and-improving-protections-for-us-workers-in-the-perm-immigrant |
| 5 | Mayer Brown | 17 Sep 2026 (background) | Trump Administration announces new enforcement actions against employers in H‑1B and PERM fraud probes | https://www.mayerbrown.com/en/insights/publications/2026/09/trump-administration-announces-new-enforcement-actions-against-employers-in-h-1b-and-perm-fraud-probes |
| 6 | VisaVerge | Dec 2026 | CBP launches voluntary Verify My Exit app feature | https://www.visaverge.com/visa/cbp-launches-voluntary-verify-my-exit-app-feature-southwest/ |
| 7 | Rustourismnews | 4 Dec 2026 | US introduces new biometric departure verification for travelers crossing into Mexico | https://www.rustourismnews.com/2026/12/04/us-introduces-new-biometric-departure-verification-for-travelers-crossing-into-mexico/ |
| 8 | Free Movement | around 4 Dec 2026 | Endorsement does not stop Home Office genuineness checks, Court of Appeal confirms (headline only) | https://freemovement.org.uk/ |
| 9 | HJT Training | 4 Dec 2026 | Immigration News Update – 4 December 2026 | https://hjt-training.co.uk/uk-immigration-news/4-december-2026/ |
| 10 | Legal 500 | Dec 2026 | December 2026 UK Immigration Rule Changes for Employers | https://www.legal500.com/intelligence/united-kingdom/immigration/december-2026-uk-immigration-rule-changes-for-employers |
| 11 | IND (Netherlands) | around 3–4 Dec 2026 | IND beëindigt dienstverband na schending integriteitsregels | https://ind.nl/nl/nieuws/ind-beeindigt-dienstverband-na-schending-integriteitsregels |
| 12 | NieuwRechts | around 4 Dec 2026 | IND ontslaat eigen medewerker om fraude met verblijfsvergunning | https://nieuwrechts.nl/114767-ind-ontslaat-eigen-medewerker-om-fraude-met-verblijfsvergunning |
| 13 | DHS Acquisition Planning Forecast System | Nov 2026 | Forecast record — USCIS Sayari acquisition | https://apfs-era.dhs.gov/public-view/74201 |
| 14 | Biometric Update | Nov 2026 | USCIS turns to Sayari to trace financial ties in immigration fraud investigations | https://www.biometricupdate.com/202611/uscis-turns-to-sayari-to-trace-financial-ties-in-immigration-fraud-investigations |
| 15 | Biometric Update | Sep 2026 (background) | DHS expands RIVR testing to deepfakes, AI-generated IDs | https://www.biometricupdate.com/202609/dhs-expands-rivr-testing-to-deepfakes-ai-generated-ids |
| 16 | APSCA | 2–4 Dec 2026 | 8th Border Management and Identity Conference (BMIC8) | https://www.apsca.org/events/bmic8/info |
| 17 | Entrust | 17 Nov 2026 (background; vendor) | 2027 Identity Fraud Report | https://www.entrust.com/company/newsroom/2027-identity-fraud-report |
| 18 | Ministry of Manpower (Singapore) | 19 Nov 2026 (background) | Seven individuals and a company charged for false declarations in work pass applications | https://www.mom.gov.sg/newsroom/press-releases/2026/1911-seven-individuals-and-a-company-charged-for-false-declarations-in-work-pass-applications |
| 19 | Ministry of Manpower (Singapore) | 17 Nov 2026 (background) | 13 individuals charged with false declaration offences in work pass applications | https://mom.gov.sg/newsroom/press-releases/2026/1117-13-individuals-charged-with-false-declaration-offences-in-work-pass-applications |
| 20 | Ministry of Manpower (Singapore) | Nov 2026 (background) | From November 2026: apply for a TP, view and update WP holders' particulars and extend IPA | https://www.mom.gov.sg/passes-and-permits/work-permit-for-foreign-worker/enhancements-to-work-permit-eservice-on-mymom-portal/from-november-2026-apply-for-a-tp-view-and-update-wp-holders-particulars-and-extend-ipa |
| 21 | National Tribune (Australia) | around 25 Nov 2026 (background) | Employers sanctioned and named on Prohibited Employer Register for exploiting migrant workers | https://www.nationaltribune.com.au/employers-sanctioned-and-named-on-prohibited-employer-register-for-exploiting-migrant-workers/ |
| 22 | Moving2Canada | Dec 2026 | IRCC increases immigration application fees starting December 1 | https://moving2canada.com/2026/12/ircc-increases-immigration-application-fees-starting-december-1/ |
