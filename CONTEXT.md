# CONTEXT.md

## High Impact Athletes (HIA)

High Impact Athletes is a nonprofit founded by Olympic tennis player Marcus Daniell. It connects 230+ professional athletes with evidence-based charities. HIA's model directs donations to a portfolio of charities selected for their measurable, cost-effective impact on global health, poverty, and existential risk.

Key people: Marcus Daniell (co-founder), Hugo Inglis (co-founder, senior leader), Kevin Rassool (Tech Director), Paddy (tech).

## Race for Impact (RFI)

Race for Impact is HIA's peer-to-peer fundraising programme, embedded within HYROX fitness events globally. Athletes sign up to fundraise for HIA's charity portfolio alongside their HYROX race. The programme has raised millions across 15+ countries.

### How it works

1. An athlete registers to fundraise via their Raisely-powered fundraising page.
2. They share their page with friends, family, and colleagues to collect donations.
3. Donations go to HIA's portfolio of evidence-based charities.
4. Athletes race at HYROX events, with fundraising tied to their race participation.

### Brand

- Full name: Race for Impact
- Partnership: HIA x HYROX
- Positioning line: "Compete for a Better World"
- Tone: Fundraising coach. Motivational, direct, confident. Not preachy. Not corporate.
- See the tone guidelines in the organisation's shared skills if writing copy.

### Key terminology

- **Fundraiser / Athlete**: The person racing and fundraising. Not "donor".
- **Donor / Supporter**: The person giving money to a fundraiser's page.
- **Campaign**: A specific HYROX event's fundraising instance (e.g. "RFI London 2026").
- **Portfolio**: HIA's curated set of charities. Never name individual charities as the sole recipient.
- **PURL**: Personal URL. Each fundraiser's unique Raisely page link.
- **Pro / Relay / Singles**: HYROX race categories.

### Tech stack

- **Raisely**: Fundraising platform (heavily customised). Hosts campaign and fundraiser pages.
- **Customer.io**: Email/messaging automation.
- **PostHog**: Product analytics.
- **Stripe**: Payment processing.
- **Make.com**: Workflow automation.
- **Cloudflare Pages**: Hosting for custom-built sites (corp landing, wrapped, roxfit, etc.).
- **Twenty CRM**: Self-hosted CRM at crm.hia.team.
- **Claude Code**: AI coding agent, integrated with Slack for the vibe coding pipeline.

### Repo ecosystem

| Repo | Purpose |
|---|---|
| `rfi-corporate-landing` | Corporate partnerships signup page |
| `wrapped` | Post-race personalised impact experience |
| `raisely-campaign-global` | Raisely custom components for RFI campaigns |
| `roxfit-landing` | ROXFIT partnership landing page |

New repos created from this template inherit the org-level branch protection ruleset automatically.

## Impact data

HIA maintains a canonical spreadsheet of charity impact calculations, published as auto-updating CSV:

```
https://docs.google.com/spreadsheets/d/e/2PACX-1vRSgjBNpPeStWu9uqEXHKqhwN37nKNpr0CUoTqJu2csRK0a0AymEDRxv8mwt5kb8-6GpB6XYDx6BSmQ/pub?gid=1488097246&single=true&output=csv
```

Fetch this URL to get current impact metrics for all HIA charities. Use this when building anything that references donation impact.
