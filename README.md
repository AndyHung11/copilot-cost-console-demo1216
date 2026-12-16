# Copilot Credit Console Demo

Static deployment: https://andyhung11.github.io/copilot-cost-console-demo1216/

The site starts in isolated Sample Data mode with fictional records. No sign-in or Microsoft Graph requests are needed for the demo. Sample actions affect memory only.

The sample represents 1,000 employees, 800 managed users and eight departments, with natural fictional names. Cowork monthly targets reference Corporate Knowledge Workers in the [official Copilot Credit Estimator](https://aka.ms/CopilotCreditPlanningModel), reviewed December 16, 2026: light 2,200–6,160, medium 6,160–8,800 and heavy 8,800–15,400 credits per person per month (official daily ranges multiplied by 22 working days). These are planning estimates, not guaranteed usage or fixed rates.

The 50%/30%/20% intensity distribution, individual variation, onboarding, inactive users, daily allocation and sessions are local demonstration assumptions. Departments have unequal headcounts (240/160/65/110/45/85/30/65), distinct intensity mixes, rollout timing, idle rates and budgets. Per-person activity includes non-use days and occasional bursts, alongside departmental sprint, month-close and marketing campaign patterns. Cowork full-month plans stay within the referenced ranges.

Other service scenarios use department affinities, individual adoption and separate monthly ramps and activity calendars instead of a fixed portfolio percentage. Their quantities are fictional, not official service estimates. The three `sample-*` services are not a Microsoft service catalog; their modeled launch dates are fictional. Funding shares vary across modeled prepaid cycles and PAYG/overage scenarios. All synthetic reports reconcile, and a fixed seed keeps the same as-of date reproducible. The expandable sample model panel displays these distinctions, department composition and the official source.

Light/dark appearance can be switched in the header and is saved locally. The Copilot image and favicon are served locally from an [official Microsoft image](https://res.cdn.office.net/officehub/images/content/images/unauth-copilotcom/copilot-mobile-logo-static-286643fc8c.png). This is an independent demonstration, not an official Microsoft product.

The executive home starts with the selected-period trend and comparison. Quick periods, time granularity and standard comparisons apply immediately; manual dates and custom comparison dates show a pending notice until applied. Fixed MTD/QTD/YTD benchmarks depend on the end date, not the selected start date. Balance, policy and watchlist displays remain explicitly latest snapshots rather than fabricated historical results.

This repository contains compiled static website assets, not a backend, tenant data, credentials, or the development project's environment files.

Real mode requires your own public Entra application identifiers, the exact site's HTTPS URL registered as a SPA redirect URI, and the relevant delegated permissions and directory roles. Deployment does not register redirect URIs or grant tenant consent. Do not enter passwords, client secrets, or tokens in the console.

Microsoft Graph Cost Management endpoints are beta and not supported by Microsoft for production use. Quantities are credits; forecasts and any optional manually configured currency conversions are estimates.

History and settings stay in each browser. Synchronization does not continue after closing the page. Displayed roles are navigation preferences, not backend authorization.

Publish this repository's `main` branch, root folder `/`, using GitHub Pages.
