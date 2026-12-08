# Official source register

Reviewed December 7, 2026. Recheck live definitions and dates on every run. The API table uses the publisher's dataset metadata read during the package build. Select fields by API name rather than a display label.

| Agency or portal | Route and lookup |
|---|---|
| NYC Planning | [GeoSearch](https://geosearch.planninglabs.nyc/) to resolve address, PAD BBL and BIN. Confirm against [ZoLa](https://zola.planning.nyc.gov/) and PLUTO. |
| NYC Planning and Landmarks | [Zoning Resolution](https://zr.planning.nyc.gov/) for applicable text and effective dates. [LPC designation maps](https://www.nyc.gov/site/lpc/designations/maps.page) for parcel intersection and designation report. |
| Finance (DOF) | [Property portal](https://www.nyc.gov/site/finance/property/property.page) → tax maps, notices, assessment and bills by BBL. Match fiscal year and bill quarter. [Lien-sale information](https://www.nyc.gov/site/finance/property/property-lien-sales.page) supplies list dates; search recorded instruments and tax bills for additional evidence. |
| Finance sales | [Rolling and annualized sales](https://www.nyc.gov/site/finance/property/property-rolling-sales-data.page). Download the borough file, check its first and last coverage month, and combine with historical years when needed. |
| City Register and County Clerk | [ACRIS](https://www.nyc.gov/site/finance/property/acris.page) → Search Property Records → parcel or document ID → image and referenced documents. Covers four boroughs from 1966. [Richmond County Clerk](https://landrec.nycourts.gov/) for Staten Island; document any free-index or image access limits. |
| Buildings (DOB) | [Building history](https://www.nyc.gov/site/buildings/tenant/get-building-history.page) → BIS and DOB NOW; search BIN/address for filings, violations, permits, occupancy, vacate and stop-work orders. A job filed, a permit issued and a job signed off are separate milestones. |
| Housing Preservation and Development (HPD) | [HPD Online](https://www.nyc.gov/site/hpd/about/hpd-online.page) → address, verify building ID, review registration, complaints, violations, charges and litigation. |
| Rent regulation | [NYC Rent Guidelines Board building lists](https://rentguidelinesboard.cityofnewyork.us/resources/rent-stabilized-building-lists/) by borough/year. Follow NYS Homes and Community Renewal's tenant rent-history instructions linked there. Check DOF benefit history and coverage dates. |
| 311, police, fire and marshals | Use the official datasets below. Search dedicated 311 historical releases for pre-2020 queries; check NYPD historic and year-to-date vintages before combining. Deduplicate by complaint number across releases. |
 
## API index

Open the metadata link for field types, last data update and status descriptions. The data link is an endpoint root; add filters before retrieval. Example: append `?bin=1234567` only where the metadata actually names that field `bin`. For parcel component fields check leading zeros and field types. Retain exact filtered URLs. Obtain an aggregate count first; for raw rows order by a verified unique key and page until the distinct-ID count agrees. If freshness or scope is unclear, check the agency portal and disclose the uncertainty.

| Dataset and metadata | Data | Lookup fields or counting unit |
|---|---|---|
| [Primary Land Use Tax Lot Output (PLUTO)](https://data.cityofnewyork.us/api/views/64uk-42ks) | [Rows](https://data.cityofnewyork.us/resource/64uk-42ks.json) | bbl, address, version |
| [Property Valuation and Assessment Data Tax Classes 1,2,3,4](https://data.cityofnewyork.us/api/views/8y4t-faws) | [Rows](https://data.cityofnewyork.us/resource/8y4t-faws.json) | parid, year; read final roll fields |
| [NYC Citywide Rolling Calendar Sales](https://data.cityofnewyork.us/api/views/usep-8jbt) | [Rows](https://data.cityofnewyork.us/resource/usep-8jbt.json) | borough, block, lot, sale_date; check class and area |
| [ACRIS - Real Property Legals](https://data.cityofnewyork.us/api/views/8h5j-fqxa) | [Rows](https://data.cityofnewyork.us/resource/8h5j-fqxa.json) | borough, block, lot → document_id |
| [ACRIS - Real Property Master](https://data.cityofnewyork.us/api/views/bnx9-e6tj) | [Rows](https://data.cityofnewyork.us/resource/bnx9-e6tj.json) | document_id, crfn, doc_type, recorded_datetime |
| [ACRIS - Real Property Parties](https://data.cityofnewyork.us/api/views/636b-3b5g) | [Rows](https://data.cityofnewyork.us/resource/636b-3b5g.json) | document_id, party_type, name; interpret roles by instrument |
| [Housing Maintenance Code Violations](https://data.cityofnewyork.us/api/views/wvxf-dwi5) | [Rows](https://data.cityofnewyork.us/resource/wvxf-dwi5.json) | bbl or buildingid, violationid, currentstatus, class |
| [Housing Maintenance Code Complaints and Problems](https://data.cityofnewyork.us/api/views/ygpa-z7cr) | [Rows](https://data.cityofnewyork.us/resource/ygpa-z7cr.json) | complaint_id versus problem_id, BBL and verified address aliases |
| [DOB Violations](https://data.cityofnewyork.us/api/views/3h2n-5cm9) | [Rows](https://data.cityofnewyork.us/resource/3h2n-5cm9.json) | bin, number, violation_category |
| [DOB ECB Violations](https://data.cityofnewyork.us/api/views/6bgk-3dad) | [Rows](https://data.cityofnewyork.us/resource/6bgk-3dad.json) | bin, ecb_violation_number, balance_due |
| [DOB Complaints Received](https://data.cityofnewyork.us/api/views/eabe-havv) | [Rows](https://data.cityofnewyork.us/resource/eabe-havv.json) | bin, complaint_number, status |
| [DOB NOW: Build – Job Application Filings](https://data.cityofnewyork.us/api/views/w9ak-ipjd) | [Rows](https://data.cityofnewyork.us/resource/w9ak-ipjd.json) | bin, job_filing_number, filing_status |
| [DOB Job Application Filings](https://data.cityofnewyork.us/api/views/ic3t-wcy2) | [Rows](https://data.cityofnewyork.us/resource/ic3t-wcy2.json) | bin__, job__, doc__, job_status_descrp |
| [DOB Permit Issuance](https://data.cityofnewyork.us/api/views/ipu4-2q9a) | [Rows](https://data.cityofnewyork.us/resource/ipu4-2q9a.json) | bin__, job__, permit sequence and issuance |
| [DOB NOW: Build – Approved Permits](https://data.cityofnewyork.us/api/views/rbx6-tga4) | [Rows](https://data.cityofnewyork.us/resource/rbx6-tga4.json) | bin, job and permit identifiers |
| [DOB NOW: Certificate of Occupancy](https://data.cityofnewyork.us/api/views/pkdm-hqz6) | [Rows](https://data.cityofnewyork.us/resource/pkdm-hqz6.json) | bin, c_of_o_number, c_of_o_status |
| [DOB Certificate Of Occupancy](https://data.cityofnewyork.us/api/views/bs8b-p36w) | [Rows](https://data.cityofnewyork.us/resource/bs8b-p36w.json) | bin, occupancy certificate and issue date |
| [DOB Safety Violations](https://data.cityofnewyork.us/api/views/855j-jady) | [Rows](https://data.cityofnewyork.us/resource/855j-jady.json) | bin, violation_number, violation_status |
| [Housing Litigations](https://data.cityofnewyork.us/api/views/59kj-x8nc) | [Rows](https://data.cityofnewyork.us/resource/59kj-x8nc.json) | bbl, litigationid, casestatus, casejudgement |
| [Evictions](https://data.cityofnewyork.us/api/views/6z8x-wfk4) | [Rows](https://data.cityofnewyork.us/resource/6z8x-wfk4.json) | bbl, bin, address, docket_number and executed_date |
| [NYPD Complaint Data Historic](https://data.cityofnewyork.us/api/views/qgea-i56i) | [Rows](https://data.cityofnewyork.us/resource/qgea-i56i.json) | lat_lon, cmplnt_num, cmplnt_fr_dt; disclose location masking |
| [Fire Incident Dispatch Data](https://data.cityofnewyork.us/api/views/8m42-w767) | [Rows](https://data.cityofnewyork.us/resource/8m42-w767.json) | zipcode, incident_datetime, distinct starfire_incident_id |
| [311 Service Requests from 2020 to Present](https://data.cityofnewyork.us/api/views/erm2-nwe9) | [Rows](https://data.cityofnewyork.us/resource/erm2-nwe9.json) | bbl, incident_address, unique_key, created_date |
| [OATH Hearings Division Case Status](https://data.cityofnewyork.us/api/views/jz4z-kudi) | [Rows](https://data.cityofnewyork.us/resource/jz4z-kudi.json) | borough/block/lot or summons ticket_number; check formatting and agency |
| [Individual Landmark and Historic District Building Database (Map)](https://data.cityofnewyork.us/api/views/7mgd-s57w) | [Map](https://data.cityofnewyork.us/d/7mgd-s57w) | interactive map; inspect designation report and boundaries |
