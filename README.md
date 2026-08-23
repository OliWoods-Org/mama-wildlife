<p align="center">
  <h1 align="center">mama-wildlife</h1>
  <h3 align="center"><em>Endangered species tracking (IUCN), wildlife crime reporting, eco-tourism guide.</em></h3>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL-3.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/cost-Free_Forever-green" alt="Free">
  <img src="https://img.shields.io/badge/status-Prototype-yellow" alt="Prototype">
  <a href="https://mama.oliwoods.ai"><img src="https://img.shields.io/badge/Built_with-MAMA-8b5cf6" alt="Built with MAMA"></a>
  <a href="https://mama.oliwoods.ai/foundation"><img src="https://img.shields.io/badge/OliWoods-Foundation-10b981" alt="OliWoods Foundation"></a>
</p>

---

---

## Status / Honesty

This repository is a **prototype library** under the Mama Foundation (Scheme C). It is **not** production clinical software, **not** HIPAA certified, and **not** cleared for care delivery.

- Maturity: **Prototype**
- Portal path: [https://mama.oliwoods.ai/foundation/wildlife](https://mama.oliwoods.ai/foundation/wildlife)
- See [MAMA-MSTR#959](https://github.com/OliWoods-Org/MAMA-MSTR/issues/959)


> *"We are living through the sixth mass extinction. 1 million species face extinction in the coming decades — at a rate 1,000 times faster than natural background extinction. Wildlife crime is now the fourth-largest criminal enterprise on Earth. The animals need more eyes."*
> — IPBES Global Assessment, 2019 / UNODC World Wildlife Crime Report, 2022

## Why This Exists

Wildlife conservation has a data problem. Rangers are outnumbered. Sightings go unreported. Poaching networks move faster than enforcement agencies. Eco-tourists witness crimes and don't know how to report them. Species population data sits in IUCN databases that most people cannot navigate.

- **1 million species** face extinction in the coming decades — the largest extinction event since the dinosaurs (IPBES, 2019)
- **$23 billion/year** — the estimated value of the global illegal wildlife trade, making it the fourth-largest criminal enterprise globally (UNODC, 2022)
- **Wildlife crime reports** from the public have a < 5% conversion to enforcement action due to poor reporting infrastructure (TRAFFIC, 2022)
- **Eco-tourism generates $600B/year** but 80% of tourists have no structured way to contribute to conservation during visits (UNWTO, 2023)

Every sighting reported, every crime documented, every eco-tourist informed — it compounds.

## System Architecture

```mermaid
flowchart TD
    A[Ranger / Tourist / Researcher\n/ Community Member] --> B[MAMA Interface\nMobile + offline capable]
    B --> C{Report Type}
    C -->|Sighting| D[Species ID Assistant\nPhoto + description\nClaude Vision + IUCN match]
    C -->|Crime Report| E[Wildlife Crime Reporter\nStructured, anonymous\nGPS + photo + narrative]
    C -->|Eco-Tourism| F[Destination Guide\nIUCN-verified species\nby location + season]
    D --> G[IUCN Red List Sync\nReal-time conservation\nstatus lookup]
    G --> H[Sighting Database\nVerified community\nobservations + trends]
    E --> I[Crime Alert Router\nLocal authority + INTERPOL\nWildlife Crime Unit + TRAFFIC]
    F --> J[Responsible Tourism Tips\nEthical viewing guidelines\nper species]
    H --> K[Species Heatmap\nPopulation trends\nby region + time]
    K --> L[Research Export\nOpen data for\nconservation organizations]
    H & I & K --> M[(Supabase\nObservation + alert store)]
    M --> N[GBIF / iNaturalist\nBidirectional data sync]
```

## Features

| Feature | Description | Data Source |
|---------|-------------|-------------|
| **Species ID from Photo** | Upload or describe a sighting — AI identifies species and returns IUCN conservation status | Claude Vision + IUCN Red List API |
| **IUCN Red List Integration** | Real-time conservation status (Extinct → Least Concern) for 150,000+ species | IUCN API v4 |
| **Wildlife Crime Reporter** | Anonymous, structured crime reporting with GPS, photo, and narrative — routed to authorities | INTERPOL + TRAFFIC |
| **Species Sighting Database** | Community-verified observation log with population trend visualization | GBIF + iNaturalist sync |
| **Eco-Tourism Destination Guide** | IUCN-verified species by location and season with responsible viewing guidelines | UNWTO + IUCN |
| **Population Heatmap** | Geographic visualization of sighting density and trend direction per species | Open data export |
| **Ranger Alert System** | Real-time notifications to registered rangers when crime reports are filed in their zone | Twilio SMS + WhatsApp |
| **Research Data Export** | Open, structured sighting data exportable for conservation organizations and scientists | CSV + GeoJSON |

## Research Foundation

| Citation | Finding | Relevance |
|----------|---------|-----------|
| IPBES (2019) | 1 million species face extinction; rate 1,000x natural background | Urgency framing |
| UNODC (2022) | Wildlife crime = $23B/year global criminal enterprise, 4th largest | Crime reporting priority |
| TRAFFIC (2022) | < 5% of public wildlife crime reports convert to enforcement without structured reporting | Crime reporter design |
| IUCN (2023) | 44,016 species threatened; Red List is definitive global standard | Species ID architecture |

## Quick Start

```bash
git clone https://github.com/OliWoods-Org/mama-wildlife.git
cd mama-wildlife
npm install
npm run dev
```

## Tech Stack

- **Runtime:** Node.js + TypeScript
- **Validation:** Zod schemas
- **Database:** Supabase (PostgreSQL + PostGIS for geospatial)
- **AI:** Claude API (species ID from description/photo, crime classification)
- **Data:** IUCN Red List API, GBIF API, iNaturalist API
- **Alerts:** Twilio (SMS/WhatsApp), Resend (email)
- **Maps:** Mapbox GL / Leaflet with GBIF occurrence layers

## Contributing

We welcome contributions from wildlife biologists, conservation data scientists, rangers, eco-tourists, and developers. Species identification model improvements and multilingual support are the highest-value contributions right now.

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/amazing-feature`)
3. Commit your changes
4. Push and open a PR

## License

AGPL-3.0 — Free to use, modify, and distribute.

---

<p align="center">
  <strong>Built by the <a href="https://oliwoods.ai">OliWoods Foundation</a></strong><br>
  <em>Free forever. Open source. Because 1 million species cannot speak for themselves.</em>
</p>
