# AJet AI Assistant

Responsive static prototype for an internal airline customer-experience workflow.

## Run locally

Open `index.html` in a modern browser. No packages or build tools are required.

## Demo scenarios

- 10 August 2026, VF65
- 13 November 2026, VF25
- 12 September 2026, VF100

Unknown flights return a manual-review outcome. All records are illustrative sample data.

## Limitations and data handling

- This prototype is not connected to AJet IRROPS, ATOM, PSS, CRM, or regulatory systems.
- Demo outcomes are not legal determinations and must not decide real passenger claims.
- Extraordinary circumstances do not automatically remove compensation rights. A production decision engine requires validated legal rules, flight scope, causation, evidence, and review by the responsible teams.
- Do not commit real passenger data, PNRs, employee information, credentials, or confidential operational records to this repository.

## Deploy as a private web preview with Cloudflare Pages

Cloudflare Pages supports private GitHub repositories. Import this repository in the Cloudflare dashboard:

1. Open Workers & Pages and create a Pages application.
2. Choose Import an existing Git repository and select `pradeisgod/ajet-ai-assistant`.
3. Set production branch to `main`.
4. Set build command to `exit 0`.
5. Set build output directory to `.` (the repository root, where `index.html` lives).
6. Save and deploy.

Important: the normal production `*.pages.dev` address is public by default. To restrict it, open the Pages project, go to Settings, and enable the Access policy. Then open the generated Access application under Zero Trust > Access > Applications, edit its Public hostname and remove the wildcard subdomain so the policy applies to the production project hostname. Restrict the Allow policy to the intended email address. Re-enable the preview Access policy afterward if preview deployments are also used.

Cloudflare's documented procedure:
- Git integration: https://developers.cloudflare.com/pages/get-started/git-integration/
- Static HTML deployment: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
- Protecting the production pages.dev hostname: https://developers.cloudflare.com/pages/platform/known-issues/#enable-access-on-your-pagesdev-domain

The website is a demonstration only. Do not connect confidential airline systems or real passenger data without security, legal, and IT approval.
