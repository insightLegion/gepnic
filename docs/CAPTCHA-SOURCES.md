# Sources behind a captcha or an OTP (2026-12-10)

This list tells which captcha and OTP gates the lab can pass and collect behind.
It uses two lists:

- the data-rich list at india.s1d.me (16,880 sites, column `wall`);
- the source catalogue (`planned-sources`, 140 sources, column `access`).

## The rule

- A captcha may be solved (lab decisions, 2026-10).
- A login, an OTP, a token gate or a bot check is not passed. A sustained HTTP 403 or 429 stops the job until a person checks it.
- An OTP goes to a phone or an e-mail address, so no model can read it. A source that asks for an OTP is not collected.
- The privacy boundary applies also behind a captcha. Do not collect records about private individuals.

## Totals in the data-rich list

| `wall` | Sites |
|---|---|
| captcha | 1,451 |
| login | 2,716 |
| OTP | 0 (no site records an OTP as its wall) |

Of the 1,451 captcha sites:

- 285 are public;
- 147 are mixed (some pages need a login);
- 295 also need a login;
- 724 are district court sites with no access value.

## 1. Can be read now with this family's model

The family's model reads the GePNIC captcha with no change (13 of 17 first answers accepted, uktenders, 2026-12-10). `ng.py` uses it.

| Source | Sites | Status |
|---|---|---|
| GePNIC portals in `data/gepnic_portals.json` (P01) | 45 | 37 answered with the new front end. 6 give HTTP 403 and stay stopped. |
| PMGSY tender portals (`pmgsytenders*.gov.in`, `pmgsytenders*.nic.in`) | 33 | The same new front end. They are not in the registry and no family collects them. Each needs a registry entry and a hub project. |
| GePNIC "Debarment List" page (P02, D01) | 1 on each portal | It is in the new menu (`/DebarmentList`). Check its call and whether it needs a captcha. |

## 2. Captcha only, public data: a new model is necessary

Each site uses a different captcha image. This model reads only the GePNIC image.
A new model needs about 500–2,000 labelled images of that site's captcha.
This repository has no training script, so a new model starts with one.

Start with the sources that link to tenders, firms or government bodies:

| Source | Catalogue | Sites | Data | Note |
|---|---|---|---|---|
| eCourts district courts (S3WaaS court sites, `services.ecourts.gov.in`) | J04 | 724 | case status, orders | One captcha for each search. Collect only cases where a company or a government body is a party. |
| e-Jagriti consumer commissions | J07 | 1 | case status, cause lists, judgments | The same party limit. |
| Bihar eProc 2.0 (`eproc2.bihar.gov.in`) | P10 | 1 | tenders and bids | Not GePNIC: a different captcha. |
| GST taxpayer search | F10 | 1 | firm name, status, registration date | One captcha for each GSTIN or PAN. Look up only GSTINs that are already in tender or GeM records. |
| EPFO establishment search | F15 | 1 | establishment, employees, payments | One captcha for each search. |
| DGFT importer-exporter code | F17 | 1 | IEC holder details | Check first. The catalogue marks the captcha as not sure. |
| FSSAI licences (FoSCoS) | F18 | 1 | licence holders | Check first. The catalogue marks the captcha as not sure. |
| Udyam verification | F12 | 1 | MSME registration | Check first. Some Udyam pages ask for an OTP. Stop if the search asks for one. |
| Jal Jeevan Mission dashboards (`ejalshakti.gov.in`) | G08 | 1 | tap connections, schemes by district | |
| Panchayat audit reports (`auditonline.gov.in`) | none | 1 | audit reports and status | Mixed: some pages need a login. |
| Trade and price statistics (`ppac.gov.in`, `agriexchange.apeda.gov.in`, `fcainfoweb.nic.in`, `ftddp.dgciskol.gov.in`) | none | 4 | prices, trade figures | Context data for price checks. Low priority. |
| Vahan and Sarathi analytics (`analytics.parivahan.gov.in`) | none | 1 | registration counts | Only the counts. Do not collect records of persons or vehicles. |

## 3. Not collected: login, OTP or bot check

| Source | Gate |
|---|---|
| 295 captcha sites that also need a login (for example pollution consent systems `*ocmms.nic.in`, state land MIS) | login |
| NeVA assembly content systems (`cms*.neva.gov.in`, 38 sites) | login |
| AgriStack farmer registries (12 sites) | login |
| MCA company and director search (F06) | bot check (blocked from the lab) |
| Asian Development Bank documents | Cloudflare bot check |
| IREPS railway tenders (P11) | Check. The lab's IREPS vendor tool is on hold because it needs a person to sign in. |
| GePNIC portals with HTTP 403 (arunachaltenders, ddtenders, dnhtenders, mizoramtenders, nagalandtenders, sikkimtender) | HTTP 403 |

## 4. Not collected: private individuals

These sites need only a captcha, but their records are about private individuals:

- land records and property deeds, for example jamabandi, bhulekh, entebhoomi and `igrsup.gov.in`;
- electoral roll search (`electoralsearch.eci.gov.in`);
- ration card and PDS beneficiary lists;
- vehicle and driving licence lookups for one person.

## Not checked

- Only the GePNIC captcha was tested. The captcha type of each source in section 2 comes from the two lists, not from a test.
- An OTP can appear after the captcha. Before a family starts, test its search once by hand.
