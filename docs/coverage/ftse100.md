# FTSE 100 coverage

Tracks whether each current FTSE 100 constituent's UK tax strategy statement
(Schedule 19, Finance Act 2016) is listed in
[`website/_data/tax_strategy_statement.csv`](../../website/_data/tax_strategy_statement.csv).

Last updated: 2026-11-29.

## How entries were verified

Candidate URLs came from web search results; none were constructed by hand.
Each one was downloaded and checked for:

- a working link (HTTP 200);
- the right company and an actual tax strategy statement, normally one that
  cites para 16(2) of Schedule 19, Finance Act 2016;
- the latest version, found by following the company's own tax or governance
  landing page where it loaded.

Several search results were stale or wrong. Old links had moved (Reckitt,
Shell, United Utilities, Whitbread, NatWest, Croda). One PDF turned out to be
another company's (the JD Sports search hit was Belden Inc's UK tax strategy).
Phoenix Group was renamed Standard Life plc. Each of these was resolved to the
company's current, verified document.

Status key:

- **Found**: verified and added to the CSV.
- **Blocked**: the company's site refuses automated requests (Cloudflare, Akamai
  or similar bot protection returning 403 or a challenge page), so the
  candidate below could not be opened and is **not** in the CSV. It needs a
  manual check in a browser.
- **Not found**: no statement found. The notes say what was searched.

Already present in the CSV: none. No FTSE 100 constituent was in the CSV
before this work, so there were no existing rows to check for broken links.

## Constituent list

No official constituent list could be downloaded. The list below was rebuilt
from the FTSE Russell quarterly review announcements and takeover-deletion
notices for March 2025 to October 2026, as reported in search results. It
reflects the index after the September 2026 review and the 1 October 2026
deletions (Schroders and Beazley, taken over), and before the December 2026
review. That review is announced on 2 December 2026 and takes effect on 21
December; the indicative change is Airtel Mobile Commerce in and IG Group
out. The least certain names are Tritax Big Box REIT, Coca-Cola Europacific
Partners and Howden Joinery. Check the list against the official constituent
list.

Removed during 2026, so not covered here: Ashtead, Hikma, Berkeley,
Mondi, Rightmove, Entain, Persimmon, Beazley and Schroders.

## Summary

| | Count |
|---|---|
| Found (verified, added to CSV) | 67 |
| Already present in CSV | 0 |
| Blocked (candidate, site refuses automated access) | 19 |
| Not found | 14 |
| **Total** | **100** |

## Companies

| Company | Status | URL | Notes |
|---|---|---|---|
| 3i Group | Found | https://www.3i.com/media/qmwn4ail/3i-tax-approach-final-310324.pdf | FY ended 31 Mar 2024, the latest direct PDF. The landing page (which may link a newer version) blocks automated access. |
| Aberdeen Group | Not found | — | Searched abrdn.com, aberdeeninvestments.com, aberdeenplc.com and "Standard Life Aberdeen". Only a "Tax policy" section in the 2025 annual report came up. |
| Admiral Group | Blocked | https://admiralgroup.co.uk/static-files/b0527df2-4530-43fa-a615-2abf81688d15 | Site returns 403 (Akamai "Access Denied") to automated requests. |
| Airtel Africa | Found | https://cdn-webportal.airtelstream.net/website/investor/main/pdf/Tax-Strategy-2025.pdf | 2025; linked from the corporate governance page. |
| Alliance Witan | Not found | — | Investment trust. Searched the name plus "tax strategy" and site-searched alliancewitan.com. |
| Anglo American | Found | https://www.angloamerican.com/~/media/Files/A/Anglo-American-Group-v9/PLC/investors/annual-reporting/2023/anglo-american-tax-strategy-december-2023.pdf | Dec 2023; www.angloamerican.com/tax-strategy redirects here. |
| Antofagasta | Found | https://www.antofagasta.co.uk/about-us/corporate-governance/tax-strategy/ | HTML statement; cites Sch 19. |
| Associated British Foods | Blocked | https://abf.co.uk/content/dam/abf/corporate/Documents/About-us/governance/policies/abf-tax-strategy.pdf | 403 "Access Denied" (both candidate URLs). |
| AstraZeneca | Found | https://www.astrazeneca.com/content/dam/az/Sustainability/AZ-Approach-To-Taxation.pdf | Dec 2025; cites para 16(2) Sch 19. |
| Auto Trader Group | Found | https://plc.autotrader.co.uk/media/2zqlfpe1/at_grouptaxpolicy2026.pdf | YE 31 Mar 2026; cites para 16(2) Sch 19. |
| Aviva | Found | https://static.aviva.io/content/dam/aviva-corporate/documents/socialpurpose/pdfs/tax-strategy-2026.pdf | 2026; linked from the sustainability reporting page. |
| Babcock International | Blocked | https://www.babcockinternational.com/wp-content/uploads/2025/07/Babcock-International-Group-tax-strategy-2025.pdf | 403 Forbidden. |
| BAE Systems | Blocked | https://www.baesystems.com/en/sustainability/sustainability-reporting/fact-sheets/bae-systems-tax-strategy | 403. |
| Balfour Beatty | Found | https://www.balfourbeatty.com/investors/governance/tax-strategy/ | HTML statement; cites para 16(2) Sch 19. |
| Barclays | Found | https://home.barclays/content/dam/home-barclays/documents/investor-relations/reports-and-events/annual-reports/2025/Country-Snapshot-2025.pdf | Country Snapshot 2025, which contains the UK tax strategy under para 16(2) Sch 19. |
| Barratt Redrow | Found | https://www.barrattredrow.co.uk/~/media/Files/B/Barratt-Developments-V2/documents/policies-and-documents/2026-tax-strategy.pdf | YE 28 Jun 2026. |
| BP | Found | https://www.bp.com/api/files/6cqieuqhq4no/master/6T2EBAAoZdVtUKxURoaqkd/46b14913426d998ab16050b141ff767b/bp-tax-report-2025.pdf | Tax report 2025 (June 2026), stated to meet para 16(2) Sch 19. |
| British American Tobacco | Blocked | https://www.bat.com/content/dam/batcom/global/main-nav/who-we-are/our-corporate-governance-/BATrsquos-approach-to-corporate-taxation-107-kb.pdf | 403 (also https://www.bat.com/tax). |
| British Land | Found | https://www.britishland.com/media/h20bex1d/approach-to-tax-2026.pdf | "Our approach to tax 2026" (21 Mar 2026). |
| BT Group | Found | https://www.bt.com/bt-plc/assets/documents/digital-impact-and-sustainability/our-approach/our-policies-and-reports/tax-strategy/bt_tax_strategy_2025.pdf | 2025. |
| Bunzl | Found | https://www.bunzl.com/media/vd3b0tgp/group-tax-strategy-for-2026-approved-10122025.pdf | FY2026 (approved 10 Dec 2025); linked from the group tax strategy page. |
| Burberry Group | Blocked | https://burberryplc.com/company/corporate-governance/tax-strategy | Bot "Challenge Validation" page. |
| Centrica | Found | https://www.centrica.com/media/rhkfni2m/tax-strategy-2026.pdf | 2026. |
| Coca-Cola Europacific Partners | Blocked | https://www.cocacolaep.com/assets/Download-centre/CCEP-Approach-to-Tax-2024.pdf | Cloudflare challenge. |
| Coca-Cola HBC | Blocked | https://ie.coca-colahellenic.com/content/dam/cch/ie/documents/about-us/landing-page/CCHBCNI%20Tax%20Strategy%20FY25.pdf | 403 "Access Denied". |
| Compass Group | Blocked | https://compass-group.com/content/dam/compass-group/corporate/Who-we-are/Policies/tax-strategy.pdf | 403 "Access Denied". |
| Computacenter | Found | https://www.computacenter.com/docs/default-source/responsible-business/group_tax_strategy.pdf | Group Tax Strategy; cites Sch 19. |
| ConvaTec Group | Blocked | https://www.convatecgroup.com/contentassets/7f7d4b2a81fe4fe9be73e0d3ae4bf49d/fy23_tax_strategy.pdf | Cloudflare challenge. |
| Croda International | Found | https://www.croda.com/mediaassets/files/corporate/company-policy-download-area/published-tax-compliance-policy--nov-2024.pdf | Group Tax Compliance Policy (Nov 2024), which addresses Sch 19. The URL given by search (group-tax-strategy.pdf) returned 404. |
| DCC | Not found | — | Searched "DCC plc tax strategy UK", site-searched dcc.ie and ran a Schedule 19 query. The dcc.ie homepage and sustainability page have no tax strategy link. |
| Diageo | Found | https://www.diageo.com/~/media/Files/D/Diageo-V2/Diageo-Corp/our-business/corporate-governance/code-of-business-conduct/policies-and-standards/diageo-f25-tax-policy.pdf | F25 tax policy; cites para 16(2) Sch 19. |
| Diploma | Found | https://www.diplomaplc.com/media/vlcow1te/diploma-plc-tax-strategy_may-2026.pdf | For the year ending 30 Sep 2026. |
| easyJet | Found | https://s203.q4cdn.com/522538739/files/doc_downloads/2026/09/11c-Tax-Strategy-FY26.pdf | FY2026. |
| Endeavour Mining | Not found | — | Only the Tax & Economic Contribution Report came up, with no Sch 19 wording. |
| Experian | Found | https://www.experianplc.com/media/4671/tax-policy.pdf | Tax Policy Statement (version 2); cites para 16(2) Sch 19. |
| F&C Investment Trust | Not found | — | Searched the general web and fandc.com / columbiathreadneedle.com. Only the manager's strategy came up. |
| Fresnillo | Found | https://www.fresnilloplc.com/media/33zbzk1k/131125-fresnillo-plc-tax-strategy-statement-2025.pdf | Year ending 31 Dec 2025. |
| Games Workshop | Not found | — | Searched the general web, investor.games-workshop.com and a "Finance Act 2016" query. Only annual reports came up. |
| Glencore | Not found | — | Searched "Glencore UK tax strategy" and site-searched glencore.com with "Schedule 19". No tax strategy link on the homepage. |
| GSK | Found | https://www.gsk.com/media/qwvenqkb/gsk-tax-strategy.pdf | 2025. |
| Haleon | Blocked | https://www.haleon.com/content/dam/haleon/corporate/documents/who-we-are/positions/Haleon-Tax-Strategy-2025.pdf.downloadasset.pdf | 403 "Access Denied". |
| Halma | Found | https://www.halma.com/investors/tax-strategy | HTML statement; cites Sch 19. |
| Hiscox | Found | https://www.hiscoxgroup.com/sites/group/files/documents/2025-12/23247%20-%20Hiscox%20Group%20tax%20strategy%20report%202025_0.pdf | Group tax strategy report 2025; linked from the group policies page. |
| Howden Joinery Group | Found | https://www.howdenjoinerygroupplc.com/docs/librariesprovider25/archives/governance/2026-tax-strategy.pdf | 2026. |
| HSBC | Found | https://www.hsbc.com/-/files/hsbc/investors/investing-in-hsbc/all-reporting/group/2025/251223-hsbc-approach-to-tax-2025.pdf | For the year ended 31 Dec 2025. |
| IAG | Not found | — | Searched "tax strategy pdf", Schedule 19 / UK subgroup queries and British Airways. Only the UK public country-by-country report came up. iairgroup.com also blocks automated access (Cloudflare). |
| IG Group | Found | https://www.iggroup.com/~/media/Files/I/IG-Group/documents/investors/shareholder-information/regulatory-information/tax-strategy-fy23.pdf | FY to 31 May 2023, the latest found. Indicative deletion at the Dec 2026 review. |
| IMI | Blocked | https://www.imiplc.com/sites/imi-corp-rev2/files/2025-04/corporate-tax-strategy-2024.pdf | 403 "Blocked". |
| Imperial Brands | Blocked | https://www.imperialbrandsplc.com/content/dam/imperialbrands/corporate/documents/people-and-planet/governance/Tax-Strategy-FY26.pdf | 403 "Access Denied". |
| Informa | Blocked | https://www.informa.com/investors/tax/ | Cloudflare challenge. |
| InterContinental Hotels Group | Found | https://www.ihgplc.com/~/media/Files/I/Ihg-Plc/responsible-business/final-approach-to-tax-2026.pdf | Year ending 31 Dec 2026. |
| Intermediate Capital Group | Found | https://www.icgam.com/wp-content/uploads/2026/04/ICG-tax-strategy-FY26.pdf | FY2026. |
| Intertek | Found | https://cdn.intertek.com/www-intertek-com/dms-legacy/INTERTEK+GROUP+TAX+STRATEGY_2020.pdf | 2020, the only version found. |
| Investec | Found | https://www.investec.com/content/dam/investor-relations/Investec-plc-and-its-subsidiaries-approach-to-tax.pdf | Year 2024. The IR page (which may link a 2025 version) blocks automated access. |
| Ithaca Energy | Found | https://ithacaenergy.com/about-us/governance/tax-strategy | HTML statement; cites Sch 19. |
| JD Sports Fashion | Found | https://www.jdplc.com/esg/governance/tax-strategy/default.aspx | HTML statement. The q4cdn PDF that search suggested is Belden Inc's UK tax strategy, not JD's. |
| Kingfisher | Found | https://www.kingfisher.com/~/media/Files/K/Kingfisher-Plc/Universal/investors/corporate-governance/tax-governance/Jan-26/Kingfisher%20Tax%20Strategy%20January%202026.pdf | Jan 2026; linked from the tax governance page. |
| Land Securities | Found | https://content.landsec.com/media/ovahng55/tax-strategy-for-31-march-2026.docx | Word document for FY ending 31 Mar 2026; linked from the group policies page. |
| Legal & General | Found | https://group.legalandgeneral.com/media/uj3p00wu/tax-supplement-2025.pdf | Tax supplement 2025, which sets out the group tax strategy. |
| Lion Finance Group | Not found | — | Only the annual report, which says a UK tax strategy has been adopted. Searched lionfinancegroup.uk, ramad.bog.ge and bankofgeorgiagroup.com. |
| Lloyds Banking Group | Blocked | https://www.lloydsbankinggroup.com/assets/pdfs/sustainability/codes-and-policies/2026/lbg-tax-strategy-2026.pdf | The site serves an "Error" page to automated requests. |
| London Stock Exchange Group | Found | https://www.lseg.com/content/dam/lseg/en_us/documents/policies/global-tax-strategy.pdf | Global Tax Strategy issued Dec 2025. |
| LondonMetric Property | Found | https://www.londonmetric.com/sites/london-metric/files/2025-05/tax-strategy-paper-march-2025.pdf | FY ending 31 Mar 2025. |
| M&G | Found | https://www.mandg.com/~/media/Files/M/MandG-Plc/documents/Plc%20policies/2025/mgplc-tax-strategy-09-25.pdf | Tax Strategy (Sept 2025 file). |
| Marks and Spencer | Found | https://corporate.marksandspencer.com/sites/marksandspencer/files/03-2026/Tax%20Policy.pdf | Tax Policy (Mar 2026), the statement M&S publishes to meet its legal duty. |
| Melrose Industries | Found | https://www.melroseplc.net/media/0ccgiaby/tax-strategy.pdf | Dec 2025. |
| Metlen Energy & Metals | Found | https://www.metlen.com/media/ymnpcdtj/tax_document_2026.pdf | 2026. |
| National Grid | Blocked | https://www.nationalgrid.com/document/561921/download | Cloudflare challenge. |
| NatWest Group | Found | https://www.natwestgroup.com/content/dam/natwestgroup_com/natwestgroup/Docs/web-pages/sustainability/NatWest-Group-Tax-Strategy-2026-FINAL.pdf.coredownload.pdf | 2026; linked from the tax responsibilities page. The 2024 PDF from search returned 404. |
| Next | Found | https://www.nextplc.co.uk/~/media/Files/N/Next-PLC-V2/documents/2025/Next-Tax-Policy-Year-End-Jan-2025.pdf | Financial year ending 25 Jan 2025. |
| Pearson | Found | https://plc.pearson.com/sites/pearson-corp/files/2025-12/tax-report-for-2024.pdf | "Our approach to tax 2024", published Dec 2025. |
| Pershing Square Holdings | Not found | — | Guernsey closed-ended fund; probably outside Sch 19. Searched the general web and pershingsquareholdings.com. |
| Polar Capital Technology Trust | Not found | — | Investment trust. Searched polarcapitaltechnologytrust.co.uk, polarcapital.co.uk and the general web. |
| Prudential | Found | https://www.prudentialplc.com/content/dam/prudential-plc/investor/results-and-reports/all-reports/2025/prudential-tax-strategy-2025.pdf.coredownload.inline.pdf | Tax Strategy Report 2025. |
| Reckitt | Found | https://eu-assets.contentstack.com/v3/assets/blt93c8bc7a598af9f0/blt559650489014ddd5/69771ce912384d2f8ef14c36/6338082_tax_strategy_report_2025_v4-1.pdf | 2025 report, hosted on Contentstack and linked from reckitt.com/investors/our-tax-strategy. The reckitt.com/media link returned 404. |
| RELX | Found | https://www.relx.com/investors/corporate-governance/tax-principles | HTML "Tax principles"; cites Sch 19. |
| Rentokil Initial | Found | https://www.rentokil-initial.com/~/media/Files/R/Rentokil/documents/responsible-delivery/policies_ch/RI%20Tax%20Strategy%202025.pdf | 2025. |
| Rio Tinto | Found | https://www.riotinto.com/-/media/content/documents/invest/reports/taxes-paid-reports/rt-2024-taxes-paid.pdf | 2024 Taxes and Royalties Paid report, which contains the Sch 19 statement. |
| Rolls-Royce | Found | https://www.rolls-royce.com/~/media/Files/R/Rolls-Royce/documents/sustainability/tax-policy-2025.pdf | Tax policy 2025; cites para 16(2) Sch 19. |
| Sage Group | Blocked | https://www.sage.com/investors/governance/tax-strategy/ | Cloudflare "Attention Required". |
| Sainsbury's | Found | https://corporate.sainsburys.co.uk/media/0h0lryox/24-0253-tax-strategy-report_2025-final-to-publish.pdf | 2025 Tax Strategy and Contribution Report. |
| Scottish Mortgage Investment Trust | Not found | — | Only the manager's (Baillie Gifford's) group tax strategy came up, and its URL now returns 404. |
| SEGRO | Found | https://www.segro.com/media/kuph5uvo/fy25-tax-strategy-appendix-1-final-oct-2025.pdf | FY25 (Oct 2025). |
| Severn Trent | Found | https://www.severntrent.com/content/dam/stw-plc/responsibility/tax-strategy.pdf | Fixed URL; the current file references 2025. |
| Shell | Found | https://www.shell.com/what-we-do/our-strategy/sustainability/our-approach/tax-transparency.html | "UK Tax Strategy" section of the Tax transparency page; the content was checked via the page data. The search URL returned 404. |
| Smith & Nephew | Found | https://smith-nephew.stylelabs.cloud/api/public/content/6c841e781052474a900056713ae5d578?v=be3cb0a4&download=true | September 2026. |
| Smiths Group | Found | https://www.smiths.com/media/baimlbjw/published-tax-strategy-fy26.pdf | FY26. |
| Spirax Group | Found | https://content.spiraxgroup.com/-/media/engineering/documents/other/spirax-group-tax-strategy-fy-2026-final.ashx?rev=a2581ad557224420894b6c532b1ed6e9&hash=639CFAD16C9F92DF8A399F6786A5F32A | Year ended 31 Dec 2026 (issued 30 Oct 2026); linked from the governance documents page. |
| SSE | Found | https://www.sse.com/media/530godsj/talking-tax-report-2025.pdf | Talking Tax Report 2025, which contains the strategy and cites para 16(2) Sch 19. |
| St. James's Place | Found | https://www.sjp.co.uk/sites/sjp-corp/files/SJP/reports-presentation/2025/Group_Tax_Strategy_2025.pdf | Year ending 31 Dec 2025. |
| Standard Chartered | Found | https://www.sc.com/en/uploads/sites/66/content/docs/SC-Tax-Strategy-2026.pdf | 2026. |
| Standard Life (formerly Phoenix Group) | Found | https://library.standardlife.co.uk/tax-strategy.pdf | Phoenix Group Holdings was renamed Standard Life plc on 24 Feb 2026. Published 23 Jun 2026 for the year ended 31 Dec 2025. The old thephoenixgroup.com links redirect to the homepage. |
| Tesco | Blocked | https://www.tescoplc.com/about/how-we-do-business/our-approach-to-tax | 403 "Access Denied". Landing page only; not confirmed to be the Sch 19 statement. |
| Tritax Big Box REIT | Not found | — | Only a 2020 third-party copy of the RNS (MarketScreener). Searched tritaxbigbox.co.uk, RNS and AIC listings. |
| Unilever | Blocked | https://www.unilever.com/sustainability/responsible-business/responsible-taxpayer/ | 403 "Access Denied". |
| United Utilities | Found | https://www.unitedutilities.com/globalassets/documents/corporate-documents/tax-policy-2026.pdf | 2026 "UK tax policies and objectives", which states it is the para 16(2) Sch 19 strategy. The tax-strategy-2026.pdf from search returned 404. |
| Vodafone | Found | https://www.vodafone.com/~/media/Files/V/vodafone/corp/documents/research-articles/uk-policy-tax-risk-management-public-2026.pdf | 2026, for the year ended 31 Mar 2026; linked from the ESG disclosures page. |
| Weir Group | Not found | — | Searched "Weir Group tax strategy pdf", site-searched global.weir and ran "Group Tax Strategy Schedule 19". |
| Whitbread | Found | https://cdn.whitbread.co.uk/media/2026/07/FINAL-UK-Tax-Strategy-2025.26.pdf | FY 2025/26, at its current cdn.whitbread.co.uk location. The old wp-content URL returned 404. |
| WPP | Found | https://res.cloudinary.com/wpp-cloudinary/image/upload/v1778763118/yrosnkhwlsbi8hgwoznp.pdf | UK Tax Strategy (2026). |

## Next steps

1. Open the **Blocked** candidates in a normal browser, confirm each one, and
   add it to the CSV.
2. Re-search the **Not found** companies. Several searches were cut short when
   the web-search budget ran out.
3. Re-check the constituent list after the December 2026 review (effective 21
   December 2026).
