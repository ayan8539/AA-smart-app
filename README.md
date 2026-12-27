# MedCheck

## Launch
1. Open https://ayan8539.github.io/AA-smart-app/launch.html
2. If a sign-in button appears, click it.
3. In the SMART Health IT R4 sandbox, choose a sample patient.
4. You should see name, birth date, active medications and allergies.
5. Optional: click "Create health link" to show a QR code.

This is a standalone patient launch. No settings need to be entered.

## Requirement 1: Purpose
MedCheck helps caregivers check a family member's medications,
prescribers and allergies in one view. Beyond the starter app, it adds
this medication view and a QR code for sharing.

## Requirement 2: FHIR data
- Patient: name and birth date.
- MedicationRequest: active prescriptions, with the prescriber
  (Practitioner) and Medication included through _include.
- AllergyIntolerance: substance, reaction and severity.
All searches use the signed-in patient's ID.

## Requirement 3: SMART workflow and settings
- Launch type: standalone patient launch, started by launch.html.
- Server (iss): SMART Health IT R4 sandbox, set in launch.html. The
  fhirclient library discovers the authorization settings from it.
- Client ID: my_web_app. It identifies the app and is not a secret.
- Scopes: launch/patient (choose a patient), openid and fhirUser
  (identify the user), and read access to Patient, MedicationRequest,
  AllergyIntolerance, Practitioner and Medication. The server may
  grant fewer than requested.
- Redirect URI: index.html, where the browser returns. It must match
  what is registered, on servers that require registration.
- FHIR.oauth2.authorize() sends the browser to sign in. It returns
  with a code, and FHIR.oauth2.ready() exchanges the code for an
  access token that is sent with FHIR requests.

## Requirement 4: Understandable information
The medication list shows prescriptions, not doses taken. Failed
requests show "Could not load". "None recorded" means nothing was
returned, NOT that the patient has no allergies.

## Requirement 5: Responsible development
Synthetic data only. No client secret, password or token is in the
repository. Limitations: no caregiver (proxy) sign-in, and allergy
display is untested with a patient who has allergies.

## Requirement 6: Kill the Clipboard
"Create health link" encrypts a summary of medications and allergies,
hosts it on a public demo server and shows a QR code, so patients do
not have to rewrite this information. Anyone with the code can open
it. No passcode or expiry is set, and the summary has not been
validated against the IPS standard.
