# Patient Summary and Health Link: SMART on FHIR

**App:** https://shukri27.github.io/Smart-App/launch.html


**Repository:** https://github.com/Shukri27/Smart-App

**Demo:** [your video link]

Forked from samoanGuy7/Smart-App.

## Start here

1. Open the app link above.
2. On the Patient Login screen, keep **Bret Abdul Hayes** selected and click **Login**. Any password works in this sandbox.
3. Click **Approve** if asked.
4. You're in when you see **My summary** with the patient's name, problems, allergies, medications, immunizations, and results.
5. Scroll to **SMART Health Link** and click **Create health link**. A QR code appears.

## 1. Purpose and what I built

- **Who it's for:** Patients who want a portable copy of their health summary.
- **Problem it solves:** Sharing a record usually means filling out forms again.
- **What I built:** The app builds an International Patient Summary from the sandbox record and creates a scannable SMART Health Link.

## 2. FHIR data retrieval

| Resource | Request | What the app shows |
|---|---|---|
| Patient | `GET Patient/{id}` | Name, gender, birth date, age |
| Condition | `GET Condition?patient={id}&_count=20` | Problems |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=20` | Allergies |
| MedicationRequest | `GET MedicationRequest?patient={id}&_count=20` | Medications |
| Immunization | `GET Immunization?patient={id}&_count=20` | Immunizations |
| Observation | `GET Observation?patient={id}&_count=20` | Results |

The sandbox doesn't implement `Patient/$summary`, so the app assembles the summary in the browser.

## 3. SMART workflow and settings

- **Launch type:** Standalone launch, patient login.
- **FHIR server (iss):** Built at runtime in `launch.html` as `https://launch.smarthealthit.org/v/r4/sim/<encoded settings>/fhir`. The settings select a patient login.
- **Client ID:** my_web_app
- **Scopes:** `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read`. All are read-only.
- **Redirect URL:** `index.html` on the GitHub Pages site.
- **Sign-in and token:** The `fhirclient` library handles the redirect, exchanges the code for an access token using PKCE, and sends the token with each request. The token is kept in session storage, and Sign out clears it.

## 4. What users see when information is missing

- A missing name shows **Name not recorded**. A missing birth date or gender shows **birth date not recorded** or **gender not recorded**.
- A section with no records, or a failed request, shows **None recorded**.
- An empty health link section shows **No information available**.
- The app requests up to 20 records per resource.

## 5. Responsible development

- **Test data:** Synthetic patients from the SMART Health IT sandbox.
- **Access:** The app only reads data and never writes to the server.
- **Health link:** The encrypted summary is uploaded to the public demo server `api.vaxx.link`. The decryption key is in the link, so don't share links publicly. Use synthetic data only.
- **Secrets:** The repository contains no tokens, client secrets, or passwords.

## 6. Kill the Clipboard

Applicable. Patients create a SMART Health Link and QR code to share their summary without re-entering it. The recipient scans the code in the SMART Health Link viewer.

---

# SMART Patient App

A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. The app builds an International Patient Summary from that record and can create a SMART Health Link for it.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows an International Patient Summary and can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan right away.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
