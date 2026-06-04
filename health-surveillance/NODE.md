---
title: "Health Surveillance"
owners: ["serenakeyitan"]
---

# Health Surveillance Domain

Public health data visualization and tracking systems that combine authoritative sources (CDC, WHO) to provide real-time disease surveillance.

## Projects

### hantavirus-tracker
Live map combining CDC NNDSS weekly data and WHO Disease Outbreak News for hantavirus cases and outbreaks.

**Key Design Decisions:**
- Static data generation via GitHub Actions (daily at 07:00 UTC)
- No runtime API calls from browser - all data baked into deploy
- Two-tier visualization: confirmed US cases (CDC) vs outbreak posts (WHO)
- Leaflet for mapping without API keys

**Data Sources:**
- CDC NNDSS: Weekly US state-level confirmed cases (1-2 week lag)
- WHO DON: International outbreak posts (sparse global coverage)

## Principles
- Data accuracy over timeliness
- Clear source attribution
- Visual distinction between confirmed cases and outbreak reports
- Not a medical resource - always defer to local health authorities