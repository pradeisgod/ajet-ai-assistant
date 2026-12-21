# AJet AI Assistant

A responsive static prototype for an internal airline customer-experience workflow.

## Run locally

Open `index.html` in a modern browser. No build tools or package installation are required.

## Demo scenarios

- 10 August 2026, VF65
- 13 November 2026, VF25
- 12 September 2026, VF100

Unknown flights return a manual-review outcome. All records are illustrative sample data.

## Important limitations

- This prototype is not connected to AJet IRROPS, ATOM, PSS, CRM, or regulatory systems.
- Demo outcomes are not legal determinations and must not be used to decide real passenger claims.
- Extraordinary circumstances do not automatically remove compensation rights. A production decision engine requires validated legal rules, flight scope, causation, evidence, and review by the responsible teams.
- Do not commit real passenger data, PNRs, employee information, credentials, or confidential operational records to this repository.

## Private web preview

The repository can be private while a static website published through a standard public hosting URL remains publicly accessible. To keep the demo restricted, deploy it to Cloudflare Pages from this GitHub repository, then create a Cloudflare Zero Trust Access application for the site's hostname and allow only the intended email address.

Cloudflare Pages supports importing private GitHub repositories. For a plain HTML site, use:
- Production branch: `main`
- Build command: `exit 0`
- Build output directory: `/`

References:
- https://developers.cloudflare.com/pages/get-started/git-integration/
- https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/
