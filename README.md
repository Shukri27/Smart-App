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
