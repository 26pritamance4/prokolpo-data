# Candidate Dataset Review — Priority Official Source Updates

**Review date:** 2026-12-01  
**Base branch:** `main` at merge commit `d824f44baa8fc21f2a90746d33a866b77f6fb7ab`  
**Base production file:** `schemes.json`, blob `9c976c6cd73891a83abc91a3e174d54dcc9cccce`  
**Candidate file:** `candidates/schemes-priority-source-verification-2026-12-01.json`  
**Purpose:** Prepare a reviewable dataset candidate. This is not a production data update.

## Summary of candidate changes

The candidate preserves the exact production schema and the existing 38 scheme records. It updates only Annapurna Yojana, PMAY-G and Aikyashree source/process/verification data.

| Record | Source entries (before → after) | Verification status (before → after) | Main adjustment |
|---|---:|---|---|
| Annapurna Yojana | 2 → 5 | verified → needs_review | Separate scheme information, Social Registry submission route, Social Security status/form portal and Family Level Data Collection Form. |
| PMAY-G | 4 → 7 | verified → needs_review | Add the Ministry-referenced AwaasPlus route and PIB evidence; explain self-survey and assisted survey; retain empty `apply_online_url`. |
| Aikyashree | 3 → 7 | needs_review → needs_review | Reclassify BSK catalogue as a department/service catalogue; add current 2026–27 portal corroboration, BSK catalogue/notification evidence. |

Candidate snapshot totals: 38 records, 113 source entries, 112 unique source URLs, 30 verified records and 8 needs_review records. No duplicate source URLs were found within an individual scheme. All source objects retain the exact four existing fields and every source URL passes the HTTPS format check.

## 1. Annapurna Yojana

**What the official evidence supports**

- The Government of West Bengal scheme page, last updated 2026-06-26, explicitly says the Family Level Data Collection form can be submitted at BDO/SDO offices or KMC ward offices, and that online applications can be submitted at Social Registry: <https://wb.gov.in/government-schemes-details-annaapurna-yojana.aspx>.
- The separate Government of West Bengal Annapurna Yojana Portal displays Track Applicant Status and links for downloading the Family Level Data Collection form in English, Bengali and Hindi. Its office login is explicitly identified as “for Office user only”: <https://socialsecurity.wb.gov.in/>.
- The English Family Level Data Collection Form is available at <https://socialsecurity.wb.gov.in/public/pdf/Annapurna_Yojana_Family_Level_Data_Collection_Form_English.pdf>.
- The WCDSW administrative-notice index lists an “Annapurna Yojana” notification dated 2026-05-20: <https://wcdsw.wb.gov.in/notice/administrative_notice>.

**Candidate changes**

- Set `official_website` to the Government of West Bengal scheme page rather than duplicating the online submission URL.
- Keep `apply_online_url` as `https://socialregistry.wb.gov.in/`, because the state scheme page explicitly identifies it as the online route.
- Add the Social Security portal, its downloadable Family Level Data Collection Form and the WCDSW administrative notice index to `source[]`.
- Amend Bengali application steps to distinguish online submission (Social Registry), offline submission (BDO/SDO/KMC), and applicant-status/form access (Social Security portal).
- Set the record to `needs_review` because the reviewer evidence supplied by the app owner showed a blank Social Registry page. This is a user-experience/accessibility issue still requiring an ordinary Android browser test; it does not negate the government's published route.

**What still needs device confirmation**

Open `https://socialregistry.wb.gov.in/` in Chrome outside Prokolpo Bondhu and confirm whether a citizen can reach the online submission flow. Separately verify the Track Applicant Status and form-download links at `https://socialsecurity.wb.gov.in/`. Do not use the separate Office User Login for citizens.

## 2. PMAY-G

**What the official evidence supports**

- The Ministry of Rural Development's Awaas+ 2024 SOP describes the Self-Survey facility for eligible households and assisted survey through pre-registered surveyors. It also describes Aadhaar-based e-KYC: <https://pmayg.dord.gov.in/netiay/writereaddata/Circulars/SOP_AwaasPlus2024.pdf>.
- A Ministry of Rural Development PIB release dated 2024-12-10 confirms the Awaas+ 2024 self-survey and assisted-survey facility: <https://www.pib.gov.in/PressReleasePage.aspx?PRID=2082688&lang=2&reg=48>.
- A Ministry of Rural Development PIB release dated 2025-08-05 describes the AwaasPlus App under PMAY-G, its self-survey and assisted-survey features, Aadhaar-based face authentication and household/photo data capture: <https://www.pib.gov.in/Pressreleaseshare.aspx?PRID=2152589&lang=2&reg=48>.
- The Ministry SOP references `https://pmayg.nic.in/` as the AwaasPlus app download route.

**Candidate changes**

- Add `pmayg.nic.in` as an official department reference and add the two Ministry PIB releases as official press-release sources.
- Update the Bengali application steps to explain that PMAY-G beneficiary identification is survey/list based, and that eligible households may use the Awaas+ 2024 mobile app for self-survey or a pre-registered surveyor for assisted survey.
- Keep `apply_online_url` empty. Awaas+ is a separate government mobile app and this record does not establish an open public web-form application.
- Set the record to `needs_review` because the supplied app screenshot and automated checks returned HTTP 401 for the older `pmayg.dord.gov.in` pages, while the Ministry-referenced `pmayg.nic.in` route returned HTTP 502 in automated checks. The official information about the process is corroborated by Ministry/PIB evidence, but the public-facing destinations need device testing.

**What still needs device confirmation**

Open both `https://pmayg.nic.in/` and the current PMAY-G source route in Chrome outside Prokolpo Bondhu. Verify that a normal citizen can reach official information and the Awaas+ download route. Do not invent a web application form or populate `apply_online_url` with the mobile-app download page.

## 3. Aikyashree

**What the official evidence supports**

- The current Bangla Sahayata Kendra services catalogue lists “Application for Aikyasree Scholarship” under Minority Affairs & Madrasah Education Department as a transaction service: <https://bsk.wb.gov.in/v3_services?lang=en>.
- The BSK catalogue also lists Aikyashree in its scheme catalogue: <https://bsk.wb.gov.in/v3_all-schemes>.
- Chief Secretary Notification 352-CS/2020, dated 2020-10-14, states that BSK services are state-funded and provided to citizens at no cost; the service list includes “Application for Aikyashree Scholarship”: <https://bsk.wb.gov.in/download/BSK%20Notification_352-CS_2020%20dated%2014-10-2020.pdf>.
- Hooghly Mohsin College Notice No. 380/2026, dated 2026-11-23, instructs its students to apply for Aikyashree 2026–27 through `https://nspwb.wbmdfc.org/`: <https://hooghlymohsincollege.ac.in/wp-content/uploads/2026/11/AIKYASHREE-SCHOLARSHIP-2026-2027.pdf>.
- The WBMDFC corporate site identifies the corporation as established under the West Bengal Minorities' Development and Finance Corporation Act: <https://www.wbmdfc.net/>.

**Candidate changes**

- Reclassify the BSK service catalogue source from `official_application_portal` to `official_department_page`: it is a catalogue of services delivered through BSK, not the direct scholarship submission portal.
- Add the BSK scheme catalogue and Chief Secretary notification as official department/notification sources.
- Add `https://nspwb.wbmdfc.org/` as the current-cycle applicant portal source, corroborated by the Hooghly Mohsin College notice. Add that institutional notice as a supporting notification source.
- Keep `apply_online_url` at `https://nspwb.wbmdfc.org/`, but retain `needs_review`: the current portal returned HTTP 403 to automated browser access and a direct WBMDFC-issued 2026–27 notice linking this exact domain was not retrieved during this research.
- Keep the WBMDFC corporate homepage separate from the applicant portal. Do not substitute the old `wbmdfcscholarship.in` URL solely on the basis of an older government FAQ.
- The 2026-11-23 college notice has a college-office hard-copy submission window of 2026-11-25 to 2026-11-30. The candidate does not interpret this as a statewide portal deadline or assume that the portal is closed after that date.

**What still needs confirmation**

Ask WBMDFC to confirm the 2026–27 applicant portal and obtain a current WBMDFC-issued notification or an accessible public landing page. WBMDFC's site lists its toll-free number 1800-120-2130 and contact details: <https://www.wbmdfc.net/>.

## 4. Candidate validation

The candidate file was checked for:
- 38 records, preserving the existing production schema and field order.
- 113 total source entries and 112 unique source URLs.
- Exact existing four-field source object shape: `title`, `url`, `source_type`, `published_or_updated_date`.
- No duplicate source URL within the same scheme.
- HTTPS format for all source URLs.
- Wrapper counts consistent with the candidate statuses: 30 verified and 8 needs_review.

URL-format checks do not prove live reachability. Portal status and user-facing access still require manual testing.

## 5. PIP Path A approval — required before production

This branch stores the candidate only at:

`candidates/schemes-priority-source-verification-2026-12-01.json`

It does **not** modify `schemes.json` and does not add approval files. The production fidelity workflow is triggered by changes to `schemes.json` or `approved/**` and verifies an Ed25519 signature over the exact raw candidate bytes against the trusted public key pinned in the base-branch workflow.

Before the candidate can be promoted:
1. Review the exact candidate JSON.
2. Complete the manual Android portal checks listed above.
3. Resolve any corrections and regenerate the candidate bytes.
4. Have the authorised operator run the established PIP Path A signing process using the private key held outside this repository.
5. Submit the exact signed candidate as `schemes.json` with `approved/approval.txt` and `approved/approval.sig` in a separate PR. The PIP Path A Fidelity Gate must pass before merge.

No signature has been created or fabricated by this workflow. No production data, Android app release, or Play Console setting has been changed.
