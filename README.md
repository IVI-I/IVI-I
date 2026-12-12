### Matthias Huber

Independent digital marketing and web measurement specialist based in Freiburg, Germany ([flipworks](https://flipworks.de)). Active since 2011 across paid media measurement, server-side tracking, consent architecture, technical SEO, AI search visibility, and high-performance websites.

---

#### Empirical Research & Open Tools

| Repository | Scope | Links |
|---|---|---|
| [`de-tracking-ai-2026`](https://github.com/IVI-I/de-tracking-ai-2026) | Replication package & de-identified 972-site dataset for Germany Google Ads advertiser audit (`FW-TR-2026-01`) | [Zenodo DOI](https://doi.org/10.5281/zenodo.24899638) · [EN Study](https://flipworks.de/en/insights/tracking-consent-ai-study-2026/) · [DE Study](https://flipworks.de/insights/tracking-consent-ai-studie-2026/) |
| [`consent-ai-audit`](https://github.com/IVI-I/consent-ai-audit) | Single-URL CLI, GitHub Action & Agent Skill for pre-consent tracking, Basic/Advanced Consent Mode v2, 19 CMPs, sGTM IP-prefix exposure, `?gclid=` survival, mobile UX, and AI crawler directives | [PyPI](https://pypi.org/project/consent-ai-audit/) · [GitHub Marketplace](https://github.com/marketplace/actions/consent-ai-crawler-audit) · [CLI Docs](https://github.com/IVI-I/consent-ai-audit#usage) · [Agent Skill](https://github.com/IVI-I/consent-ai-audit/blob/main/skills/consent-ai-audit/SKILL.md) |

---

#### Focus Areas

- **Tracking & Consent Architecture:** Server-side GTM (sGTM), WebKit IP-prefix / CNAME exposure, Google Consent Mode v2 (`gcs`/`gcd`), GCLID redirect integrity, CRM offline conversion feedback loops.
- **Technical SEO & AI Search:** Structured data (`Schema.org` JSON-LD), raw-HTML vs. client-side JS rendering parity, AI crawler governance (`robots.txt`, RFC 9309, IETF `aipref`).
- **Paid Media Measurement:** Contribution-margin steering (POAS vs. ROAS) across Google Ads and Meta Ads.
- **Web Engineering:** Static and edge-first web architectures built with Astro and TypeScript.

---

#### Community & Standards

- **HTTP Archive (`wappalyzer`):** Added `consentmanager` CMP detection including first-party CNAME setups (`cmpmngr.host` / `cmpmngr_queryfile`) for global HTTP Archive crawls ([PR #448](https://github.com/HTTPArchive/wappalyzer/pull/448), merged).
- **Schema.org:** Fixed invalid JSON-LD keywords (`@url`, `@lang`) in live `SpecialAnnouncement` and `Book` examples ([PR #5018](https://github.com/schemaorg/schemaorg/pull/5018), merged).
- **IETF `aipref` (`ai-control`):** Submitted empirical deployment data on CDN-prepended duplicate `User-agent: *` groups in `robots.txt` ([field data](https://mailarchive.ietf.org/arch/msg/ai-control/RlfcuUM4v-pAOunBi9xebW2ibdI/) · [RFC 9309 follow-up](https://mailarchive.ietf.org/arch/msg/ai-control/yB86qWqWs0G2O7z9nTy4nWUAuCg/)).
- **HTTP Archive Web Almanac (2025):** German translation of the *Generative AI* chapter ([PR #4560](https://github.com/HTTPArchive/almanac.httparchive.org/pull/4560), pending review).

---

#### Identifiers & Links

- **ORCID:** [0009-0006-9464-7842](https://orcid.org/0009-0006-9464-7842)
- **Zenodo:** [doi:10.5281/zenodo.24899638](https://doi.org/10.5281/zenodo.24899638)
- **Website:** [flipworks.de](https://flipworks.de)
- **LinkedIn:** [linkedin.com/in/mh-matthias-huber](https://www.linkedin.com/in/mh-matthias-huber/)
