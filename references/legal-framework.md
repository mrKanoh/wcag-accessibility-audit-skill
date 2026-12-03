# Legal framework

Key jurisdictions, the laws and technical standards they cite, EN 301 549 versions, the EAA, and what to do when a law fixes WCAG 2.1. General information, not legal advice.

## Legal Framework

Compliance is often mandatory. This is general information, not legal advice: confirm the current text with the official source or a lawyer. Rows marked "verified" were checked against official sources on 2026-11-15 or 2026-12-02 (see `verified_on` in the CSV, which also says what could not be confirmed in each row); Israel is still not re-verified. Key jurisdictions:

| Region | Law | Standard | Applies to | Status |
|--------|-----|----------|------------|--------|
| 🇺🇸 USA (federal) | Section 508 (36 CFR part 1194) | WCAG 2.0 A and AA | Federal ICT | Compliance since 2018-01-18 (verified) |
| 🇺🇸 USA (state/local govt) | ADA Title II, DOJ web rule (2024) | WCAG 2.1 AA | State and local government web content and mobile apps | **2027-04-26** (50,000+ people); **2028-04-26** (under 50,000 and special districts); dates extended by DOJ in April 2026 (verified) |
| 🇺🇸 USA (private) | ADA Title III | No technical standard in DOJ rules; DOJ guidance cites WCAG as helpful guidance | Public accommodations | Case law and settlements; the Title II rule does not apply (verified) |
| 🇪🇺 EU | EAA (Directive (EU) 2019/882) | EN 301 549 is the intended harmonised standard | B2C products & services | **Applies since 28 Jun 2025** (Art. 31(2)); Art. 32 transitional measures, including: a period ending 28 Jun 2030 for providers to keep using products lawfully used for similar services before 28 Jun 2025; service contracts agreed before that date continue without alteration until they expire, at most until 28 Jun 2030; self-service terminals (if the Member State allows) until the end of their economically useful life, never more than 20 years after entry into use (verified) |
| 🇪🇺 EU | Web Accessibility Directive (2016/2102) | EN 301 549 v3.2.1 (cited by Decision (EU) 2021/1339) | Public sector websites & apps | In force (Decision (EU) 2021/1339 verified; Directive text not re-read) |
| 🇬🇧 UK | Equality Act + PSBAR 2018 | WCAG 2.2 AA (per GOV.UK guidance) | Public sector | In force (verified) |
| 🇲🇽 Mexico | Acuerdo de Disposiciones generales de accesibilidad Web (DOF 2015-12-03) | WCAG, level AA minimum (version not named) | Federal public administration | In force from 2015-12-04; later reforms not confirmed (verified) |
| 🇨🇦 Canada | ACA | No binding web standard in force today; an amendment (SOR/2025-255, not yet in force) adds CAN/ASC - EN 301 549 | Federal entities | Verified 2026-12-02 |
| 🇨🇦 Ontario | AODA (O. Reg. 191/11 s. 14) | WCAG 2.0 AA (except 1.2.4 and 1.2.5) | Public + large organizations (50+ employees) | Verified 2026-12-02 |
| 🇦🇺 Australia | DDA + Digital Experience Policy | Latest WCAG (no version or level named in the Digital Inclusion Standard) | Government digital services | Verified 2026-12-02 |
| 🇧🇷 Brazil | LBI (Lei 13.146) art. 63 + eMAG | art. 63 names no WCAG; eMAG 3.1 is based on WCAG 2.0 | Companies with a presence in Brazil + government sites | Verified 2026-12-02 |
| 🇨🇱 Chile | Ley 20.422 + Decreto 1 (2015) | Decree names no WCAG version or level | Government (Administración del Estado) | Verified 2026-12-02 |
| 🇪🇸 Spain | RD 1112/2018 (WAD transposition) | Harmonised standards cited in the Official Journal; EN 301 549 V1.1.2 as fallback in the text | Public sector | Verified 2026-12-02 |
| 🇫🇷 France | RGAA 4.1.2 + Loi 2005-102 art. 47 | EN 301 549 V2.1.2; WCAG 2.1 A and AA via RGAA | Public + companies above 250 M EUR turnover | Verified 2026-12-02 |

Mexico: NOM-034-STPS-2016 is a workplace safety norm for workers with disabilities, not a web standard.

> Full table with enforcement, notes, `source_url` and `verified_on`: `data/legal-framework.csv`
> Search: `python scripts/search.py legal --jurisdiction "Chile"`

**EN 301 549 versions.** v3.2.1 (2021-03) points to WCAG 2.1 A and AA and is the version cited under the Web Accessibility Directive. ETSI published **v4.1.1 on 2026-09-02**, which moves the web requirements to WCAG 2.2 A and AA. A harmonised standard gives a presumption of conformity under the EAA only once its reference is published in the Official Journal of the EU; as of 2026-11-15 that is not confirmed for v4.1.1 (or for any version under Directive 2019/882), and a EUR-Lex search of legal acts on 2026-12-02 found no citation after Decision (EU) 2021/1339. The National Disability Authority of Ireland says the citation in the Official Journal "is currently expected on 16 December 2026" (a forecast, not confirmed) and that V3.2.1 applies until then. Do not say v4.1.1 already gives a presumption of conformity.

**EAA**: the Directive **applies since 28 June 2025** to digital products and services for EU consumers (e-commerce, banking, transport, e-books, streaming), with a microenterprise exemption for services and the Art. 32 transitional measures, which include: a period ending 28 June 2030 during which providers may keep providing services with products they lawfully used for similar services before 28 June 2025; service contracts agreed before that date, which continue without alteration until they expire (at most until 28 June 2030); and self-service terminals, which may stay in use until the end of their economically useful life and never more than 20 years after entry into use if the Member State allows it. Check national transposition. Companies selling only to other businesses (B2B) are generally outside its consumer-facing scope; check the Directive and national law.

**When a law fixes WCAG 2.1** (for example the US Title II rule), meet that version as the legal floor. Because WCAG 2.2 conforms to 2.1 (W3C), building to 2.2 AA satisfies it; the only criterion not carried over is 4.1.1 Parsing, which 2.2 removed; the WCAG 2.1 change log says 4.1.1 "should be considered as always satisfied for any content using HTML or XML" ([WCAG 2.1](https://www.w3.org/TR/WCAG21/)). Say which version applies to each requirement.
