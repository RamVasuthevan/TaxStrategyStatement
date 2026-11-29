# FTSE 100 coverage

Tracks whether each current FTSE 100 constituent's UK tax strategy statement
(Schedule 19, Finance Act 2016) is listed in
[`website/_data/tax_strategy_statement.csv`](../../website/_data/tax_strategy_statement.csv).

Last updated: 2026-11-29.

## Status of this pass

**No rows were added to the CSV in this pass, because none of the candidate
URLs could be opened.** The research environment's network allowlist only
covers hosts used for earlier rows. Every candidate company host listed below
(about 95 hosts) was refused by the egress proxy, so no link could be
downloaded and checked.

The project rule is to add only rows whose link was opened and confirmed.
Every URL below is therefore a **candidate found in web search results**. It
still needs to be opened and checked: does it work, is it the company's own
statement, and is it the latest version? Then it can be added to the CSV.
Candidates come from search results only; none were constructed by hand.

Status key:

- **Candidate**: a direct link to the statement (PDF or a dedicated web page) appeared in search results. Not yet verified.
- **Landing page only**: search found a page that links to or describes the statement, but not the statement's own URL.
- **Not found**: no statement found. The notes say what was searched.

Already present in the CSV: none. No FTSE 100 constituent was in the CSV
before this pass, so there were no existing rows to check for broken links.

## Constituent list

No official constituent list could be downloaded (LSEG, Wikipedia and other
list sites are blocked here). The list below was rebuilt from the FTSE Russell
quarterly review announcements and takeover-deletion notices for March 2025
to October 2026, as reported in search results. It reflects the index after
the September 2026 review and the 1 October 2026 deletions (Schroders and
Beazley, taken over), and before the December 2026 review. That review is
announced on 2 December 2026 and takes effect on 21 December; the indicative
change is Airtel Mobile Commerce in and IG Group out. The least certain names
are Tritax Big Box REIT, Coca-Cola Europacific Partners and Howden Joinery.
Check the list against the official constituent list before relying on it.

Removed during 2026, so not covered here: Ashtead, Hikma, Berkeley,
Mondi, Rightmove, Entain, Persimmon, Beazley and Schroders. Search did turn up
candidate statements for most of them (for example Hikma 2026, Berkeley 2026,
Mondi 2025, Rightmove 2026 and Persimmon Dec 2025), so they could be added
later.

## Companies

| Company | Status | Candidate URL | Notes |
|---|---|---|---|
| 3i Group | Candidate | https://www.3i.com/media/qmwn4ail/3i-tax-approach-final-310324.pdf | YE 31 Mar 2024 version. The landing page https://www.3i.com/sustainability/corporate-citizenship/approach-to-taxation/ reportedly carries a newer FY2026 version. |
| Aberdeen Group | Not found | — | Searched abrdn.com, aberdeeninvestments.com, aberdeenplc.com and the "Standard Life Aberdeen" name. The only tax text found was a "Tax policy" section in the 2025 annual report. |
| Admiral Group | Candidate | https://admiralgroup.co.uk/static-files/b0527df2-4530-43fa-a615-2abf81688d15 | Possibly the 2024 Group Tax Memorandum. Several static-file links showed up without clear years, so check which year this is. Reports page: https://www.admiralgroup.co.uk/investor-relations/results-reports-and-presentations |
| Airtel Africa | Landing page only | https://www.airtel.africa/corporate-governance | "Our tax strategy" section on the governance page. No standalone document found. |
| Alliance Witan | Not found | — | Investment trust. Searched the name plus "tax strategy" and site-searched alliancewitan.com. |
| Anglo American | Landing page only | https://www.angloamerican.com/investors/shareholder-and-other-information/tax | "anglo-american-tax-strategy-december-2025.pdf" is referenced, but its full URL never appeared. Tax and Economic Contribution Report 2025: https://www.angloamerican.com/~/media/Files/A/Anglo-American-Group-v9/PLC/investors/annual-reporting/2025/tax-and-economic-contribution-report-2025.pdf |
| Antofagasta | Not found | — | The 2024 sustainability report points to a tax strategy "on the company's webpage". Site-searched antofagasta.co.uk; no direct link found. |
| Associated British Foods | Candidate | https://abf.co.uk/content/dam/abf/corporate/Documents/About-us/governance/policies/abf-tax-strategy.pdf | Alternative: https://www.abf.co.uk/content/dam/abf/corporate/Documents/About-us/governance/policies/ABF%20plc%20Tax%20Strategy.pdf. One of the two is the FY2025 version; check which. |
| AstraZeneca | Candidate | https://www.astrazeneca.com/content/dam/az/Sustainability/AZ-Approach-To-Taxation.pdf | "Approach to Taxation", December 2025. |
| Auto Trader Group | Candidate | https://plc.autotrader.co.uk/media/2zqlfpe1/at_grouptaxpolicy2026.pdf | Group tax policy, YE 31 Mar 2026. |
| Aviva | Landing page only | https://www.aviva.com/sustainability/reporting/ | The page lists a "Tax Strategy" PDF; its direct URL never appeared. |
| Babcock International | Candidate | https://www.babcockinternational.com/wp-content/uploads/2025/07/Babcock-International-Group-tax-strategy-2025.pdf | 2025 version. |
| BAE Systems | Candidate | https://www.baesystems.com/en/sustainability/sustainability-reporting/fact-sheets/bae-systems-tax-strategy | HTML tax strategy fact sheet. |
| Balfour Beatty | Candidate | https://balfourbeatty.com/investors/governance/tax-strategy | HTML page; the search snippet cites para 16(2), Sch 19. |
| Barclays | Candidate | https://home.barclays/content/dam/home-barclays/documents/investor-relations/reports-and-events/annual-reports/2025/Country-Snapshot-2025.pdf | Country Snapshot 2025, which states that it contains the UK tax strategy required by para 16(2), Sch 19. |
| Barratt Redrow | Candidate | https://www.barrattredrow.co.uk/~/media/Files/B/Barratt-Developments-V2/documents/policies-and-documents/2026-tax-strategy.pdf | 2026, YE 28 Jun 2026. |
| BP | Candidate | https://www.bp.com/api/files/6cqieuqhq4no/master/6T2EBAAoZdVtUKxURoaqkd/46b14913426d998ab16050b141ff767b/bp-tax-report-2025.pdf | bp tax report 2025, which with the Responsible Tax Principles makes up the Sch 19 statement. |
| British American Tobacco | Candidate | https://www.bat.com/content/dam/batcom/global/main-nav/who-we-are/our-corporate-governance-/BATrsquos-approach-to-corporate-taxation-107-kb.pdf | 2023 version, the latest found. See also https://www.bat.com/tax |
| British Land | Candidate | https://www.britishland.com/media/h20bex1d/approach-to-tax-2026.pdf | Our Approach to Tax 2026. |
| BT Group | Candidate | https://www.bt.com/bt-plc/assets/documents/digital-impact-and-sustainability/our-approach/our-policies-and-reports/tax-strategy/bt_tax_strategy_2025.pdf | 2025. |
| Bunzl | Candidate | https://www.bunzl.com/media/vt2lnkws/group-tax-strategy-for-2024-publication.pdf | Search only showed this path on an azurewebsites.net mirror; the bunzl.com equivalent needs checking. FY2024. |
| Burberry Group | Candidate | https://burberryplc.com/company/corporate-governance/tax-strategy | HTML page. |
| Centrica | Candidate | https://www.centrica.com/media/rhkfni2m/tax-strategy-2026.pdf | 2026. |
| Coca-Cola Europacific Partners | Candidate | https://www.cocacolaep.com/assets/Download-centre/CCEP-Approach-to-Tax-2024.pdf | 2024 edition. A 2025 report is reportedly in the download centre. |
| Coca-Cola HBC | Candidate | https://ie.coca-colahellenic.com/content/dam/cch/ie/documents/about-us/landing-page/CCHBCNI%20Tax%20Strategy%20FY25.pdf | UK sub-group statement (Coca-Cola HBC Northern Ireland), FY25. |
| Compass Group | Candidate | https://compass-group.com/content/dam/compass-group/corporate/Who-we-are/Policies/tax-strategy.pdf | Unversioned URL; the snippet covers the year to 30 Sep 2024. |
| Computacenter | Candidate | https://www.computacenter.com/docs/default-source/responsible-business/group_tax_strategy.pdf | Group Tax Strategy, approved Dec 2023 per the snippet. |
| ConvaTec Group | Candidate | https://www.convatecgroup.com/contentassets/7f7d4b2a81fe4fe9be73e0d3ae4bf49d/fy23_tax_strategy.pdf | FY23, the latest found. |
| Croda International | Candidate | https://www.croda.com/mediaassets/files/corporate/governance/croda-international-plc-group-tax-strategy.pdf | Undated. The policies page https://www.croda.com/en-gb/sustainability/reporting-datapack/policies-and-procedures lists a Nov 2025 tax policy. |
| DCC | Not found | — | Searched "DCC plc tax strategy UK", site-searched dcc.ie and ran a Schedule 19 query. Only results announcements and reports came up. |
| Diageo | Candidate | https://www.diageo.com/~/media/Files/D/Diageo-V2/Diageo-Corp/our-business/corporate-governance/code-of-business-conduct/policies-and-standards/diageo-f25-tax-policy.pdf | Tax Policy F25, which meets para 16(2), Sch 19. |
| Diploma | Candidate | https://www.diplomaplc.com/media/vlcow1te/diploma-plc-tax-strategy_may-2026.pdf | May 2026. |
| easyJet | Candidate | https://s203.q4cdn.com/522538739/files/doc_downloads/2026/09/11c-Tax-Strategy-FY26.pdf | FY26, on easyJet's investor-relations CDN. |
| Endeavour Mining | Not found | — | Only the Tax & Economic Contribution Report came up, with no Sch 19 wording. Searched the general web and the company's site. |
| Experian | Candidate | https://www.experianplc.com/media/4671/tax-policy.pdf | Older tax policy page. Tax Report 2025: https://www.experianplc.com/content/dam/marketing/global/plc/en/assets/documents/reports/2025/tax-report-2025.pdf |
| F&C Investment Trust | Not found | — | Searched the general web and fandc.com / columbiathreadneedle.com. Only the manager's (Columbia Threadneedle's) strategy came up. |
| Fresnillo | Candidate | https://www.fresnilloplc.com/media/33zbzk1k/131125-fresnillo-plc-tax-strategy-statement-2025.pdf | 2025, dated 13 Nov 2025. |
| Games Workshop | Not found | — | Searched the general web, the investor.games-workshop.com site and a "Finance Act 2016" query. Only annual reports came up. |
| Glencore | Not found | — | Searched "Glencore UK tax strategy" and site-searched glencore.com with "Schedule 19". Only the Group Tax Policy and payments-to-governments reports came up. |
| GSK | Candidate | https://www.gsk.com/media/qwvenqkb/gsk-tax-strategy.pdf | 2025, Board approved 7 Oct 2025. |
| Haleon | Candidate | https://www.haleon.com/content/dam/haleon/corporate/documents/who-we-are/positions/Haleon-Tax-Strategy-2025.pdf.downloadasset.pdf | 2025. |
| Halma | Candidate | https://www.halma.com/investors/tax-strategy | HTML page, approved 27 Jan 2026. |
| Hiscox | Landing page only | https://www.hiscoxgroup.com/about-hiscox/group-policies-and-disclosures | The 2026 group tax strategy is linked from this page. Old 2018 PDF: https://www.hiscoxgroup.com/sites/group/files/documents/2018-05/Hiscox%20Group%20tax%20strategy.pdf |
| Howden Joinery Group | Candidate | https://www.howdenjoinerygroupplc.com/docs/librariesprovider25/archives/governance/2026-tax-strategy.pdf | 2026. |
| HSBC Holdings | Candidate | https://www.hsbc.com/-/files/hsbc/investors/investing-in-hsbc/all-reporting/group/2025/251223-hsbc-approach-to-tax-2025.pdf | HSBC's approach to tax 2025. |
| IAG | Not found | — | Searched "tax strategy pdf", Schedule 19 / UK subgroup queries and British Airways. Only the UK public country-by-country report came up. A British Airways UK tax strategy may be the relevant document. |
| IG Group | Candidate | https://www.iggroup.com/~/media/Files/I/IG-Group/documents/investors/shareholder-information/regulatory-information/tax-strategy-fy23.pdf | FY23, the latest found. Indicative deletion at the Dec 2026 review. |
| IMI | Candidate | https://www.imiplc.com/sites/imi-corp-rev2/files/2025-04/corporate-tax-strategy-2024.pdf | FY2024. |
| Imperial Brands | Candidate | https://www.imperialbrandsplc.com/content/dam/imperialbrands/corporate/documents/people-and-planet/governance/Tax-Strategy-FY26.pdf | FY26. |
| Informa | Candidate | https://www.informa.com/investors/tax/ | HTML "Tax Approach" page, which says it includes the content required by FA 2016. |
| InterContinental Hotels Group | Candidate | https://www.ihgplc.com/~/media/Files/I/Ihg-Plc/responsible-business/final-approach-to-tax-2026.pdf | Approach to Tax 2026. |
| Intermediate Capital Group | Candidate | https://www.icgam.com/wp-content/uploads/2026/04/ICG-tax-strategy-FY26.pdf | FY26. |
| Intertek | Candidate | https://cdn.intertek.com/www-intertek-com/dms-legacy/INTERTEK+GROUP+TAX+STRATEGY_2020.pdf | 2020, the only version found. |
| Investec | Candidate | https://www.investec.com/content/dam/investor-relations/Investec-plc-and-its-subsidiaries-approach-to-tax.pdf | Undated. A 2025 tax strategy is listed on the UK Pillar III disclosures page. |
| Ithaca Energy | Candidate | https://ithacaenergy.com/about-us/governance/tax-strategy | HTML page. |
| JD Sports Fashion | Candidate | https://www.jdplc.com/esg/governance/tax-strategy/default.aspx | HTML page covering the period to 31 Jan 2026. |
| Kingfisher | Candidate | https://www.kingfisher.com/~/media/Files/K/Kingfisher-Plc/Universal/investors/corporate-governance/tax-governance/Kingfisher%20Tax%20Strategy%20January%202025.pdf | Jan 2025. A Jan 2026 version may be on https://www.kingfisher.com/investors/corporate-governance/tax-governance |
| Land Securities | Landing page only | https://www.landsec.com/en/about/our-commitments/corporate-governance/group-policies-and-governance | FY2025 and FY2026 versions are mentioned, but no direct URL appeared. The latest direct PDF found is from 2021. |
| Legal & General | Candidate | https://group.legalandgeneral.com/media/uj3p00wu/tax-supplement-2025.pdf | Tax supplement 2025, which sets out the group's tax strategy. |
| Lion Finance Group | Not found | — | Only the annual report, which says a UK tax strategy has been adopted. Searched lionfinancegroup.uk, ramad.bog.ge and bankofgeorgiagroup.com. |
| Lloyds Banking Group | Candidate | https://www.lloydsbankinggroup.com/assets/pdfs/sustainability/codes-and-policies/2026/lbg-tax-strategy-2026.pdf | 2026. |
| London Stock Exchange Group | Candidate | https://www.lseg.com/content/dam/lseg/en_us/documents/policies/global-tax-strategy.pdf | Global Tax Strategy at a fixed path (last seen as Dec 2024). |
| LondonMetric Property | Candidate | https://www.londonmetric.com/sites/london-metric/files/2025-05/tax-strategy-paper-march-2025.pdf | FY to 31 Mar 2025. |
| M&G | Candidate | https://www.mandg.com/~/media/Files/M/MandG-Plc/documents/Plc%20policies/2025/mgplc-tax-strategy-09-25.pdf | Sept 2025. |
| Marks and Spencer Group | Candidate | https://corporate.marksandspencer.com/sites/marksandspencer/files/03-2026/Tax%20Policy.pdf | Mar 2026 Tax Policy. Sch 19 wording not confirmed. |
| Melrose Industries | Candidate | https://www.melroseplc.net/media/0ccgiaby/tax-strategy.pdf | Group Tax Strategy, Dec 2025. |
| Metlen Energy & Metals | Candidate | https://www.metlen.com/media/ymnpcdtj/tax_document_2026.pdf | 2026, published under Sch 19. The 2025 version is on metlengroup.com. |
| National Grid | Candidate | https://www.nationalgrid.com/document/561921/download | Tax Strategy March 2026. |
| NatWest Group | Candidate | https://natwestgroup.com/content/dam/natwestgroup_com/natwestgroup/pdf/NatWest-Group-Tax-Strategy-2024.pdf | 2024, the latest PDF found. A 2026 version may be linked from https://www.natwestgroup.com/sustainability/governance-and-responsible-business/tax-responsibilities-and-payments.html |
| Next | Candidate | https://www.nextplc.co.uk/~/media/Files/N/Next-PLC-V2/documents/2025/Next-Tax-Policy-Year-End-Jan-2025.pdf | Year end Jan 2025. |
| Pearson | Candidate | https://plc.pearson.com/sites/pearson-corp/files/2025-12/tax-report-for-2024.pdf | Tax report for 2024, which contains the strategy. |
| Pershing Square Holdings | Not found | — | Guernsey closed-ended fund; probably outside Sch 19. Searched the general web and pershingsquareholdings.com. |
| Phoenix Group Holdings | Candidate | https://thephoenixgroup.com/media/sgbnekn1/tax-strategy.pdf | Undated. Landing page: https://www.thephoenixgroup.com/investors/governance/tax-strategy |
| Polar Capital Technology Trust | Not found | — | Investment trust. Searched polarcapitaltechnologytrust.co.uk, polarcapital.co.uk and the general web. |
| Prudential | Candidate | https://www.prudentialplc.com/content/dam/prudential-plc/investor/results-and-reports/all-reports/2025/prudential-tax-strategy-2025.pdf.coredownload.inline.pdf | Tax Strategy Report 2025. |
| Reckitt Benckiser | Candidate | https://www.reckitt.com/media/bvdpwshr/6338082_tax_strategy_report_2025_v4-1.pdf | 2025. |
| RELX | Candidate | https://www.relx.com/investors/corporate-governance/tax-principles | HTML page covering FY 2026. |
| Rentokil Initial | Candidate | https://www.rentokil-initial.com/~/media/Files/R/Rentokil/documents/responsible-delivery/policies_ch/RI%20Tax%20Strategy%202025.pdf | 2025. |
| Rio Tinto | Candidate | https://www.riotinto.com/-/media/content/documents/invest/reports/taxes-paid-reports/rt-2024-taxes-paid.pdf | 2024 Taxes and Royalties Paid report, which contains the Sch 19 statement for FY2025. A 2025 report exists, but its URL was not found. |
| Rolls-Royce Holdings | Candidate | https://www.rolls-royce.com/~/media/Files/R/Rolls-Royce/documents/sustainability/tax-policy-2025.pdf | Tax policy 2025. |
| Sage Group | Candidate | https://www.sage.com/investors/governance/tax-strategy/ | HTML page for the period ending 30 Sep 2025. |
| J Sainsbury | Candidate | https://corporate.sainsburys.co.uk/media/0h0lryox/24-0253-tax-strategy-report_2025-final-to-publish.pdf | 2025 Tax Strategy and Contribution Report. |
| Scottish Mortgage Investment Trust | Not found | — | Only the manager's (Baillie Gifford's) group tax strategy came up, which is not the trust's own statement. |
| Segro | Candidate | https://www.segro.com/media/kuph5uvo/fy25-tax-strategy-appendix-1-final-oct-2025.pdf | FY25, Oct 2025. |
| Severn Trent | Candidate | https://www.severntrent.com/content/dam/stw-plc/responsibility/tax-strategy.pdf | Fixed URL (last seen as the 2022 version). |
| Shell | Candidate | https://www.shell.com/sustainability/transparency-and-sustainability-reporting/shells-approach-to-tax/uk-tax-strategy.html | HTML UK tax strategy. |
| Smith & Nephew | Candidate | https://smith-nephew.stylelabs.cloud/api/public/content/6c841e781052474a900056713ae5d578?v=be3cb0a4&download=true | Oct 2025. |
| Smiths Group | Candidate | https://www.smiths.com/media/baimlbjw/published-tax-strategy-fy26.pdf | FY26. |
| Spirax Group | Landing page only | https://www.spiraxgroup.com/en/investors/corporate-governance/governance-documents | The page lists a "Group Taxation Strategy" PDF; its URL never appeared. |
| SSE | Candidate | https://www.sse.com/media/530godsj/talking-tax-report-2025.pdf | Talking Tax Report 2025, with the strategy on pp.18–19. |
| St. James's Place | Candidate | https://www.sjp.co.uk/sites/sjp-corp/files/SJP/reports-presentation/2025/Group_Tax_Strategy_2025.pdf | 2025. |
| Standard Chartered | Candidate | https://www.sc.com/en/uploads/sites/66/content/docs/SC-Tax-Strategy-2026.pdf | 2026. |
| Tesco | Landing page only | https://www.tescoplc.com/about/how-we-do-business/our-approach-to-tax | Not confirmed to be the Sch 19 statement. |
| Tritax Big Box REIT | Not found | — | Only a 2020 third-party copy of the RNS (MarketScreener) came up. Searched tritaxbigbox.co.uk, RNS and AIC listings. |
| Unilever | Candidate | https://www.unilever.com/sustainability/responsible-business/responsible-taxpayer/ | HTML page that states it meets para 19(2), Sch 19. |
| United Utilities | Candidate | https://www.unitedutilities.com/globalassets/documents/corporate-documents/tax-strategy-2026.pdf | YE 31 Mar 2026. |
| Vodafone Group | Candidate | https://assets.ctfassets.net/q7ob9vms4z5k/7LA8QchcSp2bVGAtHIuSds/840b72b13489082a2d114cb24e63f3ab/global-policy-tax-risk-management-2023.pdf | 2023 Tax Risk Management policy. A 2026 version is reportedly on https://www.vodafone.com/investors/esg-for-investors/esg-disclosures |
| Weir Group | Not found | — | Searched "Weir Group tax strategy pdf", site-searched global.weir and ran "Group Tax Strategy Schedule 19". |
| Whitbread | Candidate | https://www.whitbread.co.uk/wp-content/uploads/2025/11/FINAL-UK-Tax-Strategy-2025.26.pdf | FY 2025/26. |
| WPP | Candidate | https://res.cloudinary.com/wpp-cloudinary/image/upload/v1778763118/yrosnkhwlsbi8hgwoznp.pdf | Undated PDF on WPP's Cloudinary (the timestamp suggests May 2026). |

## Summary

| | Count |
|---|---|
| Verified and added to CSV | 0 |
| Already present in CSV | 0 |
| Candidate (direct link, unverified) | 78 |
| Landing page only | 7 |
| Not found | 15 |
| **Total** | **100** |

## Next steps

1. Allow the candidate company hosts in the research environment's network
   settings, then open each candidate and check it. Useful checks: HTTP 200, `%PDF` magic or an HTML page, and text containing
   "tax strategy" plus "Finance Act 2016" / "Schedule 19".
2. Add the verified rows to the CSV, sorted.
3. Re-search the "Not found" and "Landing page only" companies. Several
   searches were cut short when the session's web-search budget ran out.
