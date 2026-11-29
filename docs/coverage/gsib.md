# G-SIB coverage

UK tax strategy statements (Schedule 19, Finance Act 2016) for the banks on the
Financial Stability Board's list of Global Systemically Important Banks (G-SIBs).

## Source list

- **List:** FSB *2026 list of global systemically important banks (G-SIBs)*
- **Published:** 25 November 2026 (uses end-2025 data; next update due November 2027)
- **Banks:** 29, the same institutions as the 2025 list. BNP Paribas moved up to
  bucket 3 and MUFG moved down to bucket 1.
- **Caveat:** www.fsb.org was not reachable from the session that wrote this file
  (blocked by the environment's network policy). The date and membership come from
  web-search results that cite the FSB release
  (https://www.fsb.org/2026/11/fsb-publishes-2026-g-sib-list/) and from secondary
  reports of it. Check them against the FSB annex.

## Status key

- **Present:** already in `website/_data/tax_strategy_statement.csv`. Link checked.
- **Candidate (unverified):** web search returned a likely UK tax strategy URL, but
  the URL could not be opened because the environment's network policy blocks the
  host. **Not added to the CSV.** Open it and confirm before adding.
- **Not found:** no UK tax strategy statement for the bank's UK banking entities
  turned up in search.

Checked 2026-11-29.

## Summary

| Status | Count |
| --- | --- |
| Present (already in CSV) | 3 |
| Added (verified) | 0 |
| Candidate (unverified, not added) | 21 |
| Not found | 5 |
| **Total** | **29** |

## Banks

| Bank | Status | URL / notes |
| --- | --- | --- |
| JPMorgan Chase | Present | https://jpmorganchaseco.gcs-web.com/static-files/905465df-1459-4977-9abd-679bbf7fb7b4. The site answered HTTP 403 to a scripted request (bot protection on the site, not the proxy), so the link was not confirmed broken and was left unchanged. Search shows this file covers the year ending 31 Dec 2024. A possibly newer file at https://jpmorganchaseco.gcs-web.com/static-files/82b5cae1-16c4-4a95-b5c5-d3dbf65d4130 is unverified. |
| Goldman Sachs | Present | https://www.goldmansachs.com/disclosures/gs-uk-tax-strategy.pdf. HTTP 200, PDF, "Goldman Sachs' UK Tax Strategy", dated December 2025. |
| Royal Bank of Canada | Present | https://www.rbc.com/_assets-custom/includes/uk-tax-strategy.html. HTTP 200, page titled "RBC - UK Tax Strategy". |
| HSBC | Candidate | https://www.hsbc.com/-/files/hsbc/investors/investing-in-hsbc/all-reporting/group/2025/251223-hsbc-approach-to-tax-2025.pdf ("HSBC approach to tax 2025"; earlier editions state they include the Schedule 19 UK tax strategy). |
| Barclays | Candidate | https://home.barclays/content/dam/home-barclays/documents/investor-relations/reports-and-events/annual-reports/2024/Country-Snapshot-2024.pdf (Country Snapshot 2024, contains a "UK tax strategy" section; no standalone document found). Index: https://home.barclays/citizenship/our-reporting-and-policy-positions/country-snapshot |
| Standard Chartered | Candidate | https://www.sc.com/en/uploads/sites/66/content/docs/SC-Tax-Strategy-2026.pdf (search snippet cites para 16(2) Sch 19 FA 2016). |
| Bank of America | Candidate | https://business.bofa.com/content/dam/flagship/uk/about-us/BAC-UK-Tax-Strategy.pdf |
| Citigroup | Candidate | https://www.citigroup.com/rcs/citigpa/akpublic/storage/public/uk_tax_strategy.pdf (indexed title says 2023; snippet says it covers the year ended 31 Dec 2025). |
| Morgan Stanley | Candidate | https://www.morganstanley.com/content/dam/msdotcom/global-offices/united-kingdom/Morgan-Stanley-UK-Tax-Strategy-2024.pdf (latest edition found). |
| Wells Fargo | Candidate | https://www.wellsfargo.com/assets/pdf/cib/global-services/emea/uk-tax-strategy.pdf (snippet: UK sub-group, year ended 31 Dec 2025). |
| Bank of New York Mellon | Candidate | https://www.bny.com/content/dam/bnymellon/documents/pdf/csr/bny-global-tax-strategy-2025.pdf (global strategy with a UK appendix; snippet says it satisfies Sch 19). |
| State Street | Candidate | https://www.statestreet.com/web/disclosures-and-disclaimers/uk/uk-tax-strategy-2024.pdf (latest edition found). |
| BNP Paribas | Candidate | https://www.bnpparibas.co.uk/en/legal-privacy/bnp-paribas-uk-tax-strategy/ (snippet: republished December 2025). |
| Groupe Crédit Agricole | Candidate | https://www.credit-agricole.com/pdfPreview/204905 (snippet: group UK tax strategy for FY ending 31 Dec 2024, covers Crédit Agricole CIB). |
| Groupe BPCE | Candidate | https://natixis.groupebpce.com/wp-content/uploads/2024/12/Natixis-UK-Tax-Strategy-for-2026.pdf (Natixis UK Tax Strategy for 2026). |
| Société Générale | Candidate | https://www.societegenerale.co.uk/en/legal-information/group-tax-strategy (UK Group Tax Strategy, snippet dated December 2025). |
| Deutsche Bank | Candidate | https://investor-relations.db.com/files/documents/documents/2026/Tax-Strategy-2026-Deutsche-Bank.pdf (snippet cites para 16(2) Sch 19 FA 2016). |
| ING | Candidate | https://assets.ing.com/m/5985f17cd5d6605a/original/ING-Tax-Strategy-for-the-UK-2026.pdf |
| Santander | Candidate | https://www.santander.co.uk/about-santander/sustainability/taxation-strategy (Santander UK taxation strategy page; snippet lists a 2024 PDF as the latest). |
| Mizuho FG | Candidate | https://www.mizuhogroup.com/binaries/content/assets/pdf/emea/who-we-are/corporate-governance/mizuho-group-uk-tax-strategy-fy23.pdf (FY ending 31 Mar 2024; may be superseded). Index: https://www.mizuhogroup.com/emea/who-we-are/governance/mizuho-international-plc-legal-and-compliance/legal-disclosures |
| Toronto-Dominion Bank | Candidate | https://www.tdsecurities.com/tds/document/TDBG-UK-Tax-Strategy |
| ICBC | Candidate | https://v.icbc.com.cn/userfiles/Resources/ICBC/haiwai/ICBCLondon/download/2024/Tax_Strategy.pdf (ICBC London Branch and ICBC (London) plc; latest edition found). |
| Bank of China | Candidate | Index page https://www.boc.cn/uk/aboutus/ab5/ lists "Bank of China UK Sub-Group Tax Strategy 2025". The direct PDF URL for 2025 was not found. |
| China Construction Bank | Candidate | Notices page https://eu.ccb.com/lng/london/old/en/notice/index.shtml (lists tax strategy updates 2021-2024). PDFs such as https://eu.ccb.com/lng/attachDir/2025/04/2025042822482130352.pdf appeared in results but could not be identified with certainty. |
| Agricultural Bank of China | Not found | Searched "Agricultural Bank of China UK limited tax strategy". Only Companies House entries for ABC London Branch (FC034858) turned up. |
| Bank of Communications | Not found | Searched "Bank of Communications London branch UK tax strategy". It is listed as an adopter of HMRC's Code of Practice on Taxation for Banks, but no strategy document was found. |
| Mitsubishi UFJ FG | Not found | Searched "MUFG UK tax strategy statement" and "MUFG Bank London branch UK tax strategy". Only other MUFG entities turned up: Mitsubishi UFJ Trust and Banking London branch (https://www.tr.mufg.jp/english/pdf/tax_strategy.pdf, which names MUFG Bank Ltd as a member of the "MUFG UK Tax Group"; worth checking), MUFG Investor Services and MUFG Asset Management UK. |
| Sumitomo Mitsui FG | Not found | Searched "SMBC Sumitomo Mitsui UK tax strategy statement". Only SMBC Aviation Capital (UK) and the SMFG group tax policy turned up; nothing for SMBC's UK banking entities. |
| UBS | Not found | Searched "UBS UK tax strategy statement" and "UBS UK tax strategy Schedule 19 UBS AG London branch". A snippet says https://www.ubs.com/uk/en.html lists a "UBS UK Tax Strategy - December 2025" PDF, but no direct URL was found. |

## Hosts needed to verify the candidates

Allow these hosts in the environment's network settings, then re-run the check:

`www.fsb.org`, `www.hsbc.com`, `home.barclays`, `www.sc.com`, `business.bofa.com`,
`www.citigroup.com`, `www.morganstanley.com`, `www.wellsfargo.com`, `www.bny.com`,
`www.statestreet.com`, `www.bnpparibas.co.uk`, `www.credit-agricole.com`,
`natixis.groupebpce.com`, `www.societegenerale.co.uk`, `investor-relations.db.com`,
`assets.ing.com`, `www.santander.co.uk`, `www.mizuhogroup.com`, `www.tdsecurities.com`,
`v.icbc.com.cn`, `www.boc.cn`, `eu.ccb.com`, `www.ubs.com`, `www.tr.mufg.jp`
