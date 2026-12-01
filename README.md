# MEDIFLOW

MEDIFLOW is a single-page hospital and care-coordination prototype for patients and healthcare teams. Open `generativeai.html` in a modern browser to try the dashboard.

## Included workflows

- View a care-team overview and upcoming appointments.
- Use separate patient and healthcare-provider demo sign-in paths with role-specific workspaces.
- Add patients, book appointments, and review patient visit requests.
- Use the patient-facing "My care" view to review visits, readings, and follow-up reminders, or request an appointment.
- Record patient vitals and review the latest documented readings.
- Schedule follow-up reminders and mark them complete.
- Search for hospitals near a city or ZIP code using Google Maps, or request browser location to open a nearby-hospital map.
- Browse illustrative sample care listings.
- Use the MEDIFLOW Care Assistant for guided appointment, follow-up, and hospital-search workflows.

## Prototype limitations

This is a front-end demonstration, not a production hospital information system. Demo records are stored in the browser's local storage on the current device and are not encrypted, synchronized, or shared with a healthcare team. Do not enter real patient information.

Sign-in is a role-selection demo only: credentials are not verified or stored, and the role split is not an authorization or privacy boundary. The Care Assistant uses local scripted workflows; it is not connected to a language model, live support team, provider system, or emergency service.

The sample care listings are fictional/illustrative and are not verified. Nearby-hospital search opens Google Maps in a new tab; verify facility details and availability directly. MEDIFLOW does not diagnose, triage, interpret vital readings, or replace advice from a qualified healthcare professional. For emergencies, contact local emergency services.

Production use would require a secure backend, authentication and role-based permissions, encryption and audit logging, reliable verified provider data, clinical governance, and review for applicable healthcare privacy and safety requirements.
