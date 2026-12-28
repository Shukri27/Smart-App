# CrossChart: Patient Summary with Language and Social Needs (SMART on FHIR)

**App:** https://shukri27.github.io/Smart-App/launch.html

**Repository:** https://github.com/Shukri27/Smart-App

Forked from samoanGuy7/Smart-App, the SMART Patient App starter.

## Start here

1. Open the app link above.
2. On the Patient Login screen, keep **Bret Abdul Hayes** selected and click **Login**. Any password works in this sandbox.
3. Click **Approve** if asked.
4. You're in when you see **Summary** with the patient's name, problems, allergies, medications, immunizations, and results.
5. Open **Access** in the sidebar to see the preferred language, interpreter flag, and social needs.
6. Open **Languages** to see the CrossChart language page.

## 1. Purpose and what I built

- **Who it's for:** Clinicians, care navigators, and interpreters who need a patient's language and social needs quickly.
- **Problem it solves:** Language needs and social factors are often buried in a record, so they get missed.
- **What I built:** I redesigned the summary page and added an access card. It shows the preferred language, flags when an interpreter is recommended, and lists social needs from ICD-10 codes Z55 to Z65 and matching terms. I also added a Languages page with greetings in English, Spanish, French, Arabic, and Somali, five section titles, and a checklist saved in the browser. The SMART sign-in comes from the starter app.

## 2. FHIR data retrieval

| Resource | Request | What the app shows |
|---|---|---|
| Patient | `GET Patient/{id}` | Name, birth date, gender, preferred language |
| Condition | `GET Condition?patient={id}` | Problems, and social needs on the access card |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}` | Allergies |
| MedicationRequest | `GET MedicationRequest?patient={id}` | Medications |
| Immunization | `GET Immunization?patient={id}` | Immunizations |
| Observation | `GET Observation?patient={id}&category=laboratory` | Results |

The app builds the summary in the browser from these requests.

## 3. SMART workflow and settings

- **Launch type:** Standalone launch, patient login.
- **Launch link:** `launch.html` starts the sandbox sign-in and builds the FHIR server URL (`https://launch.smarthealthit.org/v/r4/sim/<encoded settings>/fhir`).
- **Client ID:** `my_web_app`
- **Scopes:** `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read`. All are read-only.
- **Redirect URL:** `index.html` on the GitHub Pages site.

## 4. What users see when information is missing

- A missing name shows **Unknown**. A missing birth date or gender shows **—**.
- A section with no records shows **None recorded**.
- If the record can't load, the page shows **Not signed in** with the error message.

## 5. Responsible development

- The app reads data only and doesn't write to the record.
- It uses only sandbox data, not real patient records.
- Translations are drafts. They should be reviewed by a fluent speaker or a certified medical interpreter before any real use.

## Requirement 1: Working app and clear purpose
- **Intended user:** Clinicians, care navigators, and interpreters who need a patient's language and social needs quickly.
- **Problem:** Language needs and social factors are often buried in a record, so they get missed.
- **Changes from the starter app:** Redesigned summary layout; added an Access card (preferred language, interpreter flag, social needs); added a Languages page (CrossChart) with greetings, section titles, and a saved checklist.
- **Requirement 6:** Not applicable.

## Requirement 2: FHIR data retrieval and use
- **Sandbox:** SMART Health IT sandbox (launch.smarthealthit.org), synthetic patient Bret Abdul Hayes.
- **Requests:** Patient read; Condition, AllergyIntolerance, MedicationRequest, and Immunization filtered by `patient={id}`; Observation filtered by `patient={id}&category=laboratory`.
- **How it's used:** The patient ID from `client.patient.read()` scopes every other request. Condition codes drive the social-needs list. `Patient.communication` drives the preferred language and interpreter flag.

## Requirement 3: SMART workflow and settings
- **Launch type:** Standalone launch with patient login.
- **FHIR server (iss):** `launch.html` builds the sandbox FHIR URL from its launch settings. The client library reads the server's SMART configuration to find the authorization endpoints.
- **Client ID:** `my_web_app`. It identifies the app and is not a secret. The access token is what grants data access, and it's kept in session storage.
- **Scopes:** `launch/patient` (patient context), `openid` and `fhirUser` (who is signed in), and `patient/...read` (read-only access to each resource the app uses).
- **Redirect URI:** `index.html` on GitHub Pages. It must match the redirect configured in `launch.html`.
- **Starting authorization:** `FHIR.oauth2.authorize()` in `launch.html` sends the browser to the sandbox sign-in.
- **Completing authorization:** `FHIR.oauth2.ready()` in `index.html` handles the return, exchanges the code for an access token, and returns a client for authorized requests.

## Requirement 4: Accurate and understandable information
- Missing name shows "Unknown." Missing birth date or gender shows "—." An empty section shows "None recorded."
- "None recorded" means nothing was documented. It does not mean there are no allergies or conditions.

## Requirement 5: Responsible development
- **Synthetic data:** Only the SMART sandbox patient is used.
- **Secrets:** The repository contains no passwords or client secrets. Tokens are held in session storage and cleared on sign out.
- **Limitations:** Read-only. Social needs are detected by ICD-10 codes and keyword matching, so they may miss some cases. Translations are drafts pending review by fluent speakers or certified interpreters.
