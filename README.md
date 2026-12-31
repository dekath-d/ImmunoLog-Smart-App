# ImmunoLog 

A patient-facing **SMART on FHIR R4** app for viewing a vaccination record and sharing it as an encrypted **SMART Health Link** with a QR code. Built with static HTML, CSS and JavaScript (no backend, no build step), hosted on GitHub Pages and connected to the SMART Health IT R4 sandbox.

- **App (deployed):** https://dekath-d.github.io/ImmunoLog-Smart-App/launch.html
- **Repository:** https://github.com/dekath-d/ImmunoLog-Smart-App

## Highlights

- Standard SMART patient standalone sign-in with PKCE and least-privilege read scopes.
- Clean, filterable immunization timeline grouped by vaccine type, with printable summary.
- **Kill the Clipboard** sharing: an encrypted SMART Health Link + QR code the patient can show or scan at a clinic or check-in instead of retyping vaccine history.
- Clear in-app limitations: immunization-only summary, unsigned, demo hosting only.

---

## Launch instructions

A reviewer can launch the app from scratch with these settings — nothing needs to be entered manually.

| Item | Value |
| --- | --- |
| **First URL to open** | https://dekath-d.github.io/ImmunoLog-Smart-App/launch.html |
| **Sandbox / launcher** | SMART Health IT R4 sandbox (`launch.smarthealthit.org`), with its full patient browser at `patient-browser.smarthealthit.org`. No launcher setup is needed: `launch.html` contains the sandbox configuration. |
| **Launch mode** | Patient standalone launch (sandbox launch type `3`), with `skip_login` enabled so the sandbox's 10-patient dropdown is bypassed and any synthetic patient can be chosen. |
| **Settings to enter** | **None.** All configuration is public and already in `launch.html` (see Requirement 3). |
| **Scopes** | `launch/patient openid fhirUser patient/Patient.read patient/Immunization.read` |
| **Redirect URI** | `./index.html` → `https://dekath-d.github.io/ImmunoLog-Smart-App/index.html` |

**Steps, in order:**

1. Open the **first URL** above. You should see **"Choose a patient | ImmunoLog"** with a **Browse patients** button.
2. Click **Browse patients**. If the browser blocks the popup, allow popups for this site and click the button again (otherwise the page shows *"The browser blocked the patient window"*). The **SMART Patient Browser** opens in a new window.
3. In the patient browser, search by name or pick any patient from the list. Open a patient's row and click **Select** (or use the checkbox next to a patient in the list), then click **OK** in the bottom bar of the popup. **Cancel** closes the popup without signing in.
4. The popup closes and `launch.html` shows *"Signing in as …"*, then redirects to the sandbox's **Authorize App Launch** screen. (No password is required because `skip_login` is set; if a demo login appears, any password works for the sandbox's sample users.)
5. Review the requested permissions on **Authorize App Launch** and click **Approve**.
6. The browser returns to `index.html`. **Success looks like this:** the page titled **Patient record | ImmunoLog** shows the patient's name as the heading, a **Patient Information** card with Name, Gender, Birth date and Age, an **Immunization Summary** with grouped vaccine tables, date/type filters, **Print summary**, a **SMART Health Link** section with **Create health link**, and **Sign out** below it.
7. **Try the sharing feature:** click **Create health link**. The status changes from *"Encrypting the summary…"* to *"Hosting the encrypted file…"* to *"Scan this code, or copy the link."* A QR code and a read-only viewer link appear. Scan the QR code with a phone or open the copied link: the **SMART Health Card Viewer** shows the heading **"ImmunoLog Immunization Summary"**, the patient's name and DOB, and their immunization table (Agustín Fonseca has 8 immunizations).
8. **Optional checks:** set **From date**, **To date** or **Vaccine type** and watch the table update; **Clear filters** resets them; **Print summary** expands collapsed vaccine groups for printing; **Sign out** clears the browser session and returns to the sign-in screen. `health.html` confirms static hosting is working.

---

## Requirement 1: Working app and clear purpose

**Who it is for:** patients who want a simple, readable view of their vaccination history and a way to share it with a clinic, school, or employer without retyping it or sending an unverified screenshot. Reviewers can use any synthetic patient in the SMART Health IT sandbox.

**The problem it solves:** immunization records are often spread across providers and hard to reconstruct from memory. ImmunoLog reads the authorized patient's `Patient` and `Immunization` resources, presents them in a compact vaccination timeline, and creates a shareable SMART Health Link + QR code.

**What the user can do:**

- See identity details (name, gender, birth date, calculated age) and all available immunization records grouped by vaccine type with Name, Date, Location, Performer, Status and (when present) Dose Quantity.
- Filter by **From date**, **To date** and **Vaccine type**, or reset with **Clear filters**.
- **Print summary** (collapsed groups open automatically for printing, then restore their previous state).
- **Create health link** to share an encrypted, purpose-specific immunization summary as a link and QR code.
- **Sign out** to clear the browser session.

**Changes from the starter app:** the starter (`SMART Patient App`) requested broad scopes and built a five-resource International Patient Summary (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation); its `launch.html` started sign-in immediately through the sandbox's 10-patient dropdown. ImmunoLog:

- Narrows the app to immunizations (`patient/Patient.read` and `patient/Immunization.read` only) and renames the UI to **ImmunoLog**.
- Replaces the automatic dropdown sign-in with a **patient picker** backed by the full SMART Patient Browser as provided separately, so any sandbox patient can be selected (`skip_login` = 1).
- Adds a grouped, filterable, expandable vaccine table, **Print summary**, **Clear filters**, and clearer empty/error states.
- Adds SMART Health Link + QR sharing with a specific title/label (**"ImmunoLog Immunization Summary"**), LOINC `60591-5` / `11369-6` document structure, and an explicit limitations note.

---

## Requirement 2: FHIR data retrieval and use

FHIR R4 against the SMART Health IT sandbox (`https://launch.smarthealthit.org/v/r4/sim/…/fhir`), which holds **synthetic patients only**. All requests are authenticated `GET` requests using the access token from SMART sign-in.

| Resource | Request in code | How the response is used |
| --- | --- | --- |
| `Patient` | `client.patient.read()` → `GET Patient/{patientId}` (`showPatient()` in `index.html`) | `name` (official name, else first name; `name.text` or given + family), `gender` and `birthDate` fill the Patient Information card; `birthDate` is used to calculate Age in years. The `Patient` is also included in the shared summary. |
| `Immunization` | `readVaccines()` → `GET Immunization?patient={patientId}&_count=100`, following every `Bundle.link` with `relation="next"` until all pages are read | `vaccineCode` labels and groups vaccines; `occurrenceDateTime` / `occurrenceString` supplies the date; `location`, `performer`, `status` and `doseQuantity` fill the table columns. Filtered, sorted (newest `occurrenceDateTime` first) and grouped by vaccine code in `renderTimeline()`. All returned `Immunization` resources are included in the shared summary. |
| `Composition` (created locally, not fetched) | Built by `ipsBundle()` | Titled **"ImmunoLog Immunization Summary"** with LOINC `60591-5` (*Patient summary Document*) and one section, LOINC `11369-6` (*Immunizations*), referencing the patient and immunizations. Added as the first entry of the `Bundle` (`type: "document"`). |
| `Patient` name lookup (display only) | `GET https://r4.smarthealthit.org/Patient/{id}` in `launch.html` `signInAs()` | Unauthenticated, read-only convenience call so the picker page can say *"Signing in as …"* before redirecting. Sign-in continues even if this call fails. Not part of the app's authorized data flow. |

**How the resources relate:** each `Immunization` belongs to the authorized patient through its patient/subject reference, which is why the app queries `Immunization?patient={client.patient.id}`. Inside the shared document Bundle, entries use `urn:uuid:<resource.id>` as `fullUrl`; `Composition.subject` points to `urn:uuid:<patient.id>` and `Composition.section.entry` points to the `urn:uuid` of each `Immunization`. If the server returns no immunizations, the section uses `emptyReason: { text: "No information available" }`.

**Code location:** all FHIR requests and data handling are in `index.html` (`FHIR.oauth2.ready()`, `showPatient()`, `readVaccines()`, `populateTypes()`, `renderTimeline()`, `vaccineRow()`, `ipsBundle()`, `createHealthLink()`); the sandbox `iss` and authorization call are in `launch.html`.

---

## Requirement 3: SMART workflow and settings

**Library:** `fhirclient@3.0.1/bundle/fhir-client.js` (loaded from jsDelivr in both `launch.html` and `index.html`). It performs SMART discovery, PKCE and the authorization-code exchange.

| Component | Value in this app |
| --- | --- |
| Launch type | **Patient standalone** (sandbox launch type `3`). `launchOptions` in `launch.html` is `[3, patientId, "", "AUTO", 1, 0, 0, "", "", "", "", "", "", "", 0, 1, ""]`: slot 2 holds the chosen patient ID and slot 5 (`1`) is `skip_login`, which skips the sandbox's 10-patient login dropdown. |
| FHIR server base URL (`iss`) | Built dynamically in `launch.html` as `https://launch.smarthealthit.org/v/r4/sim/{base64url(JSON.stringify(launchOptions))}/fhir`. `fhir-client` reads `{iss}/.well-known/smart-configuration` for the authorization and token endpoints. |
| Client ID | `my_web_app` — a **public client ID**, not a secret. No client secret is used; PKCE protects the code exchange. It is also not an access token: it only identifies the app, while the access token authorizes the FHIR requests. |
| Scopes | `launch/patient` (return the selected patient as `client.patient.id`), `openid` + `fhirUser` (identity token), `patient/Patient.read` (demographics), `patient/Immunization.read` (vaccinations). All are read-only and match the two resources the app uses. The server may grant fewer or different scopes than requested; the token response lists the granted ones. |
| Redirect URI | `./index.html`, resolved by `fhir-client` to `https://dekath-d.github.io/ImmunoLog-Smart-App/index.html`. The authorization server sends the browser here with the authorization code. It must match the redirect URI registered for the client, so that codes cannot be sent to another site; this sandbox needs no prior registration. |
| Patient selection | `launch.html` opens `https://patient-browser.smarthealthit.org/index.html?config=r4` as a popup configured with `submitStrategy: "manual"` and `outputMode: "id-list"`. On **OK**, the picker posts the chosen patient ID back via `postMessage` (origin-checked), and `launch.html` calls `authorize(patientId)`. |

**Authorization flow:**

1. `launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. The library reads the sandbox's SMART configuration, generates a PKCE `code_verifier` / `code_challenge` and `state` in `sessionStorage`, and redirects to the sandbox authorization endpoint with `patient={patientId}`.
2. The reviewer approves the requested read permissions on **Authorize App Launch**.
3. The sandbox redirects to `index.html?code=…&state=…`.
4. `index.html` calls `FHIR.oauth2.ready()`. The library verifies `state`, exchanges the code plus `code_verifier` at the token endpoint for an access token, and returns a `client`.
5. `client.patient.read()` and `client.request("Immunization?patient=…")` send `Authorization: Bearer <access token>` with each FHIR GET. **Sign out** calls `sessionStorage.clear()` and navigates to `./`.

```mermaid
sequenceDiagram
    autonumber
    participant P as Patient / Reviewer
    participant L as launch.html (GitHub Pages)
    participant PB as Patient Browser (smarthealthit.org)
    participant S as SMART Health IT R4 sandbox
    participant I as index.html (GitHub Pages)
    participant A as api.vaxx.link (SHL demo host)
    participant V as Viewer (viewer.tcpdev.org)

    Note over P,S: Scopes: launch/patient openid fhirUser patient/Patient.read patient/Immunization.read
    P->>L: Open launch.html → click Browse patients
    L->>PB: Popup: SMART Patient Browser (config=r4, outputMode=id-list)
    PB->>L: Select synthetic patient → OK → postMessage(patient ID)
    activate L
    L->>S: FHIR.oauth2.authorize(clientId, scopes, iss, PKCE challenge + state)
    S->>P: Authorize App Launch → Approve
    S->>I: Redirect index.html?code=…&state=…
    activate I
    I->>S: ready(): verify state, exchange code + code_verifier → access token
    I->>S: GET Patient/{id} (Authorization: Bearer)
    activate S
    I->>S: GET Immunization?patient={id}&_count=100 (follow next links)
    S-->>I: Return Patient + Immunization resources
    deactivate S
    I->>I: Render Patient Information + grouped, filterable Immunization Summary
    P->>I: Click Create health link
    I->>I: ipsBundle(): Composition 60591-5 + Patient + Immunizations<br/>CompactEncrypt (alg=dir, enc=A256GCM) + random 32-byte key
    I->>A: POST /api/shl → {id, managementToken}, then POST /api/shl/{id}/file (JWE)
    activate A
    A-->>I: 200 OK — encrypted file hosted
    deactivate A
    Note over A,V: Unsigned (certStatus: none), public demo host — demo only
    I->>P: QR code + viewer URL shlink:/{url,key,label} (key in # fragment)
    deactivate I
    deactivate L
    P->>V: Scan QR / open link → decrypt locally → "ImmunoLog Immunization Summary"
```

---

## Requirement 4: Accurate and understandable information

- **Presentation:** dates and times come straight from FHIR (birth date as `YYYY-MM-DD`; immunization dates from `occurrenceDateTime` or `occurrenceString`). Vaccine rows are grouped under expandable `<details>` headings like *"Influenza, seasonal, injectable, preservative free (5)"*, with "Not recorded" for any missing field and "Not available" for age when no valid birth date exists.
- **Missing data is never presented as "none":**
  - Empty record: *"No immunizations have been recorded or are available to access for <name>."* — explicitly leaves open that records may be missing from the server.
  - Filters exclude everything: *"No immunizations match these filters."*
  - Failed immunization request: identity details stay visible and the status says *"We could not load your immunizations. Please try again later."*
  - Failed sign-in: *"We could not load your patient record. Please sign in again."*
- **Scope of the record shown to the user:** the app only reads `Patient` and `Immunization`. It does **not** show or claim to show a complete medical record (no conditions, allergies, medications, or observations). The sharing section states this directly:
  > *Limitations: this link contains only the patient's identity and immunization records, not a complete medical record. The file is encrypted and the decryption key stays in the link fragment, but the file is unsigned (no certificate) and hosted on a public demo server — for demonstration only, not for real patient data or production use.*
- **Other displayed limitations:** `Composition.type` keeps the LOINC `60591-5` (*Patient summary Document*) and `Composition.title` / SHL `label` are both **"ImmunoLog Immunization Summary"**, so the viewer identifies it as an immunization-focused summary, not a full IPS. Date filters and sorting use `occurrenceDateTime` only (`occurrenceString` values are displayed but not filterable); dose quantity is shown only if at least one record has one.

---

## Requirement 5: Responsible development

- **Synthetic data only:** the app connects exclusively to the SMART Health IT R4 sandbox, whose patients are synthetic. It must not be used with real patient data.
- **Secret protection:** the repository contains no passwords, access tokens or client secrets. `my_web_app` is a public client ID; PKCE secures the code exchange. The access token is held only in the browser tab's `sessionStorage` by `fhirclient.js`, is never written to the repository or exported, and is cleared by **Sign out**. The SHL `managementToken` is kept in memory for the single file upload.
- **Link encryption:** `createHealthLink()` generates a fresh 32-byte random key with `crypto.getRandomValues` and encrypts the FHIR Bundle as a JWE using `jose` (`alg: "dir"`, `enc: "A256GCM"`, `cty: "application/fhir+json"`). The key is placed in the `shlink:/` payload after the `#` fragment, which browsers do not send to servers — so the host only stores ciphertext.
- **Printing:** Patients may print and share their own record — HIPAA's right of access explicitly covers readable paper copies, and HIPAA binds covered entities and business associates rather than patients, so **Print summary** is permitted. If a real clinical deployment printed actual PHI, reasonable safeguards would apply: use a private printer, collect pages immediately, avoid shared devices, and shred or otherwise render paper unreadable before disposal ([HHS disposal guidance](https://www.hhs.gov/hipaa/for-professionals/faq/what-does-hipaa-require-of-covered-entities-when-they-dispose-information/index.html)). Browser printing also passes data to the operating system's print spooler.
- **Implementation limitations:**
  - Read-only scopes (`patient/Patient.read`, `patient/Immunization.read`); no create, update or delete operations.
  - Encrypted files are hosted on the **public demo API** `https://api.vaxx.link/api/shl`, with no uptime or retention guarantee, no passcode, no expiry, and no signature (`certStatus: "none"`). A production deployment would host encrypted files on its own server, sign them, and add passcode/expiry, audit logging and applicable compliance controls (e.g. HIPAA/GDPR) before handling real data.
  - The viewer (`https://viewer.tcpdev.org`), the SHL demo API, and CDN libraries (jsDelivr) are third-party services; the demo depends on their availability.

---

## Requirement 6: Patient-facing "Kill the Clipboard" feature

**Applicable.** ImmunoLog lets a patient share their vaccination record without re-entering or re-typing it:

1. After sign-in, the patient clicks **Create health link** in the **SMART Health Link** section.
2. `ipsBundle()` assembles a FHIR `document` Bundle containing the `Composition` ("ImmunoLog Immunization Summary", LOINC `60591-5` with an Immunizations section `11369-6`), the `Patient`, and all retrieved `Immunization` resources.
3. `createHealthLink()` encrypts the Bundle (AES-256-GCM / `dir`), uploads the ciphertext via the SHL demo API, and builds `shlink:/<base64url({url, key, label})>`. That manifest is turned into a viewer URL (`https://viewer.tcpdev.org/shlink.html#shlink:/…`) and a **QR code** (`qrcodejs@1.0.0`).
4. The patient scans the QR code with a phone or copies the link and sends/shows it at a clinic, school, or check-in. The viewer decrypts it locally with the key from the fragment and displays the patient, DOB, and immunization table along with *"Summary prepared by ImmunoLog"*. **Print summary** provides a paper alternative.

Because the recipient receives the structured record directly, there is no manual transcription of vaccine names and dates and no repeated data entry; the patient chooses exactly what to share (identity + immunizations only), as explained in the in-app limitations note.

---

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Patient picker and SMART standalone sign-in (`FHIR.oauth2.authorize()`), at the repository root. |
| `index.html` | OAuth redirect target and the whole app: patient information, grouped/filterable immunization summary, print view, and SMART Health Link + QR sharing. |
| `health.html` | Static hosting availability check. |
| `.nojekyll` | Serves files as-is on GitHub Pages. |
| `README.md` | This documentation. |

## Publishing your own copy

1. Fork this repository, keeping `.nojekyll`.
2. In **Settings → Pages**, choose **Deploy from a branch**, select your branch and **/(root)**, and save.
3. After a minute or two, open `https://<owner>.github.io/<repo>/launch.html` and follow the launch instructions above.

## References

- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [SMART Patient Browser](https://patient-browser.smarthealthit.org/)
- [SMART Health IT sandbox](https://launch.smarthealthit.org/)
- [International Patient Summary (IPS)](https://hl7.org/fhir/uv/ips/)
