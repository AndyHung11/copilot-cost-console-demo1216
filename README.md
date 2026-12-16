# Copilot Credit Console Demo

Static deployment: https://andyhung11.github.io/copilot-cost-console-demo1216/

The site starts in isolated Sample Data mode with fictional records. No sign-in or Microsoft Graph requests are needed for the demo. Sample actions affect memory only.

This repository contains compiled static website assets, not a backend, tenant data, credentials, or the development project's environment files.

Real mode requires your own public Entra application identifiers, the exact site's HTTPS URL registered as a SPA redirect URI, and the relevant delegated permissions and directory roles. Deployment does not register redirect URIs or grant tenant consent. Do not enter passwords, client secrets, or tokens in the console.

Microsoft Graph Cost Management endpoints are beta and not supported by Microsoft for production use. Quantities are credits; forecasts and any optional manually configured currency conversions are estimates.

History and settings stay in each browser. Synchronization does not continue after closing the page. Displayed roles are navigation preferences, not backend authorization.

Publish this repository's `main` branch, root folder `/`, using GitHub Pages.
