# Heartwell Care

Build a polished, professional, modern, fully responsive healthcare SaaS web application named "CardioCare — Heart Disease Risk Assessment and Management System".

TECH / ARCHITECTURE
- Use React, TypeScript, Tailwind CSS and a clean reusable component-based architecture, following the Lovable default stack and shadcn/ui where useful.
- Use React Router (or the project-standard routing approach) with real navigable routes and a shared responsive app shell.
- Use Lucide icons, accessible semantic markup, keyboard-friendly controls, clear focus states, form labels, validation, loading/empty/success states, and responsive layouts for desktop, tablet and mobile.
- Visual identity: white/light backgrounds, deep navy blue as primary, restrained red for alerts/high risk, teal for positive/preventive actions; refined typography, generous whitespace, subtle borders/shadows, professional clinical SaaS feel. Avoid a generic template look.
- Create a cohesive design system with reusable buttons, cards, badges, form fields, tables, chart panels, page headers, sidebar, topbar, breadcrumbs, and responsive mobile navigation.

IMPORTANT MEDICAL SAFETY / DATA INTEGRITY
- This is an educational/demo prototype, NOT a medical device and NOT for diagnosis, treatment, triage, or clinical decisions.
- Do NOT implement or invent any heart-disease prediction formula, score, classifier, thresholds, or risk calculation. Do not imply that form inputs produce a medically valid risk estimate.
- Any risk/result examples must be prominently labelled "DEMO ONLY — fictional sample, not a real assessment". Keep sample risk result values static mock content, not calculated from user input. The assessment form may save a submitted questionnaire as an unscored self-reported record and show a clear message that no validated model is connected.
- Display a persistent, readable disclaimer in relevant areas: results are illustrative only; consult a qualified healthcare professional for personal medical advice. For urgent symptoms (e.g. chest pain, severe breathlessness, fainting), seek emergency medical care; do not rely on this app.
- Use fictional demonstration names and records only; never use real personal/health data. Clearly label all seeded dashboard metrics and charts as fictional demo data.

PAGES / ROUTES
1. Landing page (/): strong hero with product positioning, concise safety note, feature highlights, how-it-works steps, CTA buttons to sign in/register and a clean footer.
2. Login (/login) and registration (/register): functional client-side forms with validation and demo authentication flow. Do not require real backend credentials. Explain demo access; provide a way to enter the demo app.
3. Patient dashboard (/patient): welcome header, demo-only summary cards, recent activity, preventive checklist, trend/chart panel with fictional data and clear demo labels, quick actions.
4. Health information form (/health-information): accessible multi-section form for basic demographics (age range, sex optional/prefer not to say), lifestyle (smoking, activity, diet), and self-reported history (e.g. blood pressure/cholesterol/diabetes status, family history). Use sensible optionality, helper text, validation and consent acknowledgement. Never calculate a score. On submit, store only a local demo record (or app state) and confirm it is saved as an unscored questionnaire.
5. Cardiovascular risk assessment (/assessment): explain limitations and what the questionnaire does; allow user to review/submit health information; explicitly state no validated prediction model is connected and no automated risk assessment will be performed. Functional navigation to health form and history.
6. Risk result (/results): static fictional example result card with prominent "DEMO ONLY" label, illustrative category and explanation; explicitly state not based on the current user's answers and not clinically validated. Include safe next steps and link to guidance/history. Never present a generated personal risk result.
7. Preventive health guidance (/guidance): general evidence-informed wellness topics phrased as educational information (physical activity, balanced diet, tobacco avoidance, sleep, routine checkups, medication adherence only as directed by clinician). Avoid personalized prescriptions, exact medical targets, or replacing clinician advice. Include urgent symptom safety note.
8. Assessment history (/history): responsive table/list of fictional demo entries and locally submitted unscored questionnaires, with date/status and details; filters/search if practical. Distinguish "Unscored questionnaire" from fictional demo examples.
9. Doctor dashboard (/doctor): clinician-oriented demo overview with fictional patient list, review status, appointment/activity cards; all records labelled fictional. Do not expose real patient info or enable diagnosis.
10. Admin dashboard (/admin): demo-only operational metrics, user/role table, recent activity and system status, with clear fictional data labels. Role navigation is a prototype only.

FUNCTIONALITY
- All navigation items, CTA buttons, cards/actions, tabs, filters, forms and back links should work. No dead buttons.
- Add a role-aware demo navigation entry point so visitors can switch between Patient, Doctor and Admin demo views; clearly indicate role simulation only, not real authorization.
- Demo login/register should provide a smooth client-side flow; registration validates fields, login accepts demo credentials or any non-empty valid email/password with explicit demo-mode messaging. Use localStorage only for non-sensitive demo session and submitted unscored questionnaire data; don't store passwords or sensitive real health data. Include a clear reset/demo data control.
- Patient forms must not write health details to any remote service. Use local state/localStorage only and show privacy/demo notice.
- Charts should be attractive and use fictional static data; include accessible labels/tooltips and never imply clinical inference.
- Provide polished responsive layouts, realistic but fictional sample names/data, empty states, toast/inline feedback, and consistent visual hierarchy.

DELIVERABLE
Build the complete experience, not just a landing-page mockup. Ensure all ten requested pages are implemented, routes work, mobile navigation works, and the app compiles cleanly. Prioritize a coherent high-quality visual design and clear medical safety boundaries throughout.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/7c34f6c0-507f-40ec-b98d-50ea65ebb39a).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
