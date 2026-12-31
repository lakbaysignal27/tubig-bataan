# Tubig Bataan

An independent, mobile-first directory for water interruption notices and provider contacts across all 12 cities and municipalities of Bataan.

Live site: https://lakbaysignal27.github.io/tubig-bataan/ · Public repository: https://github.com/lakbaysignal27/tubig-bataan

Tubig Bataan is a community project, not an official water provider or emergency service. Water service is not the same across the province: households may use a water district, a municipal system, wells, or another provider. This directory does not establish coverage for every barangay or household.

## What the checks mean

- GitHub Actions checks the linked official or LGU reference pages every 30 minutes and records whether each page responded. A reachable page does not mean water is flowing.
- The interruption board only shows notices that have been checked and added with a direct official source link. No verified notice here does not mean service is normal.
- The issue form is for source-linked reports. A report is not displayed as a confirmed notice until a maintainer reviews it.
- Abucay and Samal provider details are marked unconfirmed here. Bagac’s provincial profile identifies the Bagac Water District, but does not prove every household is connected to it. Check your LGU or provider for your address.
- Providers can change contact information, operating arrangements, and notices. Confirm directly before relying on a phone number or service window.

Provider references include the [Bataan Provincial Government profiles](https://bataan.gov.ph/), [Bagac profile](https://bataan.gov.ph/bagac/), official water-district sites, the [Pilar LGU Citizen’s Charter](https://pilarbataan.gov.ph/citizens-charter/services/ext-pilar-water-system-1.html), and the [LWUA directory](https://open.gov.ph/lwua).

There are no API keys or paid services. GitHub Actions and GitHub Pages host and update the static site. Scheduled runs can be delayed.

## Local checks

Node.js 22 or newer is required. No package installation is needed.

```sh
node --test
node scripts/update.mjs
node scripts/build.mjs
```

Build output is `_site/`. This software is MIT licensed. External agency pages keep their own terms.
