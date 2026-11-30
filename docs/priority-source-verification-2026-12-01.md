# Priority Official-Source Verification — Evidence and Proposed Data Actions

**Review date:** 2026-12-01  
**Repository:** `26pritamance4/prokolpo-data`  
**Base branch:** `main` at `ee48e70b7a6c6c2690cc76fa32bfc66491b81b27`  
**Production snapshot reviewed:** `schemes.json`, blob `9c976c6cd73891a83abc91a3e174d54dcc9cccce`  
**Status:** Research and proposed changes only. No production scheme record has been modified.

## Scope and interpretation

This pass follows up the four priority concerns from the Prokolpo Bondhu Official Source Register:

1. Annapurna Yojana / Social Registry and the Social Security portal.
2. PMAY-G public information and Awaas+ self-survey routes.
3. Aikyashree application and information routes.
4. WBMDFC's corporate website versus the scholarship application portal.

A source being government-owned does not by itself establish that it is a public application endpoint. The register therefore distinguishes scheme information, departmental references, service catalogues, application portals, and documents.

HTTP responses from web crawlers are recorded only as observations. A 401, 403, timeout, or 502 from a crawler is not proof that every ordinary user is blocked. The PMAY-G 401 and the blank Social Registry screen were also reported by the app owner from the in-app browser.

## Findings and proposed actions

### 1. Annapurna Yojana — Social Registry

**Current record:** `annapurna-yojana`

Current source records:
- Government of West Bengal scheme page: `https://wb.gov.in/government-schemes-details-annaapurna-yojana.aspx`
- Social Registry: `https://socialregistry.wb.gov.in/`

Evidence reviewed:
- The Government of West Bengal scheme page says the Family Level Data Collection form may be submitted at BDO/SDO/KMC Ward offices or online at Social Registry. It was last updated 2026-06-26: <https://wb.gov.in/government-schemes-details-annaapurna-yojana.aspx>.
- Finance Department circular 973-F(eGov), dated 2026-03-12, describes Social Registry as a beneficiary database and says login-based access is provided to designated departmental nodal officers, District Magistrates and BDOs: <https://finance.wb.gov.in/writereaddata/973-F%28eGov%29%202026.pdf>.
- The separate Annapurna Yojana Portal at <https://socialsecurity.wb.gov.in/> displays applicant-status tracking and downloadable Annapurna forms. It also says office-user login is for office users and that content, data, process and operation are owned and maintained by the Government of West Bengal.
- The WCDSW administrative-notice index lists a “Notification for Annapurna Yojana” dated 2026-05-20: <https://wcdsw.wb.gov.in/notice/administrative_notice>. The individual download endpoint triggered a human-verification page during this review, so the PDF itself was not retrieved.

**Interpretation:** The state scheme page names Social Registry as the online application route, while the Finance circular describes the portal's role and access in terms of beneficiary records and government officers. The Social Security portal is demonstrably an official Annapurna status/form information route, but the evidence retrieved here does not establish that it replaces Social Registry as the citizen online-submission route.

**Proposed source additions (candidate records only):**

| Title | URL | source_type | published_or_updated_date |
|---|---|---|---|
| Annapurna Yojana Portal — applicant status and application forms | `https://socialsecurity.wb.gov.in/` | `official_scheme_page` | empty |
| WCDSW administrative notices — includes Notification for Annapurna Yojana | `https://wcdsw.wb.gov.in/notice/administrative_notice` | `official_department_page` | `2026-05-20` |

**Recommended record treatment:**
- Keep the Government of West Bengal scheme page as the primary scheme explanation.
- Keep Social Registry as the online route cited by the scheme page, but flag its user-facing journey for manual confirmation because the app-owner screenshot showed a blank page and the Finance circular describes role-based access.
- Add the Social Security portal as a source for applicant status/forms, not as a confirmed substitute application endpoint.
- Add the WCDSW notice index as corroborating departmental evidence. Do not link to an unverified PDF endpoint.
- Keep the record in review until the online route is successfully tested by a citizen account or confirmed by the implementing department.

### 2. PMAY-G — public information and Awaas+ route

**Current record:** `pmay-gramin`

Current sources include:
- `https://pmayg.dord.gov.in/netiayHome/Home.aspx`
- `https://pmayg.dord.gov.in/netiayHome/about.aspx`
- Awaas+ 2024 SOP PDF at `https://pmayg.dord.gov.in/netiay/writereaddata/Circulars/SOP_AwaasPlus2024.pdf`
- `https://pmayg.gov.in/infoapp.html`

Evidence reviewed:
- The app-owner screenshot showed `401 Unauthorized` on the PMAY-G `pmayg.dord.gov.in` page.
- The Ministry of Rural Development's Awaas+ 2024 SOP, dated 2024-12-27, says the AwaasPlus app can be downloaded via `https://pmayg.nic.in` and provides an Aadhaar face-authenticated self-survey facility for eligible households: <https://pmayg.dord.gov.in/netiay/writereaddata/Circulars/SOP_AwaasPlus2024.pdf>.
- A Ministry of Rural Development press release dated 2024-12-10 also describes Awaas+ 2024 self-survey and assisted-survey functionality: <https://www.pib.gov.in/PressReleasePage.aspx?PRID=2082688&lang=2&reg=48>.
- A PIB release dated 2025-08-05 describes the Awaas+ 2024 app and the AwaasSAKHI companion application: <https://www.pib.gov.in/Pressreleaseshare.aspx?PRID=2152589&lang=2&reg=48>.
- A government training document identifies `https://pmayg.nic.in` as the PMAY-G portal for AwaasSoft: <https://rural.gov.in/sites/default/files/ACBPletterdated25-04-2023.pdf>.

**Interpretation:** PMAY-G's beneficiary identification and survey process is not a simple public web-form application. The official Awaas+ app enables self-survey for eligible households and assisted surveys by pre-registered surveyors. The 401 seen in the in-app browser should not be represented as evidence that the entire government service is unavailable.

**Proposed source additions (candidate records only):**

| Title | URL | source_type | published_or_updated_date |
|---|---|---|---|
| PMAY-G / AwaasSoft official portal (portal and AwaasPlus download route referenced by Ministry documents) | `https://pmayg.nic.in/` | `official_scheme_page` | empty |
| Ministry of Rural Development — Self-Surveys under PMAY-G | `https://www.pib.gov.in/PressReleasePage.aspx?PRID=2082688&lang=2&reg=48` | `official_press_release` | `2024-12-10` |
| Ministry of Rural Development — Introduction of AwaasPlus App under PMAY-G | `https://www.pib.gov.in/Pressreleaseshare.aspx?PRID=2152589&lang=2&reg=48` | `official_press_release` | `2025-08-05` |

**Recommended record treatment:**
- Keep the official SOP PDF and existing government sources.
- Add the PIB releases and the `pmayg.nic.in` route as corroborating sources.
- Do not set `pmayg.nic.in` as a user-facing action destination until it is opened successfully on a normal Android browser/device; the web check returned 502 during this review.
- Keep `apply_online_url` empty. The Awaas+ app is a separate government app and the survey is subject to its official eligibility, authentication and survey rules.
- In the scheme's Bengali application steps, clearly explain the self-survey/assisted-survey distinction and avoid implying that Prokolpo Bondhu accepts or submits PMAY-G applications.

### 3. Aikyashree — scholarship reference and application routes

**Current record:** `aikyashree-scholarship` (currently `needs_review`)

Current source records:
- Government of West Bengal Aikyashree FAQ PDF: `https://wb.gov.in/duare_sarkar/Aikyashree.pdf`
- Bangla Sahayata Kendra services catalogue: `https://bsk.wb.gov.in/v3_services?lang=en`
- WBMDFC site: `https://www.wbmdfc.net/`

Evidence reviewed:
- The Government of West Bengal FAQ describes Aikyashree and gives the legacy portal `www.wbmdfcscholarship.in` for application tracking and applications: <https://wb.gov.in/duare_sarkar/Aikyashree.pdf>. This is an older government FAQ and should not, by itself, be treated as proof of the current session's portal.
- The BSK services catalogue lists “Application for Aikyasree Scholarship” under the Minority Affairs & Madrasah Education Department: <https://bsk.wb.gov.in/v3_services?lang=en>.
- The BSK scheme catalogue lists Aikyashree Scholarship under the same department: <https://bsk.wb.gov.in/v3_all-schemes>.
- A recent WBMDFC-hosted Aikyashree Student Connect page is available under the `dev.wbmdfcscholarship.in` domain: <https://dev.wbmdfcscholarship.in/main/studentconncet>.
- The current dataset's `apply_online_url` is `https://nspwb.wbmdfc.org/`. Secondary sources associate this address with the 2026-27 application cycle, but no authoritative WBMDFC or West Bengal government page linking to that exact address was retrieved in this review. The browser returned 403 when opening the root address, which is not conclusive about ordinary user access.
- The WBMDFC website identifies the corporation and its statutory status: <https://www.wbmdfc.net/>.

**Interpretation:** BSK is an official government-assisted application channel and Aikyashree service directory; it is not itself necessarily the applicant's direct scholarship submission portal. The legacy portal is named by the official FAQ, but that FAQ is older. The current `nspwb.wbmdfc.org` link should remain unconfirmed until WBMDFC or a current official notice confirms it.

**Proposed source additions (candidate records only):**

| Title | URL | source_type | published_or_updated_date |
|---|---|---|---|
| Bangla Sahayata Kendra — Available Schemes (includes Aikyashree Scholarship) | `https://bsk.wb.gov.in/v3_all-schemes` | `official_department_page` | empty |
| Bangla Sahayata Kendra — Services Catalogue (includes Aikyashree application service) | `https://bsk.wb.gov.in/v3_services?lang=en` | `official_department_page` | empty |

**Recommended record treatment:**
- Keep the Aikyashree record as `needs_review`.
- Add the two BSK catalogues as official department/service-directory sources, not as a direct application portal.
- Retain the government Aikyashree FAQ as a scheme reference, but label its portal directions as historical/older information in the verification notes.
- Do not change `apply_online_url` from `https://nspwb.wbmdfc.org/` until WBMDFC confirms the current 2026-27 portal or the owner successfully tests it and captures authoritative confirmation.
- Do not replace the current portal with the older `wbmdfcscholarship.in` URL based only on the older FAQ.

### 4. WBMDFC corporate site versus Aikyashree portal

The current dataset lists `https://www.wbmdfc.net/` as the WBMDFC departmental/corporation source. The site identifies West Bengal Minorities' Development & Finance Corporation and its statutory foundation. It is suitable as a corporation reference, but it is not by itself evidence that its homepage is the current Aikyashree application form.

**Recommended treatment:** Keep the corporate website as `official_department_page`. Keep the Aikyashree student application destination separate and pending current-cycle confirmation. Do not conflate the corporation's homepage, BSK assisted-service catalogue, and scholarship application portal.

## Proposed data update summary

No production JSON changes are included in this review branch. The proposed source additions are:

| Scheme | Candidate additions | Other proposed action |
|---|---:|---|
| Annapurna Yojana | 2 | Retain Social Registry route but keep user-facing access under review; add Social Security portal for status/forms |
| PMAY-G | 3 | Keep `apply_online_url` empty; explain Awaas+ self-survey/assisted survey accurately |
| Aikyashree | 2 | Keep `needs_review`; retain current-cycle URL pending WBMDFC confirmation |
| WBMDFC | 0 | Keep corporation homepage distinct from the scholarship application portal |

The candidate source objects must use the existing exact four-field source shape:
`title`, `url`, `source_type`, `published_or_updated_date`. No schema changes are proposed.

## PIP Path A approval requirement

The repository's `PIP Path A Fidelity Gate` is triggered when a PR changes `schemes.json` or `approved/**`. Its workflow requires the PR candidate's exact `schemes.json` bytes to be accompanied by `approved/approval.txt` and `approved/approval.sig`, validated against the pinned Ed25519 public key in the trusted base workflow. The private signing key is held outside this workspace.

Accordingly, this branch intentionally changes documentation only. It does **not** modify `schemes.json`, bypass the fidelity gate, create or fabricate a signature, or publish a new dataset. Once an operator-generated Path A approval artifact has been created for the final candidate bytes, the approved JSON changes can be submitted through the required gate.

## Verification limits and next operator checks

Before signing a candidate data snapshot, the owner should:
1. Open Social Registry and Social Security from an ordinary Android browser outside the app; record which citizen actions are available.
2. Open `pmayg.nic.in` on Android and confirm it is the government-linked Awaas+ download route.
3. Ask WBMDFC to confirm the current 2026-27 Aikyashree applicant portal and record the official notice or contact response.
4. Re-run the source URL monitor after any confirmed URL changes.
5. Review the exact candidate JSON and sign its raw bytes using the established PIP Path A operator process.

This document is a source-verification proposal, not a claim that every listed site or route has been independently proven reachable to all users.
