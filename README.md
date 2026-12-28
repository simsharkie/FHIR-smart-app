# ClearScript — SMART on FHIR Patient Application

ClearScript is a patient-facing SMART on FHIR application designed to improve medication literacy, simplify access to personal health information, and support communication between patients and healthcare providers.

The application connects to the SMART Health IT R4 sandbox and retrieves synthetic patient information using SMART on FHIR authorization. Patients can review prescriptions, explore medication instructions, access personalized health information, prepare for healthcare appointments, and share selected health information through MedPass.

**Live Application:** https://simsharkie.github.io/FHIR-smart-app/

**GitHub Repository:** https://github.com/simsharkie/FHIR-smart-app

---

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Main application interface, OAuth redirect target, FHIR data retrieval, medication dashboard, scheduling, patient profile, and MedPass functionality. |
| `launch.html` | Initiates the SMART on FHIR patient standalone launch using `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting health check to verify GitHub Pages availability. |
| `.nojekyll` | Allows GitHub Pages to serve application files without Jekyll processing. |
| `README.md` | Application documentation, launch instructions, technical implementation, and limitations. |

---

## Launch Instructions

ClearScript is hosted on GitHub Pages and requires no local installation or additional software configuration.

### Application URLs

| Page | URL |
| --- | --- |
| Application homepage | https://simsharkie.github.io/FHIR-smart-app/ |
| Patient sign-in | https://simsharkie.github.io/FHIR-smart-app/launch.html |
| OAuth redirect page | https://simsharkie.github.io/FHIR-smart-app/index.html |
| Health check | https://simsharkie.github.io/FHIR-smart-app/health.html |
| SMART Health IT Sandbox | https://launch.smarthealthit.org/ |

### Launch Configuration

| Setting | Configuration |
| --- | --- |
| Sandbox | SMART Health IT R4 Sandbox |
| FHIR Version | R4 |
| Launch Mode | Patient Standalone Launch |
| Authentication | SMART on FHIR OAuth 2.0 |
| Client ID | `my_web_app` |
| Redirect URI | `https://simsharkie.github.io/FHIR-smart-app/index.html` |
| JavaScript Library | FHIR Client JS 3.0.1 |
| Hosting | GitHub Pages |
| Patient Data | Synthetic patient records |

All required configuration settings are predefined within `launch.html`. Reviewers do not need to manually configure the SMART Launcher, register an application, or enter a client secret.

### Steps to Launch

1. Open https://simsharkie.github.io/FHIR-smart-app/ in a web browser.
2. Click **Sign in to the demo**.
3. The application redirects to the SMART Health IT R4 sandbox.
4. Select a synthetic patient from the patient dropdown menu.
5. Leave the prefilled demonstration password unchanged. If prompted, enter a fictional demonstration password.
6. Click **Login**.
7. Review the requested permissions on the authorization screen.
8. Click **Approve**.
9. Wait for the browser to redirect back to ClearScript.
10. Explore the personalized dashboard, medications, schedule, profile, and MedPass features.

For demonstration purposes, **Mr. Bret Abdul Hayes** is a suitable synthetic patient with populated prescription information, if available in the sandbox.

### Expected Successful Launch

Following successful authentication and authorization, the application should display:

- A personalized greeting containing the selected patient's name.
- A medication dashboard populated with available prescription information.
- A searchable and filterable medication list.
- A medication schedule.
- Patient demographics, allergies, and medical conditions.
- Available health measurements.
- Personalized educational resources.
- Appointment preparation and MedPass functionality.

The information displayed depends on the selected synthetic patient's available health records.

### Troubleshooting

- If authorization is denied, return to the homepage and restart the sign-in process.
- If a resource fails to load, use the available retry option.
- If a patient has limited clinical information, select another synthetic patient.
- If the application does not load, verify GitHub Pages availability using the health check URL.
- If the sandbox is temporarily unavailable, retry at a later time.

---

## Requirement 1: Working Application and Clear Purpose

### Application Purpose

ClearScript was developed to help patients better understand their prescribed medications and personal health information through an accessible, patient-centered interface.

Patients managing multiple prescriptions may experience difficulty understanding medical terminology, remembering medication instructions, tracking prescription information, and communicating their health history during healthcare appointments.

ClearScript addresses these challenges by organizing electronic health information into a personalized and understandable digital experience.

### Intended Users

The application is designed for:

- Patients managing multiple prescriptions.
- Patients who experience difficulty understanding medical terminology.
- Individuals seeking easier access to their health information.
- Patients preparing for healthcare appointments.
- Patients who want to share selected health information with healthcare providers.

### Main Application Features

| Feature | Description |
| --- | --- |
| Personalized Dashboard | Displays a personalized greeting and relevant medication information. |
| My Medications | Allows patients to search, filter, and review prescription records. |
| Medication Details | Presents available medication names, dosage information, frequency, and recorded instructions. |
| Medication Schedule | Organizes available prescription instructions into a calendar-based interface. |
| Patient Profile | Displays patient demographics, allergies, and medical conditions. |
| Health Measurements | Displays selected clinical observations, including blood pressure and cholesterol. |
| Educational Resources | Provides medication education and personalized recommended reading. |
| Appointment Preparation | Allows patients to organize concerns, medication discrepancies, and questions for healthcare providers. |
| MedPass | Creates patient-selected digital health summaries and SMART Health Links. |
| Accessibility Settings | Supports appearance preferences, contrast settings, and reduced motion. |

### Improvements Beyond the Starter Application

The original starter application provided SMART on FHIR authentication, a patient summary, and SMART Health Link sharing functionality.

ClearScript expands upon this foundation through the following improvements:

- A redesigned patient-facing interface and custom branding.
- A personalized medication dashboard.
- Searchable and filterable prescription records.
- Individual medication detail pages.
- An interactive medication schedule.
- Personalized educational resources.
- Clinical measurement displays.
- Appointment preparation tools.
- Patient-controlled health information selection.
- Enhanced digital health summary and sharing functionality.
- Additional accessibility and appearance preferences.
- Improved missing information and error handling.

These enhancements extend the starter application into a patient-centered medication management and health literacy tool.

**Supporting File:** [index.html](index.html)

---

## Requirement 2: FHIR Data Retrieval and Use

### FHIR Sandbox

ClearScript connects to the [SMART Health IT R4 Sandbox](https://launch.smarthealthit.org/) using synthetic patient records.

The application retrieves patient-specific clinical information through an authorized SMART on FHIR client.

### FHIR Resources Retrieved

ClearScript actively retrieves five FHIR resource types.

| FHIR Resource | Information Retrieved | Application Use |
| --- | --- | --- |
| `Patient` | Name, birth date, gender, and demographic information. | Personalized dashboard and patient profile. |
| `MedicationRequest` | Prescriptions, medication names, dosage instructions, and prescription status. | Medication dashboard, medication details, and schedule. |
| `AllergyIntolerance` | Recorded allergies and intolerances. | Patient allergy information and health summaries. |
| `Condition` | Recorded medical conditions and diagnoses. | Patient health background and personalized information. |
| `Observation` | Selected clinical measurements. | Blood pressure and cholesterol displays. |

### FHIR Resource Configuration

The application defines the resources to retrieve within `index.html`.

    const sections = {
        Patient: "your profile",
        MedicationRequest: "your medications",
        AllergyIntolerance: "your allergies",
        Condition: "your conditions",
        Observation: "your readings"
    };

The following loop calls the `loadSection()` function for each resource type using the authorized FHIR client.

    for (const type of Object.keys(sections))
        loadSection(client, type);

This allows the application to retrieve and process each category of patient information independently.

**Supporting Code:**

- [FHIR Resource Definitions — index.html, Lines 2332–2336](index.html#L2332-L2336)
- [Resource Loading Loop — index.html, Line 2516](index.html#L2516)

### Patient-Specific FHIR Requests

The authenticated patient's identifier is obtained through:

    patientId = client.patient.id;

The application uses this identifier to construct patient-specific search requests.

    const query = new URLSearchParams({
        patient: patientId
    });

This ensures that search requests are associated with the patient selected during authorization.

### FHIR Request Examples

The following examples represent the request patterns generated by the application. `{patientId}` represents the authorized patient's identifier.

| Resource | FHIR Request |
| --- | --- |
| Patient | `GET Patient/{patientId}` |
| MedicationRequest | `GET MedicationRequest?patient={patientId}` |
| AllergyIntolerance | `GET AllergyIntolerance?patient={patientId}` |
| Condition | `GET Condition?patient={patientId}` |
| Observation | `GET Observation?patient={patientId}&code={codes}` |

Patient demographic information is retrieved using:

    const patient = await client.patient.read();

Other clinical resources are retrieved through the authorized client's request function.

    const bundle = await client.request(
        next.href,
        { pageLimit: 1 }
    );

The FHIR server returns a Bundle containing matching resources. The application processes each entry and follows additional pagination links when available.

### Relationships Between FHIR Resources

The Patient resource provides the central patient context. Other clinical resources reference the associated patient.

| Resource | Patient Reference |
| --- | --- |
| `MedicationRequest` | `subject.reference` |
| `AllergyIntolerance` | `patient.reference` |
| `Condition` | `subject.reference` |
| `Observation` | `subject.reference` |

ClearScript additionally validates returned patient references against the authorized patient identifier.

    const ref = localReference(
        (type === "AllergyIntolerance"
            ? row.patient
            : row.subject)?.reference
    );

    if (ref.replace(/\/_history\/[^/]+$/, "")
        !== "Patient/" + patientId)
        throw new Error();

This validation provides an additional safeguard against displaying clinical information belonging to a different patient.

### Processing Retrieved Information

Retrieved prescription records are stored and passed into application display functions.

    prescriptions = rows;

    showMedications();
    refresh();

The `showMedications()` function updates the medication interface, while `refresh()` updates related dashboard information.

### Clinical Measurements and LOINC Codes

ClearScript uses standardized LOINC codes to identify relevant clinical observations.

| Measurement | LOINC Code |
| --- | --- |
| Blood Pressure Panel | `85354-9` |
| Systolic Blood Pressure | `8480-6` |
| Diastolic Blood Pressure | `8462-4` |
| HDL Cholesterol | `2085-9` |
| LDL Cholesterol | `13457-7` |

Using standardized clinical terminology allows the application to identify specific measurements within the patient's available observation records.

**Supporting Code:**

- [Clinical Measurement Codes — index.html, Lines 588–596](index.html#L588-L596)
- [FHIR Search and Patient Validation — index.html, Lines 2378–2408](index.html#L2378-L2408)
- [FHIR Data Retrieval and Processing — index.html, Lines 2434–2496](index.html#L2434-L2496)
- [Authorized Patient Context — index.html, Lines 2504–2508](index.html#L2504-L2508)

---

## Requirement 3: SMART on FHIR Workflow and Settings

ClearScript implements the SMART on FHIR OAuth 2.0 authorization-code workflow using the FHIR Client JavaScript library.

The application obtains authorized access to patient information through the SMART Health IT sandbox.

### SMART JavaScript Library

The application uses FHIR Client JS version 3.0.1.

    <script
      src="https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js">
    </script>

The library manages SMART configuration discovery, authorization redirects, authorization-code exchange, access-token management, and authorized FHIR requests.

### Launch Type

ClearScript uses a patient standalone launch.

The patient independently opens the application through GitHub Pages and initiates authentication by selecting the sign-in button.

The SMART simulator configuration specifies a patient standalone launch through the following launch options.

    var launchOptions = [
      3, "", "", "AUTO",
      0, 0, 0,
      "", "", "", "", "", "", "",
      0, 1, ""
    ];

The value `3` identifies the patient standalone launch mode within the SMART Health IT simulator.

Patient context is established during authorization.

### FHIR Server Base URL (iss)

The `iss` parameter identifies the FHIR server base URL.

    var sandboxIss =
      "https://launch.smarthealthit.org/v/r4/sim/"
      + btoa(JSON.stringify(launchOptions))
        .replace(/=+$/g, "")
        .replace(/\+/g, "-")
        .replace(/\//g, "_")
      + "/fhir";

The application dynamically constructs the SMART Health IT R4 simulator URL using encoded launch configuration settings.

The SMART JavaScript library uses this address to discover the server's SMART authorization configuration through an endpoint such as:

    {FHIR_BASE_URL}/.well-known/smart-configuration

Compatible FHIR capability metadata can also support endpoint discovery.

The discovered configuration identifies the authorization endpoint and token endpoint required to complete the OAuth workflow.

### Client ID

    clientId: "my_web_app"

The client ID publicly identifies ClearScript to the authorization server.

| Credential | Purpose |
| --- | --- |
| Client ID | Public identifier representing the application requesting access. |
| Client Secret | Confidential credential used by applications capable of securely storing secrets. |
| Authorization Code | Temporary, single-use code exchanged for an access token. |
| Access Token | Temporary credential authorizing access to permitted FHIR resources. |

ClearScript is a browser-based public client hosted on GitHub Pages. It does not embed a client secret.

### Requested Scopes

The application requests the following SMART authorization scopes.

| Scope | Purpose |
| --- | --- |
| `launch/patient` | Requests patient context during the standalone launch. |
| `openid` | Requests OpenID Connect authentication and an identity token. |
| `fhirUser` | Requests the authenticated user's FHIR identity. |
| `patient/Patient.read` | Allows retrieval of patient demographic information. |
| `patient/AllergyIntolerance.read` | Allows retrieval of recorded allergies and intolerances. |
| `patient/Condition.read` | Allows retrieval of medical conditions. |
| `patient/MedicationRequest.read` | Allows retrieval of prescriptions and medication instructions. |
| `patient/Immunization.read` | Requests vaccination information. Currently unused by the application. |
| `patient/Observation.read` | Allows retrieval of clinical measurements and observations. |

The requested clinical scopes provide read-only access.

The authorization server determines which scopes are granted. Granted permissions may differ from requested permissions depending on user consent and server access policies.

ClearScript includes a `permitted()` function that examines the granted scopes returned in the token response.

    const granted =
        clean(authorized.state?.tokenResponse?.scope);

If the granted scope list is available, the application checks whether the requested resource can be accessed. If the scope list is omitted, the FHIR server continues to enforce authorization.

Removing unused permissions, such as Immunization access, is a planned improvement that supports the principle of least privilege.

### Redirect URI

    redirectUri: "index.html"

The redirect URI resolves to:

https://simsharkie.github.io/FHIR-smart-app/index.html

Following successful authorization, the authorization server redirects the browser to this location with a temporary authorization code and state parameter.

In a registered SMART application, the redirect URI must match the approved callback configuration to prevent authorization information from being redirected to unauthorized destinations.

### Starting Authorization — FHIR.oauth2.authorize()

Authorization begins in `launch.html`.

    FHIR.oauth2.authorize({
        clientId: "my_web_app",
        scope: "launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read",
        redirectUri: "index.html",
        iss: sandboxIss
    });

The `FHIR.oauth2.authorize()` function initiates authorization by preparing the request and redirecting the browser to the SMART authorization server.

The patient authenticates through the sandbox and approves the requested permissions.

### Completing Authorization — FHIR.oauth2.ready()

Authorization is completed in `index.html`.

    client = await FHIR.oauth2.ready();

    authorized = client;
    patientId = client.patient.id;
    server = client.state.serverUrl;

During a fresh authorization workflow, the `FHIR.oauth2.ready()` function handles the following steps:

1. Processes the authorization code returned through the callback.
2. Associates the callback with the saved authorization state.
3. Exchanges the authorization code at the token endpoint.
4. Obtains an access token and authorized launch context.
5. Returns an authorized FHIR client.

The application validates the patient identifier and server URL before retrieving clinical information.

The SMART JavaScript library automatically includes the access token in subsequent authorized FHIR requests using a bearer authorization header.

### Complete SMART Authorization Workflow

1. The patient opens ClearScript.
2. The patient selects **Sign in to the demo**.
3. `launch.html` calls `FHIR.oauth2.authorize()`.
4. The SMART library discovers the authorization configuration.
5. The browser redirects to the SMART authorization server.
6. The patient authenticates and approves access.
7. The authorization server returns a temporary authorization code.
8. The browser redirects to `index.html`.
9. `FHIR.oauth2.ready()` exchanges the authorization code for an access token.
10. The authorized patient context becomes available.
11. ClearScript requests permitted FHIR resources.
12. Retrieved clinical information populates the personalized application interface.

**Supporting Code:**

- [SMART Launch Configuration — launch.html, Lines 16–30](launch.html#L16-L30)
- [Starting Authorization — launch.html, Lines 34–46](launch.html#L34-L46)
- [Granted Scope Validation — index.html, Lines 2368–2376](index.html#L2368-L2376)
- [Completing Authorization — index.html, Lines 2499–2516](index.html#L2499-L2516)

---

## Requirement 4: Accurate and Understandable Information

### Patient-Centered Information Presentation

ClearScript presents clinical information through an organized interface designed to support patient understanding and medication literacy.

The application includes:

- Personalized medication dashboards.
- Searchable prescription records.
- Individual medication information cards.
- Calendar-based medication scheduling.
- Organized patient profiles.
- Clinical measurement explanations.
- Personalized educational resources.
- Accessibility and appearance preferences.

### Handling Missing and Unavailable Information

ClearScript distinguishes between missing information, unsuccessful requests, restricted access, and successful requests containing no matching records.

| Situation | Application Response |
| --- | --- |
| No allergy records returned | No allergies recorded in your health record. |
| No condition records returned | No conditions recorded in your health record. |
| No prescription records returned | No prescriptions recorded in your health record. |
| No matching observations | No matching health measurements recorded. |
| Missing clinical detail | Not recorded in your health record. |
| Information still loading | Displays a loading state. |
| Failed resource request | Displays an error message and provides a retry option. |
| Permission denied | Explains that access to the requested information was not granted. |

### Missing Allergy Information

Missing allergy information requires particular consideration because incomplete records cannot establish the absence of allergies.

    if (!rows.length)
        byId(type).textContent = allergy
            ? "No allergies recorded in your health record."
            : "No conditions recorded in your health record.";

The application avoids automatically interpreting an empty allergy response as confirmation that the patient has no known allergies.

Additional warnings are included in health summaries to remind users that empty allergy results do not rule out allergies.

### Failed Requests

When a clinical resource cannot be retrieved, the application provides an opportunity to retry the request.

    retry.onclick = () => loadSection(client, type);

This allows users to attempt retrieval again without interpreting an unsuccessful request as an empty clinical record.

### Information Limitations

- An active prescription does not confirm that a patient is taking the medication.
- Medication scheduling depends on the completeness and accuracy of recorded instructions.
- A medication's strength does not necessarily establish the prescribed dose.
- Missing allergy records do not establish that a patient has no allergies.
- Clinical measurements are limited to supported observation types.
- Patient-reported information may require professional verification.
- Educational information cannot replace individualized medical advice.

**Supporting Code:**

- [Summary Warnings — index.html, Lines 2186–2194](index.html#L2186-L2194)
- [Missing Allergy and Condition Handling — index.html, Line 2430](index.html#L2430)
- [Unavailable Information and Retry Handling — index.html, Lines 2482–2488](index.html#L2482-L2488)

---

## Requirement 5: Responsible Development

### Synthetic Patient Data

ClearScript uses synthetic patient records provided by the SMART Health IT R4 sandbox.

Patient demographics, prescriptions, medical conditions, allergies, and clinical observations retrieved from the demonstration environment are fictional.

The application is intended for educational and development purposes. Real patient information should never be entered into the public demonstration environment or sharing service.

### Secret and Credential Protection

ClearScript uses SMART on FHIR OAuth 2.0 authorization to manage access to patient information.

| Sensitive Information | Protection Method |
| --- | --- |
| Patient passwords | Authentication occurs through the SMART authorization server. |
| Client ID | Public application identifier that does not independently grant access. |
| Client secret | No client secret is embedded in the browser-based application. |
| Authorization code | Temporarily processed by the SMART JavaScript library. |
| Access token | Obtained dynamically during authorization and managed by the SMART library. |
| Session information | Browser session storage is cleared when the application's session-ending function runs. |
| MedPass sharing links | Encrypted summary sharing with configurable expiration and revocation functionality. |

The application includes session cleanup functionality.

    sessionStorage.clear();

This clears browser session storage when ending the application session. Clearing local session storage does not independently revoke an access token at the authorization server.

Passwords, access tokens, authorization codes, client secrets, active sharing links, and readable QR codes should be excluded from public repositories, screenshots, recordings, and submitted materials.

### Current Application Limitations

| Limitation | Description |
| --- | --- |
| Synthetic environment | The application operates within a demonstration healthcare environment. |
| Read-only access | ClearScript cannot modify the patient's electronic health record. |
| Medication adherence | The application cannot confirm whether medications have been taken. |
| Record completeness | Displayed information depends on available FHIR resources. |
| Limited observations | Supported measurements currently include blood pressure, HDL cholesterol, and LDL cholesterol. |
| Internet connectivity | FHIR retrieval and externally hosted sharing functionality require internet access. |
| Clinical decision-making | The application cannot diagnose conditions or provide individualized treatment recommendations. |
| Production readiness | Additional clinical validation, security testing, and privacy assessments are required before real-world deployment. |

### Future Improvements

- Expand supported clinical measurements and FHIR resources.
- Remove unnecessary authorization permissions.
- Introduce patient-reported medication adherence tracking.
- Expand clinically reviewed medication education.
- Integrate validated medication interaction information.
- Improve handling of incomplete clinical records.
- Introduce stronger recipient authentication for shared health summaries.
- Support integration with authorized clinical intake systems.

**Supporting Code:**

- [Sandbox Configuration — launch.html](launch.html#L16-L42)
- [Session Cleanup — index.html, Lines 2338–2350](index.html#L2338-L2350)
- [Authorization and Patient Context — index.html, Lines 2499–2516](index.html#L2499-L2516)

---

## Requirement 6: Kill the Clipboard — MedPass

### Feature Overview

ClearScript includes a patient-controlled digital health information sharing feature called **MedPass**.

MedPass supports the [CMS Kill the Clipboard initiative](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard) by reducing repetitive healthcare information collection and manual data entry.

Patients are frequently required to complete intake forms containing information already available within their electronic health records.

MedPass allows patients to reuse existing health information, review selected records, and create a digital health summary that can be shared with another person or healthcare provider.

### Information Available for Sharing

| Information | Data Source |
| --- | --- |
| Patient demographics | `Patient` |
| Prescription information | `MedicationRequest` |
| Allergies | `AllergyIntolerance` |
| Medical conditions | `Condition` |
| Health measurements | `Observation` |
| Medication discrepancies | Patient-reported information |
| Additional medications or supplements | Patient-reported information |
| Health concerns | Patient-reported information |
| Personal notes | Patient-entered information |

Patients control which available information is included in their summary.

### How MedPass Works

1. The patient authenticates through SMART on FHIR.
2. ClearScript retrieves authorized clinical resources.
3. The patient opens MedPass.
4. The patient selects the information they wish to include.
5. The application generates a FHIR-based digital health summary.
6. The patient reviews the selected information.
7. The patient chooses an export method or creates a SMART Health Link.
8. The recipient opens the shared summary using the generated link or QR code.

### Available Export Options

| Export Method | Purpose |
| --- | --- |
| Download FHIR JSON | Provides a structured, machine-readable FHIR document. |
| Download Text | Provides a readable text summary. |
| Copy Summary | Allows selected information to be reused elsewhere. |
| Print / Save as PDF | Creates a printable patient summary. |
| SMART Health Link | Enables digital sharing through an encrypted health document. |
| QR Code | Allows recipients to access the sharing link using a compatible device. |

### Creating a SMART Health Link

1. Open ClearScript and complete patient authentication.
2. Navigate to **MedPass**.
3. Select the desired demographic and clinical information.
4. Add fictional patient-reported information if desired.
5. Click **Review selected information**.
6. Review the generated health summary.
7. Choose a link expiration period.
8. Confirm consent to share the fictional demonstration summary.
9. Click **Create SMART Health Link**.
10. Copy the recipient link or use the generated QR code.

### Link Expiration Options

- 15 minutes
- 1 hour
- 24 hours

### Encryption and Sharing

MedPass uses browser-based encryption before uploading the selected health summary to the public [SMART Health Link demonstration API](https://api.vaxx.link).

The application generates a random encryption key and encrypts the selected FHIR document using AES-256-GCM through the JOSE library.

    const key =
        crypto.getRandomValues(new Uint8Array(32));

    const encrypted =
        await new jose.CompactEncrypt(
            new TextEncoder().encode(JSON.stringify(doc))
        )
        .setProtectedHeader({
            alg: "dir",
            enc: "A256GCM",
            cty: "application/fhir+json"
        })
        .encrypt(key);

The encrypted document is uploaded to the demonstration service. The decryption key is included within the sharing link.

Anyone possessing a valid recipient link or QR code may be able to access the shared information. These links must therefore be treated as sensitive.

### Recipient Experience

To demonstrate the recipient workflow:

1. Create a SMART Health Link through MedPass.
2. Select **Copy recipient link**.
3. Open a separate private browser window or another device.
4. Paste the recipient link or scan the QR code.
5. Select **Open summary**.
6. Review the information selected by the patient.
7. Return to the original application and revoke the demonstration link when finished.

The recipient viewer retrieves and decrypts the selected health summary without requiring access to the patient's original SMART account.

Only information included in the patient-selected document is available through the sharing workflow.

### Reducing Repeated Information Collection

| Traditional Healthcare Intake | ClearScript MedPass |
| --- | --- |
| Patients repeatedly enter medication information. | Existing prescription information can populate a digital summary. |
| Patients attempt to remember medication names and dosages. | Available prescription details are retrieved from FHIR resources. |
| Patients repeatedly list recorded allergies. | Available allergy information can be selected and shared. |
| Patients manually provide medical history. | Recorded medical conditions can be included in the summary. |
| Patients complete repetitive paper forms. | A reusable digital summary can support healthcare intake. |

### Current Functionality

- Patient-controlled information selection.
- FHIR-based document generation.
- Patient-reported information.
- Summary review and preview.
- FHIR JSON and text exports.
- Printable health summaries.
- Encrypted SMART Health Link generation.
- QR code generation.
- Configurable link expiration.
- Link revocation functionality.
- Recipient summary viewer.

### Limitations and Planned Improvements

MedPass currently uses synthetic patient information and a public demonstration sharing service.

The following capabilities remain future improvements:

- Verified recipient identity and stronger access controls.
- Automatic integration with healthcare provider intake forms.
- Production-ready health information exchange infrastructure.
- Formal International Patient Summary (IPS) conformance validation.
- Additional interoperability and clinical validation testing.

Link expiration and revocation cannot remove copies that recipients have already downloaded or saved.

**Supporting Code:**

- [MedPass Information Selection — index.html, Lines 1636–1685](index.html#L1636-L1685)
- [Encryption and Publishing — index.html, Lines 1763–1793](index.html#L1763-L1793)
- [Consent and Expiration Settings — index.html, Lines 1794–1838](index.html#L1794-L1838)
- [SMART Health Link and QR Code Generation — index.html, Lines 1839–1865](index.html#L1839-L1865)
- [Recipient Viewer — index.html, Lines 1869–1940](index.html#L1869-L1940)

---

## Technologies and Standards

| Technology | Purpose |
| --- | --- |
| HTML5 | Application structure and interface. |
| CSS3 | Styling, responsive design, and accessibility preferences. |
| JavaScript | Application functionality and clinical data processing. |
| SMART on FHIR | Standardized healthcare application authorization and launch. |
| FHIR R4 | Structured healthcare data exchange. |
| OAuth 2.0 | Authorization and access-token management. |
| OpenID Connect | User authentication and identity support. |
| FHIR Client JS | SMART authorization and FHIR API communication. |
| LOINC | Standardized clinical observation identifiers. |
| SMART Health Links | Patient-controlled digital health information sharing. |
| JOSE | Encryption and decryption of shared health documents. |
| GitHub Pages | Application hosting and deployment. |

---

## Deployment

ClearScript is deployed through GitHub Pages.

To deploy a separate copy of this application:

1. Place the application files, including `.nojekyll`, in the root of a GitHub repository.
2. Push the files to the `main` branch.
3. Open **Settings → Pages → Build and deployment**.
4. Select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` directory.
6. Save the configuration.
7. Wait for GitHub Pages deployment to complete.
8. Open the deployed application and verify the SMART authorization workflow.

When using a different hosting environment or registered SMART authorization server, ensure the client configuration and approved redirect URI match the deployment.

[GitHub Pages Setup Documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

---

## References

- [SMART Health IT Sandbox](https://launch.smarthealthit.org/)
- [HL7 FHIR R4 Documentation](https://hl7.org/fhir/R4/)
- [HL7 SMART App Launch Framework](https://hl7.org/fhir/smart-app-launch/)
- [SMART on FHIR JavaScript Client](https://docs.smarthealthit.org/client-js/)
- [HL7 Patient Resource](https://hl7.org/fhir/R4/patient.html)
- [HL7 MedicationRequest Resource](https://hl7.org/fhir/R4/medicationrequest.html)
- [HL7 AllergyIntolerance Resource](https://hl7.org/fhir/R4/allergyintolerance.html)
- [HL7 Condition Resource](https://hl7.org/fhir/R4/condition.html)
- [HL7 Observation Resource](https://hl7.org/fhir/R4/observation.html)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links Specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [CMS Kill the Clipboard Initiative](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)
- [LOINC](https://loinc.org/)

---

## Disclaimer

ClearScript is an educational SMART on FHIR application developed using synthetic patient data.

The application has not been clinically validated for production use and should not be used for medical diagnosis, treatment decisions, or real-world patient care.

All medication instructions and clinical information should be verified with a qualified healthcare professional.
